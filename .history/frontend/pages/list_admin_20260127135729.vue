<template>
  <v-container fluid class="astra-wrapper pa-2 pa-sm-4 min-h-screen">
    <div class="background-glow"></div>

    <v-row justify="center" class="mb-4 relative">
      <v-col cols="12" lg="11" class="d-flex align-center justify-space-between flex-wrap ga-2">
        <div class="z-10">
          <h1 class="text-h4 font-weight-black text-white title-gradient">User <span class="text-accent">Nexus</span></h1>
          <p class="text-caption text-purple-lighten-4 opacity-70">Identity & Access Control</p>
        </div>
        <v-btn color="purple-accent-3" height="48" variant="elevated" rounded="lg" @click="add" class="astra-add-btn px-6 text-none font-weight-black">
          <v-icon start icon="mdi-plus-circle"></v-icon> ADD USER
        </v-btn>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="11">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-neon overflow-hidden">
          <v-data-table :headers="headers" :items="users" :loading="loading" class="astra-table" hover>
            <template v-slot:item.email="{ item }">
              <div class="mobile-cell" data-label="USER">
                <span class="text-body-2 font-weight-bold text-white">{{ item.email }}</span>
              </div>
            </template>
            <template v-slot:item.name_th="{ item }">
              <div class="mobile-cell" data-label="NAME">
                <span class="text-body-2 text-purple-lighten-4">{{ item.name_th || '—' }}</span>
              </div>
            </template>
            <template v-slot:item.role="{ item }">
              <div class="mobile-cell" data-label="ROLE">
                <v-chip size="x-small" :color="getRoleColor(item.role)" variant="flat" class="font-weight-black">{{ item.role.toUpperCase() }}</v-chip>
              </div>
            </template>
            <template v-slot:item.status="{ item }">
              <div class="mobile-cell" data-label="STATUS">
                <v-chip :color="item.status === 'active' ? 'success' : 'error'" size="x-small" variant="tonal" class="font-weight-black">{{ item.status }}</v-chip>
              </div>
            </template>
            <template v-slot:item.actions="{ item }">
              <div class="mobile-cell justify-end ga-2" data-label="ACTIONS">
                <v-btn icon="mdi-pencil" size="36" color="cyan-accent-2" variant="text" @click="edit(item)"></v-btn>
                <v-btn icon="mdi-trash-can" size="36" color="pink-accent-2" variant="text" @click="remove(item.id)"></v-btn>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" fullscreen transition="dialog-bottom-transition" persistent>
      <v-card class="astra-form-bg">
        <v-toolbar color="purple-darken-4" flat class="border-b-neon">
          <v-btn icon="mdi-close" color="white" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-white text-h6">
            {{ isEditing ? 'UPDATE USER' : 'CREATE NEW IDENTITY' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn color="purple-accent-2" variant="elevated" rounded="pill" class="px-6 font-weight-black" @click="save">SAVE</v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-10 bg-dark-solid">
          <v-row justify="center">
            <v-col cols="12" md="8" lg="6">
              <v-form @submit.prevent="save">
                
                <div class="form-section-title"><v-icon size="18" class="me-2">mdi-account-key</v-icon> Account Details</div>
                <v-card class="pa-5 mb-5 astra-input-card" border="thin">
                  <v-text-field
                    v-model="formModel.email"
                    label="Email Address"
                    variant="outlined"
                    density="comfortable"
                    class="astra-text-field mb-2"
                    color="purple-accent-2"
                    bg-color="rgba(0,0,0,0.3)"
                    hide-details="auto"
                  ></v-text-field>
                  
                  <v-text-field
                    v-model="formModel.password_hash"
                    label="Access Password"
                    :type="visible ? 'text' : 'password'"
                    variant="outlined"
                    density="comfortable"
                    class="astra-text-field mt-4"
                    color="purple-accent-2"
                    bg-color="rgba(0,0,0,0.3)"
                    :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
                    @click:append-inner="visible = !visible"
                    :hint="isEditing ? 'Keep blank to remain unchanged' : ''"
                    persistent-hint
                  ></v-text-field>
                </v-card>

                <div class="form-section-title"><v-icon size="18" class="me-2">mdi-card-account-details</v-icon> Personal Info</div>
                <v-card class="pa-5 mb-5 astra-input-card">
                  <v-text-field
                    v-model="formModel.name_th"
                    label="Full Name (Thai)"
                    variant="outlined"
                    density="comfortable"
                    class="astra-text-field"
                    color="purple-accent-2"
                    bg-color="rgba(0,0,0,0.3)"
                    hide-details
                  ></v-text-field>
                </v-card>

                <div class="form-section-title"><v-icon size="18" class="me-2">mdi-shield-check</v-icon> System Status</div>
                <v-card class="pa-5 astra-input-card">
                  <v-row dense>
                    <v-col cols="6">
                      <v-select
                        v-model="formModel.role"
                        :items="['admin', 'evaluatee', 'evaluator']"
                        label="User Role"
                        variant="outlined"
                        density="comfortable"
                        class="astra-text-field"
                        color="purple-accent-2"
                      ></v-select>
                    </v-col>
                    <v-col cols="6">
                      <v-select
                        v-model="formModel.status"
                        :items="['active', 'disabled']"
                        label="Status"
                        variant="outlined"
                        density="comfortable"
                        class="astra-text-field"
                        color="purple-accent-2"
                      ></v-select>
                    </v-col>
                    <v-col cols="12">
                      <v-select
                        v-model="formModel.department_id"
                        :items="departmentList"
                        item-title="name_th"
                        item-value="id"
                        label="Assign Department"
                        variant="outlined"
                        density="comfortable"
                        class="astra-text-field"
                        color="purple-accent-2"
                        clearable
                      ></v-select>
                    </v-col>
                  </v-row>
                </v-card>
                
                <div class="py-10"></div>
              </v-form>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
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
  { title: 'USER', key: 'email' },
  { title: 'NAME', key: 'name_th' },
  { title: 'ROLE', key: 'role', align: 'center' },
  { title: 'STATUS', key: 'status', align: 'center' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false },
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
/* 🌌 Core Astra Theme */
.astra-wrapper {
  background: #0a0a14;
  font-family: 'Plus Jakarta Sans', sans-serif;
}

.background-glow {
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 50%, rgba(124, 58, 237, 0.1), transparent);
  pointer-events: none;
}

.title-gradient {
  background: linear-gradient(to right, #ffffff, #a78bfa);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* 🌌 Form Styling (Add/Edit) - แก้ไขจุดนี้ให้อ่านง่าย */
.astra-form-bg {
  background: #0f111a !important; /* พื้นหลังเข้มขึ้นเพื่อให้ตัวหนังสือขาวเด่น */
}

.bg-dark-solid {
  background-color: #0a0a12;
}

.form-section-title {
  color: #a78bfa;
  font-weight: 800;
  font-size: 0.75rem;
  letter-spacing: 1.5px;
  text-transform: uppercase;
  margin-bottom: 12px;
  display: flex;
  align-items: center;
}

.astra-input-card {
  background: rgba(255, 255, 255, 0.03) !important;
  border: 1px solid rgba(167, 139, 250, 0.2) !important;
  border-radius: 16px !important;
}

.astra-text-field :deep(input) {
  color: #ffffff !important; /* ตัวหนังสือสีขาวชัดเจน */
  font-weight: 600;
}

.astra-text-field :deep(label) {
  color: #94a3b8 !important; /* สี Label ให้ดูซอฟต์ลง */
}

.astra-text-field :deep(.v-field--focused) {
  box-shadow: 0 0 15px rgba(167, 139, 250, 0.3) !important; /* ไฟนีออนเวลา Focus */
}

/* 🌌 Table & Responsive (640px) */
.astra-glass-card {
  background: rgba(15, 15, 25, 0.8) !important;
  border: 1px solid rgba(139, 92, 246, 0.2) !important;
}

.astra-table { background: transparent !important; color: white !important; }

@media (max-width: 640px) {
  .astra-table :deep(thead) { display: none; }
  .astra-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 20px !important;
    margin: 10px;
    background: rgba(255,255,255,0.03) !important;
    border-radius: 20px !important;
    border: 1px solid rgba(139, 92, 246, 0.15) !important;
    height: auto !important;
  }

  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 0;
    width: 100%;
  }

  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.65rem;
    font-weight: 900;
    color: #6d28d9;
    letter-spacing: 1px;
  }
}

.border-b-neon { border-bottom: 2px solid #7c3aed !important; }
</style>