<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useMenu } from '~/composables/useMenu'
import { useAuthStore } from '~/stores/auth'
import { useDisplay } from 'vuetify'

const router = useRouter()
const { mobile } = useDisplay()
const drawer = ref(!mobile.value)
const authStore = useAuthStore()

const role = computed(() => authStore.user?.role || '')
const { menu } = useMenu(role)

const userProfile = computed(() => ({
  name: authStore.user?.name_th || 'Guest User',
  email: authStore.user?.email || 'unverified@vec.go.th',
  initials: (authStore.user?.name_th || 'G').charAt(0)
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
  <v-app class="modern-app">
    <v-navigation-drawer 
      v-model="drawer" 
      width="280" 
      elevation="0" 
      class="glass-sidebar"
      floating
    >
      <div class="pa-6 d-flex align-center brand-section">
        <v-avatar color="indigo-accent-3" class="elevation-12 mr-3" rounded="lg">
          <v-icon icon="mdi-rocket-launch" color="white"></v-icon>
        </v-avatar>
        <div>
          <div class="text-h6 font-weight-black tracking-tighter text-indigo-darken-4">VEC <span class="text-indigo-accent-2">HUB</span></div>
          <div class="text-caption font-weight-bold text-indigo-lighten-1">CORE MANAGEMENT</div>
        </div>
      </div>

      <v-list density="comfortable" nav class="px-4 mt-4">
        <template v-for="(section, i) in menu" :key="i">
          <div v-if="section.label" class="menu-label">{{ section.label }}</div>
          
          <v-list-item
            v-for="(it, j) in section.items"
            :key="j"
            :to="it.to"
            active-class="active-menu-item"
            rounded="xl"
            class="mb-2 menu-item"
          >
            <template v-slot:prepend>
              <v-icon :icon="it.icon" size="22" class="mr-2"></v-icon>
            </template>
            <v-list-item-title class="font-weight-bold">{{ it.label }}</v-list-item-title>
          </v-list-item>
        </template>
      </v-list>

      <template v-slot:append>
        <div class="pa-4">
          <v-card variant="tonal" color="indigo-lighten-4" rounded="xl" class="pa-4 logout-card">
            <div class="d-flex align-center mb-3">
              <v-avatar size="32" color="indigo-accent-2" class="mr-2 text-white">{{ userProfile.initials }}</v-avatar>
              <div class="text-truncate text-caption font-weight-bold text-indigo-darken-4">{{ userProfile.name }}</div>
            </div>
            <v-btn block color="indigo-darken-4" variant="flat" rounded="lg" size="small" @click="logout">
              SIGN OUT
            </v-btn>
          </v-card>
        </div>
      </template>
    </v-navigation-drawer>

    <v-app-bar color="transparent" elevation="0" flat class="px-4" height="80">
      <v-btn 
        icon="mdi-menu-variant" 
        variant="text" 
        color="indigo-darken-4" 
        @click="drawer = !drawer" 
        class="mr-2"
      ></v-btn>
      
      <v-toolbar-title class="text-h6 font-weight-black text-indigo-darken-4">
        DASHBOARD
      </v-toolbar-title>

      <v-spacer />

      <v-menu location="bottom end" transition="slide-y-transition">
        <template v-slot:activator="{ props }">
          <v-avatar v-bind="props" color="white" size="45" class="elevation-4 cursor-pointer profile-avatar">
            <span class="text-h6 font-weight-bold text-indigo-accent-3">{{ userProfile.initials }}</span>
          </v-avatar>
        </template>
        <v-card min-width="240" rounded="xl" class="mt-2 pa-2 elevation-12">
          <v-list-item class="mb-2">
            <template v-slot:prepend>
               <v-avatar color="indigo-lighten-4" class="text-indigo-darken-4">{{ userProfile.initials }}</v-avatar>
            </template>
            <v-list-item-title class="font-weight-black">{{ userProfile.name }}</v-list-item-title>
            <v-list-item-subtitle>{{ userProfile.email }}</v-list-item-subtitle>
          </v-list-item>
          <v-divider class="mb-2 mx-2"></v-divider>
          <v-list-item prepend-icon="mdi-account-circle-outline" title="My Profile" rounded="lg"></v-list-item>
          <v-list-item prepend-icon="mdi-cog-outline" title="Settings" rounded="lg"></v-list-item>
          <v-list-item prepend-icon="mdi-logout" title="Sign Out" rounded="lg" color="error" @click="logout"></v-list-item>
        </v-card>
      </v-menu>
    </v-app-bar>

    <v-main class="main-content">
      <div class="bg-gradient-orb"></div>
      <v-container fluid class="py-0 px-6">
        <slot /> 
      </v-container>
      
      <v-footer color="transparent" class="text-caption justify-center text-indigo-lighten-1 py-6">
        &copy; 2026 <strong>VEC SKILLS NETWORK</strong> — INTELLIGENT EVALUATION
      </v-footer>
    </v-main>
  </v-app>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');

.modern-app {
  font-family: 'Plus Jakarta Sans', sans-serif !important;
}

/* Sidebar Styling */
.glass-sidebar {
  background: rgba(255, 255, 255, 0.7) !important;
  backdrop-filter: blur(20px);
  border-right: 1px solid rgba(255, 255, 255, 0.4) !important;
}

.brand-section {
  position: sticky;
  top: 0;
  z-index: 10;
  background: transparent;
}

.menu-label {
  font-size: 0.65rem;
  font-weight: 800;
  color: #94a3b8;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding: 12px 16px 8px;
}

.menu-item {
  color: #475569;
  transition: all 0.3s ease;
}

.active-menu-item {
  background: linear-gradient(135deg, #6366f1 0%, #4f46e5 100%) !important;
  color: white !important;
  box-shadow: 0 10px 20px -5px rgba(79, 70, 229, 0.4);
}

/* Main Content Background */
.main-content {
  background: #f8fafc;
  position: relative;
  overflow: hidden;
}

.bg-gradient-orb {
  position: absolute;
  top: -20%;
  right: -10%;
  width: 600px;
  height: 600px;
  background: radial-gradient(circle, rgba(99, 102, 241, 0.15) 0%, rgba(255, 255, 255, 0) 70%);
  z-index: 0;
  pointer-events: none;
}

.profile-avatar {
  border: 2px solid white;
  transition: transform 0.2s ease;
}

.profile-avatar:hover {
  transform: scale(1.05);
}

.logout-card {
  border: 1px solid rgba(255, 255, 255, 0.5);
}

.tracking-tighter { letter-spacing: -1px; }
</style>