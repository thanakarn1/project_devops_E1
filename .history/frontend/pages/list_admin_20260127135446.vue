<template>
  <v-container fluid class="astra-wrapper pa-4 pa-sm-8 min-h-screen">
    <div class="background-glow"></div>

    <v-row justify="center" class="mb-6 relative">
      <v-col cols="12" lg="11" class="d-flex align-center justify-space-between flex-wrap ga-4">
        <div class="z-10 header-text-box">
          <h1 class="text-h4 font-weight-black text-white tracking-tighter title-gradient">
            User <span class="text-accent">Nexus</span>
          </h1>
          <p class="text-subtitle-2 text-purple-lighten-4 opacity-70">Control Center & Identity Management</p>
        </div>
        
        <v-btn
          color="purple-accent-3"
          height="54"
          variant="elevated"
          rounded="pill"
          @click="add"
          class="astra-add-btn px-8 text-none font-weight-black"
        >
          <v-icon start icon="mdi-account-plus" class="me-2"></v-icon>
          ADD NEW USER
        </v-btn>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="11">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-neon overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="users"
            :loading="loading"
            class="astra-table"
            hover
          >
            <template v-slot:item.email="{ item }">
              <div class="mobile-cell" data-label="USER IDENTITY">
                <div class="d-flex align-center">
                  <v-avatar size="36" color="purple-darken-4" class="me-3 border-thin neon-shadow-sm">
                    <v-icon size="20" color="purple-accent-1">mdi-shield-account</v-icon>
                  </v-avatar>
                  <span class="text-body-1 font-weight-bold text-white">{{ item.email }}</span>
                </div>
              </div>
            </template>

            <template v-slot:item.name_th="{ item }">
              <div class="mobile-cell" data-label="FULL NAME">
                <span class="text-body-2 text-purple-lighten-4 font-weight-medium">{{ item.name_th || '—' }}</span>
              </div>
            </template>

            <template v-slot:item.role="{ item }">
              <div class="mobile-cell" data-label="AUTHORIZATION">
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
              <div class="mobile-cell" data-label="ACCOUNT STATUS">
                <div class="d-flex align-center">
                  <div :class="['status-glow-dot', item.status === 'active' ? 'bg-success' : 'bg-error']"></div>
                  <span :class="['text-caption font-weight-black text-uppercase', item.status === 'active' ? 'text-success' : 'text-error']">
                    {{ item.status }}
                  </span>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="mobile-cell justify-end ga-3" data-label="COMMANDS">
                <v-btn
                  icon="mdi-pencil-box-outline"
                  size="40"
                  color="cyan-accent-2"
                  variant="text"
                  class="action-btn"
                  @click="edit(item)"
                ></v-btn>
                <v-btn
                  icon="mdi-delete-empty-outline"
                  size="40"
                  color="pink-accent-2"
                  variant="text"
                  class="action-btn"
                  @click="remove(item.id)"
                ></v-btn>
              </div>
            </template>

            <template v-slot:no-data>
              <div class="pa-16 text-center">
                <v-icon size="100" color="purple-darken-3" class="mb-4 opacity-30">mdi-database-search</v-icon>
                <h3 class="text-h6 text-purple-lighten-4 opacity-50">NO RECORDS DETECTED</h3>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" fullscreen transition="dialog-bottom-transition" persistent>
      <v-card class="astra-dialog-bg">
        <v-toolbar color="purple-darken-4" flat class="px-2 px-sm-6 border-b-thin">
          <v-btn icon="mdi-close" color="white" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-white text-uppercase tracking-widest">
            {{ isEditing ? 'Update Profile' : 'New Identity' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn 
            variant="elevated" 
            color="purple-accent-3" 
            rounded="pill" 
            class="px-4 px-sm-10 font-weight-black text-white" 
            @click="save"
          >
            COMMIT
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-10">
          <v-row justify="center">
            <v-col cols="12" md="10" lg="8">
              <v-form @submit.prevent="save">
                
                <div class="astra-label mb-6"><v-icon class="me-2">mdi-shield-key</v-icon>Credential Security</div>
                <v-card elevation="0" rounded="xl" class="pa-6 astra-glass-card mb-8">
                  <v-text-field
                    v-model="formModel.email"
                    label="Access Email"
                    variant="outlined"
                    rounded="lg"
                    class="astra-field mb-4"
                    prepend-inner-icon="mdi-at"
                    color="purple-accent-2"
                  ></v-text-field>
                  <v-text-field
                    v-model="formModel.password_hash"
                    label="Access Password"
                    :type="visible ? 'text' : 'password'"
                    variant="outlined"
                    rounded="lg"
                    class="astra-field"
                    prepend-inner-icon="mdi-lock-open-outline"
                    :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
                    @click:append-inner="visible = !visible"
                    :hint="isEditing ? 'Encryption active: Blank to keep current' : ''"
                    persistent-hint
                    color="purple-accent-2"
                  ></v-text-field>
                </v-card>

                <div class="astra-label mb-6"><v-icon class="me-2">mdi-account-circle</v-icon>Personal Metadata</div>
                <v-card elevation="0" rounded="xl" class="pa-6 astra-glass-card mb-8">
                  <v-text-field
                    v-model="formModel.name_th"
                    label="Full Name (Thai)"
                    variant="outlined"
                    rounded="lg"
                    class="astra-field"
                    prepend-inner-icon="mdi-account-box-outline"
                    color="purple-accent-2"
                  ></v-text-field>
                </v-card>

                <div class="astra-label mb-6"><v-icon class="me-2">mdi-tune-vertical</v-icon>System Authorization</div>
                <v-card elevation="0" rounded="xl" class="pa-6 astra-glass-card">
                  <v-row>
                    <v-col cols="12" sm="6">
                      <v-select
                        v-model="formModel.role"
                        :items="['admin', 'evaluatee', 'evaluator']"
                        label="Account Level"
                        variant="outlined"
                        rounded="lg"
                        class="astra-field"
                        color="purple-accent-2"
                      ></v-select>
                    </v-col>
                    <v-col cols="12" sm="6">
                      <v-select
                        v-model="formModel.status"
                        :items="['active', 'disabled']"
                        label="Current Status"
                        variant="outlined"
                        rounded="lg"
                        class="astra-field"
                        color="purple-accent-2"
                      ></v-select>
                    </v-col>
                    <v-col cols="12">
                      <v-select
                        v-model="formModel.department_id"
                        :items="departmentList"
                        item-title="name_th"
                        item-value="id"
                        label="Assigned Division"
                        variant="outlined"
                        rounded="lg"
                        class="astra-field"
                        color="purple-accent-2"
                        clearable
                      ></v-select>
                    </v-col>
                  </v-row>
                </v-card>

              </v-form>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
/* --- LOGIC: คงเดิมตาม API และความต้องการของคุณ --- */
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
  { title: 'IDENT_USER', key: 'email', sortable: true },
  { title: 'FULL_NAME', key: 'name_th', sortable: true },
  { title: 'AUTH_ROLE', key: 'role', align: 'center' },
  { title: 'STATUS', key: 'status', align: 'center' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false },
]

const formModel = ref({
  id: null, email: '', name_th: '', password_hash: '',
  status: 'active', role: 'evaluatee', department_id: null
})

const isEditing = computed(() => !!formModel.value.id)

const getRoleIcon = (role) => {
  if (role === 'admin') return 'mdi-shield-crown'
  if (role === 'evaluator') return 'mdi-account-star'
  return 'mdi-account'
}

const getRoleColor = (role) => {
  if (role === 'admin') return 'deep-purple-accent-3'
  if (role === 'evaluator') return 'cyan-darken-1'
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
  } catch (e) { console.error(e) } 
  finally { loading.value = false }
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
  } catch (e) { alert('Operation Failed') }
}

const remove = async (id) => {
  if (!confirm("DELETE THIS USER FROM SYSTEM?")) return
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
/* 🌌 1. Core Astra Styles */
.astra-wrapper {
  background-color: #05050a;
  background-image: 
    radial-gradient(at 0% 0%, rgba(124, 58, 237, 0.2) 0, transparent 50%),
    radial-gradient(at 100% 100%, rgba(219, 39, 119, 0.1) 0, transparent 50%);
  position: relative;
  overflow-x: hidden;
}

.background-glow {
  position: absolute;
  inset: 0;
  background: url("https://www.transparenttextures.com/patterns/carbon-fibre.pattern");
  opacity: 0.15;
  pointer-events: none;
}

.title-gradient {
  background: linear-gradient(to right, #ffffff, #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* 🌌 2. Advanced Responsive Table (Optimized for 640px) */
.astra-glass-card {
  background: rgba(15, 15, 25, 0.8) !important;
  backdrop-filter: blur(25px);
  border: 1px solid rgba(139, 92, 246, 0.2) !important;
  box-shadow: 0 25px 50px -12px rgba(0,0,0,0.7) !important;
}

.astra-table {
  background: transparent !important;
  color: #f1f5f9 !important;
}

.astra-table :deep(thead th) {
  background: rgba(139, 92, 246, 0.05) !important;
  color: #c4b5fd !important;
  font-weight: 800 !important;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  border-bottom: 2px solid rgba(139, 92, 246, 0.3) !important;
}

.status-glow-dot {
  width: 10px;
  height: 10px;
  border-radius: 50%;
  margin-right: 12px;
  box-shadow: 0 0 10px currentColor;
}

/* 🌌 3. Animation & Buttons */
.astra-add-btn {
  background: linear-gradient(45deg, #7c3aed, #db2777) !important;
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.5) !important;
  transition: all 0.3s ease;
}

.astra-add-btn:hover {
  transform: translateY(-3px) scale(1.03);
  box-shadow: 0 0 35px rgba(124, 58, 237, 0.8) !important;
}

.action-btn { transition: 0.2s ease; }
.action-btn:hover { transform: scale(1.25); filter: drop-shadow(0 0 8px currentColor); }

/* 🌌 4. Responsive Media Queries ($640px or less) */
@media (max-width: 640px) {
  .astra-table :deep(thead) { display: none; }
  
  .astra-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 24px !important;
    margin: 16px;
    background: rgba(255,255,255,0.03) !important;
    border-radius: 24px !important;
    border: 1px solid rgba(139, 92, 246, 0.2) !important;
    height: auto !important;
    box-shadow: 0 10px 20px rgba(0,0,0,0.2) !important;
  }

  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 12px 0;
    width: 100%;
    border-bottom: 1px solid rgba(255,255,255,0.05);
  }

  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.65rem;
    font-weight: 900;
    color: #8b5cf6; /* Purple-500 */
    text-transform: uppercase;
    letter-spacing: 1.2px;
  }

  .mobile-cell[data-label="COMMANDS"] {
    border-bottom: none;
    margin-top: 10px;
    background: rgba(139, 92, 246, 0.05);
    border-radius: 12px;
    padding: 12px;
  }

  .astra-table :deep(td) {
    padding: 0 !important;
    border: none !important;
    height: auto !important;
  }

  .header-text-box { text-align: center; width: 100%; }
  .astra-add-btn { width: 100%; }
}

/* 🌌 5. Dialog & Input Styling */
.astra-dialog-bg { background: #0a0a14 !important; }
.astra-label {
  font-size: 0.75rem;
  font-weight: 800;
  color: #a78bfa;
  letter-spacing: 2px;
  text-transform: uppercase;
  border-left: 4px solid #7c3aed;
  padding-left: 12px;
}

.astra-field :deep(.v-field) {
  background: rgba(255,255,255,0.02) !important;
  border-radius: 12px !important;
}

.border-b-thin { border-bottom: 1px solid rgba(139, 92, 246, 0.3) !important; }
</style>