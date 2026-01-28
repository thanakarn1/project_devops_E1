<template>
  <v-container fluid class="pa-3 pa-sm-5 bg-grey-lighten-4 min-h-screen">
    <v-row>
      <v-col cols="12" lg="4" class="pb-0 pb-lg-3">
        <v-card elevation="3" rounded="xl" class="border-t-bold-dynamic mb-4" :class="{ 'editing-glow': isEditing }">
          <v-card-item class="bg-white py-3">
            <template v-slot:prepend>
              <v-avatar :color="isEditing ? 'amber-lighten-5' : 'indigo-lighten-5'" rounded="lg" size="42">
                <v-icon :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'" size="24">
                  {{ isEditing ? 'mdi-pencil-circle' : 'mdi-account-multiple-plus' }}
                </v-icon>
              </v-avatar>
            </template>
            <v-card-title class="font-weight-black text-body-1">
              {{ isEditing ? 'แก้ไขข้อมูลการจับคู่' : 'จับคู่ประเมินใหม่' }}
            </v-card-title>
            <v-card-subtitle class="text-caption">กำหนดความสัมพันธ์รายบุคคล</v-card-subtitle>
          </v-card-item>

          <v-divider></v-divider>

          <v-card-text class="pa-4 pa-sm-6">
            <v-row dense>
              <v-col cols="12">
                <v-select
                  v-model="selectedPeriod"
                  :items="periods"
                  item-title="name_th"
                  item-value="id"
                  label="รอบการประเมิน"
                  variant="filled"
                  rounded="t-lg"
                  color="indigo"
                  density="comfortable"
                  hide-details
                ></v-select>
              </v-col>

              <v-col cols="12" class="mt-2">
                <v-autocomplete
                  v-model="form.evaluator_id"
                  :items="evaluators"
                  item-title="name_th"
                  item-value="id"
                  label="กรรมการ (Evaluator)"
                  placeholder="พิมพ์เพื่อค้นหา..."
                  variant="outlined"
                  color="teal-darken-1"
                  prepend-inner-icon="mdi-account-tie"
                  density="comfortable"
                  rounded="lg"
                  class="custom-field"
                >
                  <template v-slot:item="{ props, item }">
                    <v-list-item v-bind="props" :subtitle="item.raw.role"></v-list-item>
                  </template>
                </v-autocomplete>
              </v-col>

              <v-col cols="12">
                <v-autocomplete
                  v-model="form.evaluatee_id"
                  :items="evaluatees"
                  item-title="name_th"
                  item-value="id"
                  label="ผู้รับการประเมิน (Evaluatee)"
                  placeholder="ค้นหาชื่อหรือแผนก..."
                  variant="outlined"
                  color="amber-darken-4"
                  prepend-inner-icon="mdi-account-school"
                  density="comfortable"
                  rounded="lg"
                  class="custom-field"
                >
                  <template v-slot:item="{ props, item }">
                    <v-list-item v-bind="props" :subtitle="item.raw.dept_name"></v-list-item>
                  </template>
                </v-autocomplete>
              </v-col>
            </v-row>

            <div class="d-flex ga-2 mt-4">
              <v-btn
                v-if="isEditing"
                variant="outlined"
                color="grey-darken-1"
                rounded="lg"
                class="flex-grow-1"
                @click="cancelEdit"
              >ยกเลิก</v-btn>
              
              <v-btn
                :color="isEditing ? 'amber-darken-3' : 'indigo-darken-1'"
                elevation="2"
                rounded="lg"
                class="flex-grow-1 font-weight-bold"
                :loading="submitting"
                :disabled="!isValidForm"
                @click="saveAssignment"
              >
                {{ isEditing ? 'บันทึกแก้ไข' : 'ยืนยันการจับคู่' }}
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" lg="8">
        <v-card elevation="2" rounded="xl" class="border-thin overflow-hidden bg-white h-100">
          <v-toolbar flat color="white" class="px-4 border-b">
            <v-icon color="indigo" class="me-2">mdi-format-list-bulleted</v-icon>
            <v-toolbar-title class="text-body-1 font-weight-bold">รายการที่จับคู่ไว้</v-toolbar-title>
            <v-spacer></v-spacer>
            <v-text-field
              v-model="search"
              prepend-inner-icon="mdi-magnify"
              label="ค้นหา..."
              variant="solo-filled"
              flat
              hide-details
              density="compact"
              rounded="pill"
              class="search-box"
            ></v-text-field>
          </v-toolbar>

          <div class="table-container">
            <v-data-table
              :headers="headers"
              :items="filteredAssignments"
              :search="search"
              hover
              density="comfortable"
              class="modern-table"
            >
              <template v-slot:item.evaluator="{ item }">
                <div class="d-flex align-center py-2 min-w-150">
                  <v-avatar color="teal-lighten-5" size="32" class="me-2">
                    <span class="text-caption font-weight-bold text-teal-darken-3">{{ item.evaluator_name.charAt(0) }}</span>
                  </v-avatar>
                  <div class="text-no-wrap">
                    <div class="text-body-2 font-weight-bold">{{ item.evaluator_name }}</div>
                    <div class="text-tiny text-grey">{{ item.evaluator_role }}</div>
                  </div>
                </div>
              </template>

              <template v-slot:item.arrow>
                <v-icon color="grey-lighten-3" size="20">mdi-chevron-right</v-icon>
              </template>

              <template v-slot:item.evaluatee="{ item }">
                <div class="d-flex align-center py-2 min-w-150">
                  <v-avatar color="amber-lighten-5" size="32" class="me-2">
                    <span class="text-caption font-weight-bold text-amber-darken-4">{{ item.evaluatee_name.charAt(0) }}</span>
                  </v-avatar>
                  <div class="text-no-wrap">
                    <div class="text-body-2 font-weight-bold text-indigo-darken-3">{{ item.evaluatee_name }}</div>
                    <div class="text-tiny text-grey">{{ item.evaluatee_dept }}</div>
                  </div>
                </div>
              </template>

              <template v-slot:item.actions="{ item }">
                <div class="d-flex justify-end">
                  <v-btn icon="mdi-pencil-outline" size="30" variant="text" color="amber-darken-2" @click="editAssignment(item)"></v-btn>
                  <v-btn icon="mdi-trash-can-outline" size="30" variant="text" color="red-lighten-1" @click="removeAssignment(item.id)"></v-btn>
                </div>
              </template>
            </v-data-table>
          </div>
        </v-card>
      </v-col>
    </v-row>

    </v-container>
</template>

<style scoped>
/* พื้นฐานการตกแต่ง */
.border-thin { border: 1px solid rgba(0,0,0,0.06) !important; }
.text-tiny { font-size: 0.7rem; line-height: 1; }
.min-w-150 { min-width: 150px; }

/* Dynamic Border ตามสถานะ */
.border-t-bold-dynamic {
  border-top: 5px solid v-bind('isEditing ? "#FF8F00" : "#3949AB"') !important;
}

.editing-glow {
  box-shadow: 0 0 15px rgba(255, 143, 0, 0.15) !important;
}

/* ปรับแต่งช่องค้นหา */
.search-box {
  max-width: 180px;
  transition: max-width 0.3s ease;
}
.search-box:focus-within {
  max-width: 250px;
}

/* หัวตารางสวยๆ */
:deep(.v-data-table-header__content) {
  font-weight: 800 !important;
  font-size: 0.72rem;
  color: #7986cb;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* จัดการส่วน Table ให้ปัดซ้ายขวาได้ในขนาด 640px */
.table-container {
  width: 100%;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

.modern-table {
  min-width: 600px; /* บังคับให้หน้าจอ 640px ยังคงเห็นตารางแนวยาวสวยงาม */
}

/* ปรับปรุงฟอร์มให้ประหยัดพื้นที่แนวตั้ง (สำหรับความสูง 800px) */
.custom-field :deep(.v-input__details) {
  padding-top: 2px;
  min-height: 18px;
}

@media (max-width: 640px) {
  .v-container {
    padding: 8px !important;
  }
  .v-card-title {
    font-size: 0.95rem !important;
  }
  /* ซ่อนลูกศรในจอมือถือที่เล็กมากจริงๆ */
  :deep(.v-data-table__td:nth-child(2)) {
    width: 20px !important;
    padding: 0 !important;
  }
}
</style>