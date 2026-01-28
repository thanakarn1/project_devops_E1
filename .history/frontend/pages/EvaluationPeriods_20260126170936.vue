<template>
  <v-container fluid class="pa-2 pa-sm-4">
    <v-card elevation="4" rounded="lg">
      <v-data-table 
        :headers="headers" 
        :items="periods" 
        :loading="loading"
        hover 
        density="comfortable"
        class="responsive-table"
      >
        <template v-slot:top>
          <v-toolbar color="teal-darken-1" flat rounded="t-lg" class="px-2">
            <v-toolbar-title class="font-weight-bold text-subtitle-1 text-sm-h6">
              <v-icon icon="mdi-calendar-clock" start></v-icon>
              <span class="d-none d-sm-inline">จัดการรอบการประเมิน (Evaluation Periods)</span>
              <span class="d-inline d-sm-none">รอบการประเมิน</span>
            </v-toolbar-title>
            <v-spacer></v-spacer>
            <v-btn 
              color="white" 
              variant="flat" 
              prepend-icon="mdi-plus-circle" 
              rounded="pill"
              class="text-none"
              size="small"
              @click="openDialog()"
            >
              <span class="d-none d-sm-inline">เปิดรอบประเมินใหม่</span>
              <span class="d-inline d-sm-none">เปิดรอบใหม่</span>
            </v-btn>
          </v-toolbar>
        </template>

        <template v-slot:item.period_date="{ item }">
          <div class="text-caption py-1">
            <div class="d-flex align-center">
              <v-icon size="14" color="success" class="me-1">mdi-play-circle-outline</v-icon>
              เริ่ม: {{ formatDate(item.start_date) }}
            </div>
            <div class="d-flex align-center mt-1">
              <v-icon size="14" color="error" class="me-1">mdi-stop-circle-outline</v-icon>
              สิ้นสุด: {{ formatDate(item.end_date) }}
            </div>
          </div>
        </template>

        <template v-slot:item.is_active="{ item }">
          <div class="d-flex align-center justify-start justify-sm-center">
            <v-switch
              v-model="item.is_active"
              :model-value="item.is_active === 1 || item.is_active === true"
              color="success"
              hide-details
              density="compact"
              inset
              @update:model-value="toggleStatus(item)"
            ></v-switch>
          </div>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="d-flex justify-end ga-1">
            <v-btn icon="mdi-pencil" size="x-small" variant="text" color="amber-darken-2" @click="openDialog(item)"></v-btn>
            <v-btn icon="mdi-delete" size="x-small" variant="text" color="red-lighten-1" @click="deletePeriod(item.id)"></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
          <div class="pa-10 text-center text-medium-emphasis">
            <v-icon size="64" color="grey-lighten-2" class="mb-4">mdi-calendar-remove</v-icon>
            <p>ไม่พบข้อมูลรอบการประเมิน</p>
          </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog v-model="dialog" max-width="600px" transition="dialog-bottom-transition" persistent>
      <v-card rounded="xl">
        <v-toolbar :color="isEditing ? 'amber-darken-1' : 'teal'" theme="dark">
          <v-toolbar-title class="text-h6 font-weight-bold">
            <v-icon :icon="isEditing ? 'mdi-pencil' : 'mdi-plus-circle'" start></v-icon>
            {{ isEditing ? 'แก้ไขรอบการประเมิน' : 'สร้างรอบใหม่' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close" variant="text" @click="dialog = false"></v-btn>
        </v-toolbar>

        <v-card-text class="pa-4 pa-sm-6">
          <v-form ref="form" v-model="valid">
            <v-row dense>
              <v-col cols="12" sm="6">
                <v-text-field
                  v-model="formModel.code"
                  label="รหัสรอบ (Code)"
                  hint="เช่น 1/2568"
                  persistent-hint
                  variant="outlined"
                  density="comfortable"
                  color="teal"
                  :rules="[v => !!v || 'กรุณากรอกรหัส']"
                ></v-text-field>
              </v-col>

              <v-col cols="12" sm="6">
                <v-text-field
                  v-model="formModel.buddhist_year"
                  label="ปีงบประมาณ (พ.ศ.)"
                  type="number"
                  variant="outlined"
                  density="comfortable"
                  color="teal"
                  :rules="[v => !!v || 'กรุณากรอกปี พ.ศ.']"
                ></v-text-field>
              </v-col>

              <v-col cols="12">
                <v-text-field
                  v-model="formModel.name_th"
                  label="ชื่อรอบการประเมิน (ภาษาไทย)"
                  variant="outlined"
                  density="comfortable"
                  color="teal"
                  :rules="[v => !!v || 'กรุณากรอกชื่อรอบ']"
                ></v-text-field>
              </v-col>

              <v-col cols="12" sm="6">
                <v-text-field
                  v-model="formModel.start_date"
                  label="วันที่เริ่มต้น"
                  type="date"
                  variant="outlined"
                  density="comfortable"
                  color="teal"
                  :rules="[v => !!v || 'กรุณาเลือกวันเริ่มต้น']"
                ></v-text-field>
              </v-col>
              <v-col cols="12" sm="6">
                <v-text-field
                  v-model="formModel.end_date"
                  label="วันที่สิ้นสุด"
                  type="date"
                  variant="outlined"
                  density="comfortable"
                  color="teal"
                  :rules="[v => !!v || 'กรุณาเลือกวันสิ้นสุด']"
                ></v-text-field>
              </v-col>
              
              <v-col cols="12">
                <v-checkbox
                  v-model="formModel.is_active"
                  label="เปิดใช้งานทันที (Active)"
                  color="success"
                  hide-details
                ></v-checkbox>
              </v-col>
            </v-row>
          </v-form>
        </v-card-text>

        <v-divider></v-divider>

        <v-card-actions class="pa-4 bg-grey-lighten-5">
          <v-spacer class="d-none d-sm-block"></v-spacer>
          <v-btn block sm="auto" variant="text" color="grey-darken-1" @click="dialog = false" class="me-sm-2 mb-2 mb-sm-0">ยกเลิก</v-btn>
          <v-btn 
            block 
            sm="auto"
            variant="elevated" 
            :color="isEditing ? 'amber-darken-3' : 'teal-darken-1'" 
            class="px-8"
            rounded="pill"
            @click="savePeriod"
          >
            บันทึกข้อมูล
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';
import axios from 'axios';

// --- State Variables ---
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

// Headers Configuration with minWidth for horizontal scroll on smaller screens
const headers = [
  { title: 'รหัส', key: 'code', width: '90px' },
  { title: 'ปี (พ.ศ.)', key: 'buddhist_year', align: 'center', width: '90px' },
  { title: 'ชื่อรอบการประเมิน', key: 'name_th', minWidth: '180px' },
  { title: 'ระยะเวลา', key: 'period_date', sortable: false, minWidth: '160px' },
  { title: 'สถานะ', key: 'is_active', align: 'center', width: '100px' },
  { title: 'จัดการ', key: 'actions', align: 'end', sortable: false, width: '100px' },
];

const isEditing = computed(() => !!formModel.value.id);

// --- API Methods ---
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

// --- Helpers ---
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
/* Mobile Table Optimizations */
@media (max-width: 600px) {
  .responsive-table :deep(thead) {
    display: none; /* ซ่อนหัวตารางบนจอเล็ก */
  }
  .responsive-table :deep(tr) {
    display: block;
    margin-bottom: 12px;
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    padding: 8px;
  }
  .responsive-table :deep(td) {
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: none !important;
    padding: 4px 8px !important;
    height: auto !important;
  }
  /* เพิ่ม Label หน้าข้อมูลสำหรับโหมด Card */
  .responsive-table :deep(td::before) {
    content: attr(data-label);
    font-weight: bold;
    color: #666;
  }
  .responsive-table :deep(td:last-child) {
    border-top: 1px solid #f0f0f0 !important;
    margin-top: 8px;
    padding-top: 10px !important;
  }
}

/* รักษารูปแบบปุ่มใน Dialog ให้เต็มความกว้างในมือถือ */
@media (max-width: 600px) {
  .v-card-actions .v-btn {
    margin-left: 0 !important;
  }
}
</style>