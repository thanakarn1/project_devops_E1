<template>
  <v-container fluid class="pa-2 pa-sm-4 bg-grey-lighten-5 min-h-screen">
    <v-row justify="center">
      <v-col cols="12" md="4" lg="4" class="pb-2">
        <v-card 
          elevation="4" 
          rounded="xl" 
          class="form-container"
          :class="isEditing ? 'border-amber' : 'border-indigo'"
        >
          <v-card-item class="bg-white py-3">
            <template v-slot:prepend>
              <v-icon 
                :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'" 
                size="28"
                class="mr-2"
              >
                {{ isEditing ? 'mdi-pencil-box-multiple' : 'mdi-plus-circle' }}
              </v-icon>
            </template>
            <v-card-title class="text-body-1 font-weight-black">
              {{ isEditing ? 'แก้ไขการจับคู่' : 'จับคู่การประเมิน' }}
            </v-card-title>
          </v-card-item>

          <v-divider></v-divider>

          <v-card-text class="pa-4 pa-sm-5">
            <v-row dense>
              <v-col cols="12" class="mb-2">
                <v-select
                  v-model="selectedPeriod"
                  :items="periods"
                  item-title="name_th"
                  item-value="id"
                  label="ปี/รอบการประเมิน"
                  variant="solo-filled"
                  flat
                  rounded="lg"
                  bg-color="indigo-lighten-5"
                  density="comfortable"
                  hide-details
                ></v-select>
              </v-col>

              <v-col cols="12" class="mb-2">
                <v-autocomplete
                  v-model="form.evaluator_id"
                  :items="evaluators"
                  item-title="name_th"
                  item-value="id"
                  label="ผู้ประเมิน (Evaluator)"
                  variant="outlined"
                  density="comfortable"
                  rounded="lg"
                  color="teal"
                  prepend-inner-icon="mdi-account-tie"
                  hide-details="auto"
                >
                  <template v-slot:item="{ props, item }">
                    <v-list-item v-bind="props" :subtitle="item.raw.role"></v-list-item>
                  </template>
                </v-autocomplete>
              </v-col>

              <v-col cols="12" class="mb-4">
                <v-autocomplete
                  v-model="form.evaluatee_id"
                  :items="evaluatees"
                  item-title="name_th"
                  item-value="id"
                  label="ผู้รับการประเมิน (Evaluatee)"
                  variant="outlined"
                  density="comfortable"
                  rounded="lg"
                  color="amber-darken-3"
                  prepend-inner-icon="mdi-account-school"
                  hide-details="auto"
                >
                  <template v-slot:item="{ props, item }">
                    <v-list-item v-bind="props" :subtitle="item.raw.dept_name"></v-list-item>
                  </template>
                </v-autocomplete>
              </v-col>
            </v-row>

            <div class="d-flex ga-2">
              <v-btn
                v-if="isEditing"
                variant="tonal"
                color="grey-darken-1"
                rounded="lg"
                class="flex-grow-1"
                @click="cancelEdit"
              >ยกเลิก</v-btn>
              
              <v-btn
                :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'"
                rounded="lg"
                elevation="2"
                class="flex-grow-1 font-weight-bold"
                :loading="submitting"
                :disabled="!isValidForm"
                @click="saveAssignment"
              >
                {{ isEditing ? 'บันทึก' : 'จับคู่ (Assign)' }}
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8" lg="8">
        <v-card elevation="2" rounded="xl" class="overflow-hidden border-thin h-100">
          <v-toolbar flat color="white" class="px-4" height="64">
            <v-toolbar-title class="text-subtitle-1 font-weight-bold d-flex align-center">
              <v-badge :content="filteredAssignments.length" color="indigo" inline class="mr-2"></v-badge>
              รายการจับคู่
            </v-toolbar-title>
            <v-spacer></v-spacer>
            <v-text-field
              v-model="search"
              prepend-inner-icon="mdi-magnify"
              label="ค้นหา..."
              variant="solo"
              flat
              hide-details
              density="compact"
              rounded="pill"
              bg-color="grey-lighten-4"
              style="max-width: 180px;"
            ></v-text-field>
          </v-toolbar>

          <v-divider></v-divider>

          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            :loading="loading"
            density="comfortable"
            hover
            class="compact-table"
          >
            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-1">
                <v-avatar color="teal-lighten-5" size="32" class="mr-2">
                  <v-icon color="teal" size="16">mdi-account-tie</v-icon>
                </v-avatar>
                <div>
                  <div class="text-body-2 font-weight-bold">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-grey-darken-1 text-truncate" style="max-width: 120px;">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="grey-lighten-3">mdi-arrow-right-thin</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-1">
                <v-avatar color="amber-lighten-5" size="32" class="mr-2">
                  <v-icon color="amber-darken-3" size="16">mdi-account-school</v-icon>
                </v-avatar>
                <div>
                  <div class="text-body-2 font-weight-bold text-indigo">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-grey-darken-1">{{ item.evaluatee_dept }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex">
                <v-btn icon="mdi-pencil" variant="text" color="amber-darken-3" size="small" @click="editAssignment(item)"></v-btn>
                <v-btn icon="mdi-delete" variant="text" color="red-lighten-1" size="small" @click="removeAssignment(item.id)"></v-btn>
              </div>
            </template>

            <template v-slot:no-data>
              <div class="pa-8 text-center text-grey">
                <v-icon size="40" class="mb-2">mdi-database-off</v-icon>
                <p>ไม่พบข้อมูล</p>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="2500" location="top right" rounded="pill">
      {{ snackbarText }}
    </v-snackbar>
  </v-container>
</template>

<style scoped>
.min-h-screen { min-height: 100vh; }
.ga-2 { gap: 8px; }
.border-thin { border: 1px solid rgba(0,0,0,0.05) !important; }

/* ขอบ Card ตามสถานะ */
.form-container {
  border-top-width: 6px !important;
  border-top-style: solid !important;
  transition: all 0.3s ease;
}
.border-indigo { border-top-color: #3f51b5 !important; }
.border-amber { border-top-color: #ffb300 !important; }

/* ปรับแต่ง Table ให้ดูทันสมัยและรองรับจอ 640px */
.compact-table :deep(thead) {
  background-color: #f8f9fa;
}
.compact-table :deep(th) {
  text-transform: uppercase;
  font-size: 0.7rem !important;
  font-weight: 800 !important;
  color: #5c6bc0 !important;
  letter-spacing: 0.5px;
}

@media (max-width: 640px) {
  /* ปรับแต่งให้ตารางแสดงผลสวยงามในที่แคบ */
  .compact-table :deep(td) {
    padding: 8px 4px !important;
  }
  /* ซ่อนคอลัมน์ลูกศรในมือถือที่เล็กเกินไป */
  .compact-table :deep(th:nth-child(2)),
  .compact-table :deep(td:nth-child(2)) {
    display: none;
  }
}

/* เพิ่ม Effect เมื่อ Hover บนปุ่ม */
.v-btn {
  text-transform: none;
  letter-spacing: 0.5px;
}
</style>