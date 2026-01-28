<template>
  <v-container fluid class="astra-wrapper pa-2 pa-sm-4 min-h-screen">
    <div class="background-glow"></div>

    <v-row>
      <v-col cols="12" md="4">
        <v-card elevation="0" rounded="xl" class="astra-glass-card border-neon-indigo h-100">
          <v-card-item class="pa-4 pa-sm-6">
            <v-card-title class="font-weight-black text-white d-flex align-center">
              <v-icon :icon="isEditing ? 'mdi-pencil-circle' : 'mdi-link-variant-plus'" start color="indigo-accent-2" class="me-2"></v-icon>
              <span class="title-text">{{ isEditing ? 'MODIFY CORE' : 'MATCHMAKING' }}</span>
            </v-card-title>
            <v-card-subtitle class="text-indigo-lighten-4">เชื่อมโยงกรรมการและผู้รับการประเมิน</v-card-subtitle>
          </v-card-item>

          <v-divider color="indigo-lighten-3" class="opacity-25"></v-divider>

          <v-card-text class="mt-2 pa-4 pa-sm-6">
            <div class="d-flex flex-column" style="gap: 20px;">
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
                hide-details
              ></v-select>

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
                hide-details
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
                label="EVALUATEE (ผู้รับการประเมิน)"
                placeholder="ค้นหาชื่อ หรือ แผนก..."
                variant="outlined"
                color="pink-accent-2"
                prepend-inner-icon="mdi-account-star"
                class="astra-field"
                clearable
                :loading="loading"
                :custom-filter="filterByDept"
                hide-details
              >
                <template v-slot:item="{ props, item }">
                  <v-list-item v-bind="props" class="astra-list-item">
                    <template v-slot:subtitle>
                      <span class="text-pink-accent-1">{{ item.raw.dept_name || 'No Sector' }}</span>
                    </template>
                  </v-list-item>
                </template>
              </v-autocomplete>

              <div class="d-flex flex-column mt-4" style="gap: 12px;">
                <v-btn
                  block
                  :color="isEditing ? 'cyan-accent-4' : 'indigo-accent-3'"
                  size="large"
                  rounded="lg"
                  height="54"
                  :disabled="!isValidForm || loading"
                  :loading="submitting"
                  @click="saveAssignment"
                  class="font-weight-black astra-btn"
                >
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
                  CANCEL
                </v-btn>
              </div>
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
            hover
            class="astra-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="transparent" class="px-4 py-4 d-flex flex-column flex-sm-row" height="auto">
                <v-toolbar-title class="font-weight-black text-white">
                  LINKED LIST ({{ filteredAssignments.length }})
                </v-toolbar-title>
                <v-spacer></v-spacer>
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  label="Search Matrix..."
                  variant="outlined"
                  density="compact"
                  color="indigo-accent-1"
                  class="astra-search mt-2 mt-sm-0"
                  hide-details
                  rounded="lg"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-2">
                <v-avatar color="indigo-darken-4" size="36" class="me-3">
                  <v-icon color="cyan-accent-2" size="18">mdi-shield-account</v-icon>
                </v-avatar>
                <div>
                  <div class="font-weight-bold text-white">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-indigo-lighten-4">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="indigo-lighten-3" class="opacity-20 d-none d-sm-inline-flex">mdi-chevron-double-right</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-2">
                <v-avatar color="pink-darken-4" size="36" class="me-3">
                  <v-icon color="pink-accent-2" size="18">mdi-target</v-icon>
                </v-avatar>
                <div>
                  <div class="font-weight-bold text-white">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-pink-lighten-4">{{ item.evaluatee_dept || '-' }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex justify-end">
                <v-btn icon="mdi-pencil-outline" variant="text" color="cyan-accent-2" size="small" @click="editAssignment(item)"></v-btn>
                <v-btn icon="mdi-trash-can-outline" variant="text" color="pink-accent-2" size="small" @click="removeAssignment(item.id)"></v-btn>
              </div>
            </template>
            
            <template v-slot:no-data>
              <div class="pa-10 text-center opacity-30">
                <v-icon size="48" color="white">mdi-database-off</v-icon>
                <p class="text-white">NO DATA</p>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor" timeout="3000" location="bottom">
      {{ snackbarText }}
    </v-snackbar>
  </v-container>
</template>

<style scoped>
/* 🌌 Theme Core */
.astra-wrapper {
  background-color: #06060e;
  background-image: radial-gradient(circle at 20% 20%, rgba(83, 109, 254, 0.15) 0%, transparent 40%);
  position: relative;
}

.background-glow {
  position: absolute;
  top: 0; left: 0; width: 100%; height: 100%;
  background: url("https://www.transparenttextures.com/patterns/stardust.pattern");
  opacity: 0.2;
  pointer-events: none;
}

/* 🧪 Glass Card */
.astra-glass-card {
  background: rgba(15, 15, 30, 0.8) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1) !important;
}

.border-neon-indigo { border-top: 4px solid #536dfe !important; }
.border-neon-purple { border-top: 4px solid #7c4dff !important; }

.title-text {
  background: linear-gradient(to right, #fff, #9fa8da);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

/* ⌨️ Form Inputs */
.astra-field :deep(.v-field) {
  background: rgba(0, 0, 0, 0.3) !important;
}
.astra-field :deep(input), .astra-field :deep(.v-label) {
  color: white !important;
}

.astra-list-item {
  background: #0d0d1a !important;
  color: white !important;
}

.astra-btn {
  box-shadow: 0 4px 15px rgba(0,0,0,0.4);
}

.astra-search {
  width: 100%;
  max-width: 250px;
}

/* 📊 Table Styles */
.astra-table {
  background: transparent !important;
  color: white !important;
}
.astra-table :deep(th) {
  background: rgba(255, 255, 255, 0.05) !important;
  color: #7986cb !important;
  font-weight: bold !important;
}
.astra-table :deep(tr:hover) {
  background: rgba(255, 255, 255, 0.02) !important;
}

/* 📱 Mobile 640x800 */
@media (max-width: 640px) {
  .astra-table :deep(thead) { display: none; }
  .astra-table :deep(tbody tr) {
    display: block;
    margin: 15px;
    border: 1px solid rgba(255,255,255,0.1);
    border-radius: 15px;
    background: rgba(255,255,255,0.02) !important;
    height: auto !important;
    padding: 10px;
  }
  .astra-table :deep(td) {
    display: flex;
    align-items: center;
    border: none !important;
    padding: 5px 10px !important;
  }
  .astra-table :deep(td:last-child) {
    justify-content: flex-end;
    border-top: 1px solid rgba(255,255,255,0.05) !important;
  }
  .astra-search {
    max-width: 100% !important;
  }
}
</style>