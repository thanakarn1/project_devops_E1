<template>
  <v-container fluid class="pa-2 pa-sm-4">
    <v-card elevation="4" rounded="lg">
      <v-data-table 
        :headers="headers" 
        :items="users" 
        :loading="loading" 
        hover 
        density="comfortable"
        class="responsive-table"
      >
        <template v-slot:top>
          <v-toolbar color="indigo-darken-1" flat rounded="t-lg" class="px-2">
            <v-toolbar-title class="font-weight-bold text-subtitle-1 text-sm-h6">
              <v-icon icon="mdi-account-group" start></v-icon>
              <span class="d-none d-sm-inline">รายชื่อผู้ใช้งาน (Admin List)</span>
              <span class="d-inline d-sm-none">ผู้ใช้งาน</span>
            </v-toolbar-title>

            <v-spacer></v-spacer>

            <v-btn 
              class="text-none" 
              color="white" 
              variant="flat" 
              prepend-icon="mdi-plus-circle" 
              rounded="pill"
              @click="add"
            >
              <span class="d-none d-sm-inline">Add New User</span>
              <span class="d-inline d-sm-none">Add</span>
            </v-btn>
          </v-toolbar>
        </template>

        <template v-slot:item.status="{ value }">
          <v-chip 
            :color="value === 'active' ? 'success' : 'grey'" 
            class="text-uppercase font-weight-bold"
            size="x-small" 
            variant="flat" 
            prepend-icon="mdi-circle-medium"
          >
            {{ value }}
          </v-chip>
        </template>

        <template v-slot:item.created_at="{ value }">
          <span class="text-caption">{{ new Date(value).toLocaleDateString('th-TH') }}</span>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="d-flex ga-1 justify-end">
            <v-btn icon="mdi-pencil" size="x-small" color="amber-darken-2" variant="text" @click="edit(item)"></v-btn>
            <v-btn icon="mdi-delete" size="x-small" color="red-lighten-1" variant="text" @click="remove(item.id)"></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
          <div class="pa-10 text-center">
            <v-icon icon="mdi-alert-circle-outline" size="64" color="grey-lighten-1" class="mb-2"></v-icon>
            <div class="text-h6 text-medium-emphasis mb-2">ไม่พบข้อมูลในระบบ</div>
            <v-btn prepend-icon="mdi-refresh" rounded="pill" color="indigo" variant="outlined" @click="fetchData">
              Reload Data
            </v-btn>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog v-model="dialog" max-width="600" transition="dialog-bottom-transition" persistent>
      <v-card rounded="xl">
        <v-toolbar :color="isEditing ? 'amber-darken-1' : 'indigo'" theme="dark">
          <v-toolbar-title class="text-h6 font-weight-bold">
            <v-icon :icon="isEditing ? 'mdi-pencil-box' : 'mdi-account-plus'" start></v-icon>
            {{ isEditing ? 'Edit User' : 'New User' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon="mdi-close" variant="text" @click="dialog = false"></v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-6">
          <v-form @submit.prevent="save">
            <v-row dense>
              <v-col cols="12">
                <v-text-field 
                  v-model="formModel.email" 
                  label="Email Address" 
                  prepend-inner-icon="mdi-email-outline"
                  variant="outlined" 
                  color="indigo" 
                  density="comfortable"
                  hide-details="auto"
                  class="mb-3"
                ></v-text-field>
              </v-col>

              <v-col cols="12" sm="6">
                <v-select 
                  v-model="formModel.status" 
                  label="Status" 
                  :items="['active', 'disabled']"
                  prepend-inner-icon="mdi-toggle-switch-outline" 
                  variant="outlined" 
                  color="indigo"
                  density="comfortable"
                  hide-details="auto"
                  class="mb-3"
                ></v-select>
              </v-col>

              <v-col cols="12" sm="6">
                <v-select 
                  v-model="formModel.role" 
                  label="Role" 
                  :items="['admin', 'evaluatee', 'evaluator']"
                  prepend-inner-icon="mdi-badge-account-outline" 
                  variant="outlined" 
                  color="indigo"
                  density="comfortable"
                  hide-details="auto"
                  class="mb-3"
                ></v-select>
              </v-col>

              <v-col cols="12" sm="6">
                <v-select 
                  v-model="formModel.department_id" 
                  label="Department" 
                  :items="departmentList"
                  item-title="name_th" 
                  item-value="id" 
                  prepend-inner-icon="mdi-domain" 
                  variant="outlined" 
                  color="indigo"
                  density="comfortable" 
                  clearable
                  hide-details="auto"
                  class="mb-3"
                ></v-select>
              </v-col>

              <v-col cols="12" sm="6">
                <v-select 
                  v-model="formModel.org_group_id" 
                  label="Org Group" 
                  :items="orgGroupList"
                  item-title="name_th" 
                  item-value="id" 
                  prepend-inner-icon="mdi-office-building-cog" 
                  variant="outlined"
                  color="indigo" 
                  density="comfortable" 
                  clearable
                  hide-details="auto"
                  class="mb-3"
                ></v-select>
              </v-col>

              <v-col cols="12">
                <v-text-field 
                  v-model="formModel.name_th" 
                  label="ชื่อภาษาไทย" 
                  prepend-inner-icon="mdi-account-outline"
                  variant="outlined" 
                  color="indigo" 
                  density="comfortable"
                  hide-details="auto"
                  class="mb-3"
                ></v-text-field>
              </v-col>

              <v-col cols="12">
                <v-text-field 
                  v-model="formModel.password_hash" 
                  label="Password" 
                  :type="visible ? 'text' : 'password'"
                  :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'" 
                  @click:append-inner="visible = !visible"
                  prepend-inner-icon="mdi-lock-outline" 
                  variant="outlined" 
                  color="indigo"
                  :hint="isEditing ? 'ปล่อยว่างหากไม่ต้องการเปลี่ยนรหัสผ่าน' : 'กำหนดรหัสผ่านเริ่มต้น'" 
                  persistent-hint
                  density="comfortable"
                ></v-text-field>
              </v-col>
            </v-row>
          </v-form>
        </v-card-text>

        <v-divider></v-divider>

        <v-card-actions class="pa-4 bg-grey-lighten-5">
          <v-btn text="Cancel" variant="text" color="grey-darken-1" @click="dialog = false"></v-btn>
          <v-spacer></v-spacer>
          <v-btn 
            :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'" 
            variant="elevated" 
            rounded="pill" 
            class="px-6"
            @click="save"
          >
            {{ isEditing ? 'Update' : 'Save' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { onMounted, ref, computed } from 'vue'
import { useRouter } from 'vue-router'
import axios from 'axios'

// --- State ---
const router = useRouter()
const users = ref([])
const loading = ref(false)
const dialog = ref(false)
const visible = ref(false)
const departmentList = ref([])
const orgGroupList = ref([])

// Responsive Headers
const headers = [
  { title: 'EMAIL', key: 'email', minWidth: '150px' },
  { title: 'ชื่อไทย', key: 'name_th', minWidth: '150px' },
  { title: 'ROLE', key: 'role', align: 'center', minWidth: '100px' },
  { title: 'STATUS', key: 'status', align: 'center', minWidth: '100px' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false, minWidth: '100px' },
]

const formModel = ref({
  id: null,
  email: '',
  name_th: '',
  password_hash: '',
  status: 'active',
  role: 'evaluatee',
  department_id: null,
  org_group_id: null
})

const isEditing = computed(() => !!formModel.value.id)

// --- Logic ---
function resetForm() {
  formModel.value = {
    id: null, email: '', name_th: '', password_hash: '',
    status: 'active', role: 'evaluatee', department_id: null, org_group_id: null
  }
}

async function checkAuth() {
  const token = localStorage.getItem('token');
  const userStr = localStorage.getItem('user_info');
  if (!token) {
    router.push('/login');
    return false;
  }
  if (userStr) {
    const user = JSON.parse(userStr);
    if (user.role !== 'admin') {
      router.push('/');
      return false;
    }
  }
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
    if (error.response?.status === 403) router.push('/login');
  } finally {
    loading.value = false;
  }
}

const fetchMasterData = async () => {
  try {
    const token = localStorage.getItem('token');
    const [deptRes, orgRes] = await Promise.all([
      axios.get("http://localhost:7000/api/admin/departments", { headers: { Authorization: `Bearer ${token}` } }),
      axios.get("http://localhost:7000/api/admin/org-groups", { headers: { Authorization: `Bearer ${token}` } })
    ]);
    departmentList.value = deptRes.data;
    orgGroupList.value = orgRes.data;
  } catch (error) {
    console.error(error);
  }
}

function add() { resetForm(); dialog.value = true; }
function edit(item) { formModel.value = { ...item, password_hash: '' }; dialog.value = true; }

async function remove(id) {
  if (!confirm("แน่ใจนะว่าจะลบผู้ใช้นี้?")) return;
  try {
    const token = localStorage.getItem('token');
    await axios.delete(`http://localhost:7000/api/admin/users/${id}`, {
      headers: { Authorization: `Bearer ${token}` }
    });
    fetchData();
  } catch (error) {
    alert('ลบไม่สำเร็จ');
  }
}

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
    alert('บันทึกไม่สำเร็จ: ' + (error.response?.data?.message || error.message));
  }
}

onMounted(() => {
  checkAuth().then(isAuth => {
    if (isAuth) {
      fetchData();
      fetchMasterData();
    }
  });
})

definePageMeta({ middleware: 'auth' })
</script>

<style scoped>
/* ปรับแต่ง Table ให้รองรับการเลื่อนในมือถือ */
.responsive-table :deep(.v-table__wrapper) {
  overflow-x: auto;
}

/* เพิ่มระยะห่างบรรทัดเล็กน้อยในมือถือ */
@media (max-width: 600px) {
  .v-toolbar-title {
    font-size: 0.9rem !important;
  }
}
</style>