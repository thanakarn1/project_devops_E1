<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'

definePageMeta({
  layout: false // ใช้ Layout อิสระเพื่อคุม Background เอง
})

const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()

// ดึงข้อมูล
const { data: assignments, pending, error } = await useFetch(`${config.public.apiBase}/api/evaluator/assignments`, {
    headers: { Authorization: `Bearer ${authStore.token}` } 
})

// แปลงเป็น Array กัน error
const items = computed(() => assignments.value || [])

// ไปหน้าประเมิน
const selectEvaluatee = (id) => {
    router.push(`/assess-hybrid?id=${id}`)
}

// Helper: สีสถานะ (ปรับให้เข้ากับธีม Neon)
const getStatusColor = (status) => {
    if(status === 'completed') return 'green-accent-3'
    if(status === 'in_progress') return 'amber-accent-3'
    return 'cyan-darken-1' // Pending
}

const getStatusLabel = (status) => {
    if(status === 'completed') return 'COMPLETE'
    if(status === 'in_progress') return 'IN PROGRESS'
    return 'PENDING'
}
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
              <v-icon start color="cyan-accent-3" class="mr-3">mdi-radar</v-icon>
              TARGET LIST
            </h1>
          </div>
          <div class="d-none d-sm-block text-right">
             <div class="text-caption text-grey-darken-1 font-weight-bold">SYS_TIME: {{ new Date().toLocaleTimeString('en-GB') }}</div>
             <div class="text-caption text-green-accent-3">CONNECTED</div>
          </div>
        </div>

        <div v-if="pending" class="text-center mt-16">
            <v-progress-circular indeterminate color="cyan-accent-3" size="64" width="6"></v-progress-circular>
            <div class="mt-4 text-h6 text-cyan-accent-2 tracking-widest blink">SCANNING DATABASE...</div>
        </div>

        <div v-else-if="error" class="text-center mt-16">
            <v-icon color="red-accent-2" size="64" class="mb-4">mdi-alert-octagon-outline</v-icon>
            <div class="text-h5 text-red-accent-2 font-weight-bold">COMMUNICATION FAILURE</div>
            <div class="text-caption text-grey">{{ error.message }}</div>
        </div>

        <div v-else-if="items.length === 0" class="text-center mt-16 opacity-70">
            <v-icon color="grey-darken-1" size="80" class="mb-4">mdi-radar-off</v-icon>
            <div class="text-h5 text-grey font-weight-bold tracking-widest">NO TARGETS FOUND</div>
            <div class="text-body-2 text-grey-darken-1">All assigned evaluations are complete or unavailable.</div>
        </div>

        <v-row v-else>
          <v-col v-for="item in items" :key="item.id" cols="12" sm="6" md="4" lg="3">
            
            <v-hover v-slot="{ isHovering, props }">
              <v-card 
                v-bind="props"
                @click="selectEvaluatee(item.id)" 
                class="holo-card cursor-pointer h-100 d-flex flex-column"
                :class="{ 'hover-active': isHovering }"
                elevation="0"
              >
                <div class="card-corner top-left"></div>
                <div class="card-corner bottom-right"></div>
                
                <div class="status-indicator pa-3 d-flex justify-end">
                    <v-chip 
                      :color="getStatusColor(item.status)" 
                      size="small" 
                      variant="outlined" 
                      class="font-weight-bold tracking-wider tech-chip"
                      :class="{ 'glow-chip': item.status === 'in_progress' }"
                    >
                        <v-icon start size="small" v-if="item.status === 'completed'">mdi-check</v-icon>
                        <v-icon start size="small" v-else-if="item.status === 'in_progress'">mdi-loading mdi-spin</v-icon>
                        <v-icon start size="small" v-else>mdi-circle-small</v-icon>
                        {{ getStatusLabel(item.status) }}
                    </v-chip>
                </div>

                <v-card-item class="text-center pt-2 pb-6 flex-grow-1">
                    <div class="avatar-container mx-auto mb-4">
                        <div class="avatar-ring" :class="{ 'spin-ring': isHovering }"></div>
                        <v-avatar size="80" color="grey-darken-4">
                            <span class="text-h4 font-weight-black text-cyan-accent-2">
                                {{ item.evaluatee_name?.charAt(0) }}
                            </span>
                        </v-avatar>
                    </div>

                    <div class="text-h6 font-weight-bold text-white text-uppercase tracking-wide mb-1 name-truncate">
                        {{ item.evaluatee_name }}
                    </div>
                    
                    <div class="text-caption text-cyan-lighten-3 font-weight-medium text-uppercase ls-1 mb-4">
                        {{ item.position }}
                    </div>

                    <v-divider class="border-cyan opacity-30 mb-4 mx-4"></v-divider>

                    <div class="d-flex justify-space-between px-4 text-caption text-grey-lighten-1">
                        <span>DEPT:</span>
                        <span class="text-white text-truncate" style="max-width: 120px;">{{ item.department }}</span>
                    </div>
                    <div class="d-flex justify-space-between px-4 text-caption text-grey-lighten-1 mt-1">
                        <span>PERIOD:</span>
                        <span class="text-cyan-accent-3">{{ item.period_name }}</span>
                    </div>
                </v-card-item>

                <div class="action-footer py-3 text-center" :class="`bg-${getStatusColor(item.status)}-transparent`">
                    <span class="text-caption font-weight-black text-uppercase tracking-widest" 
                          :class="`text-${getStatusColor(item.status)}`">
                        {{ item.status === 'completed' ? 'REVIEW DATA' : 'INITIALIZE' }}
                        <v-icon end size="small">mdi-chevron-right</v-icon>
                    </span>
                </div>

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

/* 🌌 Global Sci-Fi Theme */
.sci-fi-wrapper {
  background-color: #050510;
  font-family: 'Rajdhani', sans-serif;
  min-height: 100vh;
  position: relative;
  overflow-x: hidden; /* Prevent scrollbar from background */
}

/* Background Elements */
.nebula-bg {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: radial-gradient(circle at 50% 0%, rgba(34, 211, 238, 0.1) 0%, transparent 60%);
  z-index: 1;
  position: fixed; /* Fix background during scroll */
}

.grid-overlay {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background-image: linear-gradient(rgba(34, 211, 238, 0.05) 1px, transparent 1px),
  linear-gradient(90deg, rgba(34, 211, 238, 0.05) 1px, transparent 1px);
  background-size: 50px 50px;
  z-index: 2;
  position: fixed;
  pointer-events: none;
}

.stars-overlay {
    position: fixed; width: 100%; height: 100%;
    background-image: radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 3px);
    background-size: 550px 550px; opacity: 0.3; z-index: 1;
}

.z-10 { z-index: 10; }

/* 🃏 Holographic Card */
.holo-card {
  background: rgba(12, 20, 35, 0.7) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(34, 211, 238, 0.2) !important;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
  position: relative;
  overflow: hidden;
}

.holo-card.hover-active {
  border-color: #22d3ee !important;
  transform: translateY(-5px);
  box-shadow: 0 10px 30px -10px rgba(34, 211, 238, 0.3);
  background: rgba(15, 25, 45, 0.9) !important;
}

/* Card Corners (HUD Style) */
.card-corner {
    position: absolute;
    width: 10px; height: 10px;
    border-color: #22d3ee;
    border-style: solid;
    transition: all 0.3s;
    opacity: 0.5;
}
.top-left { top: 0; left: 0; border-width: 2px 0 0 2px; }
.bottom-right { bottom: 0; right: 0; border-width: 0 2px 2px 0; }

.holo-card.hover-active .card-corner {
    width: 20px; height: 20px;
    opacity: 1;
    box-shadow: 0 0 10px #22d3ee;
}

/* 👤 Avatar Ring */
.avatar-container {
    position: relative;
    width: 90px; height: 90px;
    display: flex; align-items: center; justify-content: center;
}
.avatar-ring {
    position: absolute;
    top: 0; left: 0; width: 100%; height: 100%;
    border-radius: 50%;
    border: 2px dashed rgba(34, 211, 238, 0.3);
    transition: all 0.5s ease;
}
.spin-ring {
    border-color: #22d3ee;
    animation: spin 4s linear infinite;
}

/* 🏷 Chips & Text */
.tech-chip { border-radius: 4px; letter-spacing: 1px; }
.glow-chip { box-shadow: 0 0 10px rgba(255, 193, 7, 0.3); }

.name-truncate {
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
}

.border-cyan { border-color: #22d3ee !important; }
.border-b-neon { border-bottom: 1px solid rgba(34, 211, 238, 0.3); }

/* 🚀 Footer */
.action-footer {
    border-top: 1px solid rgba(255,255,255,0.05);
    transition: all 0.3s;
}
.bg-green-accent-3-transparent { background: rgba(0, 230, 118, 0.1); }
.bg-amber-accent-3-transparent { background: rgba(255, 193, 7, 0.1); }
.bg-cyan-darken-1-transparent { background: rgba(0, 188, 212, 0.1); }

.holo-card.hover-active .action-footer {
    background: rgba(34, 211, 238, 0.15);
}

/* Utilities */
.tracking-wider { letter-spacing: 2px !important; }
.tracking-widest { letter-spacing: 3px !important; }
.ls-1 { letter-spacing: 1px; }
.blink { animation: blinker 1.5s linear infinite; }
@keyframes blinker { 50% { opacity: 0.3; } }
@keyframes spin { 100% { transform: rotate(360deg); } }

</style>