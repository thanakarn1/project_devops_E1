<template>
  <v-app class="glass-bg">
    <v-container :class="xs ? 'pa-2' : 'pa-6'" fluid class="min-h-screen">
      
      <v-card class="mb-6 glass-card header-gradient" rounded="xl" elevation="0">
        <div :class="xs ? 'pa-4' : 'pa-6'" class="d-flex align-center">
          <v-avatar color="white" :size="xs ? '40' : '56'" class="elevation-10 mr-4 avatar-glow">
            <v-icon color="indigo-darken-3" icon="mdi-auto-fix" :size="xs ? 'default' : 'large'"></v-icon>
          </v-avatar>
          <div>
            <div :class="xs ? 'text-h6' : 'text-h5'" class="font-weight-black text-white tracking-tight">
              VOCATIONAL <span class="text-indigo-lighten-3">HUB</span>
            </div>
            <div class="text-caption text-indigo-lighten-4 font-weight-medium">
              <v-icon icon="mdi-circle-medium" color="green-accent-3"></v-icon> Cloud Management System
            </div>
          </div>
          <v-spacer></v-spacer>
          <v-btn 
            color="white" 
            variant="text" 
            @click="logout" 
            icon="mdi-power" 
            class="logout-btn"
          ></v-btn>
        </div>
      </v-card>

      <v-card class="glass-card elevation-0" rounded="xl">
        <v-data-table
          :headers="filteredHeaders"
          :items="categories"
          :search="search"
          :loading="loading"
          class="custom-table"
        >
          <template v-slot:top>
            <v-toolbar flat color="transparent" :height="xs ? 'auto' : '80'" class="px-4 pt-2">
              <v-row no-gutters align="center" class="w-100">
                <v-col cols="12" sm="5" md="4">
                  <v-text-field
                    v-model="search"
                    density="comfortable"
                    variant="solo"
                    label="Search categories..."
                    prepend-inner-icon="mdi-magnify"
                    hide-details
                    rounded="lg"
                    flat
                    bg-color="rgba(255,255,255,0.8)"
                    class="search-box"
                  ></v-text-field>
                </v-col>
                
                <v-spacer class="d-none d-sm-block"></v-spacer>
                
                <v-col cols="12" sm="auto" :class="xs ? 'mt-3 mb-2' : ''">
                  <v-btn
                    color="indigo-accent-3"
                    variant="elevated"
                    prepend-icon="mdi-plus"
                    rounded="lg"
                    :block="xs"
                    height="48"
                    class="add-btn px-6 font-weight-bold"
                    @click="add"
                  >
                    ADD NEW CATEGORY
                  </v-btn>
                </v-col>
              </v-row>
            </v-toolbar>
          </template>

          <template v-slot:item.code="{ value }">
            <code class="code-badge">{{ value }}</code>
          </template>
          
          <template v-slot:item.name_th="{ value }">
            <span class="text-subtitle-2 font-weight-bold text-slate-900">{{ value }}</span>
          </template>

          <template v-slot:item.actions="{ item }">
            <div class="d-flex justify-end gap-2">
              <v-btn icon="mdi-pencil-outline" variant="flat" color="amber-lighten-4" size="small" class="action-btn text-amber-darken-4" @click="edit(item.id)"></v-btn>
              <v-btn icon="mdi-delete-outline" variant="flat" color="red-lighten-4" size="small" class="action-btn text-red-darken-4" @click="remove(item.id)"></v-btn>
            </div>
          </template>

          <template v-slot:loading>
            <v-skeleton-loader type="table-row-divider@5"></v-skeleton-loader>
          </template>
        </v-data-table>
      </v-card>

      <v-dialog v-model="dialog" :fullscreen="xs" max-width="450px" transition="slide-y-transition">
        <v-card class="glass-dialog" rounded="xl">
          <v-card-title class="pa-6 d-flex align-center">
            <span class="text-h6 font-weight-black">{{ isEditing ? 'EDIT' : 'CREATE' }} CATEGORY</span>
            <v-spacer></v-spacer>
            <v-btn icon="mdi-close" variant="text" @click="dialog = false" size="small"></v-btn>
          </v-card-title>
          
          <v-card-text class="pa-6 pt-0">
            <label class="custom-label">Identity Code</label>
            <v-text-field
              v-model="formModel.code"
              placeholder="e.g. ENG-01"
              variant="outlined"
              density="comfortable"
              rounded="lg"
              color="indigo-accent-3"
              class="mt-1 mb-4"
            ></v-text-field>
            
            <label class="custom-label">Thai Name Description</label>
            <v-text-field
              v-model="formModel.name_th"
              placeholder="ชื่อหมวดหมู่ภาษาไทย"
              variant="outlined"
              density="comfortable"
              rounded="lg"
              color="indigo-accent-3"
              class="mt-1"
            ></v-text-field>
          </v-card-text>

          <v-card-actions class="pa-6 pt-0">
            <v-btn block color="indigo-accent-3" variant="elevated" size="large" rounded="lg" @click="save" class="font-weight-bold">
              {{ isEditing ? 'UPDATE DATA' : 'CONFIRM SAVE' }}
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-dialog>

    </v-container>
  </v-app>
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

const createNewRecord = () => ({ code: '', name_th: '' })
const formModel = ref(createNewRecord())
const isEditing = toRef(() => !!formModel.value.id)

const headers = [
  { title: 'CODE', key: 'code', align: 'start', width: '120px' },
  { title: 'CATEGORY NAME', key: 'name_th', align: 'start' },
  { title: 'ACTIONS', key: 'actions', align: 'end', sortable: false, width: '120px' },
]

const filteredHeaders = computed(() => headers)

const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get("http://localhost:7000/api/users/list_all")
    categories.value = data.list
  } catch (error) {
    console.error("API Error:", error)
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
  if (confirm("Are you sure you want to delete this?")) {
    try {
      await axios.delete(`http://localhost:7000/api/cat/catdelete/${id}`)
      fetchData()
    } catch (e) { console.error(e) }
  }
}

async function save() {
  try {
    const url = isEditing.value ? "updateCatigory" : "createCatigory"
    await axios[isEditing.value ? 'put' : 'post'](`http://localhost:7000/api/cat/${url}`, formModel.value)
    fetchData()
    dialog.value = false
  } catch (e) { console.error(e) }
}
</script>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@400;600;800&display=swap');

/* Global Font & Background */
:deep(*) {
  font-family: 'Plus Jakarta Sans', 'Kanit', sans-serif !important;
}

.glass-bg {
  background: radial-gradient(circle at top right, #4f46e5, #312e81, #111827) !important;
  min-height: 100vh;
}

/* Glassmorphism Effect */
.glass-card {
  background: rgba(255, 255, 255, 0.85) !important;
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.3);
}

.header-gradient {
  background: linear-gradient(135deg, rgba(79, 70, 229, 0.9) 0%, rgba(124, 58, 237, 0.9) 100%) !important;
}

.avatar-glow {
  box-shadow: 0 0 20px rgba(255, 255, 255, 0.4);
}

/* Table Customization */
.custom-table {
  background: transparent !important;
}

:deep(.v-data-table-header) {
  background: rgba(0, 0, 0, 0.03);
  text-transform: uppercase;
  font-size: 0.75rem;
  letter-spacing: 1px;
}

:deep(.v-data-table__tr:hover) {
  background: rgba(79, 70, 229, 0.05) !important;
  transition: 0.3s ease;
}

.code-badge {
  background: #1e293b;
  color: #f8fafc;
  padding: 4px 10px;
  border-radius: 6px;
  font-size: 0.8rem;
  font-weight: bold;
}

/* Buttons & Inputs */
.add-btn {
  box-shadow: 0 10px 20px -10px rgba(79, 70, 229, 0.5);
  transition: 0.3s;
}

.add-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 15px 25px -10px rgba(79, 70, 229, 0.6);
}

.action-btn {
  border-radius: 10px !important;
  transition: 0.2s;
}

.action-btn:hover {
  transform: scale(1.1);
}

.custom-label {
  font-size: 0.75rem;
  font-weight: 800;
  color: #64748b;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.glass-dialog {
  background: rgba(255, 255, 255, 0.95) !important;
  backdrop-filter: blur(20px);
}

/* Mobile Adjustments */
@media (max-width: 600px) {
  .search-box {
    margin: 0 !important;
  }
}
</style>