<template>
  <v-container :class="xs ? 'pa-2' : 'pa-4'" fluid class="bg-grey-lighten-4 min-h-screen">
    
    <v-card class="mb-4 elevation-1 border-thin" rounded="xl" color="white">
      <div :class="xs ? 'pa-3' : 'pa-4'" class="d-flex align-center">
        <v-avatar color="indigo-lighten-5" :size="xs ? '40' : '48'" class="mr-3">
          <v-icon color="indigo-darken-1" icon="mdi-shape-plus" :size="xs ? 'small' : 'default'"></v-icon>
        </v-avatar>
        <div>
          <div :class="xs ? 'text-subtitle-1' : 'text-h6'" class="font-weight-black text-indigo-darken-3">ระบบจัดการหมวดหมู่</div>
          <div class="text-caption text-grey d-none d-sm-block">Vocational Categories Management</div>
        </div>
        <v-spacer></v-spacer>
        <v-btn 
          color="grey-lighten-3" 
          variant="flat" 
          icon="mdi-logout" 
          @click="logout" 
          :size="xs ? 'small' : 'default'" 
          class="rounded-lg text-grey-darken-3"
        ></v-btn>
      </div>
    </v-card>

    <v-card elevation="0" rounded="xl" class="border-thin overflow-hidden">
      <v-data-table
        :headers="filteredHeaders"
        :items="categories"
        :search="search"
        :loading="loading"
        hover
        class="custom-table"
      >
        <template v-slot:top>
          <v-toolbar flat color="white" :height="xs ? 'auto' : '72'" class="px-2 py-3">
            <v-row no-gutters align="center" class="w-100">
              <v-col cols="12" sm="5" md="4" class="mb-2 mb-sm-0">
                <v-text-field
                  v-model="search"
                  density="comfortable"
                  variant="solo-filled"
                  label="ค้นหาหมวดหมู่..."
                  prepend-inner-icon="mdi-magnify"
                  hide-details
                  rounded="lg"
                  flat
                  bg-color="grey-lighten-4"
                  class="mx-1"
                ></v-text-field>
              </v-col>
              
              <v-spacer class="d-none d-sm-block"></v-spacer>
              
              <v-col cols="12" sm="auto" class="text-right px-1">
                <v-btn
                  color="indigo-darken-1"
                  variant="elevated"
                  prepend-icon="mdi-plus"
                  rounded="lg"
                  :block="xs"
                  height="44"
                  elevation="1"
                  @click="add"
                  class="text-none font-weight-bold"
                >
                  เพิ่มหมวดหมู่
                </v-btn>
              </v-col>
            </v-row>
          </v-toolbar>
        </template>

        <template v-slot:item.code="{ item }">
          <div class="mobile-cell" data-label="CODE">
            <v-chip color="indigo-lighten-1" variant="flat" size="small" class="font-weight-bold rounded-lg">
              {{ item.code }}
            </v-chip>
          </div>
        </template>
        
        <template v-slot:item.name_th="{ item }">
          <div class="mobile-cell" data-label="NAME">
            <span class="text-body-2 font-weight-bold text-grey-darken-4">{{ item.name_th }}</span>
          </div>
        </template>

        <template v-slot:item.created_at="{ item }">
          <div class="mobile-cell" data-label="DATE">
            <span class="text-caption text-grey-darken-1">{{ formatDate(item.created_at) }}</span>
          </div>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="mobile-cell justify-end ga-1" data-label="ACTIONS">
             <v-btn icon="mdi-pencil-outline" variant="tonal" color="amber-darken-3" size="32" rounded="lg" @click="edit(item.id)"></v-btn>
             <v-btn icon="mdi-trash-can-outline" variant="tonal" color="red-lighten-1" size="32" rounded="lg" @click="remove(item.id)"></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
           <div class="pa-12 text-center">
             <v-icon size="64" color="grey-lighten-2">mdi-database-search-outline</v-icon>
             <div class="mt-2 text-grey-darken-1">ไม่พบข้อมูลในระบบ</div>
             <v-btn variant="text" color="indigo" class="mt-2" @click="fetchData">Refresh Data</v-btn>
           </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog 
      v-model="dialog" 
      :fullscreen="xs" 
      max-width="480px" 
      transition="dialog-bottom-transition"
      persistent
    >
      <v-card :rounded="xs ? '0' : 'xl'" class="bg-grey-lighten-5">
        <v-toolbar color="white" flat class="border-bottom">
           <v-btn icon="mdi-close" @click="dialog = false" size="small"></v-btn>
           <v-toolbar-title class="text-body-1 font-weight-black text-indigo-darken-3">
             {{ isEditing ? 'แก้ไขหมวดหมู่' : 'สร้างหมวดหมู่ใหม่' }}
           </v-toolbar-title>
           <v-spacer></v-spacer>
           <v-btn variant="text" color="indigo-darken-1" @click="save" class="font-weight-bold">บันทึก</v-btn>
        </v-toolbar>

        <v-card-text :class="xs ? 'pa-4' : 'pa-8'">
            <v-form ref="form">
              <v-card elevation="0" rounded="lg" class="pa-5 border-thin mb-4" color="white">
                <div class="text-overline text-indigo mb-1">Category Details</div>
                
                <v-text-field
                  v-model="formModel.code"
                  label="รหัสหมวดหมู่"
                  variant="outlined"
                  density="comfortable"
                  rounded="lg"
                  placeholder="เช่น VOC-01"
                  persistent-placeholder
                  class="mb-2"
                ></v-text-field>
                
                <v-text-field
                  v-model="formModel.name_th"
                  label="ชื่อหมวดหมู่ (ภาษาไทย)"
                  variant="outlined"
                  density="comfortable"
                  rounded="lg"
                  placeholder="ระบุชื่อภาษาไทย"
                  persistent-placeholder
                ></v-text-field>
              </v-card>
              
              <div v-if="isEditing" class="text-center text-caption text-grey">
                ID อ้างอิงระบบ: {{ formModel.id }}
              </div>
            </v-form>
        </v-card-text>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
import { onMounted, ref, shallowRef, toRef, computed } from 'vue'
import { useRouter } from 'vue-router' 
import { useDisplay } from 'vuetify'
import axios from 'axios'

const router = useRouter()
const { xs } = useDisplay()

const search = ref('')
const loading = ref(false)
const dialog = shallowRef(false)
const categories = ref([])

function createNewRecord() {
  return { code: '', name_th: '' }
}
const formModel = ref(createNewRecord())
const isEditing = toRef(() => !!formModel.value.id)

const headers = [
  { title: 'รหัส', key: 'code', align: 'start', width: '120px' },
  { title: 'ชื่อหมวดหมู่', key: 'name_th', align: 'start' },
  { title: 'วันที่สร้าง', key: 'created_at', align: 'end', width: '130px', hideOnMobile: true },
  { title: '', key: 'actions', align: 'end', sortable: false, width: '110px' },
]

const filteredHeaders = computed(() => {
  return xs.value ? headers.filter(h => !h.hideOnMobile) : headers
})

const formatDate = (dateStr) => {
  if (!dateStr) return '-'
  return new Date(dateStr).toLocaleDateString('th-TH', {
    year: '2-digit', month: 'short', day: 'numeric'
  })
}

const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get("http://localhost:7000/api/users/list_all")
    categories.value = data.list || []
  } catch (error) {
    console.error("Fetch error:", error)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  if (!localStorage.getItem('token')) router.push('/login')
  else fetchData()
})

const add = () => { formModel.value = createNewRecord(); dialog.value = true }
const edit = (id) => {
  const found = categories.value.find(c => c.id === id)
  if(found) { formModel.value = { ...found }; dialog.value = true }
}
const logout = () => { localStorage.removeItem('token'); router.push('/login') }

async function remove(id) {
  if (!confirm("คุณต้องการลบหมวดหมู่นี้ใช่หรือไม่?")) return
  try {
    await axios.delete(`http://localhost:7000/api/cat/catdelete/${id}`)
    fetchData()
  } catch (error) { console.error(error) }
}

async function save() {
  try {
    const url = isEditing.value ? "updateCatigory" : "createCatigory"
    const method = isEditing.value ? "put" : "post"
    await axios[method](`http://localhost:7000/api/cat/${url}`, formModel.value)
    fetchData()
    dialog.value = false
  } catch (error) { console.error(error) }
}
</script>

<style scoped>
.min-h-screen { min-height: 100vh; }
.border-thin { border: 1px solid rgba(0, 0, 0, 0.08) !important; }
.border-bottom { border-bottom: 1px solid rgba(0, 0, 0, 0.08) !important; }

/* Responsive Table กลายเป็น Card เมื่อหน้าจอแคบ */
@media (max-width: 640px) {
  .custom-table :deep(thead) {
    display: none;
  }

  .custom-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 16px !important;
    margin: 8px 12px 12px 12px;
    background: white !important;
    border-radius: 16px !important;
    border: 1px solid rgba(0, 0, 0, 0.05) !important;
    height: auto !important;
    box-shadow: 0 2px 8px rgba(0,0,0,0.02) !important;
  }

  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 6px 0;
    width: 100%;
  }

  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.65rem;
    font-weight: 800;
    color: #9ea8da;
    letter-spacing: 0.5px;
  }

  .custom-table :deep(td) {
    padding: 0 !important;
    border: none !important;
    height: auto !important;
  }
}

.custom-table :deep(.v-data-table-footer) {
  border-top: 1px solid rgba(0, 0, 0, 0.05);
}
</style>