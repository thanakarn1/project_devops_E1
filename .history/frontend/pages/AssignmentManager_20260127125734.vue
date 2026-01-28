<template>
  <v-container fluid class="pa-2 pa-sm-4 bg-grey-lighten-4 min-h-screen">
    <v-row>
      <v-col cols="12" md="4">
        <v-card elevation="2" rounded="lg" class="h-100 border-t-bold">
          <v-card-item class="bg-white">
            <v-card-title class="font-weight-bold text-subtitle-1 text-sm-h6" :class="isEditing ? 'text-amber-darken-3' : 'text-indigo'">
              <v-icon :icon="isEditing ? 'mdi-pencil-box' : 'mdi-link-variant-plus'" start></v-icon>
              {{ isEditing ? 'แก้ไขการจับคู่' : 'จับคู่การประเมิน' }}
            </v-card-title>
            <v-card-subtitle class="text-caption">เลือกปี, กรรมการ และผู้รับการประเมิน</v-card-subtitle>
          </v-card-item>

          <v-divider></v-divider>

          <v-card-text class="d-flex flex-column gap-4 mt-2 pa-4 pa-sm-6">
            <v-select
              v-model="selectedPeriod"
              :items="periods"
              item-title="name_th"
              item-value="id"
              label="เลือกรอบการประเมิน"
              variant="outlined"
              color="indigo"
              prepend-inner-icon="mdi-calendar-clock"
              density="comfortable"
              :loading="loading"
              hide-details="auto"
            ></v-select>

            <v-divider class="my-1 border-opacity-50"></v-divider>

            <v-autocomplete
              v-model="form.evaluator_id"
              :items="evaluators"
              item-title="name_th"
              item-value="id"
              label="เลือกกรรมการ (Evaluator)"
              placeholder="พิมพ์ชื่อเพื่อค้นหา..."
              variant="outlined"
              color="teal"
              prepend-inner-icon="mdi-account-tie"
              density="comfortable"
              clearable
              :loading="loading"
              hide-details="auto"
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" :subtitle="'Role: ' + item.raw.role"></v-list-item>
              </template>
            </v-autocomplete>

            <v-autocomplete
              v-model="form.evaluatee_id"
              :items="evaluatees"
              item-title="name_th"
              item-value="id"
              label="เลือกผู้รับการประเมิน (Evaluatee)"
              placeholder="พิมพ์ชื่อ หรือ แผนก..."
              variant="outlined"
              color="amber-darken-3"
              prepend-inner-icon="mdi-account-school"
              density="comfortable"
              clearable
              :loading="loading"
              :custom-filter="filterByDept"
              hide-details="auto"
            >
              <template v-slot:item="{ props, item }">
                <v-list-item 
                  v-bind="props" 
                  :subtitle="item.raw.dept_name || 'ไม่ระบุแผนก'"
                ></v-list-item>
              </template>
            </v-autocomplete>

            <div class="d-flex flex-column gap-2 mt-4">
              <v-btn
                block
                :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'"
                size="large"
                rounded="pill"
                :prepend-icon="isEditing ? 'mdi-content-save-edit' : 'mdi-plus-circle'"
                :disabled="!isValidForm || loading"
                :loading="submitting"
                @click="saveAssignment"
                class="font-weight-bold"
              >
                {{ isEditing ? 'บันทึกการแก้ไข' : 'จับคู่ (Assign)' }}
              </v-btn>

              <v-btn
                v-if="isEditing"
                block
                variant="text"
                color="grey-darken-1"
                rounded="pill"
                prepend-icon="mdi-close"
                @click="cancelEdit"
              >
                ยกเลิก
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8">
        <v-card elevation="2" rounded="lg" class="h-100 overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            density="comfortable"
            hover
            class="mobile-optimized-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="white" class="px-2 py-3 flex-column flex-sm-row" height="auto">
                <v-toolbar-title class="font-weight-bold text-subtitle-1">
                  รายการจับคู่ ({{ filteredAssignments.length }})
                </v-toolbar-title>
                <v-spacer class="d-none d-sm-block"></v-spacer>
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  label="ค้นหา..."
                  single-line
                  hide-details
                  density="compact"
                  variant="outlined"
                  class="mt-3 mt-sm-0 w-100"
                  style="max-width: 100%; sm-max-width: 250px;"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-2">
                <v-avatar color="teal-lighten-5" size="36" class="mr-3 flex-shrink-0">
                  <v-icon color="teal" size="18">mdi-account-tie</v-icon>
                </v-avatar>
                <div class="text-truncate">
                  <div class="font-weight-bold text-body-2">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-grey text-truncate">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="grey-lighten-2" class="d-none d-sm-inline-flex">mdi-arrow-right</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-2">
                <v-avatar color="amber-lighten-5" size="36" class="mr-3 flex-shrink-0">
                  <v-icon color="amber-darken-3" size="18">mdi-account-school</v-icon>
                </v-avatar>
                <div class="text-truncate">
                  <div class="font-weight-bold text-body-2">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-grey text-truncate">{{ item.evaluatee_dept || '-' }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex justify-end gap-1">
                <v-tooltip text="แก้ไข" location="top">
                  <template v-slot:activator="{ props }">
                    <v-btn v-bind="props" icon="mdi-pencil-outline" variant="text" color="amber-darken-3" size="small" @click="editAssignment(item)"></v-btn>
                  </template>
                </v-tooltip>
                <v-tooltip text="ลบ" location="top">
                  <template v-slot:activator="{ props }">
                    <v-btn v-bind="props" icon="mdi-trash-can-outline" variant="text" color="red-lighten-1" size="small" @click="removeAssignment(item.id)"></v-btn>
                  </template>
                </v-tooltip>
              </div>
            </template>
            
            <template v-slot:no-data>
               <div class="pa-10 text-center text-grey">
                 <v-icon size="48" class="mb-2" color="grey-lighten-1">mdi-database-off</v-icon>
                 <p>ยังไม่มีข้อมูลการจับคู่ในระบบ</p>
               </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000" location="top right" rounded="pill">
      <v-icon start icon="mdi-information-outline"></v-icon>
      {{ snackbarText }}
      <template v-slot:actions>
        <v-btn variant="text" icon="mdi-close" @click="snackbar = false"></v-btn>
      </template>
    </v-snackbar>
  </v-container>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import axios from 'axios';

definePageMeta({
  middleware: 'auth'
})

// --- State ---
const periods = ref([]);
const evaluators = ref([]);
const evaluatees = ref([]);
const assignments = ref([]);

const selectedPeriod = ref(null);
const form = ref({ evaluator_id: null, evaluatee_id: null });
const search = ref('');
const loading = ref(false);
const submitting = ref(false);

// ✅ State สำหรับการแก้ไข
const isEditing = ref(false);
const editingId = ref(null);

const snackbar = ref(false);
const snackbarText = ref('');
const snackbarColor = ref('success');

const headers = [
  { title: 'ผู้ประเมิน (Evaluator)', key: 'evaluator', width: '40%' },
  { title: '', key: 'arrow', align: 'center', sortable: false, width: '40px' },
  { title: 'ผู้รับการประเมิน (Evaluatee)', key: 'evaluatee', width: '40%' },
  { title: 'จัดการ', key: 'actions', align: 'end', sortable: false },
];

// --- Computed ---
const filteredAssignments = computed(() => {
  if (!selectedPeriod.value) return [];
  return assignments.value.filter(a => a.period_id === selectedPeriod.value);
});

const isValidForm = computed(() => {
  return selectedPeriod.value && form.value.evaluator_id && form.value.evaluatee_id;
});

const filterByDept = (itemTitle, queryText, item) => {
    const textName = item.raw.name_th ? item.raw.name_th.toLowerCase() : '';
    const textDept = item.raw.dept_name ? item.raw.dept_name.toLowerCase() : '';
    const searchText = queryText.toLowerCase();
    return textName.indexOf(searchText) > -1 || textDept.indexOf(searchText) > -1;
};

// --- API Helpers ---
const getAuthHeader = () => {
  return { headers: { Authorization: `Bearer ${localStorage.getItem('token')}` } };
};

const fetchData = async () => {
  loading.value = true;
  try {
    const header = getAuthHeader();
    const [resPeriods, resEvaluators, resEvaluatees, resAssignments] = await Promise.all([
        axios.get('http://localhost:7000/api/admin/periods', header),
        axios.get('http://localhost:7000/api/admin/users/evaluators', header),
        axios.get('http://localhost:7000/api/admin/users/evaluatees', header),
        axios.get('http://localhost:7000/api/admin/assignments', header)
    ]);

    periods.value = resPeriods.data;
    evaluators.value = resEvaluators.data;
    evaluatees.value = resEvaluatees.data;
    assignments.value = resAssignments.data;

    // Auto-select ปีที่ Active
    const activePeriod = periods.value.find(p => p.is_active === 1 || p.active === 1);
    if (activePeriod && !selectedPeriod.value) {
        selectedPeriod.value = activePeriod.id;
    }

  } catch (error) {
    console.error("Error fetching data:", error);
    showSnackbar('โหลดข้อมูลไม่สำเร็จ', 'error');
  } finally {
    loading.value = false;
  }
};

// --- Actions ---

const saveAssignment = async () => {
  if (!isValidForm.value) return;
  submitting.value = true;
  
  try {
    const payload = {
        period_id: selectedPeriod.value,
        evaluator_id: form.value.evaluator_id,
        evaluatee_id: form.value.evaluatee_id
    };

    if (isEditing.value) {
        await axios.put(`http://localhost:7000/api/admin/assignments/${editingId.value}`, payload, getAuthHeader());
        showSnackbar('แก้ไขข้อมูลเรียบร้อย');
    } else {
        await axios.post('http://localhost:7000/api/admin/assignments', payload, getAuthHeader());
        showSnackbar('จับคู่สำเร็จเรียบร้อย');
    }
    
    const res = await axios.get('http://localhost:7000/api/admin/assignments', getAuthHeader());
    assignments.value = res.data;
    cancelEdit(); 

  } catch (error) {
    showSnackbar(error.response?.data?.message || 'เกิดข้อผิดพลาด', 'error');
  } finally {
    submitting.value = false;
  }
};

const editAssignment = (item) => {
    isEditing.value = true;
    editingId.value = item.id;
    form.value = {
        evaluator_id: item.evaluator_id,
        evaluatee_id: item.evaluatee_id
    };
    selectedPeriod.value = item.period_id;
};

const cancelEdit = () => {
    isEditing.value = false;
    editingId.value = null;
    form.value = { evaluator_id: null, evaluatee_id: null };
};

const removeAssignment = async (id) => {
  if (!confirm('ยืนยันที่จะลบการจับคู่นี้?')) return;
  try {
    await axios.delete(`http://localhost:7000/api/admin/assignments/${id}`, getAuthHeader());
    assignments.value = assignments.value.filter(a => a.id !== id);
    showSnackbar('ลบรายการเรียบร้อย');
    if (editingId.value === id) cancelEdit();
  } catch (error) {
    showSnackbar('ลบไม่สำเร็จ', 'error');
  }
};

const showSnackbar = (text, color = 'success') => {
  snackbarText.value = text;
  snackbarColor.value = color;
  snackbar.value = true;
};

onMounted(() => {
  fetchData();
});
</script>

<style scoped>
/* ระยะห่างทั่วไป */
.gap-4 { gap: 16px; }
.gap-2 { gap: 8px; }
.gap-1 { gap: 4px; }

/* ขอบบนสี Indigo/Amber สำหรับ Card ฟอร์ม */
.border-t-bold {
  border-top: 4px solid #3f51b5;
}

/* Responsive Table: เปลี่ยนตารางเป็น Card บนมือถือ */
@media (max-width: 600px) {
  .mobile-optimized-table :deep(thead) {
    display: none; /* ซ่อนหัวตาราง */
  }
  .mobile-optimized-table :deep(tr) {
    display: block;
    margin-bottom: 16px;
    border: 1px solid #e0e0e0;
    border-radius: 12px;
    padding: 8px;
    background: white;
    box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  }
  .mobile-optimized-table :deep(td) {
    display: flex;
    align-items: center;
    border-bottom: none !important;
    height: auto !important;
    padding: 6px 12px !important;
  }
  /* ซ่อนลูกศรในมือถือ */
  .mobile-optimized-table :deep(.v-data-table__td:nth-child(2)) {
    display: none;
  }
  /* ส่วนท้ายของ Card รายการ */
  .mobile-optimized-table :deep(td:last-child) {
    justify-content: flex-end;
    border-top: 1px solid #f0f0f0 !important;
    margin-top: 8px;
    padding-top: 10px !important;
  }
}

/* ปรับความกว้างของ TextField ค้นหาบนจอเล็ก */
@media (max-width: 599px) {
  .v-toolbar-title {
    font-size: 1rem !important;
  }
}
</style>