<template>
  <v-container fluid class="pa-2 pa-sm-6 bg-grey-lighten-4 min-h-screen">
    
    <v-row justify="center" class="mb-2">
      <v-col cols="12">
        <div class="d-flex align-center bg-white pa-4 rounded-xl border-thin shadow-sm">
          <v-avatar color="indigo-lighten-5" rounded="lg" size="48" class="me-4">
            <v-icon color="indigo-darken-1" size="28">mdi-format-list-bulleted-type</v-icon>
          </v-avatar>
          <div>
            <h1 class="text-h6 font-weight-black text-indigo-darken-4 mb-0">จัดการหมวดหมู่</h1>
            <span class="text-caption text-grey-darken-1 font-weight-medium">VOCATIONAL CATEGORIES</span>
          </div>
          <v-spacer></v-spacer>
          <v-btn
            icon="mdi-power"
            color="red-lighten-5"
            class="text-red-darken-2 rounded-lg"
            variant="flat"
            size="40"
            @click="logout"
          ></v-btn>
        </div>
      </v-col>
    </v-row>

    <v-card elevation="0" rounded="xl" class="border-thin bg-white">
      <div class="horizontal-scroll-wrapper">
        <v-data-table
          :headers="headers"
          :items="categories"
          :search="search"
          :loading="loading"
          hover
          density="comfortable"
          class="custom-horizontal-table"
        >
          <template v-slot:top>
            <v-toolbar flat color="white" height="auto" class="pa-4">
              <v-row no-gutters align="center">
                <v-col cols="12" sm="6" md="4">
                  <v-text-field
                    v-model="search"
                    label="ค้นหาหมวดหมู่..."
                    prepend-inner-icon="mdi-magnify"
                    variant="solo-filled"
                    flat
                    hide-details
                    rounded="lg"
                    bg-color="grey-lighten-5"
                    density="comfortable"
                  ></v-text-field>
                </v-col>
                <v-spacer></v-spacer>
                <v-col cols="12" sm="auto" class="mt-3 mt-sm-0">
                  <v-btn
                    color="indigo-darken-1"
                    prepend-icon="mdi-plus-circle"
                    rounded="lg"
                    height="44"
                    elevation="2"
                    @click="add"
                    class="text-none font-weight-bold px-6"
                  >
                    เพิ่มหมวดหมู่ใหม่
                  </v-btn>
                </v-col>
              </v-row>
            </v-toolbar>
            <v-divider></v-divider>
          </template>

          <template v-slot:item.code="{ item }">
            <v-chip color="indigo-darken-1" variant="flat" size="small" class="font-weight-black rounded-md px-3">
              {{ item.code }}
            </v-chip>
          </template>
          
          <template v-slot:item.name_th="{ item }">
            <span class="text-body-2 font-weight-bold text-grey-darken-4">{{ item.name_th }}</span>
          </template>

          <template v-slot:item.actions="{ item }">
            <div class="d-flex ga-1">
               <v-btn icon="mdi-pencil-outline" variant="text" color="amber-darken-3" size="32" @click="edit(item.id)"></v-btn>
               <v-btn icon="mdi-trash-can-outline" variant="text" color="red-lighten-1" size="32" @click="remove(item.id)"></v-btn>
            </div>
          </template>

          <template v-slot:no-data>
             <div class="pa-12 text-center">
               <v-icon size="48" color="grey-lighten-3">mdi-database-search</v-icon>
               <div class="text-subtitle-2 text-grey-lighten-1">ไม่พบข้อมูลหมวดหมู่</div>
             </div>
          </template>
        </v-data-table>
      </div>
    </v-card>

    <v-dialog v-model="dialog" :fullscreen="xs" max-width="500px" transition="dialog-bottom-transition" persistent>
      <v-card :rounded="xs ? '0' : 'xl'" class="bg-grey-lighten-5">
        <v-toolbar color="white" flat border>
           <v-btn icon="mdi-close" @click="dialog = false" size="small"></v-btn>
           <v-toolbar-title class="text-subtitle-1 font-weight-black text-indigo-darken-3">
             {{ isEditing ? 'แก้ไขข้อมูลหมวดหมู่' : 'ลงทะเบียนหมวดหมู่ใหม่' }}
           </v-toolbar-title>
           <v-spacer></v-spacer>
           <v-btn variant="flat" color="indigo-darken-1" @click="save" rounded="lg" class="px-6 font-weight-bold">บันทึก</v-btn>
        </v-toolbar>
        <v-card-text :class="xs ? 'pa-4' : 'pa-8'">
            <v-form ref="form">
              <v-card elevation="0" rounded="xl" class="pa-6 border-thin bg-white shadow-sm">
                <v-text-field v-model="formModel.code" label="รหัสอ้างอิง (Code)" variant="outlined" density="comfortable" rounded="lg" class="mb-4" color="indigo"></v-text-field>
                <v-text-field v-model="formModel.name_th" label="ชื่อหมวดหมู่ (ภาษาไทย)" variant="outlined" density="comfortable" rounded="lg" color="indigo"></v-text-field>
              </v-card>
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

function createNewRecord() { return { code: '', name_th: '' } }
const formModel = ref(createNewRecord())
const isEditing = toRef(() => !!formModel.value.id)

const headers = [
  { title: 'รหัสอ้างอิง', key: 'code', align: 'start', minWidth: '120px' },
  { title: 'ชื่อหมวดหมู่ (ภาษาไทย)', key: 'name_th', align: 'start', minWidth: '250px' },
  { title: 'จัดการ', key: 'actions', align: 'end', sortable: false, minWidth: '100px' },
]

const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get("http://localhost:7000/api/users/list_all")
    categories.value = data.list || []
  } catch (error) { console.error(error) } 
  finally { loading.value = false }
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
  if (!confirm("คุณแน่ใจว่าต้องการลบข้อมูลนี้อย่างถาวร?")) return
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
    fetchData(); dialog.value = false
  } catch (error) { console.error(error) }
}
</script>

<style scoped>
.min-h-screen { min-height: 100vh; }
.border-thin { border: 1px solid rgba(0, 0, 0, 0.05) !important; }
.shadow-sm { box-shadow: 0 2px 10px rgba(0,0,0,0.02) !important; }

/* บังคับให้ Scroll แนวนอนแทนการบีบตาราง */
.horizontal-scroll-wrapper {
  width: 100%;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}

/* ตั้งค่าหัวตารางให้ดูดี */
.custom-horizontal-table :deep(.v-data-table-header__content) {
  font-weight: 800 !important;
  color: #3949ab;
  font-size: 0.75rem;
  text-transform: uppercase;
}

/* CSS บังคับให้เป็นแนวนอนเสมอ ไม่เปลี่ยนเป็น Stack */
@media (max-width: 640px) {
  .custom-horizontal-table {
    min-width: 550px; /* บังคับความกว้างขั้นต่ำของตัวตาราง */
  }

  :deep(.v-data-table__table) {
    display: table !important; /* บังคับให้เป็น Table */
  }

  :deep(.v-data-table__thead) {
    display: table-header-group !important; /* แสดงหัวตาราง */
  }

  :deep(.v-data-table__tr) {
    display: table-row !important; /* แสดงเป็นแถว */
  }

  :deep(.v-data-table__td) {
    display: table-cell !important; /* แสดงเป็นช่อง */
    white-space: nowrap; /* ไม่ให้ตัวหนังสือขึ้นบรรทัดใหม่จนแถวเบี้ยว */
    padding: 12px 16px !important;
  }
}
</style>