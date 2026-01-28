<template>
  <v-container fluid class="astra-wrapper min-h-screen pa-4 pa-md-8">
    <div class="background-glow"></div>

    <v-row justify="center" class="mb-8">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="astra-glass-card px-6 py-6 px-md-10">
          <div class="d-flex flex-column flex-sm-row align-start align-sm-center justify-space-between gap-4">
            
            <div class="d-flex align-center gap-4">
              <v-avatar color="transparent" rounded="lg" size="64" class="astra-icon-box hidden-xs-only">
                <v-icon color="white" size="32">mdi-account-group</v-icon>
              </v-avatar>
              <div>
                <h1 class="text-h4 font-weight-black text-white tracking-tight mb-1 title-gradient">
                  USER <span class="text-accent">NEXUS</span>
                </h1>
                <div class="d-flex align-center gap-2">
                  <v-icon size="small" color="purple-lighten-3">mdi-shield-account</v-icon>
                  <span class="text-subtitle-2 text-purple-lighten-4 opacity-70">Identity & Access Control Protocol</span>
                </div>
              </div>
            </div>

            <v-btn
              color="purple-accent-3"
              height="50"
              rounded="pill"
              class="astra-add-btn px-8 font-weight-bold text-white shadow-glow"
              @click="add"
            >
              <v-icon start>mdi-plus-box</v-icon>
              NEW IDENTITY
            </v-btn>
            
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="astra-glass-card overflow-hidden">
          
          <v-data-table
            :headers="headers"
            :items="users"
            :loading="loading"
            class="astra-table"
            hover
          >
            <template v-slot:item="{ item }">
              <tr class="astra-table-row">
                <td class="py-4">
                  <div class="d-flex align-center">
                    <v-avatar color="rgba(255,255,255,0.05)" rounded="circle" size="40" class="me-3 border-subtle">
                      <v-icon color="white" size="20">mdi-account</v-icon>
                    </v-avatar>
                    <div>
                      <div class="font-weight-bold text-white text-body-1">{{ item.email }}</div>
                      <div class="text-caption text-purple-lighten-4 opacity-60">ID: {{ item.id }}</div>
                    </div>
                  </div>
                </td>

                <td class="py-4">
                  <span class="text-body-2 font-weight-medium text-white opacity-90">{{ item.name_th || '—' }}</span>
                </td>

                <td class="text-center">
                   <v-chip
                    size="small"
                    :color="getRoleColor(item.role)"
                    variant="flat"
                    class="font-weight-black text-uppercase tracking-wider"
                  >
                    {{ item.role }}
                  </v-chip>
                </td>

                <td class="text-center">
                  <v-chip
                    :color="item.status === 'active' ? 'green-accent-3' : 'red-accent-2'"
                    size="small"
                    variant="outlined"
                    class="font-weight-bold text-uppercase"
                    :prepend-icon="item.status === 'active' ? 'mdi-check-circle' : 'mdi-cancel'"
                  >
                    {{ item.status }}
                  </v-chip>
                </td>

                <td class="text-end">
                  <div class="d-flex justify-end gap-2">
                    <v-btn icon variant="text" color="cyan-accent-2" size="small" class="action-glow" @click="edit(item)">
                      <v-icon>mdi-pencil</v-icon>
                    </v-btn>
                    <v-btn icon variant="text" color="pink-accent-2" size="small" class="action-glow" @click="remove(item.id)">
                      <v-icon>mdi-delete</v-icon>
                    </v-btn>
                  </div>
                </td>
              </tr>
            </template>

            <template v-slot:loading>
               <div class="pa-10 text-center">
                 <v-progress-circular indeterminate color="purple-accent-2"></v-progress-circular>
               </div>
            </template>

            <template v-slot:no-data>
               <div class="pa-10 text-center text-purple-lighten-4 opacity-50">
                 NO USERS FOUND IN DATABASE
               </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" fullscreen transition="dialog-bottom-transition" persistent>
      <v-card class="astra-bg-dark">
        <v-toolbar color="transparent" class="px-4 border-b-neon bg-glass-header" height="80">
          <v-btn icon="mdi-close" variant="text" color="white" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-white text-uppercase tracking-widest ml-2">
            <span class="text-purple-accent-2">{{ isEditing ? 'UPDATE' : 'CREATE' }}</span> IDENTITY
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn
            color="purple-accent-3"
            variant="elevated"
            rounded="pill"
            class="px-8 font-weight-black shadow-glow"
            height="45"
            @click="save"
          >
            SAVE CHANGES
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-0">
          <v-container class="h-100 d-flex align-center justify-center pa-4 pa-md-10">
            <v-row justify="center" class="w-100">
              <v-col cols="12" md="8" lg="6">
                <v-form @submit.prevent="save">
                  
                  <div class="astra-section-label">
                    <v-icon start size="small">mdi-lock-outline</v-icon> ACCESS CREDENTIALS
                  </div>
                  <v-card class="astra-input-group pa-6 mb-6">
                    <v-text-field
                      v-model="formModel.email"
                      label="Email Address"
                      placeholder="user@vocational.ac.th"
                      variant="solo-filled"
                      bg-color="rgba(255,255,255,0.05)"
                      color="purple-accent-2"
                      rounded="lg"
                      class="astra-field mb-4"
                      prepend-inner-icon="mdi-email-outline"
                      hide-details="auto"
                    ></v-text-field>
                    
                    <v-text-field
                      v-model="formModel.password_hash"
                      label="Password"
                      placeholder="••••••••"
                      :type="visible ? 'text' : 'password'"
                      variant="solo-filled"
                      bg-color="rgba(255,255,255,0.05)"
                      color="purple-accent-2"
                      rounded="lg"
                      class="astra-field"
                      :prepend-inner-icon="visible ? 'mdi-eye-off-outline' : 'mdi-lock-outline'"
                      :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
                      @click:append-inner="visible = !visible"
                      :hint="isEditing ? 'Leave blank to keep current password' : ''"
                      persistent-hint
                    ></v-text-field>
                  </v-card>

                  <div class="astra-section-label">
                    <v-icon start size="small">mdi-card-account-details-outline</v-icon> PROFILE INFORMATION
                  </div>
                  <v-card class="astra-input-group pa-6 mb-6">
                    <v-text-field
                      v-model="formModel.name_th"
                      label="Full Name (Thai)"
                      placeholder="ระบุชื่อ-นามสกุล..."
                      variant="solo-filled"
                      bg-color="rgba(255,255,255,0.05)"
                      color="cyan-accent-2"
                      rounded="lg"
                      class="astra-field"
                      prepend-inner-icon="mdi-account-circle-outline"
                      hide-details
                    ></v-text-field>
                  </v-card>

                  <div class="astra-section-label">
                    <v-icon start size="small">mdi-shield-check-outline</v-icon> PERMISSIONS & STATUS
                  </div>
                  <v-card class="astra-input-group pa-6">
                    <v-row>
                      <v-col cols="12" sm="6">
                        <v-select
                          v-model="formModel.role"
                          :items="['admin', 'evaluatee', 'evaluator']"
                          label="System Role"
                          variant="solo-filled"
                          bg-color="rgba(255,255,255,0.05)"
                          color="pink-accent-2"
                          rounded="lg"
                          class="astra-field"
                          prepend-inner-icon="mdi-badge-account-outline"
                          hide-details
                        ></v-select>
                      </v-col>
                      <v-col cols="12" sm="6">
                        <v-select
                          v-model="formModel.status"
                          :items="['active', 'disabled']"
                          label="Account Status"
                          variant="solo-filled"
                          bg-color="rgba(255,255,255,0.05)"
                          color="green-accent-3"
                          rounded="lg"
                          class="astra-field"
                          prepend-inner-icon="mdi-toggle-switch-outline"
                          hide-details
                        ></v-select>
                      </v-col>
                      <v-col cols="12">
                        <v-select
                          v-model="formModel.department_id"
                          :items="departmentList"
                          item-title="name_th"
                          item-value="id"
                          label="Department"
                          placeholder="Select Department..."
                          variant="solo-filled"
                          bg-color="rgba(255,255,255,0.05)"
                          color="amber-accent-2"
                          rounded="lg"
                          class="astra-field"
                          prepend-inner-icon="mdi-domain"
                          clearable
                          hide-details
                        ></v-select>
                      </v-col>
                    </v-row>
                  </v-card>

                </v-form>
              </v-col>
            </v-row>
          </v-container>
        </v-card-text>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
/* --- LOGIC คงเดิม 100% ตามต้นฉบับ --- */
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
  { title: 'USER IDENTITY', key: 'email', align: 'start' },
  { title: 'FULL NAME', key: 'name_th', align: 'start' },
  { title: 'ROLE', key: 'role', align: 'center', width: '150px' },
  { title: 'STATUS', key: 'status', align: 'center', width: '150px' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false, width: '120px' },
]

const formModel = ref({
  id: null, email: '', name_th: '', password_hash: '',
  status: 'active', role: 'evaluatee', department_id: null
})

const isEditing = computed(() => !!formModel.value.id)

const getRoleColor = (role) => {
  if (role === 'admin') return 'deep-purple-accent-2'
  if (role === 'evaluator') return 'cyan-accent-3'
  return 'blue-grey-lighten-2'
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
  } catch (e) { alert('Error') }
}

const remove = async (id) => {
  if (!confirm("Confirm Delete?")) return
  try {
    const token = localStorage.getItem('token')
    await axios.delete(`http://localhost:7000/api/admin/users/${id}`, {
      headers: { Authorization: `Bearer ${token}` }
    })
    fetchData()
  } catch (e) {}
}

onMounted(() => { fetchData(); fetchMasterData() })
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');

/* 🌌 Core Astra Theme */
.astra-wrapper {
  background-color: #0a0a14;
  font-family: 'Plus Jakarta Sans', sans-serif;
  position: relative;
  overflow-x: hidden;
}

.background-glow {
  position: absolute;
  width: 100%; height: 100%;
  top: 0; left: 0;
  background: radial-gradient(circle at 50% 0%, rgba(124, 58, 237, 0.2) 0%, transparent 60%);
  pointer-events: none;
}

.astra-bg-dark {
  background: #0a0a14 !important;
}

.bg-glass-header {
  background: rgba(10, 10, 20, 0.9) !important;
  backdrop-filter: blur(10px);
  position: sticky;
  top: 0;
  z-index: 10;
}

/* 🌌 Cards & Icons */
.astra-glass-card {
  background: rgba(20, 20, 35, 0.6) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255,255,255,0.08) !important;
}

.astra-icon-box {
  background: linear-gradient(135deg, rgba(124, 58, 237, 0.8), rgba(219, 39, 119, 0.8));
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.4);
  border: 1px solid rgba(255,255,255,0.2);
}

.title-gradient {
  background: linear-gradient(to right, #fff, #e9d5ff);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.shadow-glow {
  box-shadow: 0 0 15px rgba(168, 85, 247, 0.4);
  transition: all 0.3s;
}
.shadow-glow:hover {
  box-shadow: 0 0 25px rgba(168, 85, 247, 0.6);
  transform: translateY(-2px);
}

/* 🌌 Table Styling */
.astra-table {
  background: transparent !important;
  color: white !important;
}

.astra-table :deep(thead th) {
  background: rgba(0,0,0,0.3) !important;
  color: #a78bfa !important;
  font-size: 0.75rem !important;
  font-weight: 800 !important;
  letter-spacing: 1.5px;
  border-bottom: 1px solid rgba(255,255,255,0.05) !important;
}

.astra-table-row {
  transition: background 0.2s;
}
.astra-table-row:hover {
  background: rgba(255,255,255,0.03) !important;
}
.astra-table-row td {
  border-bottom: 1px solid rgba(255,255,255,0.05) !important;
}

.action-glow:hover {
  background: rgba(255,255,255,0.1);
  transform: scale(1.1);
}

.border-subtle { border: 1px solid rgba(255,255,255,0.1); }

/* 🌌 Form Styling */
.astra-section-label {
  color: #7c3aed;
  font-size: 0.75rem;
  font-weight: 800;
  letter-spacing: 1.5px;
  margin-bottom: 12px;
  display: flex;
  align-items: center;
}

.astra-input-group {
  background: rgba(255,255,255,0.03) !important;
  border: 1px solid rgba(255,255,255,0.05) !important;
  border-radius: 16px !important;
}

.astra-field :deep(input), .astra-field :deep(.v-select__selection-text) {
  color: white !important;
  font-weight: 600;
}
.astra-field :deep(.v-field) {
  border: 1px solid transparent;
  transition: all 0.3s;
}
.astra-field :deep(.v-field--focused) {
  border-color: currentColor !important;
  box-shadow: 0 0 15px currentColor;
}

.border-b-neon { border-bottom: 1px solid rgba(124, 58, 237, 0.3) !important; }

/* 🌌 Responsive Adjustments */
.gap-2 { gap: 8px; }
.gap-4 { gap: 16px; }

@media (max-width: 960px) {
  .astra-table :deep(thead) { display: none; }
  
  .astra-table-row {
    display: flex;
    flex-direction: column;
    padding: 16px;
    margin-bottom: 16px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(255,255,255,0.05);
    border-radius: 16px;
  }

  .astra-table-row td {
    border: none !important;
    padding: 4px 0 !important;
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
  }

  /* จัดตำแหน่ง Action ใหม่บนมือถือ */
  .astra-table-row td:last-child {
    border-top: 1px solid rgba(255,255,255,0.1) !important;
    margin-top: 12px;
    padding-top: 12px !important;
    justify-content: flex-end;
  }
}
</style>