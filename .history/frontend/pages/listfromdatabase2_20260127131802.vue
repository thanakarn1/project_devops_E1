<template>
  <v-container fluid class="main-dashboard-wrapper min-h-screen pa-4 pa-md-8">
    
    <v-row justify="center" class="mb-8">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="hero-header-card">
          <div class="d-flex align-center pa-6 pa-md-8 relative overflow-hidden">
            <div class="blob-decoration"></div>
            
            <v-avatar color="indigo-darken-4" rounded="xl" size="70" class="me-6 elevation-15 hero-icon-3d">
              <v-icon color="white" size="40">mdi-database-settings</v-icon>
            </v-avatar>
            
            <div class="z-10">
              <h1 class="text-h4 font-weight-black text-indigo-darken-4 tracking-tighter mb-1">
                Vocational <span class="text-indigo-accent-4">Manager</span>
              </h1>
              <div class="d-flex align-center">
                <v-chip size="small" color="indigo-darken-4" class="font-weight-bold px-4 me-3">ADMIN PANEL</v-chip>
                <span class="text-subtitle-2 text-indigo-lighten-1 font-weight-medium d-none d-sm-block">
                  ระบบจัดการหมวดหมู่ข้อมูลวิชาชีพขั้นสูง
                </span>
              </div>
            </div>
            
            <v-spacer></v-spacer>
            
            <v-btn
              icon="mdi-power"
              color="red-darken-1"
              variant="elevated"
              size="50"
              class="logout-btn-3d"
              @click="logout"
            >
              <v-icon size="28">mdi-power</v-icon>
              <v-tooltip activator="parent" location="bottom">ออกจากระบบ</v-tooltip>
            </v-btn>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="glass-container border-thin">
          
          <v-toolbar flat color="transparent" height="100" class="px-4">
            <v-row no-gutters align="center" class="w-100">
              <v-col cols="12" sm="6" md="4">
                <v-text-field
                  v-model="search"
                  label="ค้นหาหมวดหมู่..."
                  prepend-inner-icon="mdi-magnify"
                  variant="solo"
                  flat
                  hide-details
                  rounded="lg"
                  class="search-field-3d"
                ></v-text-field>
              </v-col>
              <v-spacer></v-spacer>
              <v-col cols="12" sm="auto" class="mt-4 mt-sm-0 text-right">
          <v-btn
          color="indigo-darken-4"
              prepend-icon="mdi-plus-circle"
            rounded="lg"
              height="54"
            /* เพิ่ม text-white เข้าไปตรงนี้ครับ */
              class="add-btn-gradient px-8 text-none text-white" 
              @click="add"
              >
                เพิ่มหมวดหมู่ใหม่
            </v-btn>
              </v-col>
            </v-row>
          </v-toolbar>

          <v-divider class="opacity-10"></v-divider>

          <div class="pa-4">
            <v-data-table
              :headers="headers"
              :items="categories"
              :search="search"
              :loading="loading"
              hover
              class="custom-premium-table"
            >
              <template v-slot:loading>
                <v-skeleton-loader type="table-row@5"></v-skeleton-loader>
              </template>

              <template v-slot:item.code="{ item }">
                <div class="d-flex align-center py-3">
                  <div class="code-tag">{{ item.code }}</div>
                </div>
              </template>
              
              <template v-slot:item.name_th="{ item }">
                <span class="font-weight-bold text-indigo-darken-3 text-subtitle-1">{{ item.name_th }}</span>
              </template>

              <template v-slot:item.actions="{ item }">
                <div class="d-flex ga-3 justify-end">
                   <v-btn 
                    icon="mdi-pencil" 
                    variant="flat" 
                    color="indigo-lighten-5" 
                    size="38" 
                    class="text-indigo-darken-2 action-hover-edit"
                    @click="edit(item.id)"
                   ></v-btn>
                   <v-btn 
                    icon="mdi-trash-can-outline" 
                    variant="flat" 
                    color="red-lighten-5" 
                    size="38" 
                    class="text-red-darken-2 action-hover-delete"
                    @click="remove(item.id)"
                   ></v-btn>
                </div>
              </template>

              <template v-slot:no-data>
                <div class="pa-12 text-center">
                  <v-icon size="80" color="indigo-lighten-4">mdi-folder-open-outline</v-icon>
                  <h3 class="text-h6 mt-4 text-grey-darken-1">ไม่พบข้อมูลในขณะนี้</h3>
                </div>
              </template>
            </v-data-table>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" :fullscreen="xs" max-width="500px" transition="dialog-bottom-transition" persistent>
      <v-card rounded="xl" class="dialog-3d">
        <v-toolbar color="indigo-darken-4" flat>
          <v-toolbar-title class="font-weight-black">
            <v-icon class="me-2">mdi-form-select</v-icon>
            {{ isEditing ? 'แก้ไขหมวดหมู่' : 'เพิ่มหมวดหมู่ใหม่' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close" @click="dialog = false"></v-btn>
        </v-toolbar>

        <v-card-text class="pa-8">
          <v-form ref="form">
            <div class="field-label">รหัสอ้างอิงระบบ (Reference Code)</div>
            <v-text-field 
              v-model="formModel.code" 
              placeholder="VEC-XXXX" 
              variant="outlined" 
              rounded="lg"
              class="mb-4"
              color="indigo"
            ></v-text-field>
            
            <div class="field-label">ชื่อหมวดหมู่ภาษาไทย (Category Name)</div>
            <v-text-field 
              v-model="formModel.name_th" 
              placeholder="ระบุชื่อที่ต้องการแสดง..." 
              variant="outlined" 
              rounded="lg"
              color="indigo"
            ></v-text-field>
          </v-form>
        </v-card-text>

        <v-card-actions class="pa-6 bg-grey-lighten-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" class="px-6" @click="dialog = false">ยกเลิก</v-btn>
          <v-btn 
            color="indigo-darken-4" 
            variant="elevated" 
            rounded="lg" 
            class="px-10 font-weight-bold shadow-soft"
            height="48"
            @click="save"
          >
            บันทึกข้อมูล
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
import { onMounted, ref, shallowRef, toRef } from 'vue'
import { useRouter } from 'vue-router' 
import { useDisplay } from 'vuetify'
import axios from 'axios'

const router = useRouter()
const { xs } = useDisplay()

const search = ref('')
const loading = ref(false)
const dialog = shallowRef(false)
const categories = ref([])

const headers = [
  { title: 'CODE', key: 'code', align: 'start', width: '15%' },
  { title: 'ชื่อหมวดหมู่ (ภาษาไทย)', key: 'name_th', align: 'start' },
  { title: 'จัดการ', key: 'actions', align: 'end', sortable: false, width: '15%' },
]

function createNewRecord() { return { code: '', name_th: '' } }
const formModel = ref(createNewRecord())
const isEditing = toRef(() => !!formModel.value.id)

const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get("http://localhost:7000/api/users/list_all")
    categories.value = data.list || []
  } catch (error) { console.error("Fetch error:", error) } 
  finally { loading.value = false }
}

onMounted(() => {
  const token = localStorage.getItem('token')
  if (!token) router.push('/login')
  else fetchData()
})

const add = () => { formModel.value = createNewRecord(); dialog.value = true }
const edit = (id) => {
  const found = categories.value.find(c => c.id === id)
  if(found) { formModel.value = { ...found }; dialog.value = true }
}
const logout = () => { localStorage.removeItem('token'); router.push('/login') }

async function remove(id) {
  if (!confirm("⚠️ คุณยืนยันที่จะลบข้อมูลนี้ใช่หรือไม่?")) return
  try {
    await axios.delete(`http://localhost:7000/api/cat/catdelete/${id}`)
    fetchData()
  } catch (error) { alert("ลบข้อมูลไม่สำเร็จ") }
}

async function save() {
  try {
    const url = isEditing.value ? "updateCatigory" : "createCatigory"
    const method = isEditing.value ? "put" : "post"
    await axios[method](`http://localhost:7000/api/cat/${url}`, formModel.value)
    fetchData(); 
    dialog.value = false
  } catch (error) { alert("บันทึกข้อมูลไม่สำเร็จ") }
}
</script>

<style scoped>
/* 🎨 1. พื้นหลัง Mesh Gradient แบบขยับได้ */
.main-dashboard-wrapper {
  background: radial-gradient(at 0% 0%, rgba(224, 231, 255, 0.5) 0, transparent 50%),
              radial-gradient(at 100% 100%, rgba(199, 210, 254, 0.5) 0, transparent 50%),
              #f8fafc;
  min-height: 100vh;
}

/* 🎨 2. Hero Header 3D Style */
.hero-header-card {
  background: white !important;
  box-shadow: 0 20px 40px -15px rgba(26, 35, 126, 0.15) !important;
  border: 1px solid rgba(26, 35, 126, 0.05);
}

.hero-icon-3d {
  background: linear-gradient(135deg, #1a237e 0%, #3949ab 100%) !important;
  box-shadow: 0 10px 25px rgba(26, 35, 126, 0.4) !important;
  transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
}

.hero-icon-3d:hover { transform: scale(1.1) rotate(5deg); }

.blob-decoration {
  position: absolute;
  top: -50px;
  right: -50px;
  width: 200px;
  height: 200px;
  background: radial-gradient(circle, rgba(63, 81, 181, 0.08) 0%, transparent 70%);
  border-radius: 50%;
}

/* 🎨 3. Glassmorphism Card */
.glass-container {
  background: rgba(255, 255, 255, 0.7) !important;
  backdrop-filter: blur(15px);
  border: 1px solid rgba(255, 255, 255, 0.4);
  box-shadow: 0 30px 60px -12px rgba(0, 0, 0, 0.05) !important;
}

/* 🎨 4. Data Table Styling */
.custom-premium-table :deep(thead th) {
  font-weight: 800 !important;
  color: #1e293b !important;
  text-transform: uppercase;
  letter-spacing: 1px;
  font-size: 0.75rem !important;
  background-color: rgba(248, 250, 252, 0.5) !important;
  border-bottom: 2px solid #e2e8f0 !important;
}

.code-tag {
  background: #1a237e;
  color: white;
  padding: 6px 14px;
  border-radius: 10px;
  font-family: 'JetBrains Mono', monospace;
  font-weight: 700;
  font-size: 0.85rem;
  box-shadow: 0 4px 10px rgba(26, 35, 126, 0.2);
}

/* 🎨 5. Buttons & Interactions */
.add-btn-gradient {
  background: linear-gradient(90deg, #1a237e 0%, #3949ab 100%) !important;
  box-shadow: 0 10px 20px rgba(26, 35, 126, 0.3) !important;
  transition: all 0.3s ease;
}

.add-btn-gradient:hover {
  transform: translateY(-3px);
  box-shadow: 0 15px 30px rgba(26, 35, 126, 0.4) !important;
}

.logout-btn-3d {
  transition: all 0.3s ease;
  box-shadow: 0 8px 15px rgba(211, 47, 47, 0.2) !important;
}

.logout-btn-3d:hover {
  transform: rotate(90deg) scale(1.1);
}

.action-hover-edit:hover { background-color: #3949ab !important; color: white !important; transform: scale(1.1); }
.action-hover-delete:hover { background-color: #d32f2f !important; color: white !important; transform: scale(1.1); }

/* 🎨 6. Form Styles */
.field-label {
  font-size: 0.75rem;
  font-weight: 800;
  color: #475569;
  text-transform: uppercase;
  margin-bottom: 8px;
  letter-spacing: 0.5px;
}

.dialog-3d {
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.25) !important;
}

.search-field-3d :deep(.v-field) {
  box-shadow: 0 10px 20px rgba(0,0,0,0.03) !important;
  border: 1px solid #e2e8f0;
}

/* Responsive fixes */
@media (max-width: 600px) {
  .hero-header-card h1 { font-size: 1.5rem !important; }
  .custom-premium-table { min-width: 700px; } /* ให้ตาราง scroll ในมือถือ */
}
</style>