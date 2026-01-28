<template>
  <v-container fluid class="pa-2 pa-sm-4 bg-grey-lighten-4 min-h-screen">
    <v-card class="mb-4 elevation-1 border-thin" rounded="xl">
      <div class="pa-4 d-flex align-center justify-space-between">
        <div>
          <h1 class="text-h6 font-weight-black text-indigo-darken-3">User Management</h1>
          <div class="text-caption text-grey">จัดการข้อมูลและสิทธิ์การเข้าถึงระบบ</div>
        </div>
        <v-btn 
          color="indigo-accent-3" 
          prepend-icon="mdi-plus" 
          rounded="lg" 
          @click="add" 
          class="text-none font-weight-bold"
          elevation="2"
        >
          Add User
        </v-btn>
      </div>
    </v-card>

    <v-card elevation="0" rounded="xl" class="border-thin overflow-hidden">
      <div class="horizontal-scroll-container">
        <v-data-table
          :headers="headers"
          :items="users"
          :loading="loading"
          hover
          density="comfortable"
          class="modern-horizontal-table"
        >
          <template v-slot:item.email="{ value }">
            <span class="text-body-2 font-weight-medium text-indigo-darken-1">{{ value }}</span>
          </template>

          <template v-slot:item.role="{ value }">
            <v-chip size="small" :color="getRoleColor(value)" variant="tonal" class="font-weight-bold">
              <v-icon start size="14" :icon="getRoleIcon(value)"></v-icon>
              {{ value }}
            </v-chip>
          </template>

          <template v-slot:item.status="{ value }">
            <v-chip
              :color="value === 'active' ? 'success' : 'error'"
              size="x-small"
              variant="flat"
              rounded="pill"
              class="px-3"
            >
              {{ value }}
            </v-chip>
          </template>

          <template v-slot:item.actions="{ item }">
            <div class="d-flex ga-1">
              <v-btn icon="mdi-pencil-outline" size="30" variant="text" color="indigo" @click="edit(item)"></v-btn>
              <v-btn icon="mdi-trash-can-outline" size="30" variant="text" color="red-lighten-1" @click="remove(item.id)"></v-btn>
            </div>
          </template>
        </v-data-table>
      </div>
    </v-card>

    <v-dialog v-model="dialog" fullscreen transition="dialog-bottom-transition" persistent>
      <v-card class="bg-grey-lighten-5">
        <v-toolbar color="white" flat border>
          <v-btn icon="mdi-close" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-indigo-darken-3">
            {{ isEditing ? 'Edit User' : 'New User' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn variant="text" color="indigo-accent-3" class="font-weight-bold" @click="save">บันทึกข้อมูล</v-btn>
        </v-toolbar>
        <v-card-text class="pa-4">
          <v-row justify="center">
            <v-col cols="12" sm="8" md="6">
              <v-card variant="outlined" rounded="xl" class="pa-5 bg-white mb-4">
                <v-text-field v-model="formModel.email" label="Email" variant="outlined" density="comfortable" class="mb-2"></v-text-field>
                <v-text-field v-model="formModel.name_th" label="ชื่อไทย" variant="outlined" density="comfortable"></v-text-field>
              </v-card>
              <v-card variant="outlined" rounded="xl" class="pa-5 bg-white">
                <v-select v-model="formModel.role" :items="['admin', 'evaluatee', 'evaluator']" label="Role" variant="outlined" density="comfortable" class="mb-2"></v-select>
                <v-select v-model="formModel.status" :items="['active', 'disabled']" label="Status" variant="outlined" density="comfortable"></v-select>
              </v-card>
            </v-col>
          </v-row>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'

const users = ref([])
const loading = ref(false)
const dialog = ref(false)
const visible = ref(false)

const headers = [
  { title: 'USER / EMAIL', key: 'email', minWidth: '200px' },
  { title: 'FULL NAME', key: 'name_th', minWidth: '180px' },
  { title: 'ROLE', key: 'role', align: 'center', minWidth: '120px' },
  { title: 'STATUS', key: 'status', align: 'center', minWidth: '100px' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false, minWidth: '100px' },
]

const formModel = ref({ id: null, email: '', name_th: '', status: 'active', role: 'evaluatee' })
const isEditing = computed(() => !!formModel.value.id)

const getRoleIcon = (role) => role === 'admin' ? 'mdi-shield-check' : 'mdi-account'
const getRoleColor = (role) => role === 'admin' ? 'indigo' : 'blue-grey'

// Logic API (fetchData, save, remove) ใส่ตามความเดิมของคุณ
const fetchData = async () => {
  loading.value = true
  try {
    const token = localStorage.getItem('token')
    const { data } = await axios.get("http://localhost:7000/api/admin/users", {
      headers: { Authorization: `Bearer ${token}` }
    })
    users.value = data
  } catch (e) { console.error(e) }
  finally { loading.value = false }
}

onMounted(fetchData)
const add = () => { formModel.value = { id: null, email: '', name_th: '', status: 'active', role: 'evaluatee' }; dialog.value = true }
const edit = (item) => { formModel.value = { ...item }; dialog.value = true }
</script>

<style scoped>
.min-h-screen { min-height: 100vh; }
.border-thin { border: 1px solid rgba(0, 0, 0, 0.08) !important; }

/* เทคนิคจัดแนวนอน */
.horizontal-scroll-container {
  width: 100%;
  overflow-x: auto; /* เปิดให้เลื่อนซ้ายขวา */
  -webkit-overflow-scrolling: touch;
}

.modern-horizontal-table {
  min-width: 700px; /* บังคับความกว้างให้ตารางยืดออกไปไม่โดนบีบ */
}

/* บังคับไม่ให้ Vue ปรับเป็น Mobile View แบบ Stack */
@media (max-width: 640px) {
  :deep(.v-data-table__table) {
    display: table !important;
  }
  :deep(.v-data-table__thead) {
    display: table-header-group !important;
  }
  :deep(.v-data-table__tr) {
    display: table-row !important;
  }
  :deep(.v-data-table__td) {
    display: table-cell !important;
    white-space: nowrap; /* ป้องกันข้อความขึ้นบรรทัดใหม่ */
  }
}
</style>