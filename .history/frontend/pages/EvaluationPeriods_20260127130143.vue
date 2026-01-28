<template>
  <v-container fluid class="pa-2 pa-sm-4 bg-slate-50 min-h-screen">
    <v-card elevation="2" rounded="xl" class="mb-4 overflow-hidden border-0 bg-gradient-teal">
      <v-toolbar color="transparent" class="px-4" height="75" theme="dark">
        <template v-slot:prepend>
          <v-avatar color="white" rounded="lg" size="48" class="elevation-2">
            <v-icon color="teal-darken-2" size="30">mdi-calendar-sync</v-icon>
          </v-avatar>
        </template>
        
        <v-toolbar-title class="ml-3">
          <div class="text-h6 font-weight-black letter-spacing-1">Evaluation Periods</div>
          <div class="text-caption opacity-80 font-weight-medium">จัดการกำหนดเวลารอบการประเมิน</div>
        </v-toolbar-title>

        <v-spacer></v-spacer>

        <v-btn
          color="white"
          variant="elevated"
          prepend-icon="mdi-plus-thick"
          rounded="pill"
          elevation="4"
          class="px-6 font-weight-bold text-teal-darken-3 action-btn-hover"
          @click="openDialog()"
        >
          <span class="d-none d-sm-inline">สร้างรอบใหม่</span>
          <span class="d-inline d-sm-none">เพิ่ม</span>
        </v-btn>
      </v-toolbar>
    </v-card>

    <v-card elevation="3" rounded="xl" class="border-thin overflow-hidden">
      <v-data-table
        :headers="headers"
        :items="periods"
        :loading="loading"
        hover
        density="comfortable"
        class="modern-data-table"
      >
        <template v-slot:item.code="{ item }">
          <div class="py-2">
            <v-chip size="small" color="teal-darken-1" variant="flat" class="font-weight-black px-3" rounded="lg">
              {{ item.code }}
            </v-chip>
          </div>
        </template>

        <template v-slot:item.buddhist_year="{ item }">
          <span class="font-weight-bold text-slate-600">{{ item.buddhist_year }}</span>
        </template>

        <template v-slot:item.name_th="{ item }">
          <div class="font-weight-bold text-indigo-darken-3 text-truncate max-w-200">
            {{ item.name_th }}
          </div>
        </template>

        <template v-slot:item.period_date="{ item }">
          <div class="date-badge-container my-1">
            <div class="d-flex align-center mb-1">
              <v-icon size="14" color="teal" class="me-2">mdi-calendar-check</v-icon>
              <span class="text-caption font-weight-bold">{{ formatDate(item.start_date) }}</span>
            </div>
            <div class="d-flex align-center">
              <v-icon size="14" color="pink-lighten-1" class="me-2">mdi-calendar-remove</v-icon>
              <span class="text-caption font-weight-bold">{{ formatDate(item.end_date) }}</span>
            </div>
          </div>
        </template>

        <template v-slot:item.is_active="{ item }">
          <div class="status-wrapper">
            <v-switch
              v-model="item.is_active"
              :model-value="item.is_active === 1 || item.is_active === true"
              color="success"
              hide-details
              density="compact"
              inset
              class="custom-switch"
              @update:model-value="toggleStatus(item)"
            ></v-switch>
          </div>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="d-flex justify-end ga-1">
            <v-btn
              icon="mdi-pencil-box-outline"
              size="36"
              variant="text"
              color="amber-darken-3"
              @click="openDialog(item)"
            ></v-btn>
            <v-btn
              icon="mdi-delete-sweep-outline"
              size="36"
              variant="text"
              color="red-lighten-1"
              @click="deletePeriod(item.id)"
            ></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
          <div class="pa-12 text-center">
            <v-img src="https://cdn-icons-png.flaticon.com/512/7486/7486744.png" height="80" class="opacity-20 mb-4 mx-auto"></v-img>
            <p class="text-grey font-weight-medium">ยังไม่มีข้อมูลรอบการประเมินในระบบ</p>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog v-model="dialog" max-width="550px" transition="scale-transition" persistent>
      <v-card rounded="xl" class="dialog-card shadow-2xl">
        <div :class="isEditing ? 'bg-amber-darken-1' : 'bg-teal-darken-2'" class="pa-5 d-flex align-center text-white">
          <v-icon size="32" class="me-3">{{ isEditing ? 'mdi-edit' : 'mdi-plus-circle-outline' }}</v-icon>
          <div>
            <div class="text-h6 font-weight-bold">{{ isEditing ? 'แก้ไขข้อมูลรอบ' : 'เปิดรอบการประเมินใหม่' }}</div>
            <div class="text-caption opacity-80">กรุณากรอกข้อมูลให้ครบถ้วนเพื่อดำเนินการ</div>
          </div>
          <v-spacer></v-spacer>
          <v-btn icon="mdi-close" variant="text" size="small" @click="dialog = false"></v-btn>
        </div>

        <v-card-text class="pa-6">
          <v-form ref="form" v-model="valid">
            <v-row dense>
              <v-col cols="12" sm="7">
                <v-text-field
                  v-model="formModel.code"
                  label="รหัสรอบประเมิน"
                  placeholder="เช่น 1/2568"
                  variant="outlined"
                  density="comfortable"
                  color="teal-darken-1"
                  rounded="lg"
                  :rules="[v => !!v || 'จำเป็นต้องกรอกรหัส']"
                ></v-text-field>
              </v-col>
              <v-col cols="12" sm="5">
                <v-text-field
                  v-model="formModel.buddhist_year"
                  label="ปี พ.ศ."
                  type="number"
                  variant="outlined"
                  density="comfortable"
                  color="teal-darken-1"
                  rounded="lg"
                  :rules="[v => !!v || 'ระบุปี']"
                ></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-text-field
                  v-model="formModel.name_th"
                  label="ชื่อรอบการประเมิน (TH)"
                  variant="outlined"
                  density="comfortable"
                  color="teal-darken-1"
                  rounded="lg"
                  :rules="[v => !!v || 'ระบุชื่อรอบ']"
                ></v-text-field>
              </v-col>
              <v-col cols="12" sm="6">
                <v-text-field
                  v-model="formModel.start_date"
                  label="วันที่เริ่มต้น"
                  type="date"
                  variant="filled"
                  density="comfortable"
                  rounded="lg"
                  color="teal"
                ></v-text-field>
              </v-col>
              <v-col cols="12" sm="6">
                <v-text-field
                  v-model="formModel.end_date"
                  label="วันที่สิ้นสุด"
                  type="date"
                  variant="filled"
                  density="comfortable"
                  rounded="lg"
                  color="teal"
                ></v-text-field>
              </v-col>
              <v-col cols="12">
                <div class="bg-slate-50 pa-3 rounded-lg border-dashed">
                  <v-checkbox
                    v-model="formModel.is_active"
                    label="ตั้งเป็นรอบปัจจุบัน (Active Status)"
                    color="success"
                    hide-details
                    density="compact"
                  ></v-checkbox>
                </div>
              </v-col>
            </v-row>
          </v-form>
        </v-card-text>

        <v-divider></v-divider>

        <v-card-actions class="pa-6">
          <v-btn variant="text" color="grey-darken-1" rounded="pill" class="px-6 font-weight-bold" @click="dialog = false">ยกเลิก</v-btn>
          <v-spacer></v-spacer>
          <v-btn 
            :color="isEditing ? 'amber-darken-3' : 'teal-darken-2'" 
            variant="elevated" 
            rounded="pill" 
            class="px-10 font-weight-bold"
            elevation="6"
            @click="savePeriod"
          >
            {{ isEditing ? 'อัปเดตข้อมูล' : 'สร้างข้อมูล' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import axios from 'axios';

// --- State Variables (คงเดิม) ---
const periods = ref([]);
const loading = ref(false);
const dialog = ref(false);
const valid = ref(false);
const formModel = ref({
  id: null,
  code: '',
  name_th: '',
  buddhist_year: new Date().getFullYear() + 543,
  start_date: '',
  end_date: '',
  is_active: false
});

const headers = [
  { title: 'รหัส', key: 'code', width: '100px', sortable: true },
  { title: 'ปี (พ.ศ.)', key: 'buddhist_year', align: 'center', width: '90px' },
  { title: 'ชื่อรอบการประเมิน', key: 'name_th', minWidth: '180px' },
  { title: 'ระยะเวลา', key: 'period_date', sortable: false, minWidth: '160px' },
  { title: 'สถานะ', key: 'is_active', align: 'center', width: '100px' },
  { title: 'จัดการ', key: 'actions', align: 'end', sortable: false, width: '110px' },
];

const isEditing = computed(() => !!formModel.value.id);

// --- API Methods (คงเดิม) ---
const getAuthHeader = () => {
  const token = localStorage.getItem('token');
  return { headers: { Authorization: `Bearer ${token}` } };
};

const fetchPeriods = async () => {
  loading.value = true;
  try {
    const res = await axios.get('http://localhost:7000/api/admin/periods', getAuthHeader());
    periods.value = res.data;
  } catch (error) {
    console.error("Error fetching periods:", error);
  } finally {
    loading.value = false;
  }
};

const savePeriod = async () => {
  if (!formModel.value.code || !formModel.value.name_th) return;
  try {
    const payload = { ...formModel.value };
    payload.is_active = payload.is_active ? 1 : 0; 
    if (isEditing.value) {
      await axios.put(`http://localhost:7000/api/admin/periods/${payload.id}`, payload, getAuthHeader());
    } else {
      await axios.post('http://localhost:7000/api/admin/periods', payload, getAuthHeader());
    }
    dialog.value = false;
    fetchPeriods();
  } catch (error) {
    alert('บันทึกไม่สำเร็จ: ' + (error.response?.data?.message || error.message));
  }
};

const deletePeriod = async (id) => {
  if (!confirm('ยืนยันการลบรอบการประเมินนี้?')) return;
  try {
    await axios.delete(`http://localhost:7000/api/admin/periods/${id}`, getAuthHeader());
    fetchPeriods();
  } catch (error) {
    alert('ลบไม่สำเร็จ: ' + error.message);
  }
};

const toggleStatus = async (item) => {
  try {
    const newStatus = item.is_active ? 1 : 0;
    await axios.put(`http://localhost:7000/api/admin/periods/${item.id}/status`, { 
      is_active: newStatus 
    }, getAuthHeader());
    fetchPeriods();
  } catch (error) {
    console.error("Toggle error:", error);
    item.is_active = !item.is_active;
  }
};

const openDialog = (item = null) => {
  if (item) {
    formModel.value = { 
      ...item,
      start_date: item.start_date ? item.start_date.split('T')[0] : '',
      end_date: item.end_date ? item.end_date.split('T')[0] : '',
      is_active: item.is_active === 1 || item.is_active === true
    };
  } else {
    formModel.value = {
      id: null,
      code: '',
      name_th: '',
      buddhist_year: new Date().getFullYear() + 543,
      start_date: '',
      end_date: '',
      is_active: false
    };
  }
  dialog.value = true;
};

const formatDate = (dateStr) => {
  if (!dateStr) return '-';
  const date = new Date(dateStr);
  return date.toLocaleDateString('th-TH', { day: '2-digit', month: 'short', year: 'numeric' });
};

onMounted(() => {
  fetchPeriods();
});

definePageMeta({
  middleware: 'auth'
})
</script>

<style scoped>
/* 🖌️ Custom Styles for Extra "Tung" */
.bg-gradient-teal {
  background: linear-gradient(135deg, #00796b 0%, #004d40 100%) !important;
}

.bg-slate-50 { background-color: #f8fafc !important; }
.text-slate-600 { color: #475569; }
.border-thin { border: 1px solid rgba(0, 0, 0, 0.08) !important; }
.border-dashed { border: 1px dashed #cbd5e1 !important; }
.letter-spacing-1 { letter-spacing: 1px; }

/* Table Styling */
.modern-data-table :deep(thead) {
  background-color: #f1f5f9;
}
.modern-data-table :deep(th) {
  text-transform: uppercase;
  font-weight: 800 !important;
  font-size: 0.75rem !important;
  color: #64748b !important;
  letter-spacing: 0.5px;
}

.date-badge-container {
  background-color: #f1f5f9;
  padding: 6px 10px;
  border-radius: 12px;
  border: 1px solid #e2e8f0;
  display: inline-block;
  min-width: 140px;
}

.max-w-200 { max-width: 200px; }

/* Switch & Controls */
.custom-switch :deep(.v-selection-control__input) {
  transform: scale(0.9);
}

/* Animations & Effects */
.action-btn-hover:hover {
  transform: scale(1.05);
  transition: transform 0.2s ease;
}

.dialog-card {
  overflow: hidden;
  backdrop-filter: blur(10px);
}

/* Responsive Fix for 640x800 */
@media (max-width: 640px) {
  .v-toolbar-title {
    font-size: 1rem !important;
  }
  
  .modern-data-table :deep(.v-data-table__wrapper) {
    max-height: 520px; /* คุมความสูงไม่ให้เกิน 800px ของจอ */
    overflow-y: auto;
  }
  
  /* บีบคอลัมน์วันที่ให้เล็กลงในจอแคบ */
  .date-badge-container {
    min-width: 120px;
    padding: 4px 8px;
  }
}
</style>