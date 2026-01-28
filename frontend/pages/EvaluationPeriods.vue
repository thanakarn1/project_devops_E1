<template>
  <v-container fluid class="astra-wrapper min-h-screen pa-4 pa-md-8">
    <div class="background-glow"></div>

    <v-row justify="center" class="mb-8">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="astra-glass-card px-6 py-6 px-md-10">
          <div class="d-flex flex-column flex-sm-row align-start align-sm-center justify-space-between gap-4">
            
            <div class="d-flex align-center gap-4">
              <v-avatar color="transparent" rounded="lg" size="64" class="astra-icon-box hidden-xs-only">
                <v-icon color="white" size="32">mdi-calendar-sync</v-icon>
              </v-avatar>
              <div>
                <h1 class="text-h4 font-weight-black text-white tracking-tight mb-1 title-gradient">
                  EVALUATION <span class="text-accent">CYCLES</span>
                </h1>
                <div class="d-flex align-center gap-2">
                  <v-icon size="small" color="purple-lighten-3">mdi-timeline-clock</v-icon>
                  <span class="text-subtitle-2 text-purple-lighten-4 opacity-70">Period & Timeline Management</span>
                </div>
              </div>
            </div>

            <v-btn
              color="cyan-accent-3"
              height="50"
              rounded="pill"
              class="astra-add-btn px-8 font-weight-bold text-black shadow-glow"
              @click="openDialog()"
            >
              <v-icon start>mdi-plus-box</v-icon>
              NEW PERIOD
            </v-btn>
            
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="astra-glass-card overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="periods"
            :loading="loading"
            class="astra-table"
            hover
          >
            <template v-slot:item="{ item }">
              <tr class="astra-table-row">
                <td class="py-4">
                  <div class="d-flex align-center">
                    <v-chip
                      size="small"
                      color="cyan-accent-3"
                      variant="flat"
                      class="font-weight-black text-black me-3"
                    >
                      {{ item.code }}
                    </v-chip>
                    <span class="text-h6 font-weight-bold text-white">{{ item.buddhist_year }}</span>
                  </div>
                </td>

                <td class="py-4">
                  <div class="font-weight-bold text-purple-lighten-1 text-body-1">{{ item.name_th }}</div>
                </td>

                <td class="py-4">
                  <div class="timeline-box">
                    <div class="d-flex align-center mb-1">
                      <v-icon size="14" color="green-accent-3" class="me-2">mdi-calendar-start</v-icon>
                      <span class="text-caption font-weight-bold text-white">{{ formatDate(item.start_date) }}</span>
                    </div>
                    <div class="d-flex align-center">
                      <v-icon size="14" color="pink-accent-2" class="me-2">mdi-calendar-end</v-icon>
                      <span class="text-caption font-weight-bold text-white opacity-80">{{ formatDate(item.end_date) }}</span>
                    </div>
                  </div>
                </td>

                <td class="text-center">
                  <div class="d-flex justify-center">
                     <v-switch
                      v-model="item.is_active"
                      :model-value="item.is_active === 1 || item.is_active === true"
                      color="green-accent-3"
                      hide-details
                      density="compact"
                      inset
                      class="astra-switch"
                      @update:model-value="toggleStatus(item)"
                    >
                      <template v-slot:label>
                         <span class="text-caption font-weight-bold ms-2" :class="item.is_active ? 'text-green-accent-3' : 'text-grey'">
                           {{ item.is_active ? 'ACTIVE' : 'INACTIVE' }}
                         </span>
                      </template>
                    </v-switch>
                  </div>
                </td>

                <td class="text-end">
                  <div class="d-flex justify-end gap-2">
                    <v-btn icon variant="text" color="amber-accent-2" size="small" class="action-glow" @click="openDialog(item)">
                      <v-icon>mdi-pencil</v-icon>
                    </v-btn>
                    <v-btn icon variant="text" color="pink-accent-2" size="small" class="action-glow" @click="deletePeriod(item.id)">
                      <v-icon>mdi-trash-can</v-icon>
                    </v-btn>
                  </div>
                </td>
              </tr>
            </template>

            <template v-slot:loading>
               <div class="pa-10 text-center">
                 <v-progress-circular indeterminate color="cyan-accent-3"></v-progress-circular>
               </div>
            </template>

            <template v-slot:no-data>
               <div class="pa-10 text-center text-purple-lighten-4 opacity-50">
                 <v-icon size="40" class="mb-2">mdi-calendar-blank</v-icon>
                 <p>NO CYCLES FOUND</p>
               </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" max-width="600px" transition="dialog-bottom-transition" persistent>
      <v-card class="astra-bg-dark border-neon">
        <v-toolbar color="transparent" class="px-4 border-b-subtle">
          <v-icon color="cyan-accent-3" class="me-3">mdi-calendar-edit</v-icon>
          <v-toolbar-title class="font-weight-black text-white text-uppercase tracking-wider">
            {{ isEditing ? 'Edit Cycle' : 'New Cycle' }}
          </v-toolbar-title>
          <v-spacer></v-spacer>
          <v-btn icon="mdi-close" variant="text" color="white" @click="dialog = false"></v-btn>
        </v-toolbar>

        <v-card-text class="pa-6">
          <v-form ref="form" v-model="valid">
            <v-row dense>
              <v-col cols="12" sm="7">
                <div class="astra-label">Cycle Code</div>
                <v-text-field
                  v-model="formModel.code"
                  placeholder="e.g. 1/2568"
                  variant="solo-filled"
                  bg-color="rgba(255,255,255,0.05)"
                  color="cyan-accent-3"
                  rounded="lg"
                  class="astra-field"
                  :rules="[v => !!v || 'Required']"
                ></v-text-field>
              </v-col>
              
              <v-col cols="12" sm="5">
                <div class="astra-label">B.E. Year</div>
                <v-text-field
                  v-model="formModel.buddhist_year"
                  type="number"
                  variant="solo-filled"
                  bg-color="rgba(255,255,255,0.05)"
                  color="purple-accent-2"
                  rounded="lg"
                  class="astra-field"
                  :rules="[v => !!v || 'Required']"
                ></v-text-field>
              </v-col>

              <v-col cols="12">
                <div class="astra-label">Cycle Name</div>
                <v-text-field
                  v-model="formModel.name_th"
                  placeholder="Official cycle name..."
                  variant="solo-filled"
                  bg-color="rgba(255,255,255,0.05)"
                  color="pink-accent-2"
                  rounded="lg"
                  class="astra-field"
                  :rules="[v => !!v || 'Required']"
                ></v-text-field>
              </v-col>

              <v-col cols="12" sm="6">
                <div class="astra-label">Start Date</div>
                <v-text-field
                  v-model="formModel.start_date"
                  type="date"
                  variant="solo-filled"
                  bg-color="rgba(255,255,255,0.05)"
                  color="green-accent-3"
                  rounded="lg"
                  class="astra-field"
                ></v-text-field>
              </v-col>
              <v-col cols="12" sm="6">
                <div class="astra-label">End Date</div>
                <v-text-field
                  v-model="formModel.end_date"
                  type="date"
                  variant="solo-filled"
                  bg-color="rgba(255,255,255,0.05)"
                  color="red-accent-2"
                  rounded="lg"
                  class="astra-field"
                ></v-text-field>
              </v-col>

              <v-col cols="12">
                <v-card class="pa-4 mt-2" color="rgba(124, 58, 237, 0.1)" border="thin" rounded="lg" style="border-color: rgba(124, 58, 237, 0.3) !important;">
                   <v-checkbox
                    v-model="formModel.is_active"
                    color="green-accent-3"
                    hide-details
                    density="compact"
                  >
                    <template v-slot:label>
                      <span class="text-white font-weight-bold">Set as Active Cycle</span>
                    </template>
                  </v-checkbox>
                </v-card>
              </v-col>
            </v-row>
          </v-form>
        </v-card-text>

        <v-card-actions class="pa-4 pt-0">
          <v-spacer></v-spacer>
          <v-btn
            variant="text"
            color="grey-lighten-1"
            class="font-weight-bold"
            @click="dialog = false"
          >
            CANCEL
          </v-btn>
          <v-btn 
            color="cyan-accent-3" 
            variant="flat" 
            rounded="lg" 
            class="px-6 font-weight-black text-black shadow-glow"
            @click="savePeriod"
          >
            {{ isEditing ? 'UPDATE' : 'CREATE' }}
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

const headers = [
  { title: 'CODE / YEAR', key: 'code', align: 'start' },
  { title: 'CYCLE NAME', key: 'name_th', align: 'start' },
  { title: 'TIMELINE', key: 'period_date', align: 'start' },
  { title: 'STATUS', key: 'is_active', align: 'center', width: '150px' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false, width: '120px' },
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
    alert('Error: ' + (error.response?.data?.message || error.message));
  }
};

const deletePeriod = async (id) => {
  if (!confirm('Are you sure you want to delete this cycle?')) return;
  try {
    await axios.delete(`http://localhost:7000/api/admin/periods/${id}`, getAuthHeader());
    fetchPeriods();
  } catch (error) {
    alert('Error: ' + error.message);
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
  return date.toLocaleDateString('th-TH', { day: '2-digit', month: 'short', year: '2-digit' });
};

onMounted(() => {
  fetchPeriods();
});
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');

/* 🌌 Core Astra Theme */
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
  background: radial-gradient(circle at 50% 0%, rgba(34, 211, 238, 0.15) 0%, transparent 60%);
  pointer-events: none;
}

.astra-bg-dark { background: #0f111a !important; }

/* 🌌 Cards & Icons */
.astra-glass-card {
  background: rgba(20, 20, 35, 0.6) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(34, 211, 238, 0.2) !important;
}

.astra-icon-box {
  background: linear-gradient(135deg, rgba(34, 211, 238, 0.8), rgba(124, 58, 237, 0.8));
  box-shadow: 0 0 20px rgba(34, 211, 238, 0.4);
  border: 1px solid rgba(255,255,255,0.2);
}

.title-gradient {
  background: linear-gradient(to right, #fff, #a5f3fc);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.text-accent { color: #22d3ee; }

.shadow-glow {
  box-shadow: 0 0 15px rgba(34, 211, 238, 0.4);
  transition: all 0.3s;
}
.shadow-glow:hover {
  box-shadow: 0 0 25px rgba(34, 211, 238, 0.6);
  transform: translateY(-2px);
}

/* 🌌 Table Styling */
.astra-table { background: transparent !important; color: white !important; }

.astra-table :deep(thead th) {
  background: rgba(0,0,0,0.3) !important;
  color: #a78bfa !important;
  font-size: 0.75rem !important;
  font-weight: 800 !important;
  letter-spacing: 1.5px;
  border-bottom: 1px solid rgba(34, 211, 238, 0.2) !important;
}

.astra-table-row { transition: background 0.2s; }
.astra-table-row:hover { background: rgba(255,255,255,0.03) !important; }
.astra-table-row td { border-bottom: 1px solid rgba(255,255,255,0.05) !important; }

.timeline-box {
  background: rgba(255,255,255,0.03);
  padding: 8px 12px;
  border-radius: 8px;
  border: 1px solid rgba(255,255,255,0.08);
  display: inline-block;
  min-width: 140px;
}

/* 🌌 Form & Dialog */
.astra-label {
  color: #94a3b8;
  font-size: 0.75rem;
  font-weight: 700;
  text-transform: uppercase;
  margin-bottom: 6px;
  letter-spacing: 1px;
}

.astra-field :deep(input) { color: white !important; font-weight: 600; }
.astra-field :deep(.v-field) { box-shadow: none; border: 1px solid transparent; transition: all 0.3s; }
.astra-field :deep(.v-field--focused) { 
  border-color: #22d3ee !important; 
  box-shadow: 0 0 10px rgba(34, 211, 238, 0.2); 
}

.border-neon { border: 1px solid rgba(34, 211, 238, 0.3) !important; }
.border-b-subtle { border-bottom: 1px solid rgba(255,255,255,0.1) !important; }

.action-glow:hover { background: rgba(255,255,255,0.1); transform: scale(1.1); }

/* 📱 Mobile Responsive */
@media (max-width: 960px) {
  .astra-table :deep(thead) { display: none; }
  
  .astra-table-row {
    display: flex;
    flex-direction: column;
    padding: 16px;
    margin-bottom: 16px;
    background: rgba(255,255,255,0.03);
    border: 1px solid rgba(34, 211, 238, 0.2);
    border-radius: 16px;
  }

  .astra-table-row td {
    border: none !important;
    padding: 4px 0 !important;
    width: 100%;
  }

  .astra-table-row td:last-child {
    border-top: 1px solid rgba(255,255,255,0.1) !important;
    margin-top: 12px;
    padding-top: 12px !important;
    justify-content: flex-end;
  }
}
</style>