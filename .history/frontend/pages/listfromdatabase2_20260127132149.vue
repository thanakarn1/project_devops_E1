<template>
  <v-container fluid class="dark-dashboard-wrapper min-h-screen pa-4 pa-md-8">
    
    <v-row justify="center" class="mb-8">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="cyber-header-card">
          <div class="d-flex align-center pa-6 pa-md-8 relative overflow-hidden">
            <div class="purple-glow-orb"></div>
            
            <v-avatar color="deep-purple-accent-4" rounded="xl" size="70" class="me-6 cyber-icon-3d">
              <v-icon color="white" size="40">mdi-database-eye</v-icon>
            </v-avatar>
            
            <div class="z-10">
              <h1 class="text-h4 font-weight-black text-white tracking-tighter mb-1">
                Vocational <span class="text-deep-purple-accent-2">Manager</span>
              </h1>
              <div class="d-flex align-center">
                <v-chip size="small" color="deep-purple-accent-4" class="font-weight-bold px-4 me-3 text-white">ADMIN SYSTEM</v-chip>
                <span class="text-subtitle-2 text-purple-lighten-3 font-weight-medium d-none d-sm-block opacity-70">
                  ระบบจัดการข้อมูลวิชาชีพมิติใหม่
                </span>
              </div>
            </div>
            
            <v-spacer></v-spacer>
            
            <v-btn
              icon="mdi-power"
              color="red-accent-4"
              variant="elevated"
              size="50"
              class="logout-btn-cyber"
              @click="logout"
            >
              <v-icon size="28" color="white">mdi-power</v-icon>
              <v-tooltip activator="parent" location="bottom">ออกจากระบบ</v-tooltip>
            </v-btn>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="dark-glass-container">
          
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
                  class="cyber-search-field"
                ></v-text-field>
              </v-col>
              <v-spacer></v-spacer>
              <v-col cols="12" sm="auto" class="mt-4 mt-sm-0 text-right">
                <v-btn
                  color="deep-purple-accent-4"
                  prepend-icon="mdi-plus-circle"
                  rounded="lg"
                  height="54"
                  class="add-btn-purple px-8 text-none text-white font-weight-bold"
                  @click="add"
                >
                  เพิ่มหมวดหมู่ใหม่
                </v-btn>
              </v-col>
            </v-row>
          </v-toolbar>

          <v-divider class="divider-purple"></v-divider>

          <div class="pa-4">
            <v-data-table
              :headers="headers"
              :items="categories"
              :search="search"
              :loading="loading"
              hover
              class="dark-theme-table"
            >
              <template v-slot:loading>
                <v-progress-linear color="deep-purple-accent-4" indeterminate></v-progress-linear>
              </template>

              <template v-slot:item.code="{ item }">
                <div class="d-flex align-center py-3">
                  <div class="cyber-code-tag">{{ item.code }}</div>
                </div>
              </template>
              
              <template v-slot:item.name_th="{ item }">
                <span class="font-weight-bold text-purple-lighten-4 text-subtitle-1">{{ item.name_th }}</span>
              </template>

              <template v-slot:item.actions="{ item }">
                <div class="d-flex ga-3 justify-end">
                   <v-btn 
                    icon="mdi-pencil-outline" 
                    variant="tonal" 
                    color="purple-accent-1" 
                    size="38" 
                    class="action-purple-edit"
                    @click="edit(item.id)"
                   ></v-btn>
                   <v-btn 
                    icon="mdi-delete-outline" 
                    variant="tonal" 
                    color="pink-accent-2" 
                    size="38" 
                    class="action-purple-delete"
                    @click="remove(item.id)"
                   ></v-btn>
                </div>
              </template>

              <template v-slot:no-data>
                <div class="pa-12 text-center">
                  <v-icon size="80" color="purple-darken-3">mdi-database-off-outline</v-icon>
                  <h3 class="text-h6 mt-4 text-purple-lighten-3 opacity-50">ไม่พบข้อมูลในฐานระบบ</h3>
                </div>
              </template>
            </v-data-table>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" :fullscreen="xs" max-width="500px" persistent>
      <v-card rounded="xl" class="cyber-dialog">
        <v-toolbar color="deep-purple-darken-4" flat>
          <v-toolbar-title class="font-weight-black text-white">
            <v-icon class="me-2" color="purple-accent-2">mdi-lightning-bolt</v-icon>
            {{ isEditing ? 'แก้ไขข้อมูลหมวดหมู่' : 'สร้างหมวดหมู่ใหม่' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close" color="white" @click="dialog = false"></v-btn>
        </v-toolbar>

        <v-card-text class="pa-8 bg-black-darken-1">
          <v-form ref="form">
            <div class="cyber-label">SYSTEM_CODE</div>
            <v-text-field 
              v-model="formModel.code" 
              placeholder="VEC-XXXX" 
              variant="outlined" 
              rounded="lg"
              class="mb-4 cyber-input"
              color="purple-accent-2"
            ></v-text-field>
            
            <div class="cyber-label">CATEGORY_NAME_TH</div>
            <v-text-field 
              v-model="formModel.name_th" 
              placeholder="กรอกชื่อหมวดหมู่..." 
              variant="outlined" 
              rounded="lg"
              class="cyber-input"
              color="purple-accent-2"
            ></v-text-field>
          </v-form>
        </v-card-text>

        <v-card-actions class="pa-6 bg-deep-purple-darken-4">
          <v-spacer></v-spacer>
          <v-btn variant="text" color="purple-lighten-3" class="px-6" @click="dialog = false">ยกเลิก</v-btn>
          <v-btn 
            color="purple-accent-3" 
            variant="elevated" 
            rounded="lg" 
            class="px-10 font-weight-black text-white"
            height="48"
            @click="save"
          >
            บันทึกโปรโตคอล
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
/* --- โค้ดส่วน Logic เดิมทั้งหมด ไม่มีการเปลี่ยนแปลง --- */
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
/* 🌌 1. พื้นหลัง Midnight Purple */
.dark-dashboard-wrapper {
  background: radial-gradient(circle at top right, #2d1b69 0%, #0f172a 100%);
  color: #f1f5f9;
}

/* 🌌 2. Cyber Card Header */
.cyber-header-card {
  background: rgba(30, 41, 59, 0.7) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(139, 92, 246, 0.3);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.3) !important;
}

.cyber-icon-3d {
  background: linear-gradient(135deg, #6366f1 0%, #a855f7 100%) !important;
  box-shadow: 0 0 20px rgba(168, 85, 247, 0.5) !important;
}

.purple-glow-orb {
  position: absolute;
  top: -100px;
  right: -50px;
  width: 250px;
  height: 250px;
  background: radial-gradient(circle, rgba(139, 92, 246, 0.2) 0%, transparent 70%);
}

/* 🌌 3. Dark Glass Table Container */
.dark-glass-container {
  background: rgba(15, 23, 42, 0.8) !important;
  backdrop-filter: blur(12px);
  border: 1px solid rgba(139, 92, 246, 0.2) !important;
  box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5) !important;
}

.dark-theme-table {
  background: transparent !important;
  color: #cbd5e1 !important;
}

/* ปรับแต่งหัวตาราง */
.dark-theme-table :deep(thead th) {
  background-color: rgba(30, 41, 59, 0.5) !important;
  color: #a78bfa !important;
  font-weight: 900 !important;
  text-transform: uppercase;
  letter-spacing: 1.5px;
  border-bottom: 2px solid rgba(139, 92, 246, 0.3) !important;
}

.dark-theme-table :deep(tbody tr:hover) {
  background-color: rgba(139, 92, 246, 0.1) !important;
}

/* 🌌 4. Elements & Tags */
.cyber-code-tag {
  background: rgba(139, 92, 246, 0.2);
  color: #ddd6fe;
  padding: 6px 14px;
  border-radius: 8px;
  border: 1px solid rgba(139, 92, 246, 0.4);
  font-family: 'JetBrains Mono', monospace;
  font-weight: bold;
  box-shadow: 0 0 15px rgba(139, 92, 246, 0.1);
}

.add-btn-purple {
  background: linear-gradient(90deg, #7c3aed 0%, #4f46e5 100%) !important;
  box-shadow: 0 0 20px rgba(124, 58, 237, 0.4) !important;
  transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
}

.add-btn-purple:hover {
  transform: translateY(-2px) scale(1.02);
  box-shadow: 0 0 30px rgba(124, 58, 237, 0.6) !important;
}

.cyber-search-field :deep(.v-field) {
  background: #1e293b !important;
  color: white !important;
  border: 1px solid rgba(139, 92, 246, 0.2);
}

/* Actions */
.action-purple-edit:hover { background: #7c3aed !important; color: white !important; }
.action-purple-delete:hover { background: #f43f5e !important; color: white !important; }

/* 🌌 5. Dialog & Form */
.cyber-dialog {
  border: 1px solid rgba(139, 92, 246, 0.5);
  box-shadow: 0 0 50px rgba(139, 92, 246, 0.2) !important;
}

.cyber-label {
  font-size: 0.7rem;
  font-weight: 900;
  color: #a78bfa;
  letter-spacing: 1px;
  margin-bottom: 6px;
}

.cyber-input :deep(input) { color: white !important; }
.cyber-input :deep(fieldset) { border-color: rgba(139, 92, 246, 0.3) !important; }

.divider-purple { border-color: rgba(139, 92, 246, 0.2) !important; }

@media (max-width: 600px) {
  .dark-theme-table { min-width: 700px; }
}
</style>