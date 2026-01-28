<template>
  <v-container fluid class="astra-wrapper pa-2 pa-sm-4 min-h-screen">
    <div class="background-glow"></div>

    <v-row>
      <v-col cols="12" md="4">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-indigo-accent">
          <v-card-item class="pa-4 pa-sm-6">
            <v-card-title class="font-weight-black text-white d-flex align-center">
              <v-icon :icon="isEditing ? 'mdi-pencil-circle' : 'mdi-link-variant-plus'" 
                      :color="isEditing ? 'amber-accent-2' : 'indigo-accent-2'" 
                      class="me-2"></v-icon>
              <span class="title-text">{{ isEditing ? 'MODIFY LINK' : 'NEW MATCH' }}</span>
            </v-card-title>
          </v-card-item>

          <v-divider color="white" class="opacity-10"></v-divider>

          <v-card-text class="pa-4 pa-sm-6">
            <div class="d-flex flex-column" style="gap: 20px;">
              
              <v-select
                v-model="selectedPeriod"
                :items="periods"
                item-title="name_th"
                item-value="id"
                label="SELECT PERIOD"
                variant="outlined"
                color="indigo-accent-2"
                class="astra-input"
                hide-details="auto"
              ></v-select>

              <v-autocomplete
                v-model="form.evaluator_id"
                :items="evaluators"
                item-title="name_th"
                item-value="id"
                label="EVALUATOR"
                variant="outlined"
                color="cyan-accent-2"
                class="astra-input"
                hide-details="auto"
              ></v-autocomplete>

              <v-autocomplete
                v-model="form.evaluatee_id"
                :items="evaluatees"
                item-title="name_th"
                item-value="id"
                label="EVALUATEE"
                variant="outlined"
                color="pink-accent-2"
                class="astra-input"
                hide-details="auto"
              ></v-autocomplete>

              <div class="d-flex flex-column mt-2" style="gap: 12px;">
                <v-btn
                  block
                  :color="isEditing ? 'amber-darken-3' : 'indigo-accent-3'"
                  size="large"
                  rounded="lg"
                  @click="saveAssignment"
                  class="font-weight-black shadow-glow"
                >
                  {{ isEditing ? 'SAVE CHANGES' : 'ESTABLISH LINK' }}
                </v-btn>

                <v-btn v-if="isEditing" block variant="text" color="grey-lighten-1" @click="cancelEdit">
                  CANCEL
                </v-btn>
              </div>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-purple-accent overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            class="astra-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="transparent" class="px-4 py-4">
                <v-toolbar-title class="text-white font-weight-black">CONNECTIONS</v-toolbar-title>
                <v-spacer></v-spacer>
                <v-text-field
                  v-model="search"
                  label="Search..."
                  variant="outlined"
                  density="compact"
                  hide-details
                  style="max-width: 250px;"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.actions="{ item }">
              <v-btn icon="mdi-pencil" variant="text" color="amber-accent-2" size="small" @click="editAssignment(item)"></v-btn>
              <v-btn icon="mdi-delete" variant="text" color="red-accent-2" size="small" @click="removeAssignment(item.id)"></v-btn>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref, computed } from 'vue';

// --- ประกาศตัวแปรทั้งหมดที่ Template เรียกใช้ (แก้จุดแดงในรูป) ---
const isEditing = ref(false);
const editingId = ref(null);
const selectedPeriod = ref(null);
const search = ref('');

// ข้อมูลจำลอง (เดี๋ยว API จะมาเติมตรงนี้)
const periods = ref([{ id: 1, name_th: 'รอบปี 2567' }]);
const evaluators = ref([]);
const evaluatees = ref([]);
const assignments = ref([]);

const form = ref({
  evaluator_id: null,
  evaluatee_id: null
});

const headers = [
  { title: 'Evaluator', key: 'evaluator_name' },
  { title: 'Evaluatee', key: 'evaluatee_name' },
  { title: 'Actions', key: 'actions', align: 'end' }
];

// Logic พื้นฐาน
const filteredAssignments = computed(() => {
  if (!selectedPeriod.value) return assignments.value;
  return assignments.value.filter(a => a.period_id === selectedPeriod.value);
});

const isValidForm = computed(() => {
  return selectedPeriod.value && form.value.evaluator_id && form.value.evaluatee_id;
});

const saveAssignment = () => {
  console.log("Saving...", form.value);
  // ใส่ Logic API ของคุณที่นี่
};

const editAssignment = (item) => {
  isEditing.value = true;
  editingId.value = item.id;
  form.value = { ...item };
};

const cancelEdit = () => {
  isEditing.value = false;
  editingId.value = null;
  form.value = { evaluator_id: null, evaluatee_id: null };
};

const removeAssignment = (id) => {
  assignments.value = assignments.value.filter(a => a.id !== id);
};
</script>

<style scoped>
.astra-wrapper {
  background-color: #080915;
  position: relative;
}
.astra-glass-card {
  background: rgba(18, 20, 38, 0.8) !important;
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.08) !important;
}
.border-indigo-accent { border-top: 4px solid #536dfe !important; }
.border-purple-accent { border-top: 4px solid #7c4dff !important; }
.text-white { color: white !important; }
.astra-table { background: transparent !important; color: white !important; }
.astra-table :deep(th) { color: #9fa8da !important; background: rgba(255,255,255,0.05) !important; }
</style>