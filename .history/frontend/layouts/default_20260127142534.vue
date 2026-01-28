<template>
  <v-app class="astra-wrapper">
    <div class="background-glow"></div>

    <v-navigation-drawer 
      v-model="drawer" 
      width="280" 
      class="astra-drawer border-none"
      floating
    >
      <div class="pa-6 d-flex align-center">
        <v-avatar rounded="lg" size="48" class="astra-logo-box mr-4">
          <v-icon icon="mdi-atom" color="white" size="28" class="spin-slow"></v-icon>
        </v-avatar>
        <div>
          <div class="text-h6 font-weight-black text-white tracking-tight leading-none title-gradient">
            VEC <span class="text-cyan-accent-3">SKILLS</span>
          </div>
          <div class="text-caption text-purple-lighten-4 opacity-70 mt-1 font-weight-medium ls-1">
            EVALUATION OS 1.0
          </div>
        </div>
      </div>

      <v-divider class="border-neon-subtle mx-4 mb-4"></v-divider>

      <v-list density="comfortable" nav class="px-3">
        <template v-for="(section, i) in menu" :key="i">
          <div v-if="section.label" class="astra-section-label px-3 mt-4 mb-2">
            {{ section.label }}
          </div>
          
          <v-list-item
            v-for="(it, j) in section.items"
            :key="j"
            :to="it.to"
            :prepend-icon="it.icon"
            rounded="lg"
            class="astra-nav-item mb-1"
            active-class="astra-nav-active"
          >
            <v-list-item-title class="font-weight-bold">{{ it.label }}</v-list-item-title>
          </v-list-item>
        </template>
      </v-list>

      <template v-slot:append>
        <div class="pa-4">
          <v-card class="astra-logout-card pa-4" border="thin" rounded="xl">
            <div class="d-flex align-center mb-3">
              <v-avatar color="rgba(255,255,255,0.1)" size="36" class="mr-3">
                <span class="text-subtitle-2 font-weight-bold text-white">{{ userProfile.initials }}</span>
              </v-avatar>
              <div class="overflow-hidden">
                <div class="text-body-2 font-weight-bold text-white text-truncate">{{ userProfile.name }}</div>
                <div class="text-caption text-purple-lighten-3 opacity-60 text-truncate">{{ userProfile.email }}</div>
              </div>
            </div>
            <v-btn 
              block 
              color="pink-accent-2" 
              variant="flat" 
              class="font-weight-bold text-black"
              rounded="lg"
              prepend-icon="mdi-power"
              @click="logout"
            >
              DISCONNECT
            </v-btn>
          </v-card>
        </div>
      </template>
    </v-navigation-drawer>

    <v-app-bar color="transparent" elevation="0" height="70" class="astra-app-bar px-2">
      <v-app-bar-nav-icon 
        @click="drawer = !drawer" 
        color="white" 
        variant="text" 
        class="mr-2"
      ></v-app-bar-nav-icon>
      
      <v-toolbar-title class="text-body-1 font-weight-bold text-white d-flex align-center">
        <span class="d-none d-sm-block opacity-80 mr-2">CURRENT SYSTEM:</span>
        <span class="text-cyan-accent-3 text-uppercase tracking-wider">Vocational Evaluation</span>
      </v-toolbar-title>

      <v-spacer />

      <div class="d-flex align-center gap-2 mr-2">
        <v-btn icon color="white" variant="text" class="opacity-70">
          <v-icon>mdi-bell-outline</v-icon>
        </v-btn>
        <v-btn icon color="white" variant="text" class="opacity-70">
          <v-icon>mdi-cog-outline</v-icon>
        </v-btn>
      </div>

      <v-menu location="bottom end" transition="slide-y-transition" offset="10">
        <template v-slot:activator="{ props }">
          <v-btn icon v-bind="props" class="ml-1 astra-avatar-btn">
            <v-avatar color="transparent" size="40" image="https://cdn.vuetifyjs.com/images/john.jpg">
               <span v-if="!authStore.user?.avatar" class="text-h6 font-weight-bold text-white">{{ userProfile.initials }}</span>
            </v-avatar>
            <div class="status-indicator"></div>
          </v-btn>
        </template>
        
        <v-list width="240" class="astra-menu-list border-neon" rounded="xl">
          <v-list-item class="pa-4">
             <div class="text-subtitle-2 text-white font-weight-bold">ACCOUNT SETTINGS</div>
             <div class="text-caption text-grey">Manage your profile</div>
          </v-list-item>
          <v-divider class="border-neon-subtle"></v-divider>
          <v-list-item prepend-icon="mdi-account-circle-outline" title="Profile" link class="text-white"></v-list-item>
          <v-list-item prepend-icon="mdi-shield-key-outline" title="Security" link class="text-white"></v-list-item>
          <v-divider class="border-neon-subtle my-1"></v-divider>
          <v-list-item prepend-icon="mdi-logout-variant" title="Sign Out" class="text-pink-accent-2" @click="logout"></v-list-item>
        </v-list>
      </v-menu>
    </v-app-bar>

    <v-main class="bg-transparent position-relative z-1">
      <v-container fluid class="py-6 px-4 px-md-8 h-100">
        <slot /> 
      </v-container>
      
      <v-footer color="transparent" class="text-caption justify-center text-purple-lighten-4 opacity-50 py-4">
        VEC SKILLS SYSTEM © {{ new Date().getFullYear() }} • DESIGNED FOR VOCATIONAL EXCELLENCE
      </v-footer>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRouter } from 'vue-router'
import { useMenu } from '~/composables/useMenu'
import { useAuthStore } from '~/stores/auth'

const router = useRouter()
const drawer = ref(true)
const authStore = useAuthStore()

// Role & Menu Logic
const role = computed(() => authStore.user?.role || '')
const { menu } = useMenu(role)

// User Profile Logic
const userProfile = computed(() => ({
  name: authStore.user?.name_th || 'Guest User',
  email: authStore.user?.email || 'guest@vec.go.th',
  initials: (authStore.user?.name_th || 'G').charAt(0).toUpperCase()
}))

onMounted(() => {
  authStore.hydrateFromStorage()
})

const logout = () => {
  authStore.logout()
  router.push('/login')
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap');

/* 🌌 Global Theme Reset */
.astra-wrapper {
  background-color: #0a0a14;
  font-family: 'Plus Jakarta Sans', sans-serif;
  color: white;
}

.background-glow {
  position: fixed;
  width: 100vw; height: 100vh;
  top: 0; left: 0;
  background: 
    radial-gradient(circle at 10% 20%, rgba(124, 58, 237, 0.15) 0%, transparent 40%),
    radial-gradient(circle at 90% 80%, rgba(34, 211, 238, 0.1) 0%, transparent 40%);
  pointer-events: none;
  z-index: 0;
}

/* 🌌 Drawer Styling */
.astra-drawer {
  background: rgba(15, 15, 25, 0.6) !important;
  backdrop-filter: blur(20px);
  border-right: 1px solid rgba(255, 255, 255, 0.05) !important;
}

.astra-logo-box {
  background: linear-gradient(135deg, #7c3aed, #22d3ee);
  box-shadow: 0 0 15px rgba(124, 58, 237, 0.5);
}

.title-gradient {
  background: linear-gradient(to right, #fff, #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.astra-section-label {
  color: #94a3b8;
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 1.2px;
  text-transform: uppercase;
}

/* Navigation Items */
.astra-nav-item {
  color: #e2e8f0 !important;
  transition: all 0.2s ease;
}

.astra-nav-item:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(4px);
}

.astra-nav-active {
  background: linear-gradient(90deg, rgba(124, 58, 237, 0.15), transparent) !important;
  border-left: 3px solid #7c3aed;
  color: #a78bfa !important;
  box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

.astra-nav-active :deep(.v-icon) {
  color: #22d3ee !important;
  filter: drop-shadow(0 0 5px rgba(34, 211, 238, 0.6));
}

/* 🌌 App Bar Styling */
.astra-app-bar {
  background: rgba(10, 10, 20, 0.3) !important;
  backdrop-filter: blur(10px);
  border-bottom: 1px solid rgba(255, 255, 255, 0.03);
}

.astra-avatar-btn {
  border: 1px solid rgba(255,255,255,0.1);
  position: relative;
}

.status-indicator {
  position: absolute;
  bottom: 2px; right: 2px;
  width: 10px; height: 10px;
  background: #22d3ee;
  border-radius: 50%;
  border: 2px solid #0a0a14;
  box-shadow: 0 0 8px #22d3ee;
}

/* 🌌 Menu & Logout Card */
.astra-logout-card {
  background: rgba(0,0,0,0.3) !important;
  border: 1px solid rgba(255,255,255,0.1) !important;
}

.astra-menu-list {
  background: #0f111a !important;
  border: 1px solid rgba(124, 58, 237, 0.3) !important;
}

.border-neon-subtle { border-color: rgba(255, 255, 255, 0.1) !important; }
.spin-slow { animation: spin 10s linear infinite; }

@keyframes spin { 100% { transform: rotate(360deg); } }

.ls-1 { letter-spacing: 1px; }
.leading-none { line-height: 1; }
.z-1 { z-index: 1; }
</style>