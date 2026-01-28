<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'

definePageMeta({
  layout: false 
})

const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()

// --- State ---
const currentTime = ref('')
let timeInterval = null

// ดึงข้อมูล (Mockup logic หรือใช้ useFetch ของจริงตามเดิม)
const { data: assignments, pending, error } = await useFetch(`${config.public.apiBase}/api/evaluator/assignments`, {
    headers: { Authorization: `Bearer ${authStore.token}` } 
})

const items = computed(() => assignments.value || [])

// --- Methods ---
const selectEvaluatee = (id) => {
    router.push(`/assess-hybrid?id=${id}`)
}

const handleLogout = () => {
    authStore.logout() // สมมติว่ามี action นี้
    router.push('/login')
}

const updateTime = () => {
    const now = new Date()
    currentTime.value = now.toLocaleTimeString('en-GB')
}

// สีสถานะแบบ Neon
const getStatusColor = (status) => {
    if(status === 'completed') return 'green-accent-3'
    if(status === 'in_progress') return 'amber-accent-3'
    return 'cyan-accent-3' 
}

const getStatusLabel = (status) => {
    if(status === 'completed') return 'DATA LOCKED'
    if(status === 'in_progress') return 'ANALYZING'
    return 'PENDING'
}

// --- Lifecycle ---
onMounted(() => {
    updateTime()
    timeInterval = setInterval(updateTime, 1000)
})

onUnmounted(() => {
    if (timeInterval) clearInterval(timeInterval)
})
</script>

<template>
  <v-app>
    <v-main class="sci-fi-wrapper">
      <div class="nebula-bg"></div>
      <div class="grid-overlay"></div>
      <div class="stars-overlay"></div>

      <v-container class="position-relative z-10 py-10">
        
        <div class="d-flex align-center justify-space-between mb-8 border-b-neon pb-4">
          <div>
            <div class="text-overline text-cyan-accent-2 mb-n2 tracking-widest">EVALUATION MODULE</div>
            <h1 class="text-h4 font-weight-black text-white text-uppercase tracking-wider glitch-text">
              <v-icon start color="cyan-accent-3" class="mr-3 glow-icon">mdi-radar</v-icon>
              TARGET LIST
            </h1>
          </div>
          
          <div class="text-right">
             <div class="d-none d-sm-block mb-2">
                 <span class="text-caption text-grey-darken-1 font-weight-bold mr-3">SYS_TIME: <span class="text-cyan-accent-1">{{ currentTime }}</span></span>
                 <span class="text-caption text-green-accent-3 blink font-weight-bold">ONLINE</span>
             </div>
             <v-btn size="small" variant="outlined" color="red-accent-2" prepend-icon="mdi-power" class="tech-btn" @click="handleLogout">
                DISCONNECT
             </v-btn>
          </div>
        </div>

        <div v-if="pending" class="text-center mt-16">
            <v-progress-circular indeterminate color="cyan-accent-3" size="80" width="6"></v-progress-circular>
            <div class="mt-6 text-h6 text-cyan-accent-2 tracking-widest blink">SCANNING DATABASE...</div>
        </div>

        <div v-else-if="error" class="text-center mt-16">
            <div class="holo-panel pa-6 d-inline-block border-red">
                <v-icon color="red-accent-2" size="64" class="mb-4">mdi-alert-octagon-outline</v-icon>
                <div class="text-h5 text-red-accent-2 font-weight-bold mb-2">COMMUNICATION FAILURE</div>
                <div class="text-caption text-grey">{{ error.message || 'Unable to sync with server.' }}</div>
                <v-btn color="red-accent-2" variant="outlined" class="mt-4" @click="refresh">RETRY UPLINK</v-btn>
            </div>
        </div>

        <div v-else-if="items.length === 0" class="text-center mt-16 opacity-70">
            <div class="d-inline-flex justify-center align-center rounded-circle border-dashed mb-4" style="width: 120px; height: 120px;">
                <v-icon color="grey-darken-1" size="60">mdi-radar-off</v-icon>
            </div>
            <div class="text-h5 text-grey font-weight-bold tracking-widest">NO TARGETS DETECTED</div>
            <div class="text-body-2 text-grey-darken-1">All assigned missions are complete or currently unavailable.</div>
        </div>

        <v-row v-else>
          <v-col 
            v-for="(item, index) in items" 
            :key="item.id" 
            cols="12" sm="6" md="4" lg="3"
            class="card-entry"
            :style="{ animationDelay: `${index * 100}ms` }"
          >
            
            <v-hover v-slot="{ isHovering, props }">
              <v-card 
                v-bind="props"
                @click="selectEvaluatee(item.id)" 
                class="holo-card cursor-pointer h-100 d-flex flex-column"
                :class="{ 'hover-active': isHovering }"
                elevation="0"
                v-ripple
              >
                <div class="card-corner top-left"></div>
                <div class="card-corner top-right"></div>
                <div class="card-corner bottom-right"></div>
                <div class="card-corner bottom-left"></div>
                
                <div class="status-indicator pa-3 d-flex justify-space-between align-center">
                    <div class="text-caption text-grey-darken-1 font-weight-bold">ID: {{ item.code || 'UNK-' + item.id }}</div>
                    <v-chip 
                      :color="getStatusColor(item.status)" 
                      size="small" 
                      variant="tonal" 
                      class="font-weight-bold tracking-wider tech-chip border-thin"
                      :class="{ 'glow-chip': item.status === 'in_progress' }"
                    >
                        <v-icon start size="small" v-if="item.status === 'completed'">mdi-lock-check</v-icon>
                        <v-icon start size="small" v-else-if="item.status === 'in_progress'">mdi-cpu-64-bit mdi-spin</v-icon>
                        <v-icon start size="small" v-else>mdi-target</v-icon>
                        {{ getStatusLabel(item.status) }}
                    </v-chip>
                </div>

                <v-card-item class="text-center pt-2 pb-6 flex-grow-1 position-relative z-10">
                    <div class="avatar-container mx-auto mb-4">
                        <div class="avatar-ring" :class="{ 'spin-ring': isHovering }"></div>
                        <div class="avatar-ring-inner"></div>
                        <v-avatar size="80" color="grey-darken-4">
                            <span class="text-h4 font-weight-black text-white">
                                {{ item.evaluatee_name?.charAt(0) }}
                            </span>
                        </v-avatar>
                    </div>

                    <div class="text-h6 font-weight-bold text-white text-uppercase tracking-wide mb-1 name-truncate glitch-hover">
                        {{ item.evaluatee_name }}
                    </div>
                    
                    <div class="text-caption text-cyan-accent-3 font-weight-bold text-uppercase ls-1 mb-4">
                        {{ item.position || 'OPERATIVE' }}
                    </div>

                    <div class="grid-divider mb-4 mx-4"></div>

                    <div class="info-row">
                        <span class="label">DEPT</span>
                        <span class="value">{{ item.department || 'N/A' }}</span>
                    </div>
                    <div class="info-row mt-1">
                        <span class="label">CYCLE</span>
                        <span class="value text-cyan-lighten-2">{{ item.period_name }}</span>
                    </div>
                </v-card-item>

                <div class="action-footer py-3 text-center" :class="`bg-${getStatusColor(item.status)}-dim`">
                    <span class="text-caption font-weight-black text-uppercase tracking-widest action-text" 
                          :class="`text-${getStatusColor(item.status)}`">
                        {{ item.status === 'completed' ? 'ACCESS LOGS' : 'INITIATE' }}
                        <v-icon end size="small" class="chevron-anim">mdi-chevron-right</v-icon>
                    </span>
                </div>

                <div class="scan-line" v-if="isHovering"></div>

              </v-card>
            </v-hover>
          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&display=swap');

/* 🌌 Core System */
.sci-fi-wrapper {
  background-color: #050510;
  font-family: 'Rajdhani', sans-serif;
  min-height: 100vh;
  position: relative;
  overflow-x: hidden;
}

/* Backgrounds */
.nebula-bg {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: radial-gradient(circle at 50% 0%, rgba(34, 211, 238, 0.15) 0%, transparent 70%);
  z-index: 1; pointer-events: none;
}
.grid-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: linear-gradient(rgba(34, 211, 238, 0.05) 1px, transparent 1px),
                    linear-gradient(90deg, rgba(34, 211, 238, 0.05) 1px, transparent 1px);
  background-size: 40px 40px;
  z-index: 2; pointer-events: none;
}
.stars-overlay {
    position: fixed; width: 100%; height: 100%;
    background-image: radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 3px);
    background-size: 550px 550px; opacity: 0.3; z-index: 1; pointer-events: none;
}
.z-10 { z-index: 10; position: relative; }

/* 🃏 Holographic Card */
.holo-card {
  background: rgba(10, 15, 25, 0.6) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(34, 211, 238, 0.2) !important;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.holo-card.hover-active {
  border-color: #22d3ee !important;
  transform: translateY(-5px);
  box-shadow: 0 0 20px rgba(34, 211, 238, 0.2);
  background: rgba(10, 20, 35, 0.85) !important;
}

/* Corners */
.card-corner { position: absolute; width: 8px; height: 8px; border-color: rgba(34, 211, 238, 0.5); border-style: solid; transition: all 0.3s; opacity: 0; }
.top-left { top: 0; left: 0; border-width: 2px 0 0 2px; }
.top-right { top: 0; right: 0; border-width: 2px 2px 0 0; }
.bottom-right { bottom: 0; right: 0; border-width: 0 2px 2px 0; }
.bottom-left { bottom: 0; left: 0; border-width: 0 0 2px 2px; }

.holo-card.hover-active .card-corner { width: 15px; height: 15px; opacity: 1; box-shadow: 0 0 5px #22d3ee; }

/* 👤 Avatar HUD */
.avatar-container { position: relative; width: 90px; height: 90px; display: flex; align-items: center; justify-content: center; }
.avatar-ring {
    position: absolute; top: -5px; left: -5px; width: 100px; height: 100px;
    border-radius: 50%; border: 1px dashed rgba(34, 211, 238, 0.3);
    transition: all 0.5s ease;
}
.avatar-ring-inner {
    position: absolute; top: 0; left: 0; width: 90px; height: 90px;
    border-radius: 50%; border: 1px solid rgba(34, 211, 238, 0.1);
}
.spin-ring { border-color: #22d3ee; border-style: solid; border-width: 2px; border-top-color: transparent; animation: spin 2s linear infinite; }

/* 📝 Text & Divider */
.name-truncate { white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.grid-divider { height: 1px; background: linear-gradient(90deg, transparent, rgba(34,211,238,0.3), transparent); }
.info-row { display: flex; justify-content: space-between; padding: 0 16px; font-size: 0.75rem; color: #94a3b8; }
.info-row .value { color: white; text-align: right; font-weight: 500; }

/* 🚀 Footer */
.action-footer { border-top: 1px solid rgba(255,255,255,0.05); transition: background 0.3s; }
.bg-green-accent-3-dim { background: rgba(0, 230, 118, 0.05); }
.bg-amber-accent-3-dim { background: rgba(255, 193, 7, 0.05); }
.bg-cyan-accent-3-dim { background: rgba(0, 229, 255, 0.05); }

.holo-card.hover-active .action-footer { background: rgba(34, 211, 238, 0.1); }
.chevron-anim { transition: transform 0.3s; }
.holo-card.hover-active .chevron-anim { transform: translateX(5px); }

/* ✨ Effects */
.scan-line {
    position: absolute; top: 0; left: 0; width: 100%; height: 100%;
    background: linear-gradient(to bottom, transparent, rgba(34, 211, 238, 0.1), transparent);
    animation: scan 1.5s linear infinite; pointer-events: none;
}
.tech-chip { border: 1px solid rgba(255,255,255,0.1); }
.glow-chip { box-shadow: 0 0 8px rgba(255, 193, 7, 0.3); }
.border-b-neon { border-bottom: 1px solid rgba(34, 211, 238, 0.3); }
.glow-icon { text-shadow: 0 0 10px rgba(34, 211, 238, 0.6); }

/* Utilities */
.tracking-wider { letter-spacing: 2px !important; }
.tracking-widest { letter-spacing: 3px !important; }
.ls-1 { letter-spacing: 1px; }
.blink { animation: blinker 2s linear infinite; }
.border-red { border: 1px solid #ff5252 !important; background: rgba(50,10,10,0.8); }
.border-dashed { border: 2px dashed rgba(255,255,255,0.1); }

/* Animations */
@keyframes blinker { 50% { opacity: 0.3; } }
@keyframes spin { 100% { transform: rotate(360deg); } }
@keyframes scan { 0% { transform: translateY(-100%); } 100% { transform: translateY(100%); } }

.card-entry {
    animation: slideUpFade 0.6s ease-out forwards;
    opacity: 0; transform: translateY(20px);
}
@keyframes slideUpFade {
    to { opacity: 1; transform: translateY(0); }
}
</style>