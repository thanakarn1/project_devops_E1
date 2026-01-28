<template>
  <v-app>
    <v-main class="sci-fi-wrapper">
      <div class="nebula-bg"></div>
      <div class="grid-overlay"></div>
      <div class="stars-overlay"></div>

      <v-container class="position-relative z-10 py-6">
        
        <div class="d-flex align-center mb-6">
          <v-btn 
            icon 
            variant="outlined" 
            color="cyan-accent-3" 
            class="mr-4 glow-icon hover-effect"
            @click="goBack"
          >
            <v-icon>mdi-arrow-left</v-icon>
          </v-btn>
          <div>
            <div class="text-caption text-grey-lighten-1 tracking-widest">NAVIGATION</div>
            <div class="text-subtitle-2 text-cyan-accent-2 font-weight-bold">RETURN TO DASHBOARD</div>
          </div>
        </div>

        <div class="holo-panel mb-8 pa-6">
          <div class="panel-decor top-left"></div>
          <div class="panel-decor bottom-right"></div>
          
          <v-row align="center">
            <v-col cols="12" md="8">
              <div class="d-flex align-center">
                <div class="avatar-hud mr-5">
                  <v-avatar size="70" color="grey-darken-4" class="border-neon">
                    <span class="text-h4 font-weight-black text-cyan-accent-2">{{ userInitials }}</span>
                  </v-avatar>
                  <div class="ring-spin"></div>
                </div>
                <div>
                  <div class="text-overline text-cyan-accent-3 mb-n1 ls-2">EVIDENCE UPLOAD TERMINAL</div>
                  <h1 class="text-h4 font-weight-bold text-white text-uppercase glitch-text">
                    {{ currentUser.name_th }}
                  </h1>
                  <div class="d-flex align-center mt-2 text-caption text-grey-lighten-1">
                    <v-chip size="x-small" color="purple-accent-2" variant="outlined" class="mr-2">DEPT: {{ currentUser.dept_id || 'N/A' }}</v-chip>
                    <v-chip size="x-small" color="green-accent-3" variant="outlined">PERIOD: {{ currentPeriodName || 'LOADING...' }}</v-chip>
                  </div>
                </div>
              </div>
            </v-col>
            <v-col cols="12" md="4" class="text-right d-none d-md-block">
               <div class="status-box pr-4">
                  <div class="text-caption text-cyan-darken-1 tracking-widest">SYSTEM STATUS</div>
                  <div class="text-h6 text-green-accent-3 blink font-weight-black">ONLINE / READY</div>
               </div>
            </v-col>
          </v-row>
        </div>

        <v-overlay :model-value="loading" class="align-center justify-center bg-black-opacity">
          <div class="text-center">
            <v-progress-circular color="cyan-accent-3" indeterminate size="80" width="6"></v-progress-circular>
            <div class="mt-4 text-cyan-accent-2 font-weight-bold tracking-widest blink">ESTABLISHING UPLINK...</div>
          </div>
        </v-overlay>

        <div v-if="!loading">
          
          <v-alert v-if="evaluationData.length === 0" color="rgba(255,50,50,0.2)" class="border-red mb-6">
            <template v-slot:prepend><v-icon color="red-accent-2">mdi-alert-octagon</v-icon></template>
            <div class="text-red-accent-1 font-weight-bold tracking-wide">NO MISSION DATA FOUND.</div>
          </v-alert>

          <v-expansion-panels multiple variant="accordion" class="sci-fi-accordion">
            
            <v-expansion-panel 
              v-for="(topic, tIndex) in evaluationData" 
              :key="topic.id" 
              class="mb-4 bg-transparent"
              elevation="0"
            >
              <v-expansion-panel-title class="holo-header py-4">
                <div class="d-flex align-center w-100">
                  <v-icon :color="isTopicComplete(topic) ? 'green-accent-3' : 'cyan-accent-3'" class="mr-4">
                    {{ isTopicComplete(topic) ? 'mdi-folder-check' : 'mdi-folder-network' }}
                  </v-icon>
                  
                  <div class="flex-grow-1 mr-4 overflow-hidden">
                    <div class="text-subtitle-1 font-weight-bold text-white text-uppercase ls-1 text-truncate">
                      {{ topic.title_th }}
                    </div>
                  </div>

                  <v-chip 
                    size="small" 
                    :color="isTopicComplete(topic) ? 'green-accent-3' : 'grey-darken-2'" 
                    variant="outlined"
                    class="font-weight-bold tech-chip"
                  >
                    DATA: {{ getTopicProgress(topic) }}
                  </v-chip>
                </div>
              </v-expansion-panel-title>

              <v-expansion-panel-text class="holo-content">
                <div class="scan-line"></div>
                <v-list class="bg-transparent pa-0">
                  <template v-for="(indicator, iIndex) in topic.indicators" :key="indicator.id">
                    
                    <div class="indicator-block pa-4 my-2">
                      <div class="d-flex flex-wrap align-start mb-3">
                        <v-chip size="x-small" color="cyan-accent-3" label class="mr-3 font-weight-black">
                          {{ indicator.code }}
                        </v-chip>
                        <div class="flex-grow-1">
                          <div class="text-body-2 font-weight-bold text-cyan-lighten-4 mb-1">
                            {{ indicator.name_th }}
                          </div>
                          <div class="text-caption text-grey-lighten-1">
                            {{ indicator.description }}
                          </div>
                        </div>
                      </div>

                      <div v-if="indicator.uploaded_files && indicator.uploaded_files.length > 0" class="file-grid mb-4">
                         <div v-for="file in indicator.uploaded_files" :key="file.id" class="file-chip">
                            <v-icon start size="small" color="green-accent-3">mdi-file-check-outline</v-icon>
                            <span class="text-truncate mr-2 text-caption font-weight-bold">{{ file.file_name }}</span>
                            <v-btn size="x-small" icon variant="text" color="red-accent-2" @click="deleteFile(file.id, indicator)">
                              <v-icon>mdi-close</v-icon>
                            </v-btn>
                         </div>
                      </div>

                      <div class="upload-zone d-flex flex-wrap align-center gap-3 pa-3">
                        
                        <div style="min-width: 150px;" v-if="indicator.allowed_evidence.length > 1">
                          <v-select
                            v-model="indicator.selectedEvidenceType"
                            :items="indicator.allowed_evidence"
                            item-title="name_th"
                            item-value="id"
                            label="DATA TYPE"
                            density="compact"
                            variant="outlined"
                            hide-details
                            class="tech-select"
                            bg-color="rgba(0,0,0,0.5)"
                          ></v-select>
                        </div>
                        <div v-else class="text-caption text-cyan-darken-1 font-weight-bold d-flex align-center px-2">
                           <v-icon size="small" class="mr-1">mdi-lock-outline</v-icon>
                           REQ: {{ indicator.allowed_evidence[0]?.name_th || 'DOCUMENT' }}
                        </div>

                        <v-file-input
                          v-model="indicator.tempFile"
                          :loading="uploadingId === indicator.id"
                          :disabled="uploadingId === indicator.id"
                          label="INSERT DATA SHARD..."
                          prepend-icon=""
                          prepend-inner-icon="mdi-paperclip"
                          variant="outlined"
                          density="compact"
                          hide-details
                          single-line
                          class="tech-input flex-grow-1"
                          @update:modelValue="handleFileUpload(indicator)"
                        >
                          <template v-slot:append-inner>
                             <v-icon color="cyan-accent-3" class="glow-icon">mdi-upload-network</v-icon>
                          </template>
                        </v-file-input>

                      </div>
                    </div>

                    <v-divider v-if="iIndex < topic.indicators.length - 1" class="border-neon-dim my-2"></v-divider>
                  </template>
                </v-list>
              </v-expansion-panel-text>
            </v-expansion-panel>
          </v-expansion-panels>
        </div>

      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref, reactive, computed, onMounted } from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'

definePageMeta({
  layout: false, // ปิด Layout เดิมเพื่อใช้ธีม Sci-Fi เต็มจอ
  middleware: 'auth'
})

const router = useRouter()

// --- State ---
const currentUser = reactive({ name_th: 'Operator', role: '', dept_id: '', id: null })
const currentPeriodId = ref(null)
const currentPeriodName = ref('')
const token = ref('')
const loading = ref(true)
const uploadingId = ref(null)
const evaluationData = ref([])

const userInitials = computed(() => currentUser.name_th ? currentUser.name_th.charAt(0) : 'OP')

// --- Navigation ---
const goBack = () => {
  // ลองย้อนกลับก่อน ถ้าไม่มี history ให้กลับไปหน้า Home
  if (window.history.length > 2) {
    router.back()
  } else {
    router.push('/')
  }
}

// --- Methods ---

const getTopicProgress = (topic) => {
  if (!topic.indicators) return '0/0';
  const completed = topic.indicators.filter(i => i.uploaded_files && i.uploaded_files.length > 0).length;
  return `${completed} / ${topic.indicators.length}`;
}

const isTopicComplete = (topic) => {
  if (!topic.indicators) return false;
  const completed = topic.indicators.filter(i => i.uploaded_files && i.uploaded_files.length > 0).length;
  return completed === topic.indicators.length && topic.indicators.length > 0;
}

const parseJwt = (tokenStr) => {
  try {
    const base64Url = tokenStr.split('.')[1];
    const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/');
    const jsonPayload = decodeURIComponent(window.atob(base64).split('').map(c => 
      '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2)
    ).join(''));
    return JSON.parse(jsonPayload);
  } catch (e) {
    return {};
  }
}

const initPage = async () => {
  const storedToken = localStorage.getItem('token');
  if (!storedToken) {
    alert('ACCESS DENIED. PLEASE LOGIN.');
    router.push('/login');
    return;
  }
  token.value = storedToken;

  // User Info
  const userStr = localStorage.getItem('user_info');
  if (userStr) {
    try { Object.assign(currentUser, JSON.parse(userStr)); } catch (e) { }
  }
  
  if (!currentUser.id) {
    const decoded = parseJwt(storedToken);
    Object.assign(currentUser, {
      id: decoded.id || decoded.sub,
      name_th: decoded.name || decoded.username || 'Unknown Operator',
      dept_id: decoded.dept_id || 'N/A',
      role: decoded.role || 'user'
    });
  }

  // Get Period & Data
  try {
    const periodRes = await axios.get('http://localhost:7000/api/evaluatee/current-period');
    currentPeriodId.value = periodRes.data.id;
    currentPeriodName.value = periodRes.data.period_name;
    
    await fetchEvaluationData();
  } catch (error) {
    console.error("System Error:", error);
    alert("CONNECTION FAILED: UNABLE TO SYNC PERIOD DATA.");
    loading.value = false;
  }
}

const fetchEvaluationData = async () => {
  try {
    const response = await axios.get('http://localhost:7000/api/evaluatee/form-data', {
      headers: { Authorization: `Bearer ${token.value}` },
      params: { period_id: currentPeriodId.value }
    });
    evaluationData.value = response.data;
    processEvaluationData();
  } catch (error) {
    if (error.response?.status === 401) {
      alert('SESSION EXPIRED. RE-AUTHENTICATION REQUIRED.');
      router.push('/login');
    }
  } finally {
    loading.value = false;
  }
}

const processEvaluationData = () => {
  evaluationData.value.forEach(topic => {
    topic.indicators.forEach(ind => {
      ind.tempFile = null;
      if (ind.allowed_evidence && ind.allowed_evidence.length === 1) {
        ind.selectedEvidenceType = ind.allowed_evidence[0].id;
      } else {
        ind.selectedEvidenceType = null;
      }
    });
  });
}

const handleFileUpload = async (indicator) => {
  const file = Array.isArray(indicator.tempFile) ? indicator.tempFile[0] : indicator.tempFile;
  if (!file) return;

  if (!indicator.selectedEvidenceType) {
    alert('ERROR: EVIDENCE TYPE REQUIRED.');
    indicator.tempFile = null;
    return;
  }

  uploadingId.value = indicator.id;
  const formData = new FormData();
  formData.append('file', file);
  formData.append('period_id', currentPeriodId.value);
  formData.append('evaluatee_id', currentUser.id);
  formData.append('indicator_id', indicator.id);
  formData.append('evidence_type_id', indicator.selectedEvidenceType);

  try {
    const res = await axios.post('http://localhost:7000/api/upload/file', formData, {
      headers: {
        'Content-Type': 'multipart/form-data',
        'Authorization': `Bearer ${token.value}`
      }
    });
    
    if (!indicator.uploaded_files) indicator.uploaded_files = [];
    indicator.uploaded_files.push({
      id: res.data.attachment_id || res.data.id || res.data.insertId,
      file_name: file.name
    });
    indicator.tempFile = null;
  } catch (error) {
    alert('UPLOAD FAILED: ' + (error.response?.data?.message || error.message));
    indicator.tempFile = null;
  } finally {
    uploadingId.value = null;
  }
}

const deleteFile = async (fileId, indicator) => {
  if (!confirm('CONFIRM DELETION: REMOVE THIS DATA?')) return;

  try {
    await axios.delete(`http://localhost:7000/api/upload/file/${fileId}`, {
      headers: { Authorization: `Bearer ${token.value}` }
    });
    indicator.uploaded_files = indicator.uploaded_files.filter(f => f.id !== fileId);
  } catch (error) {
    alert('DELETE FAILED: ' + (error.response?.data?.message || error.message));
  }
}

onMounted(() => {
  initPage();
})
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&display=swap');

/* 🌌 Core System */
.sci-fi-wrapper {
  background-color: #050510;
  font-family: 'Rajdhani', sans-serif;
  color: white;
  min-height: 100vh;
  position: relative;
  overflow-x: hidden;
}

/* Backgrounds */
.nebula-bg {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background: radial-gradient(circle at 80% 20%, rgba(124, 58, 237, 0.15) 0%, transparent 50%),
              radial-gradient(circle at 20% 80%, rgba(34, 211, 238, 0.1) 0%, transparent 50%);
  filter: blur(60px); z-index: 1; pointer-events: none;
}
.grid-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: linear-gradient(rgba(34, 211, 238, 0.03) 1px, transparent 1px),
                    linear-gradient(90deg, rgba(34, 211, 238, 0.03) 1px, transparent 1px);
  background-size: 40px 40px; z-index: 2; pointer-events: none;
}
.stars-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-image: radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 3px);
  background-size: 550px 550px; opacity: 0.3; z-index: 1; pointer-events: none;
}
.z-10 { z-index: 10; position: relative; }

/* 📡 Holographic Panels */
.holo-panel {
  background: rgba(10, 15, 25, 0.7);
  backdrop-filter: blur(10px);
  border: 1px solid rgba(34, 211, 238, 0.3);
  position: relative;
  box-shadow: 0 0 30px rgba(0,0,0,0.5);
}
.panel-decor {
  position: absolute; width: 15px; height: 15px;
  border-color: #22d3ee; border-style: solid;
}
.top-left { top: -1px; left: -1px; border-width: 2px 0 0 2px; }
.bottom-right { bottom: -1px; right: -1px; border-width: 0 2px 2px 0; }

/* 👤 Avatar HUD */
.avatar-hud { position: relative; width: 80px; height: 80px; display: flex; align-items: center; justify-content: center; }
.border-neon { border: 2px solid #22d3ee; }
.ring-spin {
  position: absolute; width: 100%; height: 100%; border-radius: 50%;
  border: 1px dashed rgba(124, 58, 237, 0.6);
  animation: spin 10s linear infinite;
}

/* 📂 Accordion Styles */
.sci-fi-accordion :deep(.v-expansion-panel-title) {
  background: rgba(34, 211, 238, 0.05) !important;
  border-bottom: 1px solid rgba(34, 211, 238, 0.2);
  color: white;
}
.sci-fi-accordion :deep(.v-expansion-panel-text__wrapper) {
  padding: 0;
}
.holo-content {
  background: rgba(0, 0, 0, 0.4);
  border-left: 2px solid rgba(34, 211, 238, 0.3);
  position: relative;
}
.holo-header {
    transition: background 0.3s;
}
.holo-header:hover {
    background: rgba(34, 211, 238, 0.1) !important;
}

/* 📝 Indicators & Inputs */
.indicator-block {
  background: rgba(255, 255, 255, 0.02);
  border-bottom: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.3s;
}
.indicator-block:hover {
  background: rgba(255, 255, 255, 0.04);
}

.tech-select :deep(.v-field),
.tech-input :deep(.v-field) {
  background: rgba(0, 0, 0, 0.5) !important;
  border: 1px solid rgba(34, 211, 238, 0.3);
  color: white !important;
  border-radius: 0;
  transition: all 0.3s;
}
.tech-input :deep(.v-label), .tech-select :deep(.v-label) { color: #94a3b8; }
.tech-input :deep(.v-field--focused) { border-color: #22d3ee; box-shadow: 0 0 10px rgba(34, 211, 238, 0.2); }

.upload-zone {
  background: rgba(34, 211, 238, 0.05);
  border: 1px dashed rgba(34, 211, 238, 0.2);
  border-radius: 4px;
}

/* 📎 Files */
.file-grid { display: flex; flex-wrap: wrap; gap: 8px; }
.file-chip {
  background: rgba(0, 230, 118, 0.1);
  border: 1px solid rgba(0, 230, 118, 0.3);
  padding: 4px 8px;
  border-radius: 0;
  display: flex; align-items: center;
  color: #69f0ae;
  transition: all 0.2s;
}
.file-chip:hover {
    background: rgba(0, 230, 118, 0.2);
    box-shadow: 0 0 5px rgba(0, 230, 118, 0.3);
}

/* ✨ Utilities & Animations */
.border-red { border: 1px solid #ff5252; }
.border-neon-dim { border-color: rgba(34, 211, 238, 0.1) !important; opacity: 1; }
.blink { animation: blinker 1.5s linear infinite; }
.spin { animation: spin 2s linear infinite; }
@keyframes blinker { 50% { opacity: 0.3; } }
@keyframes spin { 100% { transform: rotate(360deg); } }
.bg-black-opacity { background: rgba(0,0,0,0.8) !important; }
.ls-1 { letter-spacing: 1px; }
.ls-2 { letter-spacing: 2px; }
.tracking-wide { letter-spacing: 1px; }
.tracking-widest { letter-spacing: 2px; }
.gap-3 { gap: 12px; }

.hover-effect:hover {
    background: rgba(34, 211, 238, 0.1);
    border-color: #22d3ee;
    box-shadow: 0 0 10px rgba(34, 211, 238, 0.4);
}
</style>