<template>
  <v-container fluid class="astra-wrapper pa-2 pa-sm-4 min-h-screen">
    <div class="background-glow"></div>

    <v-row>
      <v-col cols="12" md="4">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-indigo-accent">
          <v-card-item class="pa-4 pa-sm-6">
            <v-card-title class="font-weight-black text-white d-flex align-center">
              <v-icon :icon="isEditing ? 'mdi-pencil-circle' : 'mdi-link-variant-plus'" 
                      :color="isEditing ? 'amber-accent-2' : 'indigo-accent-2'" 
                      class="me-2"></v-icon>
              <span class="title-text">{{ isEditing ? 'MODIFY LINK' : 'NEW MATCH' }}</span>
            </v-card-title>
            <v-card-subtitle class="text-indigo-lighten-4 opacity-70">เชื่อมโยงคู่ประเมินเข้าด้วยกัน</v-card-subtitle>
          </v-card-item>

          <v-divider color="white" class="opacity-10"></v-divider>

          <v-card-text class="pa-4 pa-sm-6">
            <div class="d-flex flex-column" style="gap: 24px;">
              
              <v-select
                v-model="selectedPeriod"
                :items="periods"
                item-title="name_th"
                item-value="id"
                label="SELECT PERIOD"
                variant="outlined"
                color="indigo-accent-2"
                prepend-inner-icon="mdi-calendar-clock"
                class="astra-input"
                :loading="loading"
                hide-details="auto"
              ></v-select>

              <v-autocomplete
                v-model="form.evaluator_id"
                :items="evaluators"
                item-title="name_th"
                item-value="id"
                label="EVALUATOR"
                placeholder="พิมพ์ชื่อเพื่อค้นหา..."
                variant="outlined"
                color="cyan-accent-2"
                prepend-inner-icon="mdi-account-tie"
                class="astra-input"
                clearable
                :loading="loading"
                hide-details="auto"
              >
                <template v-slot:item="{ props, item }">
                  <v-list-item v-bind="props" class="astra-list-item">
                    <template v-slot:subtitle>
                      <span class="text-cyan-accent-1">Role: {{ item.raw.role }}</span>
                    </template>
                  </v-list-item>
                </template>
              </v-autocomplete>

              <v-autocomplete
                v-model="form.evaluatee_id"
                :items="evaluatees"
                item-title="name_th"
                item-value="id"
                label="EVALUATEE"
                placeholder="พิมพ์ชื่อ หรือ แผนก..."
                variant="outlined"
                color="pink-accent-2"
                prepend-inner-icon="mdi-account-star"
                class="astra-input"
                clearable
                :loading="loading"
                :custom-filter="filterByDept"
                hide-details="auto"
              >
                <template v-slot:item="{ props, item }">
                  <v-list-item v-bind="props" class="astra-list-item">
                    <template v-slot:subtitle>
                      <span class="text-pink-accent-1">{{ item.raw.dept_name || 'No Sector' }}</span>
                    </template>
                  </v-list-item>
                </template>
              </v-autocomplete>

              <div class="d-flex flex-column mt-2" style="gap: 12px;">
                <v-btn
                  block
                  :color="isEditing ? 'amber-darken-3' : 'indigo-accent-3'"
                  size="large"
                  rounded="lg"
                  height="52"
                  :disabled="!isValidForm || loading"
                  :loading="submitting"
                  @click="saveAssignment"
                  class="font-weight-black shadow-glow"
                >
                  <v-icon :icon="isEditing ? 'mdi-check-all' : 'mdi-plus-circle'" class="me-2"></v-icon>
                  {{ isEditing ? 'SAVE CHANGES' : 'ESTABLISH LINK' }}
                </v-btn>

                <v-btn
                  v-if="isEditing"
                  block
                  variant="text"
                  color="grey-lighten-1"
                  @click="cancelEdit"
                  class="font-weight-bold"
                >
                  CANCEL
                </v-btn>
              </div>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-purple-accent h-100 overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            class="astra-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="transparent" class="px-4 py-4 d-flex flex-column flex-sm-row" height="auto">
                <v-toolbar-title class="font-weight-black text-white">
                  CONNECTIONS ({{ filteredAssignments.length }})
                </v-toolbar-title>
                <v-spacer></v-spacer>
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  label="Search Database..."
                  variant="outlined"
                  density="compact"
                  color="indigo-accent-1"
                  class="mt-2 mt-sm-0 w-100"
                  style="max-width: 280px;"
                  hide-details
                  rounded="lg"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar color="indigo-darken-4" size="38" class="me-3 border-light">
                  <v-icon color="cyan-accent-2" size="18">mdi-account-tie</v-icon>
                </v-avatar>
                <div class="text-truncate">
                  <div class="font-weight-bold text-white text-body-2">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-cyan-accent-1 opacity-60 text-truncate">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="indigo-lighten-4" class="opacity-20 d-none d-sm-inline-flex">mdi-chevron-double-right</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar color="pink-darken-4" size="38" class="me-3 border-light">
                  <v-icon color="pink-accent-2" size="18">mdi-account-school</v-icon>
                </v-avatar>
                <div class="text-truncate">
                  <div class="font-weight-bold text-white text-body-2">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-pink-accent-1 opacity-60 text-truncate">{{ item.evaluatee_dept || '-' }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex justify-end" style="gap: 4px;">
                <v-btn icon="mdi-pencil-outline" variant="text" color="amber-accent-2" size="small" @click="editAssignment(item)"></v-btn>
                <v-btn icon="mdi-trash-can-outline" variant="text" color="red-accent-2" size="small" @click="removeAssignment(item.id)"></v-btn>
              </div>
            </template>
            
            <template v-slot:no-data>
              <div class="pa-10 text-center opacity-30">
                <v-icon size="64" color="white" class="mb-2">mdi-database-off</v-icon>
                <p class="text-white">NO CONNECTIONS FOUND</p>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000" location="bottom right" rounded="lg">
      <v-icon start icon="mdi-shield-check"></v-icon>
      {{ snackbarText }}
    </v-snackbar>
  </v-container>
</template>

<style scoped>
/* 🌌 Dark Universe Theme */
.astra-wrapper {
  background-color: #080915;
  background-image: 
    radial-gradient(circle at 0% 0%, rgba(63, 81, 181, 0.12) 0%, transparent 40%),
    radial-gradient(circle at 100% 100%, rgba(156, 39, 176, 0.08) 0%, transparent 40%);
  position: relative;
  overflow-x: hidden;
}

.background-glow {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background-image: url("https://www.transparenttextures.com/patterns/stardust.pattern");
  opacity: 0.2;
  pointer-events: none;
}

/* 🧪 Glassmorphism Logic */
.astra-glass-card {
  background: rgba(18, 20, 38, 0.8) !important;
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.08) !important;
}

.border-indigo-accent { border-top: 4px solid #536dfe !important; }
.border-purple-accent { border-top: 4px solid #7c4dff !important; }

.title-text {
  background: linear-gradient(45deg, #ffffff, #c5cae9);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: 1px;
}

/* ⌨️ Dark Inputs */
.astra-input :deep(.v-field) {
  background: rgba(0, 0, 0, 0.2) !important;
  border-radius: 12px !important;
}
.astra-input :deep(.v-label), .astra-input :deep(input) {
  color: #e8eaf6 !important;
  font-size: 0.9rem;
}

.astra-list-item {
  background: #121426 !important;
  color: white !important;
}

.shadow-glow {
  box-shadow: 0 4px 15px rgba(83, 109, 254, 0.3);
}

/* 📊 Modern Table Styles */
.astra-table {
  background: transparent !important;
  color: white !important;
}
.astra-table :deep(th) {
  background: rgba(255, 255, 255, 0.03) !important;
  color: #9fa8da !important;
  font-weight: 900 !important;
  text-transform: uppercase;
  font-size: 0.75rem !important;
  letter-spacing: 1px;
}
.astra-table :deep(tr:hover) {
  background: rgba(255, 255, 255, 0.02) !important;
}

.border-light {
  border: 1px solid rgba(255, 255, 255, 0.1);
}

/* 📱 Responsive Mobile (640x800 Optimized) */
@media (max-width: 640px) {
  .astra-table :deep(thead) {
    display: none;
  }
  .astra-table :deep(tbody tr) {
    display: block;
    margin-bottom: 16px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    border-radius: 16px;
    padding: 10px;
    background: rgba(255, 255, 255, 0.02) !important;
    height: auto !important;
  }
  .astra-table :deep(td) {
    display: flex;
    align-items: center;
    border: none !important;
    padding: 6px 12px !important;
  }
  /* ซ่อนลูกศรในมือถือ */
  .astra-table :deep(td:nth-child(2)) { display: none; }
  
  .astra-table :deep(td:last-child) {
    justify-content: flex-end;
    border-top: 1px solid rgba(255, 255, 255, 0.05) !important;
    margin-top: 8px;
    padding-top: 10px !important;
  }
}
</style>