<template>
  <div class="flex flex-col h-screen bg-gray-50">
    <div v-if="isAuthenticated" class="flex flex-col flex-1">
      <!-- HEADER -->
      <header class="bg-gradient-to-r from-blue-600 to-blue-800 text-white shadow-lg flex-shrink-0">
        <div class="px-6 py-4">
          <div class="flex items-center justify-between">
            <div class="flex items-center space-x-3">
              <div class="w-10 h-10 bg-white rounded-full flex items-center justify-center text-blue-700 font-bold text-lg">
                合
              </div>
              <div>
                <h1 class="text-xl font-bold">BNP Paribas TCB Life</h1>
                <p class="text-blue-100 text-sm">旅行平安保險作業系統</p>
              </div>
            </div>

            <div class="flex items-center space-x-6">
              <div class="text-right text-sm">
                <p class="font-semibold">交易日期：{{ currentDate }}</p>
                <p class="text-blue-100">登入時間：{{ currentTime }}</p>
              </div>

              <div class="relative">
                <button
                  @click="showUserMenu = !showUserMenu"
                  class="flex items-center space-x-2 bg-blue-500 hover:bg-blue-400 px-4 py-2 rounded-lg transition"
                >
                  <span>{{ loggedInUser || 'Admin User' }}</span>
                  <span>▼</span>
                </button>

                <div v-if="showUserMenu" class="absolute right-0 mt-2 w-48 bg-white text-gray-800 rounded-lg shadow-xl z-50">
                  <button class="w-full text-left px-4 py-3 hover:bg-gray-100 flex items-center space-x-2">
                    <span>⚙️</span>
                    <span>帳戶設定</span>
                  </button>
                  <button @click="handleLogout" class="w-full text-left px-4 py-3 hover:bg-gray-100 flex items-center space-x-2 border-t">
                    <span>🚪</span>
                    <span>登出</span>
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </header>

      <!-- BODY -->
      <div class="flex flex-col flex-1 overflow-hidden">
        <!-- Tier 1 Navigation -->
        <nav class="bg-white shadow-md border-b border-gray-200 flex-shrink-0">
          <div v-if="navLoading" class="px-8 py-4 text-sm text-gray-500">功能載入中...</div>
          <div v-else-if="navError" class="px-8 py-4 text-sm text-red-600">{{ navError }}</div>
          <div v-else class="px-8 py-4 flex space-x-2 overflow-x-auto">
            <button
              v-for="item in menuTier1"
              :key="item.id"
              @click="selectTier1(item.id)"
              :class="[
                'flex items-center space-x-2 px-4 py-2 rounded-lg transition font-medium whitespace-nowrap',
                currentPage === item.id ? 'bg-blue-600 text-white' : 'text-gray-700 hover:bg-gray-100'
              ]"
            >
              <span>{{ item.icon }}</span>
              <span>{{ item.label }}</span>
            </button>
          </div>
        </nav>

        <!-- Tier 2 Navigation -->
        <nav v-if="!navLoading && menuTier2[currentPage]" class="bg-transparent flex-shrink-0">
          <div class="px-8 py-4">
            <div class="inline-flex flex-col bg-white border border-gray-200 rounded-xl shadow-lg w-64 max-h-80 overflow-y-auto">
              <div v-for="item in menuTier2[currentPage]" :key="item.id" class="px-2 py-1">
                <button
                  @click="selectTier2(item.id)"
                  :class="[
                    'w-full px-3 py-2 text-sm text-left flex items-center justify-between rounded-lg transition',
                    currentSubPage === item.id ? 'bg-blue-500 text-white' : 'text-gray-700 hover:bg-gray-100'
                  ]"
                >
                  <span>{{ item.label }}</span>
                  <span v-if="menuTier3[item.id]" class="text-xs opacity-70">▼</span>
                </button>
                <div
                  v-if="currentSubPage === item.id && menuTier3[item.id]"
                  class="mt-2 pl-4 border-l border-blue-100 space-y-1"
                >
                  <button
                    v-for="detail in menuTier3[item.id]"
                    :key="detail.id"
                    @click="selectTier3(detail.id)"
                    :class="[
                      'w-full px-3 py-1 text-xs text-left rounded transition',
                      currentDetailPage === detail.id ? 'bg-blue-600 text-white' : 'text-gray-700 hover:bg-gray-100'
                    ]"
                  >
                    {{ detail.label }}
                  </button>
                </div>
              </div>
            </div>
          </div>
        </nav>

        <!-- Main Content -->
        <main class="flex-1 overflow-y-auto p-8">
          <div class="max-w-7xl mx-auto">
            <!-- Home Page -->
            <div v-if="currentPage === 'home'" class="bg-white rounded-xl shadow-md p-8">
              <h2 class="text-3xl font-bold text-gray-800 mb-6">歡迎使用旅行平安保險作業系統</h2>
              <div class="grid grid-cols-4 gap-4">
                <div class="bg-blue-50 p-6 rounded-lg border-l-4 border-blue-600">
                  <p class="text-gray-600 text-sm">保單總數</p>
                  <p class="text-3xl font-bold text-blue-600">{{ policies.length }}</p>
                </div>
                <div class="bg-green-50 p-6 rounded-lg border-l-4 border-green-600">
                  <p class="text-gray-600 text-sm">有效保單</p>
                  <p class="text-3xl font-bold text-green-600">{{ activePoliciesCount }}</p>
                </div>
                <div class="bg-yellow-50 p-6 rounded-lg border-l-4 border-yellow-600">
                  <p class="text-gray-600 text-sm">待生效</p>
                  <p class="text-3xl font-bold text-yellow-600">{{ pendingPoliciesCount }}</p>
                </div>
                <div class="bg-red-50 p-6 rounded-lg border-l-4 border-red-600">
                  <p class="text-gray-600 text-sm">已過期</p>
                  <p class="text-3xl font-bold text-red-600">{{ expiredPoliciesCount }}</p>
                </div>
              </div>
            </div>

            <!-- Policies Page -->
            <div v-if="currentPage === 'policies'" class="bg-white rounded-xl shadow-md p-8">
              <div class="flex items-center justify-between mb-6">
                <h2 class="text-2xl font-bold text-gray-800">保單管理</h2>
                <button
                  @click="openNewPolicyForm"
                  class="flex items-center space-x-2 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg transition"
                >
                  <span>➕</span>
                  <span>新增保單</span>
                </button>
              </div>

              <!-- Policy Form -->
              <div v-if="showPolicyForm" class="bg-gray-50 p-6 rounded-lg mb-6 border border-gray-200">
                <h3 class="text-lg font-semibold text-gray-800 mb-4">{{ formData.id ? '編輯保單' : '新增保單' }}</h3>
                <div class="grid grid-cols-2 gap-4">
                  <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">保單號碼</label>
                    <input
                      v-model="formData.policyNumber"
                      type="text"
                      class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                      placeholder="POL000001"
                    />
                  </div>
                  <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">被保險人</label>
                    <input
                      v-model="formData.insuredName"
                      type="text"
                      class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                  <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">保費</label>
                    <input
                      v-model.number="formData.premium"
                      type="number"
                      class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                  </div>
                  <div>
                    <label class="block text-sm font-medium text-gray-700 mb-1">狀態</label>
                    <select
                      v-model="formData.status"
                      class="w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                    >
                      <option>有效</option>
                      <option>待生效</option>
                      <option>已過期</option>
                    </select>
                  </div>
                  <div class="col-span-2 flex space-x-2">
                    <button
                      @click="savePolicy"
                      class="flex-1 bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg transition font-medium"
                    >
                      保存
                    </button>
                    <button
                      @click="closeForm"
                      class="flex-1 bg-gray-300 hover:bg-gray-400 text-gray-800 px-4 py-2 rounded-lg transition font-medium"
                    >
                      取消
                    </button>
                  </div>
                </div>
              </div>

              <!-- Search -->
            <div class="bg-gradient-to-r from-blue-50 to-indigo-50 p-6 rounded-lg mb-6">
              <div class="flex items-center space-x-4">
                <div class="flex-1">
                  <label class="block text-sm font-medium text-gray-700 mb-2">保單號碼或被保險人</label>
                  <div class="relative">
                    <input
                      v-model="searchQuery"
                      type="text"
                      placeholder="請輸入保單號碼或被保險人名字"
                      class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500"
                    />
                    <span class="absolute right-3 top-3 text-gray-400">🔍</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Table -->
            <div class="overflow-x-auto">
              <table class="w-full text-left text-sm">
                <thead>
                  <tr class="bg-gray-100 border-b-2 border-gray-300">
                    <th class="px-6 py-4 font-semibold text-gray-800">保單號碼</th>
                    <th class="px-6 py-4 font-semibold text-gray-800">被保險人</th>
                    <th class="px-6 py-4 font-semibold text-gray-800">狀態</th>
                    <th class="px-6 py-4 font-semibold text-gray-800">保費</th>
                    <th class="px-6 py-4 font-semibold text-gray-800">保障類型</th>
                    <th class="px-6 py-4 font-semibold text-gray-800">操作</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-if="paginatedPolicies.length === 0">
                    <td colspan="6" class="px-6 py-8 text-center text-gray-500">沒有找到符合條件的保單</td>
                  </tr>
                  <tr v-for="policy in paginatedPolicies" :key="policy.id" class="border-b border-gray-200 hover:bg-gray-50 transition">
                    <td class="px-6 py-4">{{ policy.policyNumber }}</td>
                    <td class="px-6 py-4">{{ policy.insuredName }}</td>
                    <td class="px-6 py-4">
                      <span :class="['px-3 py-1 rounded-full text-xs font-semibold', getStatusColor(policy.status)]">
                        {{ policy.status }}
                      </span>
                    </td>
                    <td class="px-6 py-4">NT${{ Number(policy.premium).toLocaleString() }}</td>
                    <td class="px-6 py-4">{{ policy.coverageType }}</td>
                    <td class="px-6 py-4 flex space-x-2">
                      <button @click="editPolicy(policy)" class="text-blue-600 hover:text-blue-800">✏️</button>
                      <button @click="deletePolicy(policy.id)" class="text-red-600 hover:text-red-800">🗑️</button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <!-- Pagination -->
            <div class="mt-6 flex items-center justify-between text-sm text-gray-600">
              <span>顯示 {{ paginationStart }} 到 {{ paginationEnd }}，共 {{ filteredPolicies.length }} 筆資料</span>
              <div class="flex space-x-2">
                <button
                  @click="currentPageNum = Math.max(0, currentPageNum - 1)"
                  :disabled="currentPageNum === 0"
                  class="px-3 py-1 border border-gray-300 rounded hover:bg-gray-50 disabled:opacity-50 transition"
                >
                  上一頁
                </button>
                <button
                  @click="currentPageNum += 1"
                  :disabled="(currentPageNum + 1) * pageSize >= filteredPolicies.length"
                  class="px-3 py-1 border border-gray-300 rounded hover:bg-gray-50 disabled:opacity-50 transition"
                >
                  下一頁
                </button>
              </div>
            </div>
          </div>

          <!-- Other Pages -->
          <div v-if="currentPage !== 'home' && currentPage !== 'policies'" class="bg-white rounded-xl shadow-md p-8">
            <h2 class="text-2xl font-bold text-gray-800 mb-2">
              {{ currentPage }} <span v-if="currentSubPage">→ {{ currentSubPage }}</span> <span v-if="currentDetailPage">→ {{ currentDetailPage }}</span>
            </h2>
            <p class="text-gray-600 mb-4">此功能正在開發中...</p>
            <div class="bg-blue-50 p-6 rounded-lg border border-blue-200">
              <p class="text-gray-700">當前導航：{{ currentPage }} <span v-if="currentSubPage">→ {{ currentSubPage }}</span> <span v-if="currentDetailPage">→ {{ currentDetailPage }}</span></p>
            </div>
          </div>
        </div>
      </main>
    </div>

      <!-- FOOTER -->
      <footer class="bg-gray-800 text-gray-300 text-sm py-4 px-6 flex-shrink-0">
        <div class="flex items-center justify-between">
          <div>
            <p>© 2024 BNP Paribas TCB Life Insurance Co., Ltd. All rights reserved.</p>
            <p class="text-gray-500">旅行平安保險作業系統 v1.0.0</p>
          </div>
          <div class="flex space-x-6 text-xs">
            <a href="#" class="hover:text-white transition">隱私政策</a>
            <a href="#" class="hover:text-white transition">使用條款</a>
            <a href="#" class="hover:text-white transition">聯絡我們</a>
            <a href="#" class="hover:text-white transition">技術支援</a>
          </div>
        </div>
      </footer>
    </div>

    <div v-else class="flex flex-1 items-center justify-center px-6">
      <div class="max-w-md w-full bg-white rounded-2xl shadow-2xl p-10 space-y-6 text-center">
        <div>
          <p class="text-sm uppercase tracking-widest text-blue-500">Travel Insurance</p>
          <h1 class="text-3xl font-bold text-gray-800 mt-2">登入旅行平安保險系統</h1>
          <p class="text-gray-500 mt-2">系統會導向 Keycloak SSO 登入頁，請使用 admin / 1234 登入。</p>
        </div>
        <div class="py-4">
          <p class="text-sm text-gray-500">如遇自動登入問題，請點擊下方按鈕重新導向 Keycloak。</p>
        </div>
        <p v-if="authError" class="text-red-600 text-sm">{{ authError }}</p>
        <button
          @click="handleLogin"
          :disabled="authLoading"
          class="w-full py-3 bg-blue-600 hover:bg-blue-700 text-white rounded-lg font-semibold transition disabled:opacity-50 disabled:cursor-not-allowed"
        >
          {{ authLoading ? '重新嘗試中...' : '前往 Keycloak 登入' }}
        </button>
        <div class="text-center text-xs text-gray-400">
          <p>登入成功後會自動帶回本系統並保留操作畫面。</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onBeforeUnmount, watch } from 'vue'
import Keycloak from 'keycloak-js'

const FEATURE_API_BASE = import.meta.env.VITE_FEATURE_API ?? 'http://localhost:9090'
const KEYCLOAK_BASE_URL = import.meta.env.VITE_KEYCLOAK_BASE_URL ?? 'http://localhost:8080'
const KEYCLOAK_REALM = import.meta.env.VITE_KEYCLOAK_REALM ?? 'travel-insurance'
const KEYCLOAK_CLIENT_ID = import.meta.env.VITE_KEYCLOAK_CLIENT_ID ?? 'travel-insurance-frontend'
const keycloak = new Keycloak({
  url: KEYCLOAK_BASE_URL,
  realm: KEYCLOAK_REALM,
  clientId: KEYCLOAK_CLIENT_ID
})
let tokenRefreshInterval = null

// State
const currentPage = ref('home')
const currentSubPage = ref(null)
const currentDetailPage = ref(null)
const showUserMenu = ref(false)
const isAuthenticated = ref(false)
const authLoading = ref(false)
const authError = ref('')
const authToken = ref('')
const loggedInUser = ref('')
const searchQuery = ref('')
const currentPageNum = ref(0)
const pageSize = 10
const policies = ref([])
const showPolicyForm = ref(false)
const formData = ref({})
const currentDate = ref('')
const currentTime = ref('')
const navLoading = ref(true)
const navError = ref('')

// Menu data
const menuTier1 = ref([])
const menuTier2 = ref({})
const menuTier3 = ref({})

const ensureFreshToken = async () => {
  if (!isAuthenticated.value) {
    throw new Error('Not authenticated')
  }
  try {
    await keycloak.updateToken(30)
  } catch (error) {
    console.error('Token refresh before API call failed', error)
    authError.value = '登入狀態已過期，請重新登入。'
    await handleLogout()
    throw error
  }
  const token = keycloak.token ?? ''
  if (!token) {
    throw new Error('Missing auth token')
  }
  authToken.value = token
  return token
}

const apiFetch = async (path, options = {}) => {
  const token = await ensureFreshToken()
  const headers = new Headers(options.headers || {})
  headers.set('Authorization', `Bearer ${token}`)
  headers.set('Accept', 'application/json')
  return fetch(`${FEATURE_API_BASE}${path}`, { ...options, headers })
}

const fetchNavigation = async (role = 'admin') => {
  navLoading.value = true
  navError.value = ''
  try {
    if (!authToken.value) {
      throw new Error('Missing auth token')
    }
    const response = await apiFetch(`/api/features/${role}`)
    if (response.status === 401 || response.status === 403) {
      navError.value = '登入逾時或未授權，請重新登入。'
      await handleLogout()
      return
    }
    if (!response.ok) {
      throw new Error(`Failed to load navigation: ${response.status}`)
    }
    const data = await response.json()
    menuTier1.value = data.tier1 ?? []
    menuTier2.value = data.tier2 ?? {}
    menuTier3.value = data.tier3 ?? {}

    if (menuTier1.value.length && !menuTier1.value.some(item => item.id === currentPage.value)) {
      currentPage.value = menuTier1.value[0].id
    }
  } catch (error) {
    console.error(error)
    navError.value = '無法載入使用者功能，請稍後再試。'
  } finally {
    navLoading.value = false
  }
}

// Computed
const filteredPolicies = computed(() => {
  if (!searchQuery.value) return policies.value
  return policies.value.filter(p =>
    p.policyNumber.includes(searchQuery.value) || p.insuredName.includes(searchQuery.value)
  )
})

const paginatedPolicies = computed(() => {
  const start = currentPageNum.value * pageSize
  const end = start + pageSize
  return filteredPolicies.value.slice(start, end)
})

const paginationStart = computed(() => {
  return filteredPolicies.value.length === 0 ? 0 : currentPageNum.value * pageSize + 1
})

const paginationEnd = computed(() => {
  return Math.min((currentPageNum.value + 1) * pageSize, filteredPolicies.value.length)
})

const activePoliciesCount = computed(() => {
  return policies.value.filter(p => p.status === '有效').length
})

const pendingPoliciesCount = computed(() => {
  return policies.value.filter(p => p.status === '待生效').length
})

const expiredPoliciesCount = computed(() => {
  return policies.value.filter(p => p.status === '已過期').length
})

// Methods
const initializeSampleData = () => {
  const samplePolicies = []
  for (let i = 1; i <= 25; i++) {
    samplePolicies.push({
      id: i,
      policyNumber: `POL${String(i).padStart(6, '0')}`,
      insuredName: `被保險人${i}`,
      insuredId: `ID${String(i).padStart(8, '0')}`,
      premium: (5000 + i * 100).toFixed(2),
      status: i % 3 === 0 ? '已過期' : i % 3 === 1 ? '有效' : '待生效',
      startDate: new Date(Date.now() - 180 * 24 * 60 * 60 * 1000).toISOString().split('T')[0],
      endDate: new Date(Date.now() + 180 * 24 * 60 * 60 * 1000).toISOString().split('T')[0],
      coverageType: i % 2 === 0 ? '完整保障' : '基本保障',
      createdDate: new Date(Date.now() - i * 24 * 60 * 60 * 1000).toISOString().split('T')[0]
    })
  }
  policies.value = samplePolicies
}

const getStatusColor = (status) => {
  switch (status) {
    case '有效':
      return 'bg-green-100 text-green-800'
    case '已過期':
      return 'bg-red-100 text-red-800'
    case '待生效':
      return 'bg-yellow-100 text-yellow-800'
    default:
      return 'bg-gray-100 text-gray-800'
  }
}

const selectTier1 = (id) => {
  currentPage.value = id
  currentSubPage.value = null
  currentDetailPage.value = null
}

const selectTier2 = (id) => {
  currentSubPage.value = id
  currentDetailPage.value = null
}

const selectTier3 = (id) => {
  currentDetailPage.value = id
}

const startTokenRefresh = () => {
  if (tokenRefreshInterval) clearInterval(tokenRefreshInterval)
  tokenRefreshInterval = setInterval(async () => {
    if (!isAuthenticated.value) return
    try {
      const refreshed = await keycloak.updateToken(60)
      if (refreshed) {
        authToken.value = keycloak.token ?? ''
      }
    } catch (error) {
      console.error('Token refresh failed', error)
      authError.value = '登入逾時，請重新登入。'
      handleLogout()
    }
  }, 10000)
}

const clearTokenRefresh = () => {
  if (tokenRefreshInterval) {
    clearInterval(tokenRefreshInterval)
    tokenRefreshInterval = null
  }
}

const setAuthenticatedState = () => {
  isAuthenticated.value = true
  authToken.value = keycloak.token ?? ''
  loggedInUser.value =
    keycloak.tokenParsed?.preferred_username ??
    keycloak.tokenParsed?.name ??
    'SSO 使用者'
  authError.value = ''
  startTokenRefresh()
}

const initializeKeycloak = async () => {
  authLoading.value = true
  authError.value = ''
  try {
    const authenticated = await keycloak.init({
      onLoad: 'login-required',
      pkceMethod: 'S256',
      checkLoginIframe: false
    })
    if (authenticated) {
      setAuthenticatedState()
    } else {
      isAuthenticated.value = false
    }
  } catch (error) {
    console.error('Keycloak init failed', error)
    authError.value = '無法連線到 Keycloak，請稍後再試。'
  } finally {
    authLoading.value = false
  }
}

const handleLogin = async () => {
  authError.value = ''
  authLoading.value = true
  try {
    await keycloak.login({ redirectUri: window.location.href })
  } catch (error) {
    console.error('Keycloak login redirect failed', error)
    authError.value = '無法導向 Keycloak，請稍後再試。'
    authLoading.value = false
  }
}

const handleLogout = async () => {
  clearTokenRefresh()
  authToken.value = ''
  isAuthenticated.value = false
  loggedInUser.value = ''
  currentSubPage.value = null
  currentDetailPage.value = null
  showUserMenu.value = false
  try {
    await keycloak.logout({ redirectUri: window.location.origin })
  } catch (error) {
    console.error('Keycloak logout failed', error)
    authError.value = '登出失敗，請稍後再試。'
  }
}

watch(isAuthenticated, value => {
  if (value) {
    fetchNavigation('admin')
  } else {
    menuTier1.value = []
    menuTier2.value = {}
    menuTier3.value = {}
  }
})

const openNewPolicyForm = () => {
  showPolicyForm.value = true
  formData.value = {
    policyNumber: '',
    insuredName: '',
    premium: '',
    status: '有效'
  }
}

const closeForm = () => {
  showPolicyForm.value = false
  formData.value = {}
}

const savePolicy = () => {
  if (formData.value.id) {
    const index = policies.value.findIndex(p => p.id === formData.value.id)
    if (index !== -1) {
      policies.value[index] = { ...formData.value }
    }
  } else {
    const newPolicy = {
      ...formData.value,
      id: Math.max(...policies.value.map(p => p.id), 0) + 1,
      createdDate: new Date().toISOString().split('T')[0]
    }
    policies.value.push(newPolicy)
  }
  closeForm()
}

const editPolicy = (policy) => {
  showPolicyForm.value = true
  formData.value = { ...policy }
}

const deletePolicy = (id) => {
  policies.value = policies.value.filter(p => p.id !== id)
}

const updateDateTime = () => {
  const now = new Date()
  currentDate.value = now.toISOString().split('T')[0]
  currentTime.value = now.toLocaleTimeString('zh-TW')
}

// Lifecycle
onMounted(() => {
  initializeSampleData()
  updateDateTime()
  setInterval(updateDateTime, 1000)
  initializeKeycloak()
})

onBeforeUnmount(() => {
  clearTokenRefresh()
})
</script>

<style scoped>
/* Scoped styles if needed */
</style>
