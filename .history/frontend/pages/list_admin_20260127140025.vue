<template>
  <v-container fluid class="astra-wrapper pa-4 pa-sm-6 min-h-screen">
    <div class="background-glow"></div>

    <v-row justify="center" class="mb-8 relative">
      <v-col cols="12" lg="11" class="d-flex align-center justify-space-between flex-wrap ga-4">
        <div class="z-10 header-text-box">
          <h1 class="text-h4 font-weight-black text-white tracking-tighter title-gradient">
            User <span class="text-indigo-accent-2">Nexus</span>
          </h1>
          <p class="text-subtitle-2 text-indigo-lighten-4 opacity-70 tracking-wide">Identity & Access Control Center</p>
        </div>
        
        <v-btn
          color="indigo-accent-3"
          height="52"
          variant="elevated"
          rounded="lg"
          @click="add"
          class="astra-add-btn px-8 text-none font-weight-bold"
        >
          <v-icon start icon="mdi-plus-circle-outline" size="22"></v-icon>
          ADD NEW ACCOUNT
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
              <div class="mobile-cell" data-label="USER">
                <div class="d-flex align-center py-2">
                  <div class="user-avatar-mini me-3">
                    <v-icon size="16" color="indigo-accent-1">mdi-at</v-icon>
                  </div>
                  <span class="text-email-display font-weight-bold">{{ item.email }}</span>
                </div>
              </div>
            </template>

            <template v-slot:item.name_th="{ item }">
              <div class="mobile-cell" data-label="NAME">
                <div class="name-container">
                  <span class="text-name-display">{{ item.name_th || '—' }}</span>
                </div>
              </div>
            </template>

            <template v-slot:item.role="{ item }">
              <div class="mobile-cell" data-label="ROLE">
                <v-chip 
                  size="small" 
                  :color="getRoleColor(item.role)" 
                  variant="flat" 
                  class="font-weight-black astra-role-chip px-4"
                >
                  <v-icon start size="14" :icon="getRoleIcon(item.role)"></v-icon>
                  {{ item.role.toUpperCase() }}
                </v-chip>
              </div>
            </template>

            <template v-slot:item.status="{ item }">
              <div class="mobile-cell" data-label="STATUS">
                <div class="d-flex align-center">
                  <div :class="['status-glow', item.status === 'active' ? 'bg-success' : 'bg-error']"></div>
                  <span :class="['text-caption font-weight-black text-uppercase tracking-wider', item.status === 'active' ? 'text-success' : 'text-error']">
                    {{ item.status }}
                  </span>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="mobile-cell justify-end ga-3" data-label="ACTIONS">
                <v-btn
                  icon="mdi-pencil-outline"
                  size="38"
                  color="cyan-accent-2"
                  variant="text"
                  class="action-hover-glow"
                  @click="edit(item)"
                ></v-btn>
                <v-btn
                  icon="mdi-trash-can-outline"
                  size="38"
                  color="pink-accent-2"
                  variant="text"
                  class="action-hover-glow"
                  @click="remove(item.id)"
                ></v-btn>
              </div>
            </template>

            <template v-slot:no-data>
              <div class="pa-16 text-center text-indigo-lighten-4 opacity-40">
                <v-icon size="64" class="mb-4">mdi-account-off-outline</v-icon>
                <p class="text-h6 font-weight-light">NO IDENTITIES FOUND</p>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" fullscreen transition="dialog-bottom-transition" persistent>
      <v-card class="astra-dialog-bg">
        <v-toolbar color="indigo-darken-4" flat class="px-2 px-sm-6 border-b-neon">
          <v-btn icon="mdi-close" color="white" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-white text-uppercase tracking-widest">
            {{ isEditing ? 'Identity Overwrite' : 'New Identity Core' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn 
            variant="elevated" 
            color="indigo-accent-3" 
            rounded="lg" 
            class="px-8 font-weight-black" 
            @click="save"
          >
            EXECUTE SAVE
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-12 bg-dark-solid">
          <v-row justify="center">
            <v-col cols="12" md="10" lg="8">
              <v-form @submit.prevent="save">
                
                <div class="astra-form-label mb-6"><v-icon size="18" class="me-2">mdi-key-variant</v-icon>Security Credentials</div>
                <v-card elevation="0" rounded="xl" class="pa-6 astra-input-card mb-8">
                  <v-text-field
                    v-model="formModel.email"
                    label="Primary Email Identifier"
                    variant="outlined"
                    class="astra-field mb-4"
                    color="indigo-accent-2"
                  ></v-text-field>
                  <v-text-field
                    v-model="formModel.password_hash"
                    label="Access Password"
                    :type="visible ? 'text' : 'password'"
                    variant="outlined"
                    class="astra-field"
                    color="indigo-accent-2"
                    :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
                    @click:append-inner="visible = !visible"
                    :hint="isEditing ? 'Encryption: Leave blank to retain current hash' : ''"
                    persistent-hint
                  ></v-text-field>
                </v-card>

                <div class="astra-form-label mb-6"><v-icon size="18" class="me-2">mdi-account-circle-outline</v-icon>Legal Identity</div>
                <v-card elevation="0" rounded="xl" class="pa-6 astra-input-card mb-8">
                  <v-text-field
                    v-model="formModel.name_th"
                    label="Full Name (Thai Language)"
                    variant="outlined"
                    class="astra-field"
                    color="indigo-accent-2"
                  ></v-text-field>
                </v-card>

                <div class="astra-form-label mb-6"><v-icon size="18" class="me-2">mdi-shield-account-outline</v-icon>System Authorization</div>
                <v-card elevation="0" rounded="xl" class="pa-6 astra-input-card">
                  <v-row>
                    <v-col cols="12" sm="4">
                      <v-select
                        v-model="formModel.role"
                        :items="['admin', 'evaluatee', 'evaluator']"
                        label="Account Privilege"
                        variant="outlined"
                        class="astra-field"
                      ></v-select>
                    </v-col>
                    <v-col cols="12" sm="4">
                      <v-select
                        v-model="formModel.status"
                        :items="['active', 'disabled']"
                        label="Identity Lifecycle"
                        variant="outlined"
                        class="astra-field"
                      ></v-select>
                    </v-col>
                    <v-col cols="12" sm="4">
                      <v-select
                        v-model="formModel.department_id"
                        :items="departmentList"
                        item-title="name_th"
                        item-value="id"
                        label="Assigned Sector"
                        variant="outlined"
                        class="astra-field"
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
  { title: 'IDENTITY_TAG', key: 'email', sortable: true },
  { title: 'NAME_RECORD', key: 'name_th', sortable: true },
  { title: 'AUTH_LEVEL', key: 'role', align: 'center' },
  { title: 'SYSTEM_STATUS', key: 'status', align: 'center' },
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
  if (role === 'admin') return 'indigo-accent-4'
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
  } catch (e) { alert('Operation Failure') }
}

const remove = async (id) => {
  if (!confirm("PURGE THIS IDENTITY?")) return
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
/* 🌌 Core Design */
.astra-wrapper {
  background-color: #06060e;
  background-image: radial-gradient(at 0% 0%, rgba(63, 81, 181, 0.15) 0px, transparent 50%);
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
  background: linear-gradient(to right, #ffffff, #c5cae9);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* 🌌 Table Enhancements (Focus on User & Name) */
.astra-glass-card {
  background: rgba(15, 15, 30, 0.8) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(63, 81, 181, 0.3) !important;
}

.astra-table { background: transparent !important; color: white !important; }

/* 📧 Email Display Style */
.user-avatar-mini {
  width: 28px;
  height: 28px;
  background: rgba(63, 81, 181, 0.2);
  border-radius: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
  border: 1px solid rgba(63, 81, 181, 0.4);
}

.text-email-display {
  color: #e8eaf6;
  font-family: 'JetBrains Mono', monospace; /* ดูเป็น Tech มากขึ้น */
  font-size: 0.9rem;
  letter-spacing: -0.2px;
}

/* 👤 Name Display Style */
.name-container {
  padding-left: 8px;
  border-left: 2px solid rgba(63, 81, 181, 0.3);
}

.text-name-display {
  color: #c5cae9;
  font-weight: 500;
  font-size: 0.95rem;
  letter-spacing: 0.3px;
}

/* 🏷️ Chips & Status */
.astra-role-chip {
  text-shadow: 0 0 10px rgba(255,255,255,0.2);
  letter-spacing: 1px;
}

.status-glow {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  margin-right: 12px;
  box-shadow: 0 0 12px currentColor;
}

/* 🛠️ Actions */
.action-hover-glow:hover {
  transform: scale(1.15);
  filter: drop-shadow(0 0 8px currentColor);
}

/* 📱 Responsive (640x800) */
@media (max-width: 640px) {
  .astra-table :deep(thead) { display: none; }
  .astra-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 24px !important;
    margin: 16px;
    background: rgba(255,255,255,0.02) !important;
    border-radius: 20px !important;
    border: 1px solid rgba(63, 81, 181, 0.2) !important;
    height: auto !important;
  }

  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 10px 0;
    width: 100%;
    border-bottom: 1px solid rgba(255,255,255,0.05);
  }

  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.6rem;
    font-weight: 900;
    color: #3f51b5;
    text-transform: uppercase;
    letter-spacing: 1.5px;
  }
}

/* 🎨 Dialog UI */
.astra-dialog-bg { background: #080810 !important; }
.bg-dark-solid { background-color: #05050a; }
.border-b-neon { border-bottom: 2px solid #3f51b5 !important; }
.astra-form-label {
  color: #7986cb;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 2px;
  font-size: 0.75rem;
}
.astra-input-card {
  background: rgba(255,255,255,0.03) !important;
  border: 1px solid rgba(63, 81, 181, 0.2) !important;
}
</style>