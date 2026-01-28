<template>
  <v-container fluid class="astra-wrapper pa-2 pa-sm-4 min-h-screen">
    <div class="background-glow"></div>

    <v-row>
      <v-col cols="12" md="4">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-neon-indigo h-100">
          <v-card-item class="pa-4 pa-sm-6">
            <v-card-title class="font-weight-black text-white title-gradient d-flex align-center">
              <v-icon :icon="isEditing ? 'mdi-pencil-circle' : 'mdi-link-variant-plus'" start color="indigo-accent-2"></v-icon>
              {{ isEditing ? 'MODIFY CORE' : 'MATCHMAKING' }}
            </v-card-title>
            <v-card-subtitle class="text-indigo-lighten-4 opacity-70">เชื่อมโยงกรรมการและผู้รับการประเมิน</v-card-subtitle>
          </v-card-item>

          <v-divider class="border-opacity-25" color="indigo-lighten-3"></v-divider>

          <v-card-text class="d-flex flex-column ga-5 mt-2 pa-4 pa-sm-6">
            <v-select
              v-model="selectedPeriod"
              :items="periods"
              item-title="name_th"
              item-value="id"
              label="SELECT PERIOD"
              variant="outlined"
              color="indigo-accent-2"
              prepend-inner-icon="mdi-calendar-clock"
              class="astra-field"
              :loading="loading"
              hide-details="auto"
            ></v-select>

            <v-divider class="border-opacity-10"></v-divider>

            <v-autocomplete
              v-model="form.evaluator_id"
              :items="evaluators"
              item-title="name_th"
              item-value="id"
              label="EVALUATOR (กรรมการ)"
              placeholder="ค้นหาชื่อกรรมการ..."
              variant="outlined"
              color="cyan-accent-2"
              prepend-inner-icon="mdi-account-tie-hat"
              class="astra-field"
              clearable
              :loading="loading"
              hide-details="auto"
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" class="astra-list-item">
                  <template v-slot:subtitle>
                    <span class="text-cyan-accent-1 opacity-70">Role: {{ item.raw.role }}</span>
                  </template>
                </v-list-item>
              </template>
            </v-autocomplete>

            <v-autocomplete
              v-model="form.evaluatee_id"
              :items="evaluatees"
              item-title="name_th"
              item-value="id"
              label="EVALUATEE (ผู้รับการประเมิน)"
              placeholder="ค้นหาชื่อ หรือ แผนก..."
              variant="outlined"
              color="pink-accent-2"
              prepend-inner-icon="mdi-account-star"
              class="astra-field"
              clearable
              :loading="loading"
              :custom-filter="filterByDept"
              hide-details="auto"
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" class="astra-list-item">
                  <template v-slot:subtitle>
                    <span class="text-pink-accent-1 opacity-70">{{ item.raw.dept_name || 'No Sector' }}</span>
                  </template>
                </v-list-item>
              </template>
            </v-autocomplete>

            <div class="d-flex flex-column ga-3 mt-4">
              <v-btn
                block
                :color="isEditing ? 'cyan-accent-4' : 'indigo-accent-3'"
                size="large"
                rounded="lg"
                height="54"
                :disabled="!isValidForm || loading"
                :loading="submitting"
                @click="saveAssignment"
                class="font-weight-black astra-btn-glow"
              >
                <v-icon :icon="isEditing ? 'mdi-check-all' : 'mdi-plus-circle'" class="me-2"></v-icon>
                {{ isEditing ? 'SAVE CHANGES' : 'ESTABLISH LINK' }}
              </v-btn>

              <v-btn
                v-if="isEditing"
                block
                variant="text"
                color="white"
                @click="cancelEdit"
                class="font-weight-bold opacity-70"
              >
                CANCEL MISSION
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-neon-purple h-100 overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            density="comfortable"
            hover
            class="astra-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="transparent" class="px-4 py-6 flex-column flex-sm-row" height="auto">
                <v-toolbar-title class="font-weight-black text-white">
                  LINKED LIST ({{ filteredAssignments.length }})
                </v-toolbar-title>
                <v-spacer></v-spacer>
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  label="Search Database..."
                  variant="outlined"
                  density="compact"
                  color="indigo-accent-1"
                  class="astra-search-field mt-3 mt-sm-0 w-100"
                  hide-details
                  rounded="lg"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar color="cyan-darken-4" size="40" class="me-3 border-thin">
                  <v-icon color="cyan-accent-2" size="20">mdi-shield-account</v-icon>
                </v-avatar>
                <div>
                  <div class="font-weight-bold text-white text-body-2">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-cyan-accent-1 opacity-60">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="indigo-lighten-4" class="opacity-20 d-none d-sm-inline-flex">mdi-chevron-double-right</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar color="pink-darken-4" size="40" class="me-3 border-thin">
                  <v-icon color="pink-accent-2" size="20">mdi-target</v-icon>
                </v-avatar>
                <div>
                  <div class="font-weight-bold text-white text-body-2">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-pink-accent-1 opacity-60">{{ item.evaluatee_dept || '-' }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex justify-end ga-1">
                <v-btn icon="mdi-pencil-outline" variant="text" color="cyan-accent-2" size="small" class="action-btn" @click="editAssignment(item)"></v-btn>
                <v-btn icon="mdi-trash-can-outline" variant="text" color="pink-accent-2" size="small" class="action-btn" @click="removeAssignment(item.id)"></v-btn>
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

    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000" location="bottom right" rounded="lg" class="astra-snackbar">
      <div class="d-flex align-center">
        <v-icon start icon="mdi-sync-circle" class="spin-slow"></v-icon>
        <span class="font-weight-bold">{{ snackbarText }}</span>
      </div>
    </v-snackbar>
  </v-container>
</template>

<style scoped>
/* 🌌 Core Astra Styles */
.astra-wrapper {
  background-color: #05050a;
  background-image: 
    radial-gradient(at 0% 0%, rgba(63, 81, 181, 0.15) 0px, transparent 50%),
    radial-gradient(at 100% 0%, rgba(233, 30, 99, 0.1) 0px, transparent 50%);
  position: relative;
  overflow-x: hidden;
}

.background-glow {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: url("https://www.transparenttextures.com/patterns/stardust.pattern");
  opacity: 0.1;
  pointer-events: none;
}

/* 🧪 Glassmorphism Cards */
.astra-glass-card {
  background: rgba(15, 15, 25, 0.8) !important;
  backdrop-filter: blur(15px);
  border: 1px solid rgba(255, 255, 255, 0.05) !important;
}

.border-neon-indigo { border-top: 4px solid #536dfe !important; box-shadow: 0 10px 30px -10px rgba(83, 109, 254, 0.3); }
.border-neon-purple { border-top: 4px solid #7c4dff !important; box-shadow: 0 10px 30px -10px rgba(124, 77, 255, 0.3); }

.title-gradient {
  background: linear-gradient(45deg, #fff, #9fa8da);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: 1px;
}

/* ⌨️ Form Fields Dark Theme */
.astra-field :deep(.v-field) {
  background: rgba(0, 0, 0, 0.3) !important;
  border-radius: 12px !important;
}
.astra-field :deep(input), .astra-field :deep(.v-label) {
  color: #e8eaf6 !important;
  font-size: 0.9rem;
}

.astra-list-item {
  background: #0f0f1a !important;
  color: white !important;
}

/* 🔘 Buttons & Interactions */
.astra-btn-glow {
  box-shadow: 0 0 15px rgba(83, 109, 254, 0.4);
  transition: 0.3s;
}
.astra-btn-glow:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 5px 20px rgba(83, 109, 254, 0.6);
}

.action-btn:hover {
  background: rgba(255, 255, 255, 0.05);
}

/* 📊 Custom Table Styles */
.astra-table {
  background: transparent !important;
  color: white !important;
}
.astra-table :deep(th) {
  background: rgba(255, 255, 255, 0.03) !important;
  color: #7986cb !important;
  font-weight: 900 !important;
  text-transform: uppercase;
  font-size: 0.75rem !important;
}
.astra-table :deep(tr:hover) {
  background: rgba(255, 255, 255, 0.02) !important;
}

/* 📱 Responsive Mobile (640x800 Optimized) */
@media (max-width: 640px) {
  .astra-table :deep(thead) {
    display: none;
  }
  .astra-table :deep(tbody tr) {
    display: block;
    margin-bottom: 20px;
    border: 1px solid rgba(255, 255, 255, 0.1);
    border-radius: 20px;
    padding: 12px;
    background: rgba(255, 255, 255, 0.03) !important;
  }
  .astra-table :deep(td) {
    display: flex;
    align-items: center;
    border: none !important;
    padding: 8px 12px !important;
  }
  .astra-table :deep(td:last-child) {
    justify-content: flex-end;
    border-top: 1px solid rgba(255, 255, 255, 0.05) !important;
    margin-top: 8px;
  }
  .astra-search-field {
    max-width: 100% !important;
  }
}

.astra-search-field {
  max-width: 250px;
}

.spin-slow {
  animation: spin 3s linear infinite;
}
@keyframes spin { from { transform: rotate(0deg); } to { transform: rotate(360deg); } }
</style>