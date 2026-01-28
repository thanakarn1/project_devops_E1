<template>
  <v-container fluid class="pa-2 pa-sm-4 bg-grey-lighten-4 min-h-screen">
    <v-row justify="center">
      <v-col cols="12" class="d-flex align-center justify-space-between mb-2">
        <div>
          <h1 class="text-h5 font-weight-black text-indigo-darken-3">User Management</h1>
          <p class="text-caption text-grey-darken-1">จัดการข้อมูลผู้ใช้งานและสิทธิ์การเข้าถึง</p>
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

    <v-card elevation="0" rounded="xl" class="border">
      <v-data-table
        :headers="headers"
        :items="users"
        :loading="loading"
        class="custom-table"
        :items-per-page="10"
      >
        <template v-slot:item.status="{ value }">
          <v-chip
            :color="value === 'active' ? 'emerald' : 'rose'"
            variant="flat"
            size="small"
            class="font-weight-bold px-3"
            rounded="pill"
          >
            <v-icon start size="10" icon="mdi-circle"></v-icon>
            {{ value }}
          </v-chip>
        </template>

        <template v-slot:item.role="{ value }">
          <div class="d-flex align-center">
            <v-avatar size="24" :color="getRoleColor(value)" class="me-2">
              <v-icon size="14" color="white" :icon="getRoleIcon(value)"></v-icon>
            </v-avatar>
            <span class="text-body-2 font-weight-medium">{{ value }}</span>
          </div>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="d-flex justify-end ga-2">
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
              color="error"
              variant="tonal"
              rounded="lg"
              @click="remove(item.id)"
            ></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
          <div class="pa-12 text-center">
            <v-img
              src="https://cdn.vuetifyjs.com/images/cards/cooking.png"
              height="120"
              class="mb-4 opacity-20"
            ></v-img>
            <div class="text-h6 text-disabled">ไม่พบข้อมูลในระบบ</div>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog v-model="dialog" fullscreen sm:max-width="500" transition="dialog-bottom-transition" persistent>
      <v-card class="bg-grey-lighten-4">
        <v-toolbar color="white" elevation="1">
          <v-btn icon="mdi-close" @click="dialog = false"></v-btn>
          <v-toolbar-title class="font-weight-black text-indigo-darken-3">
            {{ isEditing ? 'Edit User Profile' : 'Register New User' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn
            variant="text"
            color="indigo-accent-3"
            class="font-weight-bold"
            @click="save"
          >
            DONE
          </v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-8">
          <v-form @submit.prevent="save">
            <v-card elevation="0" rounded="xl" class="pa-6 border mb-4">
              <p class="text-subtitle-2 font-weight-bold mb-4 text-indigo">Account Information</p>
              <v-row dense>
                <v-col cols="12">
                  <v-text-field
                    v-model="formModel.email"
                    label="Email Address"
                    variant="filled"
                    rounded="lg"
                    bg-color="white"
                    prepend-inner-icon="mdi-email-outline"
                  ></v-text-field>
                </v-col>
                <v-col cols="12">
                  <v-text-field
                    v-model="formModel.name_th"
                    label="Full Name (Thai)"
                    variant="filled"
                    rounded="lg"
                    bg-color="white"
                    prepend-inner-icon="mdi-account-circle-outline"
                  ></v-text-field>
                </v-col>
              </v-row>
            </v-card>

            <v-card elevation="0" rounded="xl" class="pa-6 border mb-4">
              <p class="text-subtitle-2 font-weight-bold mb-4 text-indigo">Role & Status</p>
              <v-row dense>
                <v-col cols="12" sm="6">
                  <v-select
                    v-model="formModel.role"
                    :items="['admin', 'evaluatee', 'evaluator']"
                    label="User Role"
                    variant="filled"
                    rounded="lg"
                    bg-color="white"
                  ></v-select>
                </v-col>
                <v-col cols="12" sm="6">
                  <v-select
                    v-model="formModel.status"
                    :items="['active', 'disabled']"
                    label="Account Status"
                    variant="filled"
                    rounded="lg"
                    bg-color="white"
                  ></v-select>
                </v-col>
              </v-row>
            </v-card>

            <v-card elevation="0" rounded="xl" class="pa-6 border">
              <p class="text-subtitle-2 font-weight-bold mb-4 text-indigo">Organization</p>
              <v-row dense>
                <v-col cols="12">
                  <v-select
                    v-model="formModel.department_id"
                    :items="departmentList"
                    item-title="name_th"
                    item-value="id"
                    label="Department"
                    variant="filled"
                    rounded="lg"
                    bg-color="white"
                  ></v-select>
                </v-col>
                <v-col cols="12">
                  <v-text-field
                    v-model="formModel.password_hash"
                    label="Set Password"
                    :type="visible ? 'text' : 'password'"
                    variant="filled"
                    rounded="lg"
                    bg-color="white"
                    :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
                    @click:append-inner="visible = !visible"
                  ></v-text-field>
                </v-col>
              </v-row>
            </v-card>
          </v-form>
        </v-card-text>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { onMounted, ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

// -- Logic & State เหมือนเดิม แต่เปลี่ยน Palette สี --
const router = useRouter()
const users = ref([])
const loading = ref(false)
const dialog = ref(false)
const visible = ref(false)
const departmentList = ref([])
const orgGroupList = ref([])

const headers = [
  { title: 'USER', key: 'email', align: 'start' },
  { title: 'NAME', key: 'name_th' },
  { title: 'ROLE', key: 'role', align: 'center' },
  { title: 'STATUS', key: 'status', align: 'center' },
  { title: '', key: 'actions', align: 'end', sortable: false },
]

const formModel = ref({
  id: null, email: '', name_th: '', password_hash: '',
  status: 'active', role: 'evaluatee', department_id: null, org_group_id: null
})

const isEditing = computed(() => !!formModel.value.id)

// Helper UI Functions
const getRoleIcon = (role) => {
  if (role === 'admin') return 'mdi-shield-check'
  if (role === 'evaluator') return 'mdi-account-star'
  return 'mdi-account'
}

const getRoleColor = (role) => {
  if (role === 'admin') return 'indigo-darken-2'
  if (role === 'evaluator') return 'teal-darken-1'
  return 'grey-darken-1'
}

// -- API Methods (เดิม) --
function resetForm() {
  formModel.value = { id: null, email: '', name_th: '', password_hash: '', status: 'active', role: 'evaluatee', department_id: null, org_group_id: null }
}

async function checkAuth() {
  const token = localStorage.getItem('token');
  if (!token) { router.push('/login'); return false; }
  return true;
}

const fetchData = async () => {
  loading.value = true;
  try {
    const token = localStorage.getItem('token');
    const { data } = await axios.get("http://localhost:7000/api/admin/users", {
      headers: { Authorization: `Bearer ${token}` },
    });
    users.value = data;
  } catch (error) {
    console.error(error);
  } finally {
    loading.value = false;
  }
}

const fetchMasterData = async () => {
  try {
    const token = localStorage.getItem('token');
    const [deptRes] = await Promise.all([
      axios.get("http://localhost:7000/api/admin/departments", { headers: { Authorization: `Bearer ${token}` } }),
    ]);
    departmentList.value = deptRes.data;
  } catch (e) {}
}

function add() { resetForm(); dialog.value = true; }
function edit(item) { formModel.value = { ...item, password_hash: '' }; dialog.value = true; }

async function save() {
  try {
    const token = localStorage.getItem('token');
    const headers = { Authorization: `Bearer ${token}` };
    const baseUrl = "http://localhost:7000/api/admin/users";
    if (isEditing.value) {
      await axios.put(`${baseUrl}/${formModel.value.id}`, formModel.value, { headers });
    } else {
      await axios.post(baseUrl, formModel.value, { headers });
    }
    dialog.value = false;
    fetchData();
  } catch (error) {
    alert('Failed to save');
  }
}

async function remove(id) {
  if (!confirm("Are you sure?")) return;
  try {
    const token = localStorage.getItem('token');
    await axios.delete(`http://localhost:7000/api/admin/users/${id}`, { headers: { Authorization: `Bearer ${token}` } });
    fetchData();
  } catch (e) {}
}

onMounted(() => {
  checkAuth().then(isAuth => {
    if (isAuth) { fetchData(); fetchMasterData(); }
  });
})
</script>

<style scoped>
/* สไตล์ที่ทำให้เหมาะกับหน้าจอขนาดเล็กและ UI สมัยใหม่ */

.min-h-screen { min-height: 100vh; }

/* ปรับแต่ง Table ให้ดูเป็นระเบียบ */
.custom-table {
  background: white !important;
}

/* ซ่อนคอลัมน์ที่ไม่จำเป็นมากบนจอเล็กมากๆ */
@media (max-width: 480px) {
  .custom-table :deep(th:nth-child(2)), 
  .custom-table :deep(td:nth-child(2)) {
    display: none;
  }
}

/* เมื่อหน้าจอแคบ (เช่น 640px) ปรับ Row ให้ดูคล้าย Card */
@media (max-width: 640px) {
  .custom-table :deep(.v-data-table__tr) {
    display: block;
    border-bottom: 1px solid #eee !important;
    padding: 10px 0;
  }
  .custom-table :deep(.v-data-table__td) {
    display: block;
    text-align: left !important;
    border-bottom: none !important;
    padding: 4px 16px !important;
  }
  .custom-table :deep(.v-data-table__td::before) {
    content: attr(data-label);
    font-weight: bold;
    display: block;
    font-size: 0.7rem;
    color: #999;
    text-transform: uppercase;
  }
}

/* สีพิเศษ */
.text-indigo { color: #3f51b5; }
.bg-emerald { background-color: #ecfdf5 !important; color: #059669 !important; }
.bg-rose { background-color: #fff1f2 !important; color: #e11d48 !important; }

/* กำหนดขนาด Max สำหรับ 640x800 */
.v-container {
  max-width: 640px;
  margin: 0 auto;
}
</style>