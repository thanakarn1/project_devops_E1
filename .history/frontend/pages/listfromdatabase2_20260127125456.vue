<template>
  <v-container fluid class="pa-2 pa-sm-4 bg-grey-lighten-4 min-h-screen">
    
    <v-card class="mb-4 elevation-1 border-thin" rounded="xl" color="white">
      <div class="pa-4 d-flex align-center">
        <v-avatar color="indigo-lighten-5" rounded="lg" size="48" class="me-4">
          <v-icon color="indigo-darken-1" size="28">mdi-format-list-bulleted-type</v-icon>
        </v-avatar>
        <div>
          <h1 class="text-h6 font-weight-black text-indigo-darken-4 mb-0">ระบบจัดการหมวดหมู่</h1>
          <span class="text-caption text-grey-darken-1">VOCATIONAL CATEGORIES</span>
        </div>
        <v-spacer></v-spacer>
        <v-btn icon="mdi-power" color="red-lighten-5" class="text-red-darken-2" variant="flat" @click="logout"></v-btn>
      </div>
    </v-card>

    <v-row class="mb-4" align="center">
      <v-col cols="12" sm="6">
        <v-text-field
          v-model="search"
          label="ค้นหาหมวดหมู่..."
          prepend-inner-icon="mdi-magnify"
          variant="solo"
          flat
          hide-details
          rounded="lg"
          bg-color="white"
          class="border-thin"
        ></v-text-field>
      </v-col>
      <v-col cols="12" sm="6" class="text-sm-right">
        <v-btn
          color="indigo-darken-1"
          prepend-icon="mdi-plus"
          rounded="lg"
          elevation="2"
          height="48"
          @click="add"
          class="text-none font-weight-bold"
        >
          เพิ่มหมวดหมู่
        </v-btn>
      </v-col>
    </v-row>

    <v-row v-if="categories.length > 0">
      <v-col cols="12" v-for="item in filteredCategories" :key="item.id" class="py-1">
        <v-card class="horizontal-item border-thin" rounded="lg" elevation="0">
          <div class="d-flex align-center pa-3 pa-sm-4 flex-wrap flex-sm-nowrap">
            
            <div class="item-section code-section">
              <span class="label d-sm-none">รหัส:</span>
              <v-chip color="indigo-darken-1" variant="flat" size="small" class="font-weight-black rounded-md">
                {{ item.code }}
              </v-chip>
            </div>

            <v-divider vertical class="mx-4 d-none d-sm-block"></v-divider>

            <div class="item-section name-section flex-grow-1">
              <span class="label d-sm-none">ชื่อหมวดหมู่:</span>
              <span class="text-body-2 font-weight-bold text-grey-darken-4">{{ item.name_th }}</span>
            </div>

            <v-divider vertical class="mx-4 d-none d-sm-block"></v-divider>

            <div class="item-section date-section px-sm-4">
              <span class="label d-sm-none">วันที่:</span>
              <span class="text-caption text-grey-darken-1">{{ formatDate(item.created_at) }}</span>
            </div>

            <div class="item-section action-section ms-auto mt-2 mt-sm-0">
              <v-btn icon="mdi-pencil" variant="text" color="amber-darken-3" size="36" @click="edit(item.id)"></v-btn>
              <v-btn icon="mdi-delete" variant="text" color="red-lighten-1" size="36" @click="remove(item.id)"></v-btn>
            </div>

          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row v-else>
      <v-col cols="12" class="text-center pa-12">
        <v-icon size="64" color="grey-lighten-2">mdi-database-off</v-icon>
        <p class="text-grey mt-2">ไม่พบข้อมูลหมวดหมู่</p>
      </v-col>
    </v-row>

    </v-container>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useDisplay } from 'vuetify'
// ... (Logic เดิมของคุณ) ...

const { xs } = useDisplay()
const search = ref('')
const categories = ref([
  { id: 1, code: 'CAT01', name_th: 'อุตสาหกรรม', created_at: '2025-11-17' },
  { id: 2, code: 'CAT02', name_th: 'บริหารธุรกิจ', created_at: '2025-11-17' }
])

const filteredCategories = computed(() => {
  return categories.value.filter(c => 
    c.name_th.includes(search.value) || c.code.includes(search.value)
  )
})

const formatDate = (date) => date // ปรับตามฟังก์ชันเดิมของคุณ
</script>

<style scoped>
.min-h-screen { min-height: 100vh; }
.border-thin { border: 1px solid rgba(0, 0, 0, 0.08) !important; }

/* จัดการรายการแนวยาว */
.horizontal-item {
  transition: all 0.2s ease;
  background-color: white;
}
.horizontal-item:hover {
  background-color: #f8f9ff;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.05) !important;
}

.item-section {
  display: flex;
  align-items: center;
}

.label {
  font-size: 0.7rem;
  font-weight: 800;
  color: #9ea8da;
  margin-right: 8px;
  min-width: 70px;
}

/* ปรับแต่งความกว้างคงที่สำหรับจอใหญ่เพื่อให้แนวตั้งตรงกัน */
@media (min-width: 600px) {
  .code-section { min-width: 100px; }
  .date-section { min-width: 120px; }
  .action-section { min-width: 100px; }
}

/* สำหรับมือถือให้แสดงแบบกึ่งการ์ด */
@media (max-width: 599px) {
  .horizontal-item .d-flex {
    flex-direction: column;
    align-items: flex-start !important;
  }
  .item-section {
    width: 100%;
    padding: 4px 0;
    border-bottom: 1px solid #f5f5f5;
  }
  .action-section {
    border-bottom: none;
    justify-content: flex-end;
  }
}
</style>