<template>
  <v-container :class="xs ? 'pa-2' : 'pa-4'" fluid class="bg-grey-lighten-4 min-h-screen">
    
    <v-card class="mb-4 elevation-2" rounded="lg">
       <div :class="xs ? 'pa-3' : 'pa-4'" class="d-flex align-center bg-indigo-darken-2">
          <v-avatar color="white" :size="xs ? '36' : '48'" class="mr-3">
             <v-icon color="indigo-darken-2" icon="mdi-shape-plus" :size="xs ? 'small' : 'large'"></v-icon>
          </v-avatar>
          <div>
            <div :class="xs ? 'text-subtitle-1' : 'text-h6'" class="font-weight-bold">ระบบจัดการหมวดหมู่</div>
            <div class="text-caption text-indigo-lighten-4 d-none d-sm-block">Vocational Categories Management</div>
          </div>
          <v-spacer></v-spacer>
          <v-btn 
            color="error" 
            variant="flat" 
            prepend-icon="mdi-logout" 
            @click="logout" 
            :size="xs ? 'x-small' : 'small'" 
            class="text-capitalize"
          >
            {{ xs ? 'ออก' : 'ออกจากระบบ' }}
          </v-btn>
       </div>
    </v-card>

    <v-card elevation="2" rounded="lg">
      <v-data-table
        :headers="filteredHeaders"
        :items="categories"
        :search="search"
        :loading="loading"
        hover
        class="rounded-lg mobile-table"
      >
        <template v-slot:top>
          <v-toolbar flat color="white" :height="xs ? 'auto' : '64'" class="px-2 py-2">
            <v-row no-gutters align="center" class="w-100">
              <v-col cols="12" sm="5" md="4" class="mb-2 mb-sm-0">
                <v-text-field
                  v-model="search"
                  density="compact"
                  variant="outlined"
                  label="ค้นหา..."
                  prepend-inner-icon="mdi-magnify"
                  hide-details
                  rounded="lg"
                  color="indigo"
                  bg-color="grey-lighten-5"
                  class="mx-1"
                ></v-text-field>
              </v-col>
              
              <v-spacer class="d-none d-sm-block"></v-spacer>
              
              <v-col cols="12" sm="auto" class="text-right">
                <v-btn
                  color="indigo-darken-1"
                  variant="flat"
                  prepend-icon="mdi-plus-circle"
                  rounded="lg"
                  :block="xs"
                  height="40"
                  @click="add"
                >
                  เพิ่มหมวดหมู่ใหม่
                </v-btn>
              </v-col>
            </v-row>
          </v-toolbar>
          <v-divider></v-divider>
        </template>

        <template v-slot:item.code="{ value }">
           <v-chip color="indigo" variant="tonal" label size="small" class="font-weight-bold">
             {{ value }}
           </v-chip>
        </template>
        
        <template v-slot:item.name_th="{ value }">
           <div class="text-body-2 font-weight-medium text-grey-darken-3 text-truncate" style="max-width: 200px;">
             {{ value }}
           </div>
        </template>

        <template v-slot:item.created_at="{ value }">
           <span class="text-caption">{{ formatDate(value) }}</span>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="d-flex justify-end">
             <v-btn icon="mdi-pencil" variant="text" color="amber-darken-2" size="small" @click="edit(item.id)"></v-btn>
             <v-btn icon="mdi-delete" variant="text" color="red-lighten-1" size="small" @click="remove(item.id)"></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
           <div class="pa-8 text-center">
             <v-icon size="48" color="grey-lighten-1">mdi-database-off</v-icon>
             <div class="mt-2 text-grey">ไม่พบข้อมูล</div>
             <v-btn size="small" variant="text" color="indigo" @click="fetchData">ลองใหม่อีกครั้ง</v-btn>
           </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog 
      v-model="dialog" 
      :fullscreen="xs" 
      max-width="500px" 
      transition="dialog-bottom-transition"
    >
      <v-card :rounded="xs ? '0' : 'xl'">
        <v-toolbar :color="isEditing ? 'amber-darken-1' : 'indigo-darken-1'" density="comfortable">
           <v-btn v-if="xs" icon="mdi-close" @click="dialog = false"></v-btn>
           <v-toolbar-title class="text-subtitle-1 font-weight-bold">
             {{ isEditing ? 'แก้ไขข้อมูล' : 'เพิ่มข้อมูลใหม่' }}
           </v-toolbar-title>
           <v-spacer></v-spacer>
           <v-btn v-if="!xs" icon="mdi-close" variant="text" @click="dialog = false"></v-btn>
           <v-btn v-if="xs" variant="text" @click="save">บันทึก</v-btn>
        </v-toolbar>

        <v-card-text :class="xs ? 'pa-4' : 'pa-6'">
            <v-form ref="form">
              <div class="text-subtitle-2 font-weight-bold mb-1 text-grey-darken-2">รหัสหมวดหมู่</div>
              <v-text-field
                v-model="formModel.code"
                variant="outlined"
                density="comfortable"
                rounded="lg"
                class="mb-2"
              ></v-text-field>
              
              <div class="text-subtitle-2 font-weight-bold mb-1 text-grey-darken-2">ชื่อหมวดหมู่ (ไทย)</div>
              <v-text-field
                v-model="formModel.name_th"
                variant="outlined"
                density="comfortable"
                rounded="lg"
              ></v-text-field>
            </v-form>
        </v-card-text>

        <v-divider v-if="!xs"></v-divider>

        <v-card-actions v-if="!xs" class="pa-4">
          <v-spacer></v-spacer>
          <v-btn color="grey" variant="text" @click="dialog = false">ยกเลิก</v-btn>
          <v-btn :color="isEditing ? 'amber-darken-2' : 'indigo-darken-1'" variant="flat" width="120" rounded="lg" @click="save">
             บันทึก
          </v-btn>
        </v-card-actions>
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
const { xs, smAndDown } = useDisplay() // ใช้สำหรับเช็คขนาดหน้าจอ

const search = ref('')
const loading = ref(false)
const dialog = shallowRef(false)
const categories = ref([])

function createNewRecord() {
  return { code: '', name_th: '' }
}
const formModel = ref(createNewRecord())
const isEditing = toRef(() => !!formModel.value.id)

// กรอง Headers: ถ้าเป็นมือถือ (xs) ให้ซ่อน ID และ วันที่สร้าง เพื่อไม่ให้ตารางเบียดกัน
const headers = [
  { title: 'ID', key: 'id', align: 'start', width: '70px', hideOnMobile: true },
  { title: 'รหัส', key: 'code', align: 'start', width: '100px' },
  { title: 'ชื่อหมวดหมู่', key: 'name_th', align: 'start' },
  { title: 'วันที่สร้าง', key: 'created_at', align: 'end', width: '120px', hideOnMobile: true },
  { title: '', key: 'actions', align: 'end', sortable: false, width: '100px' },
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

// API Methods
const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get("http://localhost:7000/api/users/list_all")
    categories.value = data.list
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
  if (!confirm("ลบข้อมูลนี้?")) return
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
.min-h-screen {
  min-height: 100vh;
}

/* ปรับแต่ง Table ให้ดูดีบนมือถือ */
:deep(.v-data-table__table) {
  table-layout: fixed !important;
}

@media (max-width: 600px) {
  :deep(.v-data-table-footer) {
    padding: 0;
    flex-wrap: wrap;
    justify-content: center;
  }
}
</style>