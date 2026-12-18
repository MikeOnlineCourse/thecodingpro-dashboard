<script setup lang="ts">
const route = useRoute()
const api = useApi()
const { session, clearSession, setIdentity } = useAuth()
const toast = useToast()

const nav = computed(() => visibleSections(session.value))
const isCurrent = (to: string) => sectionOf(route.path)?.to === to

const title = computed(() => (route.meta.title as string | undefined) ?? '')
const subtitle = computed(() => (route.meta.subtitle as string | undefined) ?? '')

// 權限一變，頁面整個重畫：舊資料可能少了欄位，或多了現在不該看到的欄位
const accessKey = computed(() => {
  const identity = session.value
  return identity ? `${identity.role}:${identity.level?.id ?? ''}:${identity.permissions.join()}` : ''
})

// 換等級、改等級的權限都是下一個請求就生效，所以打開或切回這個分頁時問一次最新的權限
async function syncIdentity() {
  if (!session.value) return
  try {
    setIdentity(await api.me())
  } catch {
    // 401 已經在 useApi 統一處理；其他錯誤就沿用手上的權限
  }
}

function onVisible() {
  if (document.visibilityState === 'visible') syncIdentity()
}

onMounted(() => {
  syncIdentity()
  document.addEventListener('visibilitychange', onVisible)
})
onBeforeUnmount(() => document.removeEventListener('visibilitychange', onVisible))

// 權限被收回後，如果人還停在不能看的頁面，帶去他看得到的第一頁
watch(accessKey, () => {
  const identity = session.value
  if (identity && !canVisit(identity, route.path)) navigateTo(homePath(identity), { replace: true })
})

// ---------- 側邊欄收合 ----------
// 只在 1280px 以上有作用（要跟 main.css 的斷點一致）：960～1279px 本來就是只有圖示的窄欄，959px 以下改用底部 tabbar
const SIDEBAR_KEY = 'course-admin.sidebar-collapsed'
const SIDEBAR_TOGGLE_QUERY = '(min-width: 1280px)'

// localStorage 可能不能用（隱私模式、被封鎖），讀不到就當作展開。
// 整站只跑在前端，直接在 setup 讀，第一次畫面就是正確的寬度，不會先展開再收起來
function readSidebarCollapsed() {
  try {
    return localStorage.getItem(SIDEBAR_KEY) === '1'
  } catch {
    return false
  }
}

const sidebarCollapsed = ref(readSidebarCollapsed())

function toggleSidebar() {
  sidebarCollapsed.value = !sidebarCollapsed.value
  try {
    localStorage.setItem(SIDEBAR_KEY, sidebarCollapsed.value ? '1' : '0')
  } catch {
    // 存不了就只在這次瀏覽有效
  }
}

// 按 [ 切換；正在打字、組字、按著組合鍵，或有抽屜、彈窗開著時不攔截
function onSidebarKeydown(event: KeyboardEvent) {
  if (event.key !== '[' || event.repeat || event.metaKey || event.ctrlKey || event.altKey) return
  if (event.isComposing || event.keyCode === 229) return
  const target = event.target as HTMLElement | null
  if (target?.isContentEditable || target?.closest('input, textarea, select, [contenteditable], dialog')) return
  if (!window.matchMedia(SIDEBAR_TOGGLE_QUERY).matches) return
  event.preventDefault()
  toggleSidebar()
}

onMounted(() => window.addEventListener('keydown', onSidebarKeydown))
onBeforeUnmount(() => window.removeEventListener('keydown', onSidebarKeydown))

const passwordOpen = ref(false)

async function logout() {
  clearSession()
  await navigateTo('/login')
  toast.show('已登出')
}
</script>

<template>
  <div class="shell" :class="{ 'shell--collapsed': sidebarCollapsed }">
    <aside class="side">
      <NuxtLink :to="homePath(session)" class="brand" aria-label="TheCodingPro 課程後台">
        <span class="brand__mark" aria-hidden="true">T</span>
        <span class="brand__name">TheCodingPro <span class="brand__sub">後台</span></span>
      </NuxtLink>
      <div class="side__group">
        <p class="side__heading">管理</p>
        <nav class="side__nav" aria-label="主選單">
          <NuxtLink
            v-for="item in nav"
            :key="item.to"
            :to="item.to"
            class="side__link"
            :title="item.label"
            :aria-current="isCurrent(item.to) ? 'page' : undefined"
          >
            <SvgIcon :name="item.icon" />
            <span class="side__label">{{ item.label }}</span>
          </NuxtLink>
        </nav>
      </div>
      <div v-if="session" class="side__foot">
        <span class="avatar" aria-hidden="true">{{ session.name.charAt(0) }}</span>
        <p class="side__who">
          <span class="truncate">{{ session.name }}</span>
          <span class="truncate">{{ roleLabel(session) }}</span>
        </p>
      </div>
      <button
        type="button"
        class="side__toggle"
        :aria-label="sidebarCollapsed ? '展開側邊欄' : '收合側邊欄'"
        :aria-expanded="!sidebarCollapsed"
        :title="sidebarCollapsed ? '展開側邊欄（[）' : '收合側邊欄（[）'"
        aria-keyshortcuts="["
        @click="toggleSidebar"
      >
        <SvgIcon :name="sidebarCollapsed ? 'chevron-right' : 'chevron-left'" />
        <span class="side__label" aria-hidden="true">收合側邊欄</span>
      </button>
    </aside>

    <div class="main">
      <header class="topbar">
        <div class="topbar__heading">
          <h1 class="topbar__title">{{ title }}</h1>
          <p v-if="subtitle" class="topbar__sub truncate">{{ subtitle }}</p>
        </div>
        <div v-if="session" class="topbar__account">
          <p class="topbar__name">
            {{ session.name }}
            <span class="role-chip" :class="{ 'role-chip--owner': session.role === 'owner' }">{{ roleLabel(session) }}</span>
          </p>
          <!-- 擁有者的密碼設定在後端的環境變數，後台不能改 -->
          <button
            v-if="session.role === 'admin'"
            type="button"
            class="btn btn--secondary btn--sm"
            aria-label="修改密碼"
            title="修改密碼"
            @click="passwordOpen = true"
          >
            <SvgIcon name="key" />
            <span class="hide-sm">修改密碼</span>
          </button>
          <button type="button" class="btn btn--secondary btn--sm" @click="logout">
            <SvgIcon name="logout" />
            登出
          </button>
        </div>
      </header>
      <main :key="accessKey" class="page">
        <slot />
      </main>
    </div>

    <nav v-if="nav.length > 0" class="tabbar" aria-label="主選單">
      <NuxtLink v-for="item in nav" :key="item.to" :to="item.to" class="tabbar__link" :aria-current="isCurrent(item.to) ? 'page' : undefined">
        <SvgIcon :name="item.icon" />
        {{ item.label }}
      </NuxtLink>
    </nav>

    <PasswordModal :open="passwordOpen" @close="passwordOpen = false" />
  </div>
</template>
