<template>
  <v-container fluid class="pa-4 pa-sm-8 main-content-bg min-h-screen">
    
    <v-row class="mb-6">
      <v-col cols="12">
        <div class="d-flex align-center">
          <v-avatar color="indigo-darken-4" rounded="xl" size="54" class="me-4 elevation-3">
            <v-icon color="white" size="30">mdi-shape-outline</v-icon>
          </v-avatar>
          <div>
            <h1 class="text-h5 font-weight-black text-indigo-darken-4 mb-0 letter-spacing-tight">จัดการหมวดหมู่</h1>
            <div class="d-flex align-center">
              <v-badge dot color="success" inline class="me-2"></v-badge>
              <span class="text-caption text-grey-darken-1 font-weight-bold uppercase-tracking">Vocational Categories Management</span>
            </div>
          </div>
          <v-spacer></v-spacer>
          <v-btn
            color="indigo-darken-3"
            prepend-icon="mdi-plus"
            rounded="xl"
            height="48"
            elevation="4"
            class="px-6 font-weight-black transition-swing d-none d-sm-flex"
            @click="add"
          >
            เพิ่มหมวดหมู่ใหม่
          </v-btn>
          <v-btn
            color="indigo-darken-3"
            icon="mdi-plus"
            size="48"
            elevation="4"
            class="d-flex d-sm-none rounded-xl"
            @click="add"
          ></v-btn>
        </div>
      </v-col>
    </v-row>

    <v-card elevation="0" rounded="xl" class="border-thin glass-card overflow-hidden">
      <v-toolbar flat color="transparent" height="80" class="px-4">
        <v-text-field
          v-model="search"
          label="ค้นหาหมวดหมู่ที่ต้องการ..."
          prepend-inner-icon="mdi-magnify"
          variant="outlined"
          density="comfortable"
          hide-details
          rounded="lg"
          color="indigo-lighten-1"
          class="search-input max-w-400"
        ></v-text-field>
        <v-spacer></v-spacer>
        <v-btn icon="mdi-filter-variant" variant="text" color="grey-darken-1"></v-btn>
        <v-btn icon="mdi-reload" variant="text" color="grey-darken-1" @click="fetchData"></v-btn>
      </v-toolbar>

      <v-divider class="opacity-50"></v-divider>

      <div class="horizontal-scroll-wrapper">
        <v-data-table
          :headers="headers"
          :items="categories"
          :search="search"
          :loading="loading"
          hover
          density="comfortable"
          class="modern-table"
        >
          <template v-slot:item.code="{ item }">
            <v-chip color="indigo-lighten-5" text-color="indigo-darken-4" variant="flat" size="small" class="font-weight-black rounded-lg px-4 border-indigo-light">
              {{ item.code }}
            </v-chip>
          </template>
          
          <template v-slot:item.name_th="{ item }">
            <span class="text-body-2 font-weight-black text-indigo-darken-4">{{ item.name_th }}</span>
          </template>

          <template v-slot:item.actions="{ item }">
            <div class="d-flex justify-end ga-2">
               <v-btn 
                icon="mdi-pencil-box-multiple-outline" 
                variant="tonal" 
                color="amber-darken-4" 
                size="36" 
                rounded="lg"
                @click="edit(item.id)"
               ></v-btn>
               <v-btn 
                icon="mdi-trash-can-arrow-up" 
                variant="tonal" 
                color="red-lighten-1" 
                size="36" 
                rounded="lg"
                @click="remove(item.id)"
               ></v-btn>
            </div>
          </template>

          <template v-slot:loading>
            <v-skeleton-loader type="table-row-divider@5"></v-skeleton-loader>
          </template>

          <template v-slot:no-data>
             <div class="pa-16 text-center">
               <v-avatar size="100" color="grey-lighten-4" class="mb-4">
                  <v-icon size="50" color="grey-lighten-2">mdi-folder-search-outline</v-icon>
               </v-avatar>
               <div class="text-h6 text-grey-darken-1 font-weight-bold">ไม่พบข้อมูลหมวดหมู่</div>
               <div class="text-caption text-grey">กรุณาตรวจสอบคำค้นหาหรือเพิ่มข้อมูลใหม่</div>
             </div>
          </template>
        </v-data-table>
      </div>
    </v-card>

    <v-dialog v-model="dialog" max-width="450px" transition="scale-transition" persistent>
      <v-card rounded="xl" class="elevation-24 overflow-hidden border-0">
        <div :class="isEditing ? 'bg-amber-darken-1' : 'bg-indigo-darken-4'" class="pa-6 text-white d-flex align-center">
          <v-icon size="32" class="me-3">{{ isEditing ? 'mdi-database-edit' : 'mdi-shape-plus' }}</v-icon>
          <div>
            <div class="text-h6 font-weight-black line-height-1">
              {{ isEditing ? 'แก้ไขหมวดหมู่' : 'เพิ่มหมวดหมู่' }}
            </div>
            <div class="text-caption opacity-80 uppercase-tracking font-weight-bold">Vocational Category Form</div>
          </div>
          <v-spacer></v-spacer>
          <v-btn icon="mdi-close" variant="text" color="white" @click="dialog = false" size="small"></v-btn>
        </div>

        <v-card-text class="pa-8 bg-slate-50">
          <v-form ref="form">
            <v-row dense>
              <v-col cols="12">
                <label class="custom-label">รหัสอ้างอิง</label>
                <v-text-field 
                  v-model="formModel.code" 
                  placeholder="เช่น CAT-001" 
                  variant="outlined" 
                  rounded="lg" 
                  bg-color="white" 
                  color="indigo"
                ></v-text-field>
              </v-col>
              <v-col cols="12">
                <label class="custom-label">ชื่อหมวดหมู่ (ภาษาไทย)</label>
                <v-text-field 
                  v-model="formModel.name_th" 
                  placeholder="ระบุชื่อหมวดหมู่..." 
                  variant="outlined" 
                  rounded="lg" 
                  bg-color="white" 
                  color="indigo"
                ></v-text-field>
              </v-col>
            </v-row>
          </v-form>
        </v-card-text>

        <v-divider></v-divider>
        <v-card-actions class="pa-6 bg-white">
          <v-btn variant="text" color="grey-darken-1" rounded="pill" class="px-6 font-weight-bold" @click="dialog = false">ยกเลิก</v-btn>
          <v-spacer></v-spacer>
          <v-btn 
            color="indigo-darken-4" 
            variant="elevated" 
            rounded="pill" 
            class="px-10 font-weight-black elevation-4"
            height="44"
            @click="save"
          >
            บันทึกข้อมูล
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<style scoped>
/* 🖌️ CSS อัปเกรดความตึง */
.main-content-bg {
  background-color: #f8fafc !important;
}

.letter-spacing-tight { letter-spacing: -0.5px; }
.uppercase-tracking { letter-spacing: 1px; text-transform: uppercase; font-size: 0.65rem !important; }
.line-height-1 { line-height: 1.2; }

.glass-card {
  background: rgba(255, 255, 255, 0.9) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(0, 0, 0, 0.05) !important;
}

.border-indigo-light {
  border: 1px solid rgba(63, 81, 181, 0.1) !important;
}

.search-input {
  max-width: 300px;
}

.custom-label {
  font-size: 0.75rem;
  font-weight: 800;
  color: #1a237e;
  margin-bottom: 8px;
  display: block;
}

/* Modern Table Styling */
.modern-table :deep(thead) {
  background-color: #f1f5f9;
}
.modern-table :deep(th) {
  font-weight: 800 !important;
  color: #475569 !important;
  font-size: 0.75rem !important;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.modern-table :deep(tr:nth-child(even)) {
  background-color: #fbfcfd;
}

/* Scroll Control */
.horizontal-scroll-wrapper {
  width: 100%;
  overflow-x: auto;
}

@media (max-width: 640px) {
  .search-input { max-width: 100%; }
  .modern-table { min-width: 600px; }
}
</style>