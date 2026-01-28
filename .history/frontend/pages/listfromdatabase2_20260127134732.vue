<template>
  <v-container fluid class="astra-wrapper min-h-screen pa-4 pa-md-8">
    <div class="background-glow"></div>
    
    <v-row justify="center" class="mb-8 relative">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="astra-header-card shimmer-box">
          <div class="d-flex align-center pa-6 pa-md-10 relative overflow-hidden">
            
            <v-avatar color="transparent" rounded="xl" size="80" class="me-6 astra-icon-3d">
              <v-icon color="white" size="45">mdi-atom</v-icon>
            </v-avatar>
            
            <div class="z-10">
              <h1 class="text-h3 font-weight-black text-white tracking-tighter mb-1 title-gradient">
                Vocational <span class="text-accent">Nova</span>
              </h1>
              <div class="d-flex align-center">
                <v-chip size="small" color="white" variant="outlined" class="font-weight-black px-4 me-3">V.2.0 PRO</v-chip>
                <span class="text-subtitle-1 text-purple-lighten-4 font-weight-medium d-none d-sm-block opacity-80">
                  Dashboard จัดการข้อมูลวิชาชีพยุคใหม่
                </span>
              </div>
            </div>
            
            <v-spacer></v-spacer>
            
            <v-btn
              icon="mdi-power-variant"
              color="white"
              variant="outlined"
              size="55"
              class="astra-logout-btn"
              @click="logout"
            >
              <v-icon size="30" color="red-accent-2">mdi-power</v-icon>
              <v-tooltip activator="parent" location="bottom">Terminate Session</v-tooltip>
            </v-btn>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="astra-glass-card">
          
          <v-toolbar flat color="transparent" height="110" class="px-6">
            <v-row no-gutters align="center" class="w-100">
              <v-col cols="12" sm="6" md="5">
                <v-text-field
                  v-model="search"
                  label="Search Protocol..."
                  prepend-inner-icon="mdi-database-search"
                  variant="outlined"
                  flat
                  hide-details
                  rounded="pill"
                  class="astra-search-bar"
                  color="purple-accent-2"
                ></v-text-field>
              </v-col>
              <v-spacer></v-spacer>
              <v-col cols="12" sm="auto" class="mt-4 mt-sm-0 text-right">
                <v-btn
                  color="purple-accent-3"
                  prepend-icon="mdi-plus-box"
                  rounded="pill"
                  height="58"
                  class="astra-add-btn px-10 text-none"
                  @click="add"
                >
                  <span class="text-white font-weight-black text-button">เพิ่มหมวดหมู่ใหม่</span>
                </v-btn>
              </v-col>
            </v-row>
          </v-toolbar>

          <v-divider class="astra-divider"></v-divider>

          <div class="pa-6">
            <v-data-table
              :headers="headers"
              :items="categories"
              :search="search"
              :loading="loading"
              hover
              class="astra-table"
            >
              <template v-slot:loading>
                <div class="pa-10 text-center">
                  <v-progress-circular indeterminate color="purple-accent-2" size="50"></v-progress-circular>
                  <div class="mt-4 text-purple-lighten-4">กำลังดึงข้อมูลจากระบบ...</div>
                </div>
              </template>

              <template v-slot:item.code="{ item }">
                <div class="d-flex align-center py-4">
                  <div class="astra-tag"># {{ item.code }}</div>
                </div>
              </template>
              
              <template v-slot:item.name_th="{ item }">
                <span class="font-weight-bold text-white text-h6">{{ item.name_th }}</span>
              </template>

              <template v-slot:item.actions="{ item }">
                <div class="d-flex ga-4 justify-end">
                   <v-btn 
                    icon="mdi-pencil-box-multiple" 
                    variant="text" 
                    color="cyan-accent-2" 
                    size="42" 
                    class="action-btn-glow"
                    @click="edit(item.id)"
                   ></v-btn>
                   <v-btn 
                    icon="mdi-delete-circle" 
                    variant="text" 
                    color="pink-accent-2" 
                    size="42" 
                    class="action-btn-glow"
                    @click="remove(item.id)"
                   ></v-btn>
                </div>
              </template>

              <template v-slot:no-data>
                <div class="pa-12 text-center">
                  <v-icon size="100" class="opacity-20 mb-4">mdi-data-matrix-scan</v-icon>
                  <h3 class="text-h5 text-purple-lighten-4 opacity-50">Empty Data Vault</h3>
                </div>
              </template>
            </v-data-table>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" :fullscreen="xs" max-width="550px" persistent>
      <v-card rounded="xl" class="astra-dialog">
        <v-toolbar color="purple-darken-4" flat class="px-4">
          <v-icon color="purple-accent-2" class="me-3">mdi-creation</v-icon>
          <v-toolbar-title class="font-weight-black text-white uppercase tracking-widest">
            {{ isEditing ? 'Update Sequence' : 'New Deployment' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close-circle" variant="text" color="white" @click="dialog = false"></v-btn>
        </v-toolbar>

        <v-card-text class="pa-10 astra-dialog-body">
          <v-form ref="form">
            <div class="astra-input-label">Ident_Code_Ref</div>
            <v-text-field 
              v-model="formModel.code" 
              placeholder="VEC-ID-XXXX" 
              variant="filled" 
              rounded="t-lg"
              class="mb-6 astra-field"
              bg-color="rgba(255,255,255,0.05)"
              color="purple-accent-2"
            ></v-text-field>
            
            <div class="astra-input-label">Display_Name_Locale_TH</div>
            <v-text-field 
              v-model="formModel.name_th" 
              placeholder="ระบุชื่อหมวดหมู่ที่นี่..." 
              variant="filled" 
              rounded="t-lg"
              class="astra-field"
              bg-color="rgba(255,255,255,0.05)"
              color="purple-accent-2"
            ></v-text-field>
          </v-form>
        </v-card-text>

        <v-card-actions class="pa-8 astra-dialog-footer">
          <v-spacer></v-spacer>
          <v-btn variant="text" color="purple-lighten-4" class="px-8 font-weight-bold" @click="dialog = false">ABORT</v-btn>
          <v-btn 
            color="purple-accent-3" 
            variant="elevated" 
            rounded="pill" 
            class="px-12 font-weight-black text-white astra-save-btn"
            height="50"
            @click="save"
          >
            COMMIT CHANGES
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
/* --- LOGIC เหมือนเดิมทุกประการ ไม่มีการเปลี่ยนแปลง --- */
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
  { title: 'IDENT_CODE', key: 'code', align: 'start', width: '20%' },
  { title: 'CATEGORY_NAME_TH', key: 'name_th', align: 'start' },
  { title: 'COMMANDS', key: 'actions', align: 'end', sortable: false, width: '15%' },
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
  if (!confirm("⚠️ CONFIRM DATA DELETION?")) return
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
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;700;800&display=swap');

/* 🌌 1. Astra Wrapper & Animated Background */
.astra-wrapper {
  background-color: #0a0a14;
  background-image: 
    radial-gradient(at 0% 0%, rgba(76, 29, 149, 0.3) 0, transparent 50%),
    radial-gradient(at 100% 100%, rgba(190, 24, 93, 0.2) 0, transparent 50%);
  font-family: 'Plus Jakarta Sans', sans-serif;
  position: relative;
  overflow: hidden;
}

.background-glow {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0; left: 0;
  background: url("https://www.transparenttextures.com/patterns/stardust.pattern");
  opacity: 0.1;
  pointer-events: none;
}

/* 🌌 2. Header & Shimmer Effect */
.astra-header-card {
  background: linear-gradient(135deg, rgba(255,255,255,0.05) 0%, rgba(255,255,255,0) 100%) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255,255,255,0.1);
  box-shadow: 0 25px 50px -12px rgba(0,0,0,0.5) !important;
}

.title-gradient {
  background: linear-gradient(to right, #fff, #c4b5fd);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.astra-icon-3d {
  background: linear-gradient(45deg, #7c3aed, #db2777);
  box-shadow: 0 0 30px rgba(124, 58, 237, 0.6);
  border: 2px solid rgba(255,255,255,0.2);
}

/* 🌌 3. Glass Card & Table */
.astra-glass-card {
  background: rgba(15, 15, 25, 0.7) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(139, 92, 246, 0.2) !important;
}

.astra-table {
  background: transparent !important;
  color: #fff !important;
}

.astra-table :deep(thead th) {
  color: #a78bfa !important;
  font-size: 0.8rem !important;
  font-weight: 800 !important;
  text-transform: uppercase;
  letter-spacing: 2px;
  background: rgba(139, 92, 246, 0.05) !important;
  border-bottom: 1px solid rgba(139, 92, 246, 0.3) !important;
}

.astra-table :deep(tbody tr:hover) {
  background: rgba(139, 92, 246, 0.08) !important;
}

.astra-tag {
  background: #1e1b4b;
  color: #c4b5fd;
  padding: 6px 16px;
  border-radius: 50px;
  border: 1px solid rgba(167, 139, 250, 0.3);
  font-family: monospace;
  font-weight: bold;
}

/* 🌌 4. Interactive Elements */
.astra-add-btn {
  background: linear-gradient(45deg, #7c3aed, #c026d3) !important;
  box-shadow: 0 0 25px rgba(124, 58, 237, 0.5) !important;
  animation: pulse-aura 3s infinite;
}

@keyframes pulse-aura {
  0% { box-shadow: 0 0 0 0 rgba(124, 58, 237, 0.7); }
  70% { box-shadow: 0 0 0 15px rgba(124, 58, 237, 0); }
  100% { box-shadow: 0 0 0 0 rgba(124, 58, 237, 0); }
}

.astra-search-bar :deep(.v-field) {
  background: rgba(255,255,255,0.03) !important;
  color: white !important;
}

.action-btn-glow:hover {
  transform: scale(1.2);
  filter: drop-shadow(0 0 8px currentColor);
}

/* 🌌 5. Dialog & Forms */
.astra-dialog {
  background: #0f172a !important;
  border: 1px solid #7c3aed;
}

.astra-input-label {
  font-size: 0.7rem;
  font-weight: 800;
  color: #a78bfa;
  text-transform: uppercase;
  margin-bottom: 8px;
  letter-spacing: 1.5px;
}

.astra-field :deep(input) { color: white !important; font-weight: bold; }

.astra-divider { border-color: rgba(139, 92, 246, 0.2) !important; }

/* Scrollbar Customization */
::-webkit-scrollbar { width: 8px; }
::-webkit-scrollbar-track { background: #0a0a14; }
::-webkit-scrollbar-thumb { background: #4c1d95; border-radius: 10px; }
::-webkit-scrollbar-thumb:hover { background: #7c3aed; }

@media (max-width: 600px) {
  .astra-table { min-width: 800px; }
}
</style>