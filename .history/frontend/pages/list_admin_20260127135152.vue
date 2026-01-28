<template>
  <v-container fluid class="astra-wrapper pa-2 pa-sm-8 min-h-screen">
    <div class="background-glow"></div>

    <v-row justify="center" class="mb-6 relative">
      <v-col cols="12" lg="11" class="d-flex align-center justify-space-between flex-wrap ga-4">
        <div class="z-10">
          <h1 class="text-h4 font-weight-black text-white tracking-tighter title-gradient">
            User <span class="text-accent">Nexus</span>
          </h1>
          <p class="text-subtitle-2 text-purple-lighten-4 opacity-70">บัญชีผู้ใช้งานและศูนย์ควบคุมสิทธิ์เข้าถึงระบบ</p>
        </div>
        
        <v-btn
          color="purple-accent-3"
          size="large"
          variant="elevated"
          rounded="pill"
          @click="add"
          class="astra-add-btn px-8 text-none font-weight-black"
        >
          <v-icon start icon="mdi-account-plus-outline" class="me-2"></v-icon>
          CREATE NEW ACCOUNT
        </v-btn>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="11">
        <v-card elevation="0" rounded="xl" class="astra-glass-card overflow-hidden border-neon">
          <v-data-table
            :headers="headers"
            :items="users"
            :loading="loading"
            class="astra-table"
            hover
          >
            <template v-slot:item.email="{ item }">
              <div class="mobile-cell" data-label="USER">
                <div class="d-flex align-center py-2">
                  <v-avatar size="32" color="purple-darken-4" class="me-3 border-thin">
                    <v-icon size="18" color="purple-accent-1">mdi-account-circle</v-icon>
                  </v-avatar>
                  <span class="text-body-1 font-weight-bold text-white">{{ item.email }}</span>
                </div>
              </div>
            </template>

            <template v-slot:item.name_th="{ item }">
              <div class="mobile-cell" data-label="NAME">
                <span class="text-body-2 text-purple-lighten-4 font-weight-medium">{{ item.name_th || '—' }}</span>
              </div>
            </template>

            <template v-slot:item.role="{ item }">
              <div class="mobile-cell" data-label="ROLE">
                <v-chip 
                  size="small" 
                  :color="getRoleColor(item.role)" 
                  variant="flat" 
                  class="font-weight-black astra-role-chip"
                >
                  <v-icon start size="14" :icon="getRoleIcon(item.role)"></v-icon>
                  {{ item.role.toUpperCase() }}
                </v-chip>
              </div>
            </template>

            <template v-slot:item.status="{ item }">
              <div class="mobile-cell" data-label="STATUS">
                <div class="d-flex align-center">
                  <div :class="['status-dot', item.status === 'active' ? 'bg-success' : 'bg-error']"></div>
                  <span :class="['text-caption font-weight-black text-uppercase', item.status === 'active' ? 'text-success' : 'text-error']">
                    {{ item.status }}
                  </span>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="mobile-cell justify-end ga-3" data-label="COMMANDS">
                <v-btn
                  icon="mdi-pencil-circle"
                  size="40"
                  color="cyan-accent-2"
                  variant="text"
                  class="action-hover-glow"
                  @click="edit(item)"
                ></v-btn>
                <v-btn
                  icon="mdi-delete-circle"
                  size="40"
                  color="pink-accent-2"
                  variant="text"
                  class="action-hover-glow"
                  @click="remove(item.id)"
                ></v-btn>
              </div>
            </template>

            <template v-slot:no-data>
              <div class="pa-16 text-center">
                <v-icon size="80" color="purple-darken-3" class="mb-4">mdi-database-off</v-icon>
                <h3 class="text-h6 text-purple-lighten-3 opacity-50 font-weight-light">NO DATA VAULT FOUND</h3>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" fullscreen transition="dialog-bottom-transition" persistent>
      <v-card class="astra-dialog-bg">
        <v-toolbar color="purple-darken-4" flat class="px-4">
          <v-btn icon="mdi-chevron-left" color="white" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-white tracking-widest">
            {{ isEditing ? 'PROTOCOL: UPDATE_USER' : 'PROTOCOL: NEW_USER' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn 
            variant="elevated" 
            color="purple-accent-3" 
            rounded="pill" 
            class="px-8 font-weight-black text-white" 
            @click="save"
          >
            EXECUTE SAVE
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-12 overflow-y-auto">
          <v-row justify="center">
            <v-col cols="12" md="10" lg="8">
              <v-form @submit.prevent="save">
                
                <v-row>
                  <v-col cols="12" md="6">
                    <v-card elevation="0" rounded="xl" class="pa-8 astra-glass-card h-100 mb-4">
                      <div class="astra-label mb-6"><v-icon class="me-2">mdi-key-variant</v-icon>ACCESS CREDENTIALS</div>
                      <v-text-field
                        v-model="formModel.email"
                        label="Primary Email"
                        variant="filled"
                        rounded="t-lg"
                        class="astra-field mb-4"
                        prepend-inner-icon="mdi-email-fast-outline"
                      ></v-text-field>
                      <v-text-field
                        v-model="formModel.password_hash"
                        label="Security Cipher (Password)"
                        :type="visible ? 'text' : 'password'"
                        variant="filled"
                        rounded="t-lg"
                        class="astra-field"
                        prepend-inner-icon="mdi-shield-lock-outline"
                        :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
                        @click:append-inner="visible = !visible"
                        :hint="isEditing ? 'Encryption: Leave blank to retain current' : ''"
                        persistent-hint
                      ></v-text-field>
                    </v-card>
                  </v-col>

                  <v-col cols="12" md="6">
                    <v-card elevation="0" rounded="xl" class="pa-8 astra-glass-card h-100 mb-4">
                      <div class="astra-label mb-6"><v-icon class="me-2">mdi-account-details</v-icon>USER IDENTITY</div>
                      <v-text-field
                        v-model="formModel.name_th"
                        label="Full Identity (Thai)"
                        variant="filled"
                        rounded="t-lg"
                        class="astra-field"
                        prepend-inner-icon="mdi-badge-account-horizontal-outline"
                      ></v-text-field>
                    </v-card>
                  </v-col>

                  <v-col cols="12">
                    <v-card elevation="0" rounded="xl" class="pa-8 astra-glass-card">
                      <div class="astra-label mb-6"><v-icon class="me-2">mdi-shield-crown-outline</v-icon>AUTHORIZATION & DEPARTMENT</div>
                      <v-row>
                        <v-col cols="12" sm="4">
                          <v-select
                            v-model="formModel.role"
                            :items="['admin', 'evaluatee', 'evaluator']"
                            label="Level"
                            variant="filled"
                            rounded="t-lg"
                            class="astra-field"
                          ></v-select>
                        </v-col>
                        <v-col cols="12" sm="4">
                          <v-select
                            v-model="formModel.status"
                            :items="['active', 'disabled']"
                            label="Lifecycle"
                            variant="filled"
                            rounded="t-lg"
                            class="astra-field"
                          ></v-select>
                        </v-col>
                        <v-col cols="12" sm="4">
                          <v-select
                            v-model="formModel.department_id"
                            :items="departmentList"
                            item-title="name_th"
                            item-value="id"
                            label="Division"
                            variant="filled"
                            rounded="t-lg"
                            class="astra-field"
                            clearable
                          ></v-select>
                        </v-col>
                      </v-row>
                    </v-card>
                  </v-col>
                </v-row>

              </v-form>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
/* --- LOGIC ยังคงเดิม 100% ตามต้นฉบับ --- */
import { onMounted, ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

const router = useRouter()
const users = ref([])
const loading = ref(false)
const dialog = ref(false)
const visible = ref(false)
const departmentList = ref([])

const headers = [
  { title: 'IDENTITY_USER', key: 'email' },
  { title: 'FULL_NAME', key: 'name_th' },
  { title: 'LEVEL_AUTH', key: 'role', align: 'center' },
  { title: 'STATUS', key: 'status', align: 'center' },
  { title: 'COMMANDS', key: 'actions', align: 'end', sortable: false },
]

const formModel = ref({
  id: null, email: '', name_th: '', password_hash: '',
  status: 'active', role: 'evaluatee', department_id: null
})

const isEditing = computed(() => !!formModel.value.id)

const getRoleIcon = (role) => {
  if (role === 'admin') return 'mdi-shield-check'
  if (role === 'evaluator') return 'mdi-account-star'
  return 'mdi-account'
}

const getRoleColor = (role) => {
  if (role === 'admin') return 'deep-purple-accent-3'
  if (role === 'evaluator') return 'teal-accent-4'
  return 'blue-grey-lighten-1'
}

const fetchData = async () => {
  loading.value = true
  try {
    const token = localStorage.getItem('token')
    const { data } = await axios.get("http://localhost:7000/api/admin/users", {
      headers: { Authorization: `Bearer ${token}` },
    })
    users.value = data
  } catch (e) {
    console.error(e)
  } finally {
    loading.value = false
  }
}

const fetchMasterData = async () => {
  try {
    const token = localStorage.getItem('token')
    const res = await axios.get("http://localhost:7000/api/admin/departments", { 
      headers: { Authorization: `Bearer ${token}` } 
    })
    departmentList.value = res.data
  } catch (e) {}
}

const add = () => {
  formModel.value = { id: null, email: '', name_th: '', password_hash: '', status: 'active', role: 'evaluatee', department_id: null }
  dialog.value = true
}

const edit = (item) => {
  formModel.value = { ...item, password_hash: '' }
  dialog.value = true
}

const save = async () => {
  try {
    const token = localStorage.getItem('token')
    const headers = { Authorization: `Bearer ${token}` }
    const url = "http://localhost:7000/api/admin/users"
    
    if (isEditing.value) {
      await axios.put(`${url}/${formModel.value.id}`, formModel.value, { headers })
    } else {
      await axios.post(url, formModel.value, { headers })
    }
    dialog.value = false
    fetchData()
  } catch (e) {
    alert('Error saving data')
  }
}

const remove = async (id) => {
  if (!confirm("ลบผู้ใช้งานนี้หรือไม่?")) return
  try {
    const token = localStorage.getItem('token')
    await axios.delete(`http://localhost:7000/api/admin/users/${id}`, {
      headers: { Authorization: `Bearer ${token}` }
    })
    fetchData()
  } catch (e) {}
}

onMounted(() => {
  fetchData()
  fetchMasterData()
})
</script>

<style scoped>
/* 🌌 1. Astra Theme Core */
.astra-wrapper {
  background-color: #0a0a14;
  background-image: 
    radial-gradient(at 0% 0%, rgba(76, 29, 149, 0.25) 0, transparent 50%),
    radial-gradient(at 100% 100%, rgba(190, 24, 93, 0.15) 0, transparent 50%);
  position: relative;
}

.background-glow {
  position: absolute;
  inset: 0;
  background: url("https://www.transparenttextures.com/patterns/stardust.pattern");
  opacity: 0.1;
  pointer-events: none;
}

.title-gradient {
  background: linear-gradient(to right, #fff, #c4b5fd);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* 🌌 2. Table & Card Styling */
.astra-glass-card {
  background: rgba(20, 20, 35, 0.8) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(139, 92, 246, 0.3) !important;
}

.astra-table {
  background: transparent !important;
  color: #fff !important;
}

.astra-table :deep(thead th) {
  background: rgba(139, 92, 246, 0.1) !important;
  color: #a78bfa !important;
  font-weight: 800 !important;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  border-bottom: 1px solid rgba(139, 92, 246, 0.4) !important;
}

.astra-table :deep(tbody tr:hover) {
  background: rgba(139, 92, 246, 0.1) !important;
}

/* 🌌 3. Chips & Status */
.astra-role-chip {
  text-shadow: 0 0 10px rgba(255,255,255,0.2);
  box-shadow: 0 0 15px currentColor;
}

.status-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  margin-right: 10px;
  box-shadow: 0 0 10px currentColor;
}

/* 🌌 4. Interactive Buttons */
.astra-add-btn {
  background: linear-gradient(45deg, #7c3aed, #db2777) !important;
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.5) !important;
  animation: astra-pulse 3s infinite;
}

@keyframes astra-pulse {
  0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(124, 58, 237, 0.7); }
  70% { transform: scale(1.02); box-shadow: 0 0 0 15px rgba(124, 58, 237, 0); }
  100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(124, 58, 237, 0); }
}

.action-hover-glow:hover {
  transform: scale(1.2);
  filter: drop-shadow(0 0 8px currentColor);
}

/* 🌌 5. Dialog & Form */
.astra-dialog-bg {
  background: #0f172a !important;
}

.astra-label {
  font-size: 0.7rem;
  font-weight: 800;
  color: #a78bfa;
  letter-spacing: 2px;
}

.astra-field :deep(.v-field) {
  background: rgba(255,255,255,0.03) !important;
  color: white !important;
}

.astra-field :deep(label) { color: #94a3b8 !important; }

/* 🌌 6. Responsive Mobile Design (640px) */
@media (max-width: 640px) {
  .astra-table :deep(thead) { display: none; }
  .astra-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 24px !important;
    margin: 12px;
    background: rgba(255,255,255,0.03) !important;
    border-radius: 24px !important;
    border: 1px solid rgba(139, 92, 246, 0.2) !important;
    height: auto !important;
  }

  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    width: 100%;
  }

  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.6rem;
    font-weight: 900;
    color: #6366f1;
    text-transform: uppercase;
    letter-spacing: 1px;
  }

  .astra-table :deep(td) {
    padding: 0 !important;
    border: none !important;
    height: auto !important;
  }
}
</style>