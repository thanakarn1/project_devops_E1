<template>
  <v-container fluid class="pa-2 pa-sm-4">
    <v-row>
      <v-col cols="12" md="4">
        <v-card elevation="2" rounded="lg" class="h-100">
          <v-card-item>
            <v-card-title class="font-weight-bold text-subtitle-1 text-sm-h6" :class="isEditing ? 'text-amber-darken-3' : 'text-indigo'">
              <v-icon :icon="isEditing ? 'mdi-pencil-box' : 'mdi-link-variant-plus'" start></v-icon>
              {{ isEditing ? 'แก้ไขการจับคู่' : 'จับคู่การประเมิน' }}
            </v-card-title>
            <v-card-subtitle class="text-caption">เลือกปี, กรรมการ และผู้รับการประเมิน</v-card-subtitle>
          </v-card-item>

          <v-divider></v-divider>

          <v-card-text class="d-flex flex-column gap-y-4 mt-2 pa-4 pa-sm-6">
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
                {{ isEditing ? 'บันทึกแก้ไข' : 'ยืนยันจับคู่' }}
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
        <v-card elevation="2" rounded="lg" class="h-100">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            density="comfortable"
            hover
            class="responsive-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="white" class="flex-column flex-sm-row pa-2" height="auto">
                <v-toolbar-title class="font-weight-bold text-subtitle-1 mb-2 mb-sm-0">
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
                  class="w-100 w-sm-auto mr-sm-4"
                  style="max-width: 100%; sm-max-width: 250px;"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-2">
                <v-avatar color="teal-lighten-5" size="32" class="mr-3">
                  <span class="teal--text text-caption font-weight-bold">ER</span>
                </v-avatar>
                <div class="text-truncate">
                  <div class="font-weight-bold text-body-2">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-grey">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="grey-lighten-2" class="d-none d-sm-inline-flex">mdi-arrow-right</v-icon>
              <v-icon color="grey-lighten-2" class="d-inline-flex d-sm-none">mdi-chevron-down</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-2">
                <v-avatar color="amber-lighten-5" size="32" class="mr-3">
                  <span class="amber--text text-caption font-weight-bold">EE</span>
                </v-avatar>
                <div class="text-truncate">
                  <div class="font-weight-bold text-body-2">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-grey">{{ item.evaluatee_dept || '-' }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex justify-end gap-1">
                <v-btn
                  icon="mdi-pencil"
                  variant="flat"
                  color="amber-lighten-4"
                  size="small"
                  class="text-amber-darken-3"
                  @click="editAssignment(item)"
                ></v-btn>
                <v-btn
                  icon="mdi-delete"
                  variant="flat"
                  color="red-lighten-4"
                  size="small"
                  class="text-red-darken-2"
                  @click="removeAssignment(item.id)"
                ></v-btn>
              </div>
            </template>
            
            <template v-slot:no-data>
               <div class="pa-10 text-center text-grey">ไม่มีข้อมูลการจับคู่</div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000" location="top right">
      {{ snackbarText }}
    </v-snackbar>
  </v-container>
</template>

<style scoped>
.gap-2 { gap: 8px; }
.gap-y-4 { row-gap: 16px; }

/* Responsive Table Hack for Mobile */
@media (max-width: 600px) {
  .responsive-table :deep(thead) {
    display: none; /* ซ่อนหัวตารางบนมือถือ */
  }
  .responsive-table :deep(tr) {
    display: block;
    margin-bottom: 1rem;
    border: 1px solid #eee;
    border-radius: 8px;
    padding: 8px;
  }
  .responsive-table :deep(td) {
    display: flex;
    align-items: center;
    justify-content: space-between;
    border: none !important;
    height: auto !important;
    padding: 8px !important;
  }
  /* จัดตำแหน่ง Action ให้เต็มบรรทัดล่างสุดของแต่ละการ์ด */
  .responsive-table :deep(.v-data-table__td:last-child) {
    justify-content: center;
    background: #fafafa;
    border-radius: 0 0 8px 8px;
  }
}
</style>