<script setup lang="ts">
import { computed, nextTick, onMounted, ref } from 'vue'
import { ArrowRight, FileText, Image, Search, X } from 'lucide-vue-next'
import ImagePreviewDialog from '@/components/ImagePreviewDialog.vue'
import { apiErrorMessage, http } from '@/services/http'
import type { ApiResponse, PairPhoto, Period, SupportPairDetail } from '@/types/api'
import { labelOf, reflectionStatusLabel } from '@/utils/labels'

type MaterialAction =
  | { kind: 'photo'; id: number; decision: 'APPROVED' | 'REJECTED' }
  | { kind: 'accept' | 'end'; id: number }

const pairs = ref<SupportPairDetail[]>([])
const periods = ref<Period[]>([])
const periodId = ref<number | ''>('')
const keyword = ref('')
const loading = ref(true)
const error = ref('')
const periodError = ref('')
const actionError = ref('')
const success = ref('')
const busy = ref(false)
const selectedPairId = ref<number>()
const detailDialog = ref<HTMLDialogElement>()
const confirmationDialog = ref<HTMLDialogElement>()
const action = ref<MaterialAction | null>(null)
const previewPhoto = ref<PairPhoto | null>(null)
const reason = ref('')
let loadVersion = 0
let detailOpener: HTMLButtonElement | undefined

function normalize(value: string) {
  return value.normalize('NFKC').replace(/\s+/g, '').toLowerCase()
}

function progressFor(pair: SupportPairDetail) {
  const approvedPhotos = pair.photos.filter(photo => photo.status === 'APPROVED').length
  const pendingPhotos = pair.photos.filter(photo => photo.status === 'ADMIN_PENDING').length
  const submittedReflections = pair.reflections.filter(item => ['SUBMITTED', 'APPROVED'].includes(item.status)).length
  const blockers: string[] = []
  if (approvedPhotos < pair.photoMin) blockers.push(`还缺 ${pair.photoMin - approvedPhotos} 张审核通过的照片`)
  if (approvedPhotos > pair.photoMax) blockers.push(`审核通过照片超过上限 ${pair.photoMax} 张`)
  if (submittedReflections < 2) blockers.push(`还缺 ${2 - submittedReflections} 份活动感悟`)
  if (submittedReflections > 2) blockers.push('活动感悟数量异常')
  const canAccept = pair.canAccept && blockers.length === 0
  const status = pair.status === 'COMPLETED' ? '验收完成'
    : pair.status === 'ENDED' ? '已解除'
    : canAccept ? '可验收'
    : pendingPhotos > 0 ? '待审核'
    : labelOf(pair.status)
  const tone = pair.status === 'COMPLETED' || canAccept ? 'mint'
    : pair.status === 'ENDED' ? 'muted'
    : pendingPhotos > 0 ? 'amber' : 'blue'
  return { approvedPhotos, pendingPhotos, submittedReflections, blockers, canAccept, status, tone }
}

const cards = computed(() => pairs.value.map(pair => ({ pair, progress: progressFor(pair) })))
const visibleCards = computed(() => {
  const term = normalize(keyword.value)
  if (!term) return cards.value
  return cards.value.filter(({ pair }) =>
    [pair.navigator.name, pair.navigator.studentNo, pair.climber.name, pair.climber.studentNo, pair.pairNo]
      .some(value => value && normalize(value).includes(term)))
})
const selected = computed(() => cards.value.find(({ pair }) => pair.id === selectedPairId.value))
const title = computed(() => {
  if (action.value?.kind === 'accept') return '人工验收帮扶对'
  if (action.value?.kind === 'end') return '解除帮扶对'
  return action.value?.kind === 'photo' && action.value.decision === 'REJECTED' ? '驳回照片' : '通过照片'
})

async function loadPairs() {
  const version = ++loadVersion
  loading.value = true
  error.value = ''
  try {
    const response = await http.get<ApiResponse<SupportPairDetail[]>>('/admin/materials/pairs', {
      params: { periodId: periodId.value || undefined },
    })
    if (version === loadVersion) pairs.value = response.data.data
  } catch (e) {
    if (version === loadVersion) error.value = apiErrorMessage(e)
  } finally {
    if (version === loadVersion) loading.value = false
  }
}

async function loadPeriods() {
  try {
    periods.value = (await http.get<ApiResponse<Period[]>>('/periods')).data.data
  } catch (e) {
    periodError.value = apiErrorMessage(e)
  }
}
async function openDetail(id: number, event: MouseEvent) {
  if (detailDialog.value?.open) return
  detailOpener = event.currentTarget as HTMLButtonElement
  success.value = ''
  selectedPairId.value = id
  await nextTick()
  detailDialog.value?.showModal()
}

function onDetailClosed() {
  if (detailDialog.value?.open) return
  selectedPairId.value = undefined
  detailOpener?.focus({ preventScroll: true })
  detailOpener = undefined
}

async function openAction(next: MaterialAction) {
  if (busy.value || confirmationDialog.value?.open) return
  action.value = next
  reason.value = ''
  actionError.value = ''
  await nextTick()
  confirmationDialog.value?.showModal()
}

function closeAction() {
  if (!busy.value) confirmationDialog.value?.close()
}

async function submit() {
  const current = action.value
  const note = reason.value.trim()
  if (!current || busy.value || !note) return
  busy.value = true
  actionError.value = ''
  try {
    const response = current.kind === 'photo'
      ? await http.post<ApiResponse<SupportPairDetail>>(`/admin/materials/photos/${current.id}/review`, {
        decision: current.decision, reason: note,
      })
      : await http.post<ApiResponse<SupportPairDetail>>(`/admin/materials/pairs/${current.id}/${current.kind}`, { reason: note })
    const updated = response.data.data
    pairs.value = pairs.value.map(pair => pair.id === updated.id ? updated : pair)
    success.value = current.kind === 'accept' ? '人工验收完成。'
      : current.kind === 'end' ? '帮扶对已解除。' : '照片审核完成。'
    confirmationDialog.value?.close()
  } catch (e) {
    actionError.value = apiErrorMessage(e)
  } finally {
    busy.value = false
  }
}

onMounted(() => { void loadPairs(); void loadPeriods() })
</script>

<template>
  <section class="card material-search">
    <header><div><h2>帮扶对总览</h2><p>查看材料进度，选择帮扶对办理审核和验收。</p></div></header>
    <div class="card-body material-filters">
      <label>搜索帮扶对
        <span class="material-search-input">
          <Search :size="18" aria-hidden="true" />
          <input v-model="keyword" type="search" placeholder="任一方姓名、学号或帮扶对编号" />
        </span>
      </label>
      <label>筛选期次
        <select v-model="periodId" @change="loadPairs">
          <option value="">全部期次</option>
          <option v-for="p in periods" :key="p.id" :value="p.id">{{ p.name }}</option>
        </select>
      </label>
    </div>
  </section>

  <div v-if="periodError" class="notice warning" role="status">期次选项加载失败：{{ periodError }} <button type="button" class="button small ghost" @click="periodError = ''; loadPeriods()">重试</button></div>
  <div v-if="loading" class="loading-state" role="status">正在加载帮扶对…</div>
  <div v-else-if="error" class="notice danger" role="alert">{{ error }} <button type="button" class="button small ghost" @click="loadPairs">重试</button></div>
  <template v-else>
    <p class="material-result-count" role="status">当前显示 {{ visibleCards.length }} 组</p>
    <div v-if="!visibleCards.length" class="empty-state card">
      <h3>{{ keyword.trim() ? '没有找到符合条件的帮扶对' : '暂无正式帮扶对' }}</h3>
      <p v-if="keyword.trim()">可试试另一方的姓名或学号，或切换期次。</p>
      <button v-if="keyword.trim()" type="button" class="button small secondary" @click="keyword = ''">清空搜索</button>
    </div>
    <div v-else class="material-pair-grid">
      <button v-for="{ pair, progress } in visibleCards" :key="pair.id" class="card material-pair-card"
        type="button" aria-haspopup="dialog" :aria-label="`查看材料：${pair.navigator.name} 与 ${pair.climber.name}，${pair.pairNo}`"
        @click="openDetail(pair.id, $event)">
        <span class="material-card-top">
          <span class="material-pair-meta">{{ pair.periodName }} · {{ pair.pairNo }}</span>
          <span class="material-badge" :data-tone="progress.tone">{{ progress.status }}</span>
        </span>
        <span class="material-names">
          <span><strong>{{ pair.navigator.name }}</strong><small v-if="pair.navigator.studentNo">{{ pair.navigator.studentNo }}</small></span>
          <span class="material-join">与</span>
          <span><strong>{{ pair.climber.name }}</strong><small v-if="pair.climber.studentNo">{{ pair.climber.studentNo }}</small></span>
        </span>
        <span class="material-card-counts">
          <span><Image :size="17" aria-hidden="true" />通过照片 <b>{{ progress.approvedPhotos }} 张</b> <small>要求 {{ pair.photoMin }}–{{ pair.photoMax }} 张</small></span>
          <span><FileText :size="17" aria-hidden="true" />活动感悟 <b>{{ progress.submittedReflections }} / 2</b></span>
        </span>
        <span class="material-card-footer">
          <span v-if="pair.status === 'ACTIVE' && progress.blockers.length" class="material-shortfall">{{ progress.blockers.join(' · ') }}</span>
          <span v-else-if="pair.status === 'ACTIVE'" class="material-shortfall">材料齐备</span>
          <span class="material-open-link">查看材料 <ArrowRight :size="16" aria-hidden="true" /></span>
        </span>
      </button>
    </div>
  </template>

  <dialog ref="detailDialog" class="material-detail" aria-labelledby="material-detail-title" @close="onDetailClosed"
    @click.self="detailDialog?.close()">
    <template v-if="selected">
      <header class="material-detail-header">
        <div>
          <span class="material-pair-meta">{{ selected.pair.periodName }} · {{ selected.pair.pairNo }}</span>
          <h2 id="material-detail-title">{{ selected.pair.navigator.name }} 与 {{ selected.pair.climber.name }}</h2>
          <span class="material-badge" :data-tone="selected.progress.tone">{{ selected.progress.status }}</span>
          <span class="material-detail-phase">{{ labelOf(selected.pair.periodStatus) }}</span>
        </div>
        <button type="button" class="button ghost" aria-label="关闭材料详情" autofocus @click="detailDialog?.close()"><X :size="20" aria-hidden="true" /></button>
      </header>
      <div class="material-detail-body">
        <p v-if="success" class="notice success" role="status">{{ success }}</p>
        <div v-if="selected.pair.status === 'ACTIVE'" class="notice" :class="{ success: selected.progress.canAccept }">
          <strong>{{ selected.progress.canAccept ? '材料齐备，可以人工验收' : '材料进度' }}</strong>
          <p>通过照片 {{ selected.progress.approvedPhotos }} 张（要求 {{ selected.pair.photoMin }}–{{ selected.pair.photoMax }} 张），感悟 {{ selected.progress.submittedReflections }} / 2。</p>
          <p v-if="selected.progress.blockers.length">{{ selected.progress.blockers.join(' · ') }}</p>
        </div>

        <div class="section-heading"><h3>过程照片</h3><span v-if="selected.progress.pendingPhotos" class="material-badge" data-tone="amber">{{ selected.progress.pendingPhotos }} 张待审核</span></div>
        <p v-if="!selected.pair.photos.length" class="muted material-empty">暂无过程照片。</p>
        <div v-else class="material-list">
          <div v-for="photo in selected.pair.photos" :key="photo.id" class="material-item">
            <div class="material-file-info">
              <strong>{{ photo.originalFilename }}</strong>
              <small>{{ photo.uploaderName }} · {{ labelOf(photo.status) }} · 第{{ photo.revisionNo }}版</small>
              <p v-if="photo.description">{{ photo.description }}</p>
              <p v-if="photo.rejectionReason" class="text-danger">驳回原因：{{ photo.rejectionReason }}</p>
            </div>
            <div class="table-actions">
              <button type="button" class="button ghost small" @click="previewPhoto = photo">站内预览</button>
              <template v-if="photo.status === 'ADMIN_PENDING'">
                <button type="button" class="button danger small" @click="openAction({ kind: 'photo', id: photo.id, decision: 'REJECTED' })">驳回</button>
                <button type="button" class="button primary small" @click="openAction({ kind: 'photo', id: photo.id, decision: 'APPROVED' })">通过</button>
              </template>
            </div>
          </div>
        </div>

        <div class="section-heading"><h3>双方活动感悟</h3></div>
        <p v-if="!selected.pair.reflections.length" class="muted material-empty">暂无已提交活动感悟。</p>
        <div v-else class="material-list">
          <details v-for="item in selected.pair.reflections" :key="item.id" class="material-reflection">
            <summary>{{ item.authorName }} · {{ item.wordCount }}字 · {{ reflectionStatusLabel(item.status) }}</summary>
            <p class="reflection-full">{{ item.content }}</p>
          </details>
        </div>
        <p v-if="selected.pair.status === 'COMPLETED'" class="notice success">验收备注：{{ selected.pair.acceptanceNote }}</p>
        <p v-if="selected.pair.status === 'ENDED'" class="notice danger">解除原因：{{ selected.pair.endReason }}</p>
      </div>
      <footer v-if="selected.pair.status === 'ACTIVE' && ['TRACKING', 'ACCEPTANCE'].includes(selected.pair.periodStatus)" class="material-detail-footer">
        <button type="button" class="button danger" @click="openAction({ kind: 'end', id: selected.pair.id })">解除帮扶</button>
        <button v-if="selected.pair.canAccept" type="button" class="button primary" :disabled="!selected.progress.canAccept"
          @click="openAction({ kind: 'accept', id: selected.pair.id })">人工验收</button>
      </footer>
    </template>
  </dialog>

  <dialog ref="confirmationDialog" class="modal material-confirmation" aria-labelledby="material-confirm-title"
    @close="action = null" @cancel.prevent="closeAction">
    <form v-if="action" @submit.prevent="submit">
      <header><h2 id="material-confirm-title">{{ title }}</h2></header>
      <div class="modal-body">
        <div v-if="action.kind === 'accept'" class="notice warning">请核对照片、双方感悟及实际帮扶情况，再确认验收。</div>
        <div v-if="action.kind === 'end'" class="notice warning">解除后，该帮扶对将无法继续提交材料。</div>
        <label>{{ action.kind === 'end' ? '解除原因（必填）' : action.kind === 'photo' && action.decision === 'REJECTED' ? '驳回原因（必填）' : '备注（必填）' }}
          <textarea v-model="reason" maxlength="500" required />
        </label>
        <p v-if="actionError" class="form-error" role="alert">{{ actionError }}</p>
      </div>
      <footer>
        <button type="button" class="button ghost" :disabled="busy" @click="closeAction">取消</button>
        <button class="button" :class="action.kind === 'end' ? 'danger' : 'primary'" :disabled="busy || !reason.trim()">确认</button>
      </footer>
    </form>
  </dialog>
  <ImagePreviewDialog :photo="previewPhoto" native-modal @close="previewPhoto = null" />
</template>

<style src="./material-workspace.css"></style>
