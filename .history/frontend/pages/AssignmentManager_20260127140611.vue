<template>
  <v-container fluid class="astra-wrapper pa-2 pa-sm-4 min-h-screen">
    <div class="background-glow"></div>

    <v-row justify="center">
      <v-col cols="12" md="4" lg="3">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-neon-indigo h-100 sticky-card">
          <v-card-item class="pa-6">
            <v-card-title class="font-weight-black text-white title-gradient-simple d-flex align-center">
              <v-icon :icon="isEditing ? 'mdi-pencil-circle' : 'mdi-plus-circle'" start color="indigo-accent-2"></v-icon>
              {{ isEditing ? 'MODIFY CORE' : 'NEW ASSIGN' }}
            </v-card-title>
            <v-card-subtitle class="text-indigo-lighten-4 opacity-60">Link evaluators to identities</v-card-subtitle>
          </v-card-item>

          <v-divider class="border-opacity-25" color="indigo-lighten-3"></v-divider>

          <v-card-text class="pa-6 d-flex flex-column ga-5">
            <v-select
              v-model="selectedPeriod"
              :items="periods"
              item-title="name_th"
              item-value="id"
              label="TIMELINE PERIOD"
              variant="outlined"
              color="indigo-accent-2"
              prepend-inner-icon="mdi-timer-outline"
              class="astra-field"
              :loading="loading"
              hide-details
            ></v-select>

            <v-autocomplete
              v-model="form.evaluator_id"
              :items="evaluators"
              item-title="name_th"
              item-value="id"
              label="SOURCE (EVALUATOR)"
              variant="outlined"
              color="cyan-accent-2"
              prepend-inner-icon="mdi-shield-account"
              class="astra-field"
              clearable
              :loading="loading"
              hide-details
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" class="astra-list-item">
                   <template v-slot:subtitle>
                     <span class="text-cyan-accent-1 opacity-70">{{ item.raw.role }}</span>
                   </template>
                </v-list-item>
              </template>
            </v-autocomplete>

            <v-autocomplete
              v-model="form.evaluatee_id"
              :items="evaluatees"
              item-title="name_th"
              item-value="id"
              label="TARGET (EVALUATEE)"
              variant="outlined"
              color="pink-accent-2"
              prepend-inner-icon="mdi-target"
              class="astra-field"
              clearable
              :loading="loading"
              :custom-filter="filterByDept"
              hide-details
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" class="astra-list-item">
                   <template v-slot:subtitle>
                     <span class="text-pink-accent-1 opacity-70">{{ item.raw.dept_name || 'Unassigned Sector' }}</span>
                   </template>
                </v-list-item>
              </template>
            </v-autocomplete>

            <div class="d-flex flex-column ga-3 mt-4">
              <v-btn
                block
                :color="isEditing ? 'cyan-accent-4' : 'indigo-accent-3'"
                height="54"
                rounded="lg"
                variant="elevated"
                :disabled="!isValidForm || loading"
                :loading="submitting"
                @click="saveAssignment"
                class="font-weight-black astra-btn-glow"
              >
                {{ isEditing ? 'EXECUTE UPDATE' : 'ESTABLISH LINK' }}
              </v-btn>

              <v-btn
                v-if="isEditing"
                block
                variant="text"
                color="white"
                @click="cancelEdit"
                class="font-weight-bold opacity-70"
              >
                ABORT MISSION
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8" lg="9">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-neon-purple overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            class="astra-table"
            hover
          >
            <template v-slot:top>
              <v-toolbar flat color="transparent" class="px-6 py-4 flex-column flex-sm-row" height="auto">
                <v-toolbar-title class="font-weight-black text-white">
                  LINKED IDENTITIES 
                  <span class="text-caption text-indigo-lighten-4 ml-2 opacity-50">/ TOTAL {{ filteredAssignments.length }}</span>
                </v-toolbar-title>
                <v-spacer></v-spacer>
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  label="Search Matrix..."
                  variant="outlined"
                  density="compact"
                  color="indigo-accent-1"
                  class="astra-search-field mt-3 mt-sm-0"
                  hide-details
                  rounded="lg"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="mobile-cell py-3" data-label="SOURCE">
                <div class="d-flex align-center">
                  <div class="avatar-hex me-4">
                    <v-icon color="cyan-accent-2" size="20">mdi-shield-account</v-icon>
                  </div>
                  <div>
                    <div class="font-weight-bold text-white text-body-2">{{ item.evaluator_name }}</div>
                    <div class="text-caption text-cyan-accent-1 opacity-60 tracking-tighter">{{ item.evaluator_role?.toUpperCase() }}</div>
                  </div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
               <div class="d-none d-sm-flex justify-center">
                  <v-icon color="indigo-lighten-4" class="opacity-20">mdi-chevron-double-right</v-icon>
               </div>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="mobile-cell py-3" data-label="TARGET">
                <div class="d-flex align-center">
                  <div class="avatar-hex border-pink me-4">
                    <v-icon color="pink-accent-2" size="20">mdi-target</v-icon>
                  </div>
                  <div>
                    <div class="font-weight-bold text-white text-body-2">{{ item.evaluatee_name }}</div>
                    <div class="text-caption text-pink-accent-1 opacity-60 tracking-tighter">{{ item.evaluatee_dept || '—' }}</div>
                  </div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="mobile-cell justify-end ga-1" data-label="COMMANDS">
                <v-btn icon="mdi-pencil-outline" variant="text" color="cyan-accent-2" size="small" class="action-btn" @click="editAssignment(item)"></v-btn>
                <v-btn icon="mdi-trash-can-outline" variant="text" color="pink-accent-2" size="small" class="action-btn" @click="removeAssignment(item.id)"></v-btn>
              </div>
            </template>
            
            <template v-slot:no-data>
               <div class="pa-16 text-center text-indigo-lighten-4 opacity-30">
                 <v-icon size="64" class="mb-4">mdi-link-variant-off</v-icon>
                 <p class="text-h6 font-weight-thin">NO ACTIVE ASSIGNMENTS</p>
               </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000" location="bottom center" rounded="lg" class="astra-snackbar">
      <div class="d-flex align-center font-weight-bold">
        <v-icon start :icon="snackbarColor === 'success' ? 'mdi-check-circle' : 'mdi-alert-circle'"></v-icon>
        {{ snackbarText }}
      </div>
    </v-snackbar>
  </v-container>
</template>

<style scoped>
/* 🌌 Core Astra Theme */
.astra-wrapper {
  background-color: #06060e;
  background-image: 
    radial-gradient(at 0% 0%, rgba(63, 81, 181, 0.15) 0px, transparent 50%),
    radial-gradient(at 100% 0%, rgba(156, 39, 176, 0.1) 0px, transparent 50%);
  position: relative;
  overflow-x: hidden;
}

.background-glow {
  position: absolute;
  inset: 0;
  background: url("https://www.transparenttextures.com/patterns/stardust.pattern");
  opacity: 0.1;
  pointer-events: none;
}

/* 🧪 Glass & Neon Styles */
.astra-glass-card {
  background: rgba(15, 15, 30, 0.7) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(255, 255, 255, 0.05) !important;
}

.border-neon-indigo { border-top: 4px solid #536dfe !important; box-shadow: 0 10px 30px -10px rgba(83, 109, 254, 0.2); }
.border-neon-purple { border-top: 4px solid #7c4dff !important; box-shadow: 0 10px 30px -10px rgba(124, 77, 255, 0.2); }

.title-gradient-simple {
  background: linear-gradient(to right, #fff, #c5cae9);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  letter-spacing: -0.5px;
}

/* ⌨️ Form Fields */
.astra-field :deep(.v-field) {
  background: rgba(0, 0, 0, 0.2) !important;
  border-radius: 12px !important;
}

.astra-field :deep(input), .astra-field :deep(.v-label) {
  color: #fff !important;
  font-size: 0.85rem !important;
  font-weight: 600;
}

.astra-search-field {
  max-width: 100%;
}
@media (min-width: 600px) { .astra-search-field { max-width: 300px; } }

/* 👥 Table Visuals */
.astra-table { background: transparent !important; color: white !important; }
.astra-table :deep(th) { 
  background: rgba(255, 255, 255, 0.03) !important; 
  color: #7986cb !important;
  font-weight: 900 !important;
  text-transform: uppercase;
  letter-spacing: 1px;
  font-size: 0.7rem !important;
}

.avatar-hex {
  width: 40px;
  height: 40px;
  background: rgba(0, 188, 212, 0.1);
  border: 1px solid rgba(0, 188, 212, 0.3);
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.avatar-hex.border-pink {
  background: rgba(233, 30, 99, 0.1);
  border: 1px solid rgba(233, 30, 99, 0.3);
}

.action-btn:hover {
  transform: translateY(-2px);
  filter: drop-shadow(0 0 5px currentColor);
}

/* 📱 Responsive 640x800 */
@media (max-width: 640px) {
  .astra-table :deep(thead) { display: none; }
  .astra-table :deep(tbody tr) {
    display: flex;
    flex-direction: column;
    padding: 16px !important;
    margin: 12px;
    background: rgba(255,255,255,0.02) !important;
    border-radius: 16px !important;
    border: 1px solid rgba(255,255,255,0.05) !important;
    height: auto !important;
  }
  .mobile-cell {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    border-bottom: 1px solid rgba(255,255,255,0.05);
  }
  .mobile-cell:last-child { border-bottom: none; }
  .mobile-cell::before {
    content: attr(data-label);
    font-size: 0.6rem;
    font-weight: 900;
    color: #536dfe;
    text-transform: uppercase;
  }
}

.sticky-card { position: sticky; top: 20px; }
.astra-list-item { background: #1a1a2e !important; color: white !important; }
</style>