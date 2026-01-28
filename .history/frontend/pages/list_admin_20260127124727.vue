<template>
  <v-container fluid class="pa-2 pa-sm-4 bg-grey-lighten-5 min-h-screen">
    <v-row justify="center" class="mb-4">
      <v-col cols="12" class="d-flex align-center justify-space-between">
        <div>
          <h1 class="text-h5 font-weight-black text-indigo-darken-3">User Management</h1>
          <p class="text-caption text-grey-darken-1">จัดการข้อมูลผู้ใช้งานและสิทธิ์การเข้าถึงระบบ</p>
        </div>
        <v-btn
          color="indigo-accent-3"
          size="large"
          variant="elevated"
          elevation="4"
          rounded="lg"
          @click="add"
          class="text-none font-weight-bold"
        >
          <v-icon start icon="mdi-plus"></v-icon>
          Add User
        </v-btn>
      </v-col>
    </v-row>

    <v-card elevation="0" rounded="xl" class="border-thin overflow-hidden">
      <v-data-table
        :headers="headers"
        :items="users"
        :loading="loading"
        class="custom-table"
        hover
      >
        <template v-slot:item.email="{ item }">
          <div class="mobile-cell" data-label="USER">
            <span class="text-body-2 font-weight-bold text-indigo-darken-2">{{ item.email }}</span>
          </div>
        </template>

        <template v-slot:item.name_th="{ item }">
          <div class="mobile-cell" data-label="NAME">
            <span class="text-body-2">{{ item.name_th || '-' }}</span>
          </div>
        </template>

        <template v-slot:item.role="{ item }">
          <div class="mobile-cell" data-label="ROLE">
            <v-chip size="small" :color="getRoleColor(item.role)" variant="tonal" class="font-weight-bold">
              <v-icon start size="14" :icon="getRoleIcon(item.role)"></v-icon>
              {{ item.role }}
            </v-chip>
          </div>
        </template>

        <template v-slot:item.status="{ item }">
          <div class="mobile-cell" data-label="STATUS">
            <v-chip
              :color="item.status === 'active' ? 'success' : 'error'"
              variant="flat"
              size="x-small"
              class="text-uppercase font-weight-black px-3"
              rounded="pill"
            >
              {{ item.status }}
            </v-chip>
          </div>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="mobile-cell justify-end ga-2" data-label="ACTIONS">
            <v-btn
              icon="mdi-pencil-outline"
              size="32"
              color="indigo-lighten-1"
              variant="tonal"
              rounded="lg"
              @click="edit(item)"
            ></v-btn>
            <v-btn
              icon="mdi-trash-can-outline"
              size="32"
              color="red-lighten-2"
              variant="tonal"
              rounded="lg"
              @click="remove(item.id)"
            ></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
          <div class="pa-12 text-center text-medium-emphasis">
            <v-icon size="64" color="grey-lighten-2" class="mb-4">mdi-account-off-outline</v-icon>
            <p>ไม่พบข้อมูลผู้ใช้งาน</p>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog v-model="dialog" fullscreen transition="dialog-bottom-transition" persistent>
      <v-card class="bg-grey-lighten-4">
        <v-toolbar color="white" elevation="1">
          <v-btn icon="mdi-close" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-indigo-darken-3">
            {{ isEditing ? 'Edit User Profile' : 'New User Account' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn variant="text" color="indigo-accent-3" class="font-weight-bold" @click="save">SAVE</v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-8">
          <v-row justify="center">
            <v-col cols="12" md="8" lg="6">
              <v-form @submit.prevent="save">
                <v-card elevation="0" rounded="xl" class="pa-6 border-thin mb-4">
                  <div class="text-overline text-indigo mb-2">Credentials</div>
                  <v-text-field
                    v-model="formModel.email"
                    label="Email Address"
                    variant="outlined"
                    density="comfortable"
                    rounded="lg"
                    prepend-inner-icon="mdi-email-outline"
                    class="mb-2"
                  ></v-text-field>
                  <v-text-field
                    v-model="formModel.password_hash"
                    label="Password"
                    :type="visible ? 'text' : 'password'"
                    variant="outlined"
                    density="comfortable"
                    rounded="lg"
                    prepend-inner-icon="mdi-lock-outline"
                    :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
                    @click:append-inner="visible = !visible"
                    :hint="isEditing ? 'Leave blank to keep current password' : ''"
                    persistent-hint
                  ></v-text-field>
                </v-card>

                <v-card elevation="0" rounded="xl" class="pa-6 border-thin mb-4">
                  <div class="text-overline text-indigo mb-2">Personal Info</div>
                  <v-text-field
                    v-model="formModel.name_th"
                    label="Full Name (Thai)"
                    variant="outlined"
                    density="comfortable"
                    rounded="lg"
                    prepend-inner-icon="mdi-account-outline"
                  ></v-text-field>
                </v-card>

                <v-card elevation="0" rounded="xl" class="pa-6 border-thin">
                  <div class="text-overline text-indigo mb-2">Permissions</div>
                  <v-select
                    v-model="formModel.role"
                    :items="['admin', 'evaluatee', 'evaluator']"
                    label="Role"
                    variant="outlined"
                    density="comfortable"
                    rounded="lg"
                  ></v-select>
                  <v-select
                    v-model="formModel.status"
                    :items="['active', 'disabled']"
                    label="Account Status"
                    variant="outlined"
                    density="comfortable"
                    rounded="lg"
                  ></v-select>
                  <v-select
                    v-model="formModel.department_id"
                    :items="departmentList"
                    item-title="name_th"
                    item-value="id"
                    label="Department"
                    variant="outlined"
                    density="comfortable"
                    rounded="lg"
                    clearable
                  ></v-select>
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

// UI Helpers
const getRoleIcon = (role) => {
  if (role === 'admin') return 'mdi-shield-check'
  if (role === 'evaluator') return 'mdi-account-star'
  return 'mdi-account'
}

const getRoleColor = (role) => {
  if (role === 'admin') return 'indigo-darken-2'
  if (role === 'evaluator') return 'teal-darken-1'
  return 'blue-grey-darken-1'
}

// Logic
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
.min-h-screen { min-height: 100vh; }
.border-thin { border: 1px solid rgba(0, 0, 0, 0.08) !important; }

/* Responsive Table Solution for 640px width */
@media (max-width: 640px) {
  /* Hide the native table headers */
  .custom-table :deep(thead) {
    display: none;
  }

  /* Force table rows to become vertical cards */
  .custom-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 16px !important;
    margin: 8px 12px 16px 12px;
    background: white !important;
    border-radius: 20px !important;
    box-shadow: 0 4px 12px rgba(0,0,0,0.05) !important;
    height: auto !important;
    border: 1px solid rgba(0, 0, 0, 0.05) !important;
  }

  /* Style each cell as a row inside the card */
  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 8px 0;
    width: 100%;
  }

  /* Inject labels from data-label attribute */
  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.65rem;
    font-weight: 800;
    color: #9ea8da; /* Indigo Light */
    letter-spacing: 0.5px;
  }

  /* Special handling for actions button area */
  .mobile-cell[data-label="ACTIONS"] {
    border-top: 1px dashed #eee;
    margin-top: 8px;
    padding-top: 12px;
  }

  /* Reset padding from native table cells */
  .custom-table :deep(td) {
    padding: 0 !important;
    border: none !important;
    height: auto !important;
  }
}

/* Fix for Table Hover in mobile */
.custom-table :deep(tbody tr:hover) {
  background-color: white !important;
  transform: translateY(-2px);
  transition: transform 0.2s ease;
}
</style>