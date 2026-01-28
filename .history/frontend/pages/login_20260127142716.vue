<template>
  <v-app>
    <v-main class="astra-wrapper">
      <div class="background-glow"></div>
      <div class="stars"></div>

      <v-container class="fill-height position-relative z-10" fluid>
        <v-row align="center" justify="center">
          <v-col cols="12" sm="8" md="6" lg="4" xl="3">
            
            <v-card class="astra-glass-card pa-8 rounded-xl" elevation="0">
              
              <div class="text-center mb-8">
                <div class="d-inline-flex align-center justify-center astra-logo-box pa-4 rounded-circle mb-4">
                  <v-icon icon="mdi-atom" color="white" size="40" class="spin-slow"></v-icon>
                </div>
                <h2 class="text-h4 font-weight-black text-white tracking-wide title-gradient">
                  VEC <span class="text-cyan-accent-3">SKILLS</span>
                </h2>
                <div class="text-caption text-purple-lighten-3 font-weight-bold letter-spacing-2 mt-1">
                  {{ isLogin ? 'SYSTEM ACCESS TERMINAL' : 'NEW OPERATOR REGISTRATION' }}
                </div>
              </div>

              <v-window v-model="step" class="overflow-visible">
                
                <v-window-item :value="1">
                  <v-form ref="loginForm" @submit.prevent="handleLogin">
                    <div class="astra-input-group mb-4">
                      <v-text-field 
                        v-model="loginData.email" 
                        prepend-inner-icon="mdi-email-outline" 
                        label="Identity (Email)"
                        variant="outlined" 
                        color="cyan-accent-3"
                        base-color="rgba(255,255,255,0.4)"
                        bg-color="rgba(0,0,0,0.2)"
                        class="astra-field"
                        rounded="lg"
                      ></v-text-field>
                    </div>

                    <div class="astra-input-group mb-6">
                      <v-text-field 
                        v-model="loginData.password" 
                        prepend-inner-icon="mdi-lock-outline" 
                        label="Passcode"
                        variant="outlined" 
                        :type="showPass ? 'text' : 'password'"
                        :append-inner-icon="showPass ? 'mdi-eye' : 'mdi-eye-off'"
                        @click:append-inner="showPass = !showPass" 
                        color="cyan-accent-3"
                        base-color="rgba(255,255,255,0.4)"
                        bg-color="rgba(0,0,0,0.2)"
                        class="astra-field"
                        rounded="lg"
                      ></v-text-field>
                    </div>

                    <v-btn 
                      block 
                      color="cyan-accent-3" 
                      size="large" 
                      class="rounded-lg font-weight-black text-black shadow-glow mb-6" 
                      height="56"
                      type="submit" 
                      :loading="loading"
                    >
                      INITIALIZE SESSION
                      <v-icon end>mdi-login-variant</v-icon>
                    </v-btn>

                    <div class="text-center">
                      <span class="text-caption text-grey">New personnel? </span>
                      <a href="#" class="text-decoration-none text-purple-accent-2 font-weight-bold text-caption link-hover" @click.prevent="step = 2">
                        REGISTER ACCESS
                      </a>
                    </div>
                  </v-form>
                </v-window-item>

                <v-window-item :value="2">
                  <v-form ref="registerForm" @submit.prevent="handleRegister">

                    <v-text-field v-model="regData.email" prepend-inner-icon="mdi-email-outline" label="Email Address"
                      variant="outlined" density="comfortable" class="astra-field mb-2" color="purple-accent-2" rounded="lg" base-color="rgba(255,255,255,0.4)"></v-text-field>

                    <v-text-field v-model="regData.password" prepend-inner-icon="mdi-lock-outline" label="Set Password"
                      variant="outlined" density="comfortable" type="password" class="astra-field mb-2" rounded="lg"
                      color="purple-accent-2" base-color="rgba(255,255,255,0.4)"></v-text-field>

                    <v-text-field v-model="regData.name_th" prepend-inner-icon="mdi-account-outline" label="Full Name (TH)"
                      variant="outlined" density="comfortable" class="astra-field mb-2" color="purple-accent-2" rounded="lg" base-color="rgba(255,255,255,0.4)"></v-text-field>

                    <v-select v-model="regData.department_id" :items="data_departments" item-title="name_th"
                      item-value="id" prepend-inner-icon="mdi-domain" label="Department" variant="outlined"
                      density="comfortable" class="astra-field mb-2" color="purple-accent-2" rounded="lg" :loading="loadingData" base-color="rgba(255,255,255,0.4)"></v-select>
                    
                    <v-select v-model="regData.org_group_id" :items="org_groups" item-title="name_th" item-value="id"
                      prepend-inner-icon="mdi-office-building-outline" label="Organization Group" variant="outlined" density="comfortable"
                      class="astra-field mb-6" color="purple-accent-2" rounded="lg" :loading="loadingData" base-color="rgba(255,255,255,0.4)"></v-select>

                    <v-btn block color="purple-accent-2" size="large" class="rounded-lg font-weight-black text-white shadow-glow-purple mb-6"
                      height="56" type="submit" :loading="loading">
                      CREATE OPERATOR
                      <v-icon end>mdi-account-plus</v-icon>
                    </v-btn>

                    <div class="text-center">
                      <span class="text-caption text-grey">Already registered? </span>
                      <a href="#" class="text-decoration-none text-cyan-accent-3 font-weight-bold text-caption link-hover"
                        @click.prevent="step = 1">
                        RETURN TO LOGIN
                      </a>
                    </div>
                  </v-form>
                </v-window-item>

              </v-window>
            </v-card>

            <v-snackbar v-model="snackbar.show" :color="snackbar.color" location="top" variant="tonal" class="mt-4 font-weight-bold border-neon">
              <div class="d-flex align-center">
                <v-icon :icon="snackbar.color === 'success' ? 'mdi-check-circle' : 'mdi-alert-circle'" class="mr-2"></v-icon>
                {{ snackbar.text }}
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
    showSnackbar('Unable to fetch organization data', 'error')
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
    showSnackbar('Access Granted. Welcome, Operator.', 'success')

    const role = authStore.user?.role
    setTimeout(async () => {
      if (role === 'admin') await router.push('/EvaluationPeriods')
      else if (role === 'evaluatee') await router.push('/EvidenceSubmission')
      else if (role === 'evaluator') await router.push('/evaluation_index')
      else await router.push('/')
    }, 800)
    
  } catch (error) {
    showSnackbar('Access Denied: ' + (error.response?.data?.message || error.message), 'error')
  } finally {
    loading.value = false
  }
}

const handleRegister = async () => {
  loading.value = true
  try {
    const payload = { ...regData }
    await axios.post('http://localhost:7000/api/users/create', payload)
    showSnackbar('Registration Complete. Please Login.', 'success')
    setTimeout(() => { step.value = 1 }, 1500)
  } catch (error) {
    showSnackbar('Registration Failed: ' + (error.response?.data?.message || error.message), 'error')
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
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap');

/* 🌌 Core Theme */
.astra-wrapper {
  background-color: #0a0a14;
  font-family: 'Plus Jakarta Sans', sans-serif;
  position: relative;
  overflow: hidden;
}

/* Background Effects */
.background-glow {
  position: absolute;
  width: 100%; height: 100%;
  top: 0; left: 0;
  background: radial-gradient(circle at 50% 50%, rgba(34, 211, 238, 0.1) 0%, transparent 70%);
  z-index: 0;
}

.stars {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background-image: 
    radial-gradient(white, rgba(255,255,255,.2) 2px, transparent 3px),
    radial-gradient(white, rgba(255,255,255,.15) 1px, transparent 2px);
  background-size: 550px 550px, 350px 350px;
  background-position: 0 0, 40px 60px;
  opacity: 0.2;
  z-index: 0;
}

.z-10 { z-index: 10; }

/* 🌌 Glass Card */
.astra-glass-card {
  background: rgba(15, 15, 25, 0.7) !important;
  backdrop-filter: blur(25px);
  border: 1px solid rgba(255, 255, 255, 0.08) !important;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
}

/* Logo */
.astra-logo-box {
  background: linear-gradient(135deg, rgba(34, 211, 238, 0.2), rgba(124, 58, 237, 0.2));
  border: 1px solid rgba(255, 255, 255, 0.1);
  box-shadow: 0 0 30px rgba(34, 211, 238, 0.2);
}

.title-gradient {
  background: linear-gradient(to right, #ffffff, #a5f3fc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* 🌌 Inputs (Customizing Vuetify) */
.astra-field :deep(.v-field) {
  border-radius: 12px;
  transition: all 0.3s ease;
}

.astra-field :deep(.v-field__outline__start),
.astra-field :deep(.v-field__outline__end),
.astra-field :deep(.v-field__outline__notch) {
  border-color: rgba(255, 255, 255, 0.15) !important;
}

.astra-field :deep(.v-field--focused .v-field__outline__start),
.astra-field :deep(.v-field--focused .v-field__outline__end),
.astra-field :deep(.v-field--focused .v-field__outline__notch) {
  border-color: #22d3ee !important;
  box-shadow: 0 0 10px rgba(34, 211, 238, 0.2);
}

.astra-field :deep(input) {
  color: white !important;
  font-weight: 500;
  letter-spacing: 0.5px;
}

.astra-field :deep(.v-label) {
  color: #94a3b8 !important;
  font-size: 0.9rem;
}

.astra-field :deep(.v-icon) {
  opacity: 0.8;
}

/* Buttons & Links */
.shadow-glow {
  box-shadow: 0 0 20px rgba(34, 211, 238, 0.4);
  transition: all 0.3s;
}
.shadow-glow:hover {
  box-shadow: 0 0 30px rgba(34, 211, 238, 0.6);
  transform: translateY(-2px);
}

.shadow-glow-purple {
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.4);
  transition: all 0.3s;
}
.shadow-glow-purple:hover {
  box-shadow: 0 0 30px rgba(124, 58, 237, 0.6);
  transform: translateY(-2px);
}

.link-hover {
  transition: color 0.2s;
  letter-spacing: 1px;
}
.link-hover:hover {
  text-decoration: underline;
  text-shadow: 0 0 8px currentColor;
}

/* Animation */
.spin-slow { animation: spin 10s linear infinite; }
@keyframes spin { 100% { transform: rotate(360deg); } }

.letter-spacing-2 { letter-spacing: 2px; }
.border-neon { border: 1px solid rgba(34, 211, 238, 0.3) !important; }
</style>