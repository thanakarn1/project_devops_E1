<template>
  <v-container fluid class="pa-2 pa-sm-6 bg-grey-lighten-4 min-h-screen">
    
    <v-row>
      <v-col cols="12" md="4" lg="3">
        <v-card 
          elevation="3" 
          rounded="xl" 
          class="border-thin sticky-form"
          :style="{ borderTop: isEditing ? '6px solid #FFB300' : '6px solid #3949AB' }"
        >
          <v-card-item class="bg-white pt-5">
            <template v-slot:prepend>
              <v-avatar :color="isEditing ? 'amber-lighten-5' : 'indigo-lighten-5'" rounded="lg" size="40">
                <v-icon :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'">
                  {{ isEditing ? 'mdi-pencil-box' : 'mdi-link-plus' }}
                </v-icon>
              </v-avatar>
            </template>
            <v-card-title class="font-weight-black text-body-1">
              {{ isEditing ? 'แก้ไขการจับคู่' : 'ลงทะเบียนจับคู่' }}
            </v-card-title>
            <v-card-subtitle>ระบบประเมินรายบุคคล</v-card-subtitle>
          </v-card-item>

          <v-divider></v-divider>

          <v-card-text class="pa-5">
            <div class="text-caption font-weight-bold text-grey-darken-1 mb-2">รอบการทำงาน</div>
            <v-select
              v-model="selectedPeriod"
              :items="periods"
              item-title="name_th"
              item-value="id"
              label="เลือกรอบการประเมิน"
              variant="outlined"
              color="indigo"
              density="comfortable"
              rounded="lg"
              class="mb-3"
              hide-details="auto"
            ></v-select>

            <v-divider class="my-4 border-dashed"></v-divider>

            <div class="text-caption font-weight-bold text-teal-darken-2 mb-2">กรรมการผู้ให้คะแนน</div>
            <v-autocomplete
              v-model="form.evaluator_id"
              :items="evaluators"
              item-title="name_th"
              item-value="id"
              label="ค้นหากรรมการ..."
              variant="outlined"
              color="teal"
              rounded="lg"
              density="comfortable"
              class="mb-4"
              prepend-inner-icon="mdi-account-tie-outline"
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" :subtitle="item.raw.role"></v-list-item>
              </template>
            </v-autocomplete>

            <div class="text-caption font-weight-bold text-amber-darken-4 mb-2">พนักงานผู้รับการประเมิน</div>
            <v-autocomplete
              v-model="form.evaluatee_id"
              :items="evaluatees"
              item-title="name_th"
              item-value="id"
              label="ค้นหาพนักงาน/แผนก..."
              variant="outlined"
              color="amber-darken-3"
              rounded="lg"
              density="comfortable"
              class="mb-6"
              prepend-inner-icon="mdi-account-school-outline"
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" :subtitle="item.raw.dept_name"></v-list-item>
              </template>
            </v-autocomplete>

            <div class="d-flex flex-column ga-2">
              <v-btn
                block
                :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'"
                size="large"
                rounded="lg"
                elevation="2"
                :loading="submitting"
                :disabled="!isValidForm"
                @click="saveAssignment"
                class="font-weight-bold"
              >
                {{ isEditing ? 'อัปเดตข้อมูล' : 'ยืนยันจับคู่' }}
              </v-btn>

              <v-btn
                v-if="isEditing"
                block
                variant="tonal"
                color="grey-darken-2"
                rounded="lg"
                @click="cancelEdit"
              >
                ยกเลิกการแก้ไข
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8" lg="9">
        <v-card elevation="0" rounded="xl" class="border-thin overflow-hidden bg-white">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            :loading="loading"
            hover
            class="custom-data-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="white" class="pa-4" height="auto">
                <div class="d-flex align-center flex-wrap ga-3 w-100">
                  <v-icon color="indigo">mdi-table-account</v-icon>
                  <span class="text-h6 font-weight-bold">รายการที่จับคู่ไว้</span>
                  <v-chip size="small" color="indigo-lighten-5" class="text-indigo font-weight-bold">
                    {{ filteredAssignments.length }} รายการ
                  </v-chip>
                  <v-spacer></v-spacer>
                  <v-text-field
                    v-model="search"
                    prepend-inner-icon="mdi-magnify"
                    label="ค้นหาในตาราง..."
                    variant="solo-filled"
                    flat
                    hide-details
                    density="compact"
                    rounded="lg"
                    style="max-width: 300px; width: 100%;"
                  ></v-text-field>
                </div>
              </v-toolbar>
              <v-divider></v-divider>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="mobile-cell py-3" data-label="ผู้ประเมิน">
                <div class="d-flex align-center">
                  <v-avatar color="teal-lighten-5" size="32" class="me-3">
                    <v-icon color="teal" size="16">mdi-account-tie</v-icon>
                  </v-avatar>
                  <div>
                    <div class="font-weight-bold text-body-2">{{ item.evaluator_name }}</div>
                    <div class="text-caption text-grey">{{ item.evaluator_role }}</div>
                  </div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="grey-lighten-2" class="d-none d-sm-flex">mdi-chevron-right</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="mobile-cell py-3" data-label="ผู้รับการประเมิน">
                <div class="d-flex align-center">
                  <v-avatar color="amber-lighten-5" size="32" class="me-3">
                    <v-icon color="amber-darken-3" size="16">mdi-account-school</v-icon>
                  </v-avatar>
                  <div>
                    <div class="font-weight-bold text-body-2 text-indigo-darken-2">{{ item.evaluatee_name }}</div>
                    <div class="text-caption text-grey">{{ item.evaluatee_dept }}</div>
                  </div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="mobile-cell justify-end ga-1" data-label="จัดการ">
                <v-btn icon="mdi-pencil-circle" variant="text" color="amber-darken-2" @click="editAssignment(item)"></v-btn>
                <v-btn icon="mdi-delete-circle" variant="text" color="red-lighten-1" @click="removeAssignment(item.id)"></v-btn>
              </div>
            </template>

            <template v-slot:no-data>
              <div class="pa-12 text-center text-grey-lighten-1">
                <v-icon size="64">mdi-layers-off-outline</v-icon>
                <div class="mt-2">ไม่พบข้อมูลการจับคู่</div>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" rounded="lg" location="bottom right">
      <div class="d-flex align-center">
        <v-icon class="me-3">{{ snackbarColor === 'success' ? 'mdi-check-circle' : 'mdi-alert' }}</v-icon>
        {{ snackbarText }}
      </div>
    </v-snackbar>

  </v-container>
</template>

<script setup>
// ... (Script Logic คงเดิมตามที่คุณส่งมาทั้งหมด) ...
</script>

<style scoped>
.min-h-screen { min-height: 100vh; }
.border-thin { border: 1px solid rgba(0, 0, 0, 0.08) !important; }
.border-dashed { border-style: dashed !important; border-color: rgba(0,0,0,0.1) !important; }

/* จอใหญ่: ให้ฟอร์มติดอยู่กับที่เวลาเลื่อนตารางยาวๆ */
@media (min-width: 960px) {
  .sticky-form {
    position: sticky;
    top: 24px;
    max-height: calc(100vh - 48px);
    overflow-y: auto;
  }
}

/* ปรับแต่ง Table ให้สวยงาม */
.custom-data-table :deep(.v-data-table-header__content) {
  font-weight: 800 !important;
  font-size: 0.75rem;
  color: #5c6bc0;
  text-transform: uppercase;
}

/* Mobile Responsive Cards */
@media (max-width: 600px) {
  .custom-data-table :deep(thead) {
    display: none;
  }

  .custom-data-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 16px !important;
    margin: 8px 16px 16px 16px;
    background: white !important;
    border-radius: 20px !important;
    border: 1px solid rgba(0, 0, 0, 0.05) !important;
    height: auto !important;
    box-shadow: 0 4px 10px rgba(0,0,0,0.03) !important;
  }

  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    padding: 6px 0;
  }

  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.65rem;
    font-weight: 800;
    color: #9ea8da;
    text-transform: uppercase;
    letter-spacing: 0.5px;
  }

  .custom-data-table :deep(td) {
    border: none !important;
    height: auto !important;
    padding: 0 !important;
  }
  
  /* ซ่อนคอลัมน์ลูกศรในมือถือ */
  .custom-data-table :deep(td:nth-child(2)) {
    display: none !important;
  }
}
</style>