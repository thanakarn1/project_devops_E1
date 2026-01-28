<template>
  <v-app>
    <v-main class="sci-fi-wrapper">
      <div class="nebula-bg"></div>
      <div class="stars-overlay"></div>
      <div class="grid-overlay"></div>

      <v-container class="fill-height position-relative z-10" fluid>
        <v-row align="center" justify="center">
          <v-col cols="12" sm="10" md="7" lg="5" xl="4">
            
            <div class="holo-frame-container pa-1">
              <div class="corner-accent top-left"></div>
              <div class="corner-accent top-right"></div>
              <div class="corner-accent bottom-left"></div>
              <div class="corner-accent bottom-right"></div>

              <v-card class="holo-card pa-8 pa-md-10" elevation="0">
                
                <div class="text-center mb-10 position-relative">
                  <div class="logo-glow-container mx-auto mb-4">
                    <v-icon icon="mdi-atom" color="cyan-accent-2" size="48" class="spin-atom"></v-icon>
                  </div>
                  <h1 class="text-h4 font-weight-black text-white tracking-widest text-uppercase glitch-text">
                    VEC <span class="text-cyan-accent-2">SKILLS</span>
                  </h1>
                  <div class="text-caption text-cyan-lighten-3 font-weight-medium ls-3 mt-2 text-uppercase">
                    {{ isLogin ? 'System Access Terminal' : 'New Operator Registration' }}
                  </div>
                  <v-divider class="mt-4 border-cyan opacity-50"></v-divider>
                </div>

                <v-window v-model="step" class="overflow-visible">
                  
                  <v-window-item :value="1">
                    <v-form ref="loginForm" @submit.prevent="handleLogin">
                      
                      <div class="input-label mb-1 text-cyan-accent-1">Identity (Email)</div>
                      <v-text-field 
                        v-model="loginData.email" 
                        prepend-inner-icon="mdi-email-outline" 
                        variant="outlined" 
                        color="cyan-accent-2"
                        class="tech-input mb-4"
                        rounded="0"
                        hide-details="auto"
                      ></v-text-field>

                      <div class="input-label mb-1 text-cyan-accent-1">Passcode</div>
                      <v-text-field 
                        v-model="loginData.password" 
                        prepend-inner-icon="mdi-lock-outline" 
                        variant="outlined" 
                        :type="showPass ? 'text' : 'password'"
                        :append-inner-icon="showPass ? 'mdi-eye' : 'mdi-eye-off'"
                        @click:append-inner="showPass = !showPass" 
                        color="cyan-accent-2"
                        class="tech-input mb-8"
                        rounded="0"
                        hide-details="auto"
                      ></v-text-field>

                      <v-btn 
                        block 
                        color="cyan-accent-3" 
                        size="x-large" 
                        class="tech-btn mb-6 text-black font-weight-black" 
                        height="60"
                        type="submit" 
                        :loading="loading"
                      >
                        INITIALIZE SESSION
                        <v-icon end class="ml-2">mdi-login-variant</v-icon>
                      </v-btn>

                      <div class="text-center">
                        <a href="#" class="text-decoration-none text-cyan-lighten-4 text-caption ls-1 hover-glow" @click.prevent="step = 2">
                          [ NEW PERSONNEL? REGISTER ACCESS ]
                        </a>
                      </div>
                    </v-form>
                  </v-window-item>

                  <v-window-item :value="2">
                    <v-form ref="registerForm" @submit.prevent="handleRegister">

                      <v-row dense>
                        <v-col cols="12">
                          <div class="input-label mb-1 text-cyan-accent-1">Email Address</div>
                          <v-text-field v-model="regData.email" prepend-inner-icon="mdi-email-outline"
                            variant="outlined" density="comfortable" class="tech-input mb-2" color="purple-accent-2" rounded="0"></v-text-field>
                        </v-col>
                        
                        <v-col cols="12">
                          <div class="input-label mb-1 text-cyan-accent-1">Password</div>
                          <v-text-field v-model="regData.password" prepend-inner-icon="mdi-lock-outline"
                            variant="outlined" density="comfortable" type="password" class="tech-input mb-2" rounded="0"
                            color="purple-accent-2"></v-text-field>
                        </v-col>

                        <v-col cols="12">
                          <div class="input-label mb-1 text-cyan-accent-1">Full Name (TH)</div>
                          <v-text-field v-model="regData.name_th" prepend-inner-icon="mdi-account-outline"
                            variant="outlined" density="comfortable" class="tech-input mb-2" color="purple-accent-2" rounded="0"></v-text-field>
                        </v-col>

                        <v-col cols="12" md="6">
                          <div class="input-label mb-1 text-cyan-accent-1">Department</div>
                          <v-select v-model="regData.department_id" :items="data_departments" item-title="name_th"
                            item-value="id" variant="outlined" density="comfortable" class="tech-input mb-2" 
                            color="purple-accent-2" rounded="0" :loading="loadingData"></v-select>
                        </v-col>

                        <v-col cols="12" md="6">
                          <div class="input-label mb-1 text-cyan-accent-1">Org Group</div>
                          <v-select v-model="regData.org_group_id" :items="org_groups" item-title="name_th" item-value="id"
                            variant="outlined" density="comfortable" class="tech-input mb-2" color="purple-accent-2" 
                            rounded="0" :loading="loadingData"></v-select>
                        </v-col>
                      </v-row>

                      <v-btn block color="purple-accent-2" size="x-large" class="tech-btn-purple mt-4 mb-6 text-white font-weight-black"
                        height="60" type="submit" :loading="loading">
                        CREATE OPERATOR
                        <v-icon end class="ml-2">mdi-account-plus</v-icon>
                      </v-btn>

                      <div class="text-center">
                        <a href="#" class="text-decoration-none text-cyan-lighten-4 text-caption ls-1 hover-glow"
                          @click.prevent="step = 1">
                          [ RETURN TO TERMINAL ]
                        </a>
                      </div>
                    </v-form>
                  </v-window-item>

                </v-window>
              </v-card>
            </div>

            <div class="text-center mt-4 text-caption text-grey-darken-1 font-weight-bold ls-2">
              SYSTEM STATUS: <span class="text-green-accent-3 blink">ONLINE</span> | VEC-OS v1.2
            </div>

            <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top" variant="outlined" class="tech-snackbar">
              <div class="d-flex align-center font-weight-bold">
                <v-icon :icon="snackbar.color === 'red-accent-2' ? 'mdi-alert-octagon' : 'mdi-check-circle'" class="mr-3"></v-icon>
                <span class="text-uppercase tracking-wider">{{ snackbar.text }}</span>
              </div>
            </v-snackbar>

          </v-col>
        </v-row>
      </v-container>
    </v-main>
  </v-app>
</template>

<script setup>
import { ref, computed, reactive, onMounted } from 'vue'
import axios from 'axios'
import { useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'

definePageMeta({
  layout: false
})

// --- State Variables ---
const step = ref(1)
const showPass = ref(false)
const loading = ref(false)
const loadingData = ref(false)
const isLogin = computed(() => step.value === 1)
const authStore = useAuthStore()
const router = useRouter()

const data_departments = ref([])
const org_groups = ref([])

const loginData = reactive({ email: '', password: '' })
const regData = reactive({ email: '', password: '', name_th: '', department_id: null, org_group_id: null })
const snackbar = reactive({ show: false, text: '', color: 'success' })

// --- Functions ---
const fetchDropdownData = async () => {
  loadingData.value = true
  try {
    const [deptRes, orgRes] = await Promise.all([
      axios.get('http://localhost:7000/api/users/departments_show_all'),
      axios.get('http://localhost:7000/api/users/org_groups_show_all')
    ])
    data_departments.value = deptRes.data.data_departments
    org_groups.value = orgRes.data.data_org_groups
  } catch (error) {
    showSnackbar('SYSTEM ERROR: DATA FETCH FAILED', 'error')
  } finally {
    loadingData.value = false
  }
}

onMounted(() => {
  fetchDropdownData()
})

const handleLogin = async () => {
  loading.value = true
  try {
    const response = await axios.post('http://localhost:7000/api/auth/login', {
      email: loginData.email,
      password: loginData.password
    })

    authStore.setAuth(response.data.token, response.data.user)
    showSnackbar('ACCESS GRANTED. INITIALIZING...', 'success')

    const role = authStore.user?.role
    setTimeout(async () => {
      if (role === 'admin') await router.push('/EvaluationPeriods')
      else if (role === 'evaluatee') await router.push('/EvidenceSubmission')
      else if (role === 'evaluator') await router.push('/evaluation_index')
      else await router.push('/')
    }, 1000)
    
  } catch (error) {
    showSnackbar('ACCESS DENIED: ' + (error.response?.data?.message || error.message), 'error')
  } finally {
    loading.value = false
  }
}

const handleRegister = async () => {
  loading.value = true
  try {
    const payload = { ...regData }
    await axios.post('http://localhost:7000/api/users/create', payload)
    showSnackbar('OPERATOR CREATED. AWAITING LOGIN.', 'success')
    setTimeout(() => { step.value = 1 }, 1500)
  } catch (error) {
    showSnackbar('REGISTRATION ERROR: ' + (error.response?.data?.message || error.message), 'error')
  } finally {
    loading.value = false
  }
}

const showSnackbar = (text, color) => {
  snackbar.text = text
  snackbar.color = color === 'error' ? 'red-accent-2' : 'green-accent-3'
  snackbar.show = true
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Rajdhani:wght@400;500;600;700&display=swap');

/* 🌌 Core Theme Setup */
.sci-fi-wrapper {
  background-color: #050510;
  font-family: 'Rajdhani', sans-serif; /* Tech font */
  position: relative;
  overflow: hidden;
  color: white;
}

/* 🌌 Backgrounds */
.nebula-bg {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: 
    radial-gradient(circle at 10% 20%, rgba(34, 211, 238, 0.15) 0%, transparent 40%),
    radial-gradient(circle at 90% 80%, rgba(124, 58, 237, 0.1) 0%, transparent 40%);
  filter: blur(40px);
  z-index: 1;
}

.grid-overlay {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background-image: 
    linear-gradient(rgba(34, 211, 238, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(34, 211, 238, 0.03) 1px, transparent 1px);
  background-size: 40px 40px;
  z-index: 2;
}

.stars-overlay {
  /* Stars CSS from before */
  position: absolute; width: 100%; height: 100%;
  background-image: radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 3px);
  background-size: 550px 550px; opacity: 0.3; z-index: 1;
}

.z-10 { z-index: 10; }

/* 🪐 Holographic Frame & Card */
.holo-frame-container {
  position: relative;
  border: 1px solid rgba(34, 211, 238, 0.3); /* Subtle outer border */
  box-shadow: 0 0 50px rgba(34, 211, 238, 0.1);
  border-radius: 4px;
}

.holo-card {
  background: rgba(10, 15, 25, 0.85) !important;
  backdrop-filter: blur(15px);
  border: 1px solid rgba(34, 211, 238, 0.5); /* Main neon border */
  box-shadow: inset 0 0 40px rgba(34, 211, 238, 0.05);
  clip-path: polygon(
    0% 0%, 
    100% 0%, 
    100% calc(100% - 20px), 
    calc(100% - 20px) 100%, 
    0% 100%
  ); /* Chamfered bottom-right corner */
}

/* Corner Accents */
.corner-accent {
  position: absolute;
  width: 20px; height: 20px;
  border-color: #22d3ee;
  border-style: solid;
  z-index: 2;
  transition: all 0.3s ease;
}

.top-left { top: -2px; left: -2px; border-width: 2px 0 0 2px; }
.top-right { top: -2px; right: -2px; border-width: 2px 2px 0 0; }
.bottom-left { bottom: -2px; left: -2px; border-width: 0 0 2px 2px; }
.bottom-right { bottom: -2px; right: -2px; border-width: 0 2px 2px 0; }

.holo-frame-container:hover .corner-accent {
  width: 30px; height: 30px;
  box-shadow: 0 0 10px #22d3ee;
}

/* 🌀 Logo & Text */
.logo-glow-container {
  width: 80px; height: 80px;
  border-radius: 50%;
  border: 2px solid rgba(34, 211, 238, 0.3);
  display: flex; align-items: center; justify-content: center;
  background: radial-gradient(circle, rgba(34, 211, 238, 0.1) 0%, transparent 70%);
  box-shadow: 0 0 20px rgba(34, 211, 238, 0.2);
}

.spin-atom { animation: spin 8s linear infinite; }
@keyframes spin { 100% { transform: rotate(360deg); } }

.ls-3 { letter-spacing: 3px; }
.ls-2 { letter-spacing: 2px; }
.ls-1 { letter-spacing: 1px; }

/* ⌨️ Inputs (Tech Style) */
.input-label {
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.tech-input :deep(.v-field) {
  background: rgba(0, 0, 0, 0.3) !important;
  border: 1px solid rgba(34, 211, 238, 0.2);
  transition: all 0.3s;
}

.tech-input :deep(.v-field__outline) { display: none; } /* Remove default Vuetify outline */

.tech-input :deep(input) {
  color: #fff !important;
  font-family: 'Rajdhani', sans-serif;
  font-size: 1.1rem;
  letter-spacing: 1px;
}

.tech-input :deep(.v-field--focused) {
  background: rgba(34, 211, 238, 0.05) !important;
  border-color: #22d3ee;
  box-shadow: 0 0 15px rgba(34, 211, 238, 0.2);
}

.tech-input :deep(.v-icon) { color: #22d3ee; opacity: 0.7; }

/* 🖱 Buttons */
.tech-btn {
  border: 1px solid #22d3ee;
  box-shadow: 0 0 20px rgba(34, 211, 238, 0.3);
  letter-spacing: 2px;
  clip-path: polygon(10px 0, 100% 0, 100% calc(100% - 10px), calc(100% - 10px) 100%, 0 100%, 0 10px);
  transition: all 0.3s;
}

.tech-btn:hover {
  background: #22d3ee !important;
  color: black !important;
  box-shadow: 0 0 40px rgba(34, 211, 238, 0.6);
  transform: translateY(-2px);
}

.tech-btn-purple {
  background: linear-gradient(45deg, #7c3aed, #a855f7);
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.3);
  letter-spacing: 2px;
  clip-path: polygon(10px 0, 100% 0, 100% calc(100% - 10px), calc(100% - 10px) 100%, 0 100%, 0 10px);
}

.hover-glow:hover {
  text-shadow: 0 0 8px currentColor;
  color: white !important;
}

/* 🚦 Footer Status */
.blink { animation: blinker 2s linear infinite; }
@keyframes blinker { 50% { opacity: 0.3; } }

/* 🔔 Snackbar */
.tech-snackbar :deep(.v-snackbar__content) {
  background: rgba(10, 20, 30, 0.95) !important;
  border: 1px solid currentColor;
  font-family: 'Rajdhani', sans-serif;
  backdrop-filter: blur(10px);
}
</style>