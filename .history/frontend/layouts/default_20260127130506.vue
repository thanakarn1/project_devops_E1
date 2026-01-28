<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useMenu } from '~/composables/useMenu'
import { useAuthStore } from '~/stores/auth'

const router = useRouter()
const drawer = ref(true)
const authStore = useAuthStore()

const role = computed(() => authStore.user?.role || '')
const { menu } = useMenu(role)

const userProfile = computed(() => ({
  name: authStore.user?.name_th || 'Guest User',
  email: authStore.user?.email || 'guest@system.com',
  initials: (authStore.user?.name_th || 'G').charAt(0),
  roleName: authStore.user?.role === 'admin' ? 'ผู้ดูแลระบบ' : 'ผู้ใช้งานทั่วไป'
}))

onMounted(() => {
  authStore.hydrateFromStorage()
})

const logout = () => {
  authStore.logout()
  router.push('/login')
}
</script>

<template>
  <v-app id="inspire">
    <v-navigation-drawer
      v-model="drawer"
      width="290"
      elevation="0"
      class="sidebar-modern py-4"
    >
      <div class="px-6 mb-8 d-flex align-center">
        <v-avatar color="indigo-darken-3" class="elevation-4 mr-3" rounded="xl" size="45">
          <v-icon icon="mdi-rocket-launch" color="white" size="24"></v-icon>
        </v-avatar>
        <div>
          <div class="text-h6 font-weight-black text-indigo-darken-4 line-height-1">VEC EVAL</div>
          <div class="text-caption font-weight-bold text-indigo-lighten-1">CORE ENGINE v1.0</div>
        </div>
      </div>

      <v-list density="comfortable" nav class="px-4">
        <template v-for="(section, i) in menu" :key="i">
          <div v-if="section.label" class="menu-label text-uppercase font-weight-black mt-5 mb-2">
            {{ section.label }}
          </div>
          
          <v-list-item
            v-for="(it, j) in section.items"
            :key="j"
            :to="it.to"
            :prepend-icon="it.icon"
            :title="it.label"
            rounded="xl"
            class="mb-1 nav-item"
            active-class="nav-item-active"
          />
        </template>
      </v-list>

      <template v-slot:append>
        <div class="pa-4">
          <v-btn
            block
            color="red-lighten-5"
            elevation="0"
            class="text-red-darken-2 font-weight-bold rounded-xl"
            prepend-icon="mdi-power"
            height="48"
            @click="logout"
          >
            ออกจากระบบ
          </v-btn>
        </div>
      </template>
    </v-navigation-drawer>

    <v-app-bar 
      flat 
      class="glass-bar px-4" 
      height="70"
    >
      <v-app-bar-nav-icon 
        @click="drawer = !drawer" 
        class="rounded-lg bg-grey-lighten-4"
      />
      
      <v-toolbar-title class="font-weight-black text-indigo-darken-4 ml-4">
        <span class="text-grey-lighten-1 font-weight-medium mr-1">Dashboard /</span>
        <span>ระบบประเมินบุคลากร</span>
      </v-toolbar-title>

      <v-spacer />

      <v-menu location="bottom end" transition="slide-y-transition" :close-on-content-click="false">
        <template v-slot:activator="{ props }">
          <v-btn v-bind="props" class="profile-btn px-2 rounded-xl" height="50">
            <div class="d-flex align-center">
              <div class="text-right mr-3 d-none d-sm-block">
                <div class="text-body-2 font-weight-black text-indigo-darken-4">{{ userProfile.name }}</div>
                <div class="text-caption text-grey-darken-1">{{ userProfile.roleName }}</div>
              </div>
              <v-avatar color="indigo-lighten-4" size="40" class="elevation-2 border-white border-sm">
                <span class="text-h6 font-weight-bold text-indigo-darken-3">{{ userProfile.initials }}</span>
              </v-avatar>
            </div>
          </v-btn>
        </template>

        <v-card width="280" rounded="xl" class="mt-2 elevation-xl border-0">
          <v-list bg-color="indigo-darken-4" theme="dark" class="pa-4">
            <v-list-item
              :title="userProfile.name"
              :subtitle="userProfile.email"
              class="pa-0"
            >
              <template v-slot:prepend>
                <v-avatar size="48" color="white" class="mr-3">
                   <span class="text-h5 font-weight-bold text-indigo-darken-4">{{ userProfile.initials }}</span>
                </v-avatar>
              </template>
            </v-list-item>
          </v-list>
          
          <v-list class="pa-2">
            <v-list-item prepend-icon="mdi-account-circle-outline" title="ข้อมูลส่วนตัว" rounded="lg"></v-list-item>
            <v-list-item prepend-icon="mdi-cog-outline" title="ตั้งค่าระบบ" rounded="lg"></v-list-item>
            <v-divider class="my-2 mx-4"></v-divider>
            <v-list-item 
              prepend-icon="mdi-logout-variant" 
              title="ออกจากระบบ" 
              color="red" 
              rounded="lg"
              @click="logout"
            ></v-list-item>
          </v-list>
        </v-card>
      </v-menu>
    </v-app-bar>

    <v-main class="main-bg">
      <v-container fluid class="py-8 px-8">
        <slot /> 
      </v-container>

      <v-footer color="transparent" class="pb-6">
        <div class="w-100 text-center text-caption text-grey-darken-1 font-weight-medium">
          © 2025 <span class="text-indigo-darken-2 font-weight-black">VEC SKILLS</span> — Premium Evaluation System
        </div>
      </v-footer>
    </v-main>
  </v-app>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;700;800&display=swap');

/* ตั้งฟอนต์ให้ดู Inter มากขึ้น */
:deep(*) {
  font-family: 'Plus Jakarta Sans', 'Sarabun', sans-serif !important;
}

.main-bg {
  background-color: #f4f7fb !important;
  background-image: radial-gradient(at 0% 0%, rgba(63, 81, 181, 0.03) 0, transparent 50%), 
                    radial-gradient(at 50% 0%, rgba(0, 150, 136, 0.03) 0, transparent 50%);
}

.sidebar-modern {
  background-color: white !important;
  border-right: 1px solid rgba(0,0,0,0.05) !important;
}

.menu-label {
  font-size: 0.65rem;
  letter-spacing: 1.5px;
  color: #94a3b8;
  padding-left: 12px;
}

.nav-item {
  color: #64748b !important;
  transition: all 0.3s ease;
}

.nav-item:hover {
  background-color: #f8fafc !important;
  color: #3f51b5 !important;
}

.nav-item-active {
  background: linear-gradient(90deg, #3f51b5 0%, #5c6bc0 100%) !important;
  color: white !important;
  box-shadow: 0 4px 15px rgba(63, 81, 181, 0.3);
}

.glass-bar {
  background: rgba(255, 255, 255, 0.8) !important;
  backdrop-filter: blur(12px) saturate(180%);
  border-bottom: 1px solid rgba(0,0,0,0.05) !important;
}

.profile-btn {
  background-color: white;
  border: 1px solid rgba(0,0,0,0.05);
  transition: all 0.3s ease;
}

.profile-btn:hover {
  background-color: #f8fafc;
  border-color: #3f51b5;
}

.line-height-1 {
  line-height: 1;
}
</style>