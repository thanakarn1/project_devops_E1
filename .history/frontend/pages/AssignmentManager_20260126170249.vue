<template>
  <v-container fluid class="bg-slate-50 min-h-screen pb-10">
    <v-row class="mb-4 pt-4">
      <v-col cols="12">
        <div class="d-flex align-center">
          <v-icon icon="mdi-vector-link" color="indigo-accent-3" size="32" class="mr-3"></v-icon>
          <div>
            <h1 class="text-h5 font-weight-black text-slate-900">Assignment Management</h1>
            <p class="text-caption font-weight-bold text-slate-500">ระบบจัดการการจับคู่ประเมินบุคลากร</p>
          </div>
        </div>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" lg="4">
        <v-card class="glass-card sticky-card border-0" rounded="xl" elevation="10">
          <v-toolbar color="transparent" flat class="px-4 pt-4">
            <v-toolbar-title class="text-subtitle-1 font-weight-black">
              <v-icon :icon="isEditing ? 'mdi-pencil-circle' : 'mdi-plus-circle'" :color="isEditing ? 'amber-darken-3' : 'indigo-accent-3'" class="mr-2"></v-icon>
              {{ isEditing ? 'แก้ไขข้อมูล' : 'จับคู่ใหม่' }}
            </v-toolbar-title>
          </v-toolbar>

          <v-card-text class="pa-6">
            <div class="input-group mb-5">
              <label class="label-text">Assessment Period</label>
              <v-select
                v-model="selectedPeriod"
                :items="periods"
                item-title="name_th"
                item-value="id"
                placeholder="เลือกรอบการประเมิน"
                variant="outlined"
                rounded="lg"
                color="indigo-accent-3"
                density="comfortable"
                hide-details
                :loading="loading"
                class="mt-1 custom-select"
              ></v-select>
            </div>

            <v-divider class="my-6 border-dashed"></v-divider>

            <div class="input-group mb-5">
              <label class="label-text text-teal-darken-2">Evaluator (กรรมการ)</label>
              <v-autocomplete
                v-model="form.evaluator_id"
                :items="evaluators"
                item-title="name_th"
                item-value="id"
                placeholder="ค้นหาชื่อกรรมการ..."
                variant="outlined"
                rounded="lg"
                color="teal"
                density="comfortable"
                hide-details
                class="mt-1"
                :loading="loading"
              >
                <template v-slot:item="{ props, item }">
                  <v-list-item v-bind="props" :subtitle="item.raw.role" class="py-2"></v-list-item>
                </template>
              </v-autocomplete>
            </div>

            <div class="input-group mb-6">
              <label class="label-text text-amber-darken-3">Evaluatee (ผู้รับการประเมิน)</label>
              <v-autocomplete
                v-model="form.evaluatee_id"
                :items="evaluatees"
                item-title="name_th"
                item-value="id"
                placeholder="ค้นหาชื่อหรือแผนก..."
                variant="outlined"
                rounded="lg"
                color="amber-darken-3"
                density="comfortable"
                hide-details
                class="mt-1"
                :loading="loading"
                :custom-filter="filterByDept"
              >
                <template v-slot:item="{ props, item }">
                  <v-list-item v-bind="props" :subtitle="item.raw.dept_name || 'General'" class="py-2"></v-list-item>
                </template>
              </v-autocomplete>
            </div>

            <v-btn
              block
              :color="isEditing ? 'amber-darken-3' : 'indigo-accent-3'"
              size="x-large"
              rounded="xl"
              class="save-btn font-weight-black elevation-8"
              :disabled="!isValidForm || loading"
              :loading="submitting"
              @click="saveAssignment"
            >
              {{ isEditing ? 'UPDATE ASSIGNMENT' : 'CONFIRM ASSIGNMENT' }}
            </v-btn>

            <v-btn
              v-if="isEditing"
              block
              variant="text"
              color="grey-darken-1"
              class="mt-3 font-weight-bold"
              @click="cancelEdit"
            >
              ยกเลิกการแก้ไข
            </v-btn>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" lg="8">
        <v-card class="glass-card border-0" rounded="xl" elevation="2">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            :loading="loading"
            hover
            class="assignment-table"
          >
            <template v-slot:top>
              <v-toolbar color="transparent" flat class="px-4 pt-2">
                <v-toolbar-title class="text-h6 font-weight-bold d-none d-sm-block">
                  Matching List
                </v-toolbar-title>
                <v-spacer></v-spacer>
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  label="Search records..."
                  variant="outlined"
                  density="compact"
                  rounded="lg"
                  hide-details
                  bg-color="white"
                  style="max-width: 300px;"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar color="teal-lighten-5" rounded="lg" size="40" class="mr-3 border-teal">
                  <v-icon icon="mdi-account-tie" color="teal"></v-icon>
                </v-avatar>
                <div>
                  <div class="font-weight-black text-slate-800">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-teal-darken-2">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="indigo-lighten-3">mdi-chevron-right-circle</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar color="amber-lighten-5" rounded="lg" size="40" class="mr-3 border-amber">
                  <v-icon icon="mdi-account-school" color="amber-darken-3"></v-icon>
                </v-avatar>
                <div>
                  <div class="font-weight-black text-slate-800">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-amber-darken-3">{{ item.evaluatee_dept || '-' }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex justify-end gap-2">
                <v-btn icon="mdi-pencil-outline" variant="tonal" color="amber-darken-3" size="x-small" @click="editAssignment(item)"></v-btn>
                <v-btn icon="mdi-trash-can-outline" variant="tonal" color="red-accent-3" size="x-small" @click="removeAssignment(item.id)"></v-btn>
              </div>
            </template>

            <template v-slot:no-data>
              <div class="pa-10 text-center">
                <v-icon size="64" color="grey-lighten-2" icon="mdi-database-search"></v-icon>
                <p class="text-grey mt-2">ไม่พบข้อมูลการจับคู่ในรอบการประเมินนี้</p>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" rounded="pill" elevation="24">
      <div class="d-flex align-center font-weight-bold">
        <v-icon :icon="snackbarColor === 'success' ? 'mdi-check-circle' : 'mdi-alert-circle'" class="mr-2"></v-icon>
        {{ snackbarText }}
      </div>
    </v-snackbar>
  </v-container>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&family=Kanit:wght@300;400;600&display=swap');

.bg-slate-50 {
  background-color: #f8fafc !important;
}

/* Typography */
:deep(*) {
  font-family: 'Plus Jakarta Sans', 'Kanit', sans-serif !important;
}

/* Glass Card Style */
.glass-card {
  background: rgba(255, 255, 255, 0.9) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(226, 232, 240, 0.8) !important;
}

.sticky-card {
  position: sticky;
  top: 100px;
}

/* Input Styles */
.label-text {
  font-size: 0.75rem;
  font-weight: 800;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: #64748b;
  margin-left: 4px;
}

/* Table Customization */
.assignment-table {
  background: transparent !important;
}

:deep(.v-data-table-header) {
  background: #f1f5f9 !important;
}

:deep(.v-data-table-header th) {
  font-weight: 800 !important;
  color: #475569 !important;
  text-transform: uppercase !important;
  font-size: 0.7rem !important;
  letter-spacing: 1px;
}

.border-teal { border: 1.5px solid rgba(0, 150, 136, 0.2) !important; }
.border-amber { border: 1.5px solid rgba(255, 143, 0, 0.2) !important; }

/* Buttons */
.save-btn {
  letter-spacing: 1px;
  transition: all 0.3s ease;
}

.save-btn:hover {
  transform: translateY(-3px);
  box-shadow: 0 12px 20px -10px rgba(79, 70, 229, 0.5);
}

/* Responsive Table Adjustment */
@media (max-width: 960px) {
  .sticky-card {
    position: relative;
    top: 0;
    margin-bottom: 20px;
  }
}

@media (max-width: 600px) {
  :deep(.v-data-table__tr) {
    display: flex !important;
    flex-direction: column !important;
    padding: 16px !important;
    border-bottom: 1px solid #eee !important;
    height: auto !important;
  }

  :deep(.v-data-table__td) {
    border-bottom: none !important;
    padding: 4px 0 !important;
    height: auto !important;
    width: 100% !important;
  }

  :deep(.v-data-table-header) {
    display: none !important;
  }
}
</style>