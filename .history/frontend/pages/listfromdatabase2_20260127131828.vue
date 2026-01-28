<template>
  <v-container fluid class="pa-4 pa-sm-8 main-dashboard-bg min-h-screen">
    
    <v-row justify="center" class="mb-6">
      <v-col cols="12">
        <v-card elevation="0" rounded="xl" class="header-card overflow-hidden">
          <div class="d-flex align-center pa-5 relative">
            <div class="header-blob"></div>
            
            <v-avatar color="indigo-darken-4" rounded="lg" size="56" class="me-5 elevation-10 hero-icon">
              <v-icon color="white" size="32">mdi-layers-triple</v-icon>
            </v-avatar>
            
            <div>
              <h1 class="text-h5 font-weight-black text-indigo-darken-4 mb-0 tracking-tighter">
                จัดการหมวดหมู่
              </h1>
              <div class="d-flex align-center mt-1">
                <v-chip size="x-small" color="indigo-darken-4" variant="flat" class="font-weight-bold me-2">CORE</v-chip>
                <span class="text-caption text-indigo-lighten-1 font-weight-bold text-uppercase tracking-widest">
                  Vocational Categories Management
                </span>
              </div>
            </div>
            
            <v-spacer></v-spacer>
            
            <v-btn
              icon="mdi-power"
              color="red-lighten-5"
              class="text-red-darken-2 rounded-xl shadow-soft pulse-hover"
              variant="flat"
              size="48"
              @click="logout"
            ></v-btn>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-card elevation="0" rounded="xl" class="table-glass-card border-thin">
      <v-toolbar flat color="transparent" height="90" class="px-6">
        <v-row no-gutters align="center">
          <v-col cols="12" sm="5" md="4">
            <v-text-field
              v-model="search"
              label="ค้นหาข้อมูล..."
              prepend-inner-icon="mdi-magnify-scan"
              variant="outlined"
              flat
              hide-details
              rounded="xl"
              bg-color="white"
              color="indigo-darken-2"
              density="comfortable"
              class="search-glow"
            ></v-text-field>
          </v-col>
          <v-spacer></v-spacer>
          <v-col cols="12" sm="auto" class="mt-4 mt-sm-0">
            <v-btn
              color="indigo-darken-4"
              prepend-icon="mdi-plus-thick"
              rounded="xl"
              height="52"
              elevation="8"
              @click="add"
              class="text-none font-weight-black px-8 btn-gradient"
            >
              เพิ่มหมวดหมู่ใหม่
            </v-btn>
          </v-col>
        </v-row>
      </v-toolbar>

      <v-divider class="mx-6 opacity-20"></v-divider>

      <div class="horizontal-scroll-wrapper pa-4">
        <v-data-table
          :headers="headers"
          :items="categories"
          :search="search"
          :loading="loading"
          hover
          density="comfortable"
          class="premium-table"
        >
          <template v-slot:loading>
            <v-skeleton-loader type="table-row@5"></v-skeleton-loader>
          </template>

          <template v-slot:item.code="{ item }">
            <div class="py-2">
              <span class="code-badge">{{ item.code }}</span>
            </div>
          </template>
          
          <template v-slot:item.name_th="{ item }">
            <span class="text-subtitle-2 font-weight-black text-slate-700">{{ item.name_th }}</span>
          </template>

          <template v-slot:item.actions="{ item }">
            <div class="d-flex ga-2 justify-end">
               <v-btn 
                icon="mdi-pencil-circle" 
                variant="tonal" 
                color="indigo-darken-1" 
                size="40" 
                class="action-btn-edit"
                @click="edit(item.id)"
               ></v-btn>
               <v-btn 
                icon="mdi-delete-circle" 
                variant="tonal" 
                color="red-accent-2" 
                size="40" 
                class="action-btn-delete"
                @click="remove(item.id)"
               ></v-btn>
            </div>
          </template>

          <template v-slot:no-data>
             <div class="pa-16 text-center empty-state">
               <v-img src="https://cdn-icons-png.flaticon.com/512/7486/7486744.png" height="100" class="mx-auto mb-4 opacity-40 grayscale"></v-img>
               <div class="text-h6 text-indigo-darken-4 font-weight-black">ไม่พบข้อมูลในระบบ</div>
               <div class="text-caption text-grey-darken-1">กรุณาลองตรวจสอบคำค้นหาใหม่อีกครั้ง</div>
             </div>
          </template>
        </v-data-table>
      </div>
    </v-card>

    <v-dialog v-model="dialog" :fullscreen="xs" max-width="480px" transition="slide-y-reverse-transition" persistent>
      <v-card :rounded="xs ? '0' : '24'" class="dialog-modern overflow-hidden">
        <div class="dialog-header-gradient pa-6 text-white text-center relative">
          <v-btn icon="mdi-close" position="absolute" style="top:10px; right:10px" variant="text" size="small" @click="dialog = false"></v-btn>
          <v-icon size="48" class="mb-2">mdi-database-plus-outline</v-icon>
          <div class="text-h6 font-weight-black">
            {{ isEditing ? 'แก้ไขข้อมูล' : 'ลงทะเบียนใหม่' }}
          </div>
          <div class="text-caption opacity-70">โปรดกรอกรายละเอียดให้ครบถ้วน</div>
        </div>

        <v-card-text class="pa-8 bg-white">
          <v-form ref="form">
            <div class="input-group mb-5">
              <label class="input-label">รหัสอ้างอิง</label>
              <v-text-field 
                v-model="formModel.code" 
                placeholder="เช่น VEC-001" 
                variant="outlined" 
                density="comfortable" 
                rounded="lg" 
                color="indigo-darken-4"
                hide-details
              ></v-text-field>
            </div>
            
            <div class="input-group">
              <label class="input-label">ชื่อหมวดหมู่ (ภาษาไทย)</label>
              <v-text-field 
                v-model="formModel.name_th" 
                placeholder="ระบุชื่อหมวดหมู่ที่ต้องการ..." 
                variant="outlined" 
                density="comfortable" 
                rounded="lg" 
                color="indigo-darken-4"
                hide-details
              ></v-text-field>
            </div>
          </v-form>
        </v-card-text>

        <v-divider class="opacity-10"></v-divider>
        
        <v-card-actions class="pa-6 bg-grey-lighten-5">
          <v-btn variant="text" color="grey-darken-2" rounded="xl" class="px-6 font-weight-bold" @click="dialog = false">ยกเลิก</v-btn>
          <v-spacer></v-spacer>
          <v-btn 
            color="indigo-darken-4" 
            variant="elevated" 
            rounded="xl" 
            class="px-10 font-weight-black elevation-6 btn-gradient"
            height="48"
            @click="save"
          >
            ยืนยันการบันทึก
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
/* --- LOGIC เหมือนเดิมทุกบรรทัด --- */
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
  { title: 'CODE', key: 'code', align: 'start', width: '150px' },
  { title: 'CATEGORY NAME (TH)', key: 'name_th', align: 'start', minWidth: '300px' },
  { title: 'MANAGEMENT', key: 'actions', align: 'end', sortable: false, width: '140px' },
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
/* 🎨 UI Enhancement Styles */
.main-dashboard-bg {
  background: linear-gradient(135deg, #f0f4f8 0%, #e2e8f0 100%) !important;
}

/* Header Enhancements */
.header-card {
  background: rgba(255, 255, 255, 0.7) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.8);
  box-shadow: 0 10px 30px -10px rgba(0,0,0,0.05);
}

.header-blob {
  position: absolute;
  top: -20px;
  right: -20px;
  width: 100px;
  height: 100px;
  background: radial-gradient(circle, rgba(63, 81, 181, 0.1) 0%, transparent 70%);
  z-index: 0;
}

.hero-icon {
  box-shadow: 0 10px 20px rgba(26, 35, 126, 0.3);
  transition: transform 0.3s ease;
}

.hero-icon:hover { transform: scale(1.05) rotate(5deg); }

/* Table Enhancements */
.table-glass-card {
  background: rgba(255, 255, 255, 0.8) !important;
  backdrop-filter: blur(20px);
  box-shadow: 0 15px 35px rgba(0,0,0,0.03) !important;
}

.premium-table :deep(thead) {
  background-color: #f8fafc;
}

.premium-table :deep(th) {
  font-weight: 800 !important;
  color: #1e293b !important;
  letter-spacing: 1px;
  font-size: 0.7rem !important;
  border-bottom: 2px solid #e2e8f0 !important;
}

.code-badge {
  background: #1a237e;
  color: white;
  padding: 4px 12px;
  border-radius: 8px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 0.75rem;
  font-weight: 700;
  box-shadow: 0 4px 10px rgba(26, 35, 126, 0.2);
}

/* Form Styles */
.input-label {
  display: block;
  font-size: 0.75rem;
  font-weight: 900;
  color: #334155;
  margin-bottom: 6px;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.dialog-header-gradient {
  background: linear-gradient(135deg, #1a237e 0%, #3f51b5 100%);
}

.btn-gradient {
  background: linear-gradient(90deg, #1a237e 0%, #3949ab 100%) !important;
  transition: all 0.3s ease !important;
}

.btn-gradient:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(26, 35, 126, 0.4) !important;
}

/* Utility */
.tracking-tighter { letter-spacing: -1.5px; }
.tracking-widest { letter-spacing: 2px; }
.shadow-soft { box-shadow: 0 5px 15px rgba(0,0,0,0.05); }
.grayscale { filter: grayscale(1); }

/* Buttons Micro-interactions */
.action-btn-edit:hover { transform: scale(1.1); background-color: #e8eaf6 !important; }
.action-btn-delete:hover { transform: scale(1.1); background-color: #ffebee !important; }

/* Responsive Adjustments */
@media (max-width: 640px) {
  .premium-table { min-width: 600px; }
}
</style>