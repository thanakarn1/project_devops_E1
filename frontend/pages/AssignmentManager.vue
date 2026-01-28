<template>
  <v-container fluid class="astra-wrapper min-h-screen pa-4 pa-md-8">
    <div class="background-glow"></div>

    <v-row>
      <v-col cols="12" md="4" lg="3">
        <v-card elevation="0" rounded="xl" class="astra-glass-card h-100 sticky-card">
          <div class="pa-6 border-b-white-10">
            <div class="d-flex align-center gap-3 mb-2">
              <v-avatar 
                rounded="lg" 
                size="48" 
                :color="isEditing ? 'amber-darken-3' : 'indigo-accent-2'" 
                class="shadow-glow"
              >
                <v-icon color="white" size="24">{{ isEditing ? 'mdi-pencil-box' : 'mdi-link-variant-plus' }}</v-icon>
              </v-avatar>
              <div>
                <div class="text-h6 font-weight-black text-white tracking-wide">
                  {{ isEditing ? 'MODIFY LINK' : 'NEW MATCH' }}
                </div>
                <div class="text-caption text-indigo-lighten-4 opacity-70">
                  {{ isEditing ? 'แก้ไขข้อมูลการจับคู่' : 'สร้างการจับคู่ใหม่' }}
                </div>
              </div>
            </div>
          </div>

          <v-card-text class="pa-6 d-flex flex-column gap-6">
            <div>
              <label class="astra-label">PERIOD SELECTION</label>
              <v-select
                v-model="selectedPeriod"
                :items="periods"
                item-title="name_th"
                item-value="id"
                placeholder="เลือกรอบการประเมิน"
                variant="solo-filled"
                bg-color="rgba(255,255,255,0.05)"
                color="indigo-accent-2"
                rounded="lg"
                prepend-inner-icon="mdi-calendar-clock"
                hide-details="auto"
                class="astra-input"
                :loading="loading"
              ></v-select>
            </div>

            <v-divider class="border-white-10"></v-divider>

            <div>
              <label class="astra-label">EVALUATOR</label>
              <v-autocomplete
                v-model="form.evaluator_id"
                :items="evaluators"
                item-title="name_th"
                item-value="id"
                placeholder="ค้นหากรรมการ..."
                variant="solo-filled"
                bg-color="rgba(255,255,255,0.05)"
                color="cyan-accent-2"
                rounded="lg"
                prepend-inner-icon="mdi-account-tie"
                clearable
                :loading="loading"
                hide-details="auto"
                class="astra-input"
              >
                <template v-slot:item="{ props, item }">
                  <v-list-item v-bind="props" class="astra-list-item">
                    <template v-slot:subtitle>
                      <span class="text-cyan-lighten-3 text-caption">Role: {{ item.raw.role }}</span>
                    </template>
                  </v-list-item>
                </template>
              </v-autocomplete>
            </div>

            <div>
              <label class="astra-label">EVALUATEE</label>
              <v-autocomplete
                v-model="form.evaluatee_id"
                :items="evaluatees"
                item-title="name_th"
                item-value="id"
                placeholder="ค้นหาผู้รับการประเมิน..."
                variant="solo-filled"
                bg-color="rgba(255,255,255,0.05)"
                color="pink-accent-2"
                rounded="lg"
                prepend-inner-icon="mdi-account-school"
                clearable
                :loading="loading"
                :custom-filter="filterByDept"
                hide-details="auto"
                class="astra-input"
              >
                <template v-slot:item="{ props, item }">
                  <v-list-item v-bind="props" class="astra-list-item">
                    <template v-slot:subtitle>
                      <span class="text-pink-lighten-3 text-caption">
                        <v-icon size="small" start>mdi-domain</v-icon>
                        {{ item.raw.dept_name || 'ไม่ระบุแผนก' }}
                      </span>
                    </template>
                  </v-list-item>
                </template>
              </v-autocomplete>
            </div>

            <div class="d-flex flex-column gap-3 mt-4">
              <v-btn
                block
                height="54"
                :color="isEditing ? 'amber-darken-3' : 'indigo-accent-3'"
                rounded="pill"
                :disabled="!isValidForm || loading"
                :loading="submitting"
                @click="saveAssignment"
                class="font-weight-black text-white shadow-glow tracking-wider"
              >
                <v-icon start>{{ isEditing ? 'mdi-content-save-edit' : 'mdi-link-plus' }}</v-icon>
                {{ isEditing ? 'UPDATE LINK' : 'ESTABLISH LINK' }}
              </v-btn>

              <v-btn
                v-if="isEditing"
                block
                variant="text"
                color="grey-lighten-1"
                rounded="pill"
                @click="cancelEdit"
                class="opacity-70 hover-opacity-100"
              >
                CANCEL OPERATION
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8" lg="9">
        <v-card elevation="0" rounded="xl" class="astra-glass-card h-100 overflow-hidden d-flex flex-column">
          <v-toolbar color="transparent" height="80" class="px-4 px-md-6 border-b-white-10">
            <div>
              <v-toolbar-title class="font-weight-black text-white text-h6 tracking-wide">
                ACTIVE CONNECTIONS
              </v-toolbar-title>
              <div class="text-caption text-indigo-lighten-4">
                รายการจับคู่ทั้งหมด {{ filteredAssignments.length }} รายการ
              </div>
            </div>
            
            <v-spacer></v-spacer>

            <v-text-field
              v-model="search"
              prepend-inner-icon="mdi-magnify"
              placeholder="Search data..."
              variant="outlined"
              density="compact"
              rounded="pill"
              hide-details
              bg-color="rgba(0,0,0,0.2)"
              class="astra-search hidden-xs-only"
              style="max-width: 250px;"
            ></v-text-field>
          </v-toolbar>

          <div class="d-flex d-sm-none px-4 pb-4">
            <v-text-field
              v-model="search"
              prepend-inner-icon="mdi-magnify"
              placeholder="Search..."
              variant="outlined"
              density="compact"
              rounded="pill"
              hide-details
              bg-color="rgba(0,0,0,0.2)"
              class="astra-search w-100"
            ></v-text-field>
          </div>

          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            class="astra-table flex-grow-1"
            hover
          >
            <template v-slot:item="{ item }">
              <tr class="astra-table-row">
                <td class="py-4">
                  <div class="d-flex align-center">
                    <v-avatar color="rgba(0, 255, 255, 0.1)" rounded="lg" size="42" class="me-3 border-cyan">
                      <v-icon color="cyan-accent-2" size="24">mdi-account-tie</v-icon>
                    </v-avatar>
                    <div>
                      <div class="font-weight-bold text-white">{{ item.evaluator_name }}</div>
                      <div class="text-caption text-cyan-lighten-3 opacity-70">{{ item.evaluator_role }}</div>
                    </div>
                  </div>
                </td>

                <td class="text-center d-none d-md-table-cell">
                  <v-icon color="white" class="opacity-30">mdi-arrow-right-thin-circle-outline</v-icon>
                </td>

                <td class="py-4">
                  <div class="d-flex align-center">
                    <v-avatar color="rgba(255, 64, 129, 0.1)" rounded="lg" size="42" class="me-3 border-pink">
                      <v-icon color="pink-accent-2" size="24">mdi-account-school</v-icon>
                    </v-avatar>
                    <div>
                      <div class="font-weight-bold text-white">{{ item.evaluatee_name }}</div>
                      <div class="text-caption text-pink-lighten-3 opacity-70">
                        {{ item.evaluatee_dept || 'Unassigned Dept' }}
                      </div>
                    </div>
                  </div>
                </td>

                <td class="text-end">
                  <v-btn 
                    icon 
                    variant="text" 
                    color="amber-accent-2" 
                    size="small" 
                    class="me-1 action-glow"
                    @click="editAssignment(item)"
                  >
                    <v-icon>mdi-pencil-circle</v-icon>
                    <v-tooltip activator="parent" location="top">Edit</v-tooltip>
                  </v-btn>
                  
                  <v-btn 
                    icon 
                    variant="text" 
                    color="red-accent-2" 
                    size="small" 
                    class="action-glow"
                    @click="removeAssignment(item.id)"
                  >
                    <v-icon>mdi-delete-circle</v-icon>
                    <v-tooltip activator="parent" location="top">Delete</v-tooltip>
                  </v-btn>
                </td>
              </tr>
            </template>

            <template v-slot:no-data>
               <div class="pa-12 text-center">
                 <v-icon size="64" color="white" class="opacity-20 mb-4">mdi-link-variant-off</v-icon>
                 <div class="text-h6 text-white opacity-50">NO CONNECTIONS FOUND</div>
                 <div class="text-caption text-white opacity-30">Select a period or create a new match</div>
               </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar 
      v-model="snackbar" 
      :color="snackbarColor === 'success' ? '#00e676' : '#ff1744'" 
      location="top right" 
      rounded="pill"
      elevation="0"
      class="astra-snackbar"
    >
      <div class="d-flex align-center">
        <v-icon start color="white" class="me-3">
          {{ snackbarColor === 'success' ? 'mdi-check-circle' : 'mdi-alert-circle' }}
        </v-icon>
        <span class="font-weight-bold text-black">{{ snackbarText }}</span>
      </div>
    </v-snackbar>
  </v-container>
</template>

<script setup>
/* --- LOGIC คงเดิม 100% --- */
import { ref, computed, onMounted } from 'vue';
import axios from 'axios';

definePageMeta({
  middleware: 'auth'
})

const periods = ref([]);
const evaluators = ref([]);
const evaluatees = ref([]);
const assignments = ref([]);

const selectedPeriod = ref(null);
const form = ref({ evaluator_id: null, evaluatee_id: null });
const search = ref('');
const loading = ref(false);
const submitting = ref(false);

const isEditing = ref(false);
const editingId = ref(null);

const snackbar = ref(false);
const snackbarText = ref('');
const snackbarColor = ref('success');

const headers = [
  { title: 'EVALUATOR', key: 'evaluator', width: '40%' },
  { title: '', key: 'arrow', align: 'center', sortable: false, width: '50px' }, // ซ่อนใน mobile ผ่าน CSS
  { title: 'EVALUATEE', key: 'evaluatee', width: '40%' },
  { title: 'ACTION', key: 'actions', align: 'end', sortable: false },
];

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
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');

/* --- Core Theme: Vocational Nova --- */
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
  background: 
    radial-gradient(circle at 10% 20%, rgba(83, 109, 254, 0.15) 0%, transparent 40%),
    radial-gradient(circle at 90% 80%, rgba(255, 64, 129, 0.1) 0%, transparent 40%);
  pointer-events: none;
  z-index: 0;
}

.astra-glass-card {
  background: rgba(18, 20, 30, 0.75) !important;
  backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.08) !important;
  box-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.3) !important;
  position: relative;
  z-index: 1;
}

.sticky-card {
  position: sticky;
  top: 20px;
}

/* --- Typography & Elements --- */
.astra-label {
  font-size: 0.75rem;
  font-weight: 800;
  color: #7986cb; /* Indigo Lighten 2 */
  letter-spacing: 1.5px;
  margin-bottom: 8px;
  display: block;
}

.astra-input :deep(.v-field) {
  border: 1px solid rgba(255, 255, 255, 0.05);
  transition: all 0.3s ease;
}
.astra-input :deep(.v-field--focused) {
  border-color: #536dfe; /* Indigo Accent 2 */
  box-shadow: 0 0 15px rgba(83, 109, 254, 0.2);
}
.astra-input :deep(input), .astra-input :deep(.v-select__selection-text) {
  color: white !important;
  font-weight: 600;
}

/* --- Buttons --- */
.shadow-glow {
  box-shadow: 0 4px 20px rgba(0,0,0,0.4);
  transition: all 0.3s ease;
}
.shadow-glow:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 25px rgba(83, 109, 254, 0.4);
}
.action-glow:hover {
  background: rgba(255,255,255,0.1);
  transform: scale(1.1);
}

/* --- Table Styles --- */
.astra-table {
  background: transparent !important;
  color: white !important;
}

.astra-table :deep(thead th) {
  background: rgba(0,0,0,0.2) !important;
  color: #9fa8da !important;
  font-size: 0.75rem !important;
  font-weight: 800 !important;
  letter-spacing: 1px;
  border-bottom: 1px solid rgba(255,255,255,0.05) !important;
}

.astra-table-row {
  transition: background 0.2s;
}
.astra-table-row:hover {
  background: rgba(255, 255, 255, 0.03) !important;
}
.astra-table-row td {
  border-bottom: 1px solid rgba(255,255,255,0.05) !important;
}

/* --- Utilities --- */
.border-white-10 { border-color: rgba(255,255,255,0.08) !important; }
.border-b-white-10 { border-bottom: 1px solid rgba(255,255,255,0.08); }
.gap-3 { gap: 12px; }
.gap-6 { gap: 24px; }
.border-cyan { border: 1px solid rgba(24, 255, 255, 0.3); }
.border-pink { border: 1px solid rgba(255, 64, 129, 0.3); }

/* --- Responsive Helpers --- */
@media (max-width: 960px) {
  .sticky-card { position: relative; top: 0; }
  .astra-table :deep(thead) { display: none; } /* ซ่อนหัวตารางบนมือถือและแท็บเล็ตเล็ก */
  
  /* เปลี่ยน Row เป็น Card ย่อยๆ */
  .astra-table-row {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    padding: 16px;
    border-bottom: 1px solid rgba(255,255,255,0.1) !important;
    position: relative;
  }
  
  .astra-table-row td {
    border: none !important;
    padding: 0 !important;
  }
  
  /* จัด layout ภายใน Row ใหม่ */
  .astra-table-row td:nth-child(1) { /* Evaluator */
    width: 100%;
    margin-bottom: 12px;
  }
  
  .astra-table-row td:nth-child(2) { /* Arrow (Hidden on mobile via d-none in template) */
    display: none;
  }
  
  .astra-table-row td:nth-child(3) { /* Evaluatee */
    width: 80%; /* แบ่งพื้นที่ให้ปุ่ม action */
  }
  
  .astra-table-row td:nth-child(4) { /* Actions */
    width: 20%;
    display: flex;
    justify-content: flex-end;
  }
}
</style>