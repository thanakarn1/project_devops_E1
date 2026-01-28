<template>
  <v-container fluid class="dark-dashboard-wrapper min-h-screen pa-4 pa-md-8">
    
    <v-row justify="center" class="mb-8">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="cyber-header-card">
          <div class="d-flex align-center pa-6 pa-md-8 relative overflow-hidden">
            <div class="purple-glow-orb"></div>
            
            <v-avatar color="deep-purple-accent-4" rounded="xl" size="70" class="me-6 cyber-icon-container">
              <v-icon color="white" size="40">mdi-incognito-circle</v-icon>
            </v-avatar>
            
            <div class="z-10">
              <h1 class="text-h4 font-weight-black text-white tracking-tighter mb-1">
                Vocational <span class="text-purple-accent-2">Nova</span>
              </h1>
              <div class="d-flex align-center">
                <v-chip size="small" color="purple-accent-3" variant="flat" class="font-weight-bold px-4 me-3 text-white">SYSTEM MASTER</v-chip>
                <span class="text-subtitle-2 text-purple-lighten-3 font-weight-medium d-none d-sm-block opacity-70">
                  Advanced Vocational Category Oversight
                </span>
              </div>
            </div>
            
            <v-spacer></v-spacer>
            
            <v-btn
              icon="mdi-power"
              color="red-accent-3"
              variant="flat"
              size="50"
              class="cyber-logout-btn"
              @click="logout"
            >
              <v-icon size="28" color="white">mdi-power</v-icon>
            </v-btn>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-row justify="center">
      <v-col cols="12" lg="10">
        <v-card elevation="0" rounded="xl" class="dark-glass-container border-purple">
          
          <v-toolbar flat color="transparent" height="100" class="px-4">
            <v-row no-gutters align="center" class="w-100">
              <v-col cols="12" sm="6" md="4">
                <v-text-field
                  v-model="search"
                  label="Search Categories..."
                  prepend-inner-icon="mdi-magnify"
                  variant="solo"
                  flat
                  hide-details
                  rounded="lg"
                  class="cyber-search"
                ></v-text-field>
              </v-col>
              <v-spacer></v-spacer>
              <v-col cols="12" sm="auto" class="mt-4 mt-sm-0 text-right">
                <v-btn
                  color="purple-accent-3"
                  prepend-icon="mdi-plus-circle"
                  rounded="lg"
                  height="54"
                  class="cyber-add-btn px-8 text-none text-white font-weight-black"
                  @click="add"
                >
                  NEW CATEGORY
                </v-btn>
              </v-col>
            </v-row>
          </v-toolbar>

          <v-divider class="purple-divider"></v-divider>

          <div class="pa-4">
            <v-data-table
              :headers="headers"
              :items="categories"
              :search="search"
              :loading="loading"
              hover
              class="dark-premium-table"
            >
              <template v-slot:loading>
                <v-progress-linear color="purple-accent-3" indeterminate></v-progress-linear>
              </template>

              <template v-slot:item.code="{ item }">
                <div class="d-flex align-center py-3">
                  <div class="cyber-tag">{{ item.code }}</div>
                </div>
              </template>
              
              <template v-slot:item.name_th="{ item }">
                <span class="font-weight-bold text-purple-lighten-4 text-subtitle-1">{{ item.name_th }}</span>
              </template>

              <template v-slot:item.actions="{ item }">
                <div class="d-flex ga-3 justify-end">
                   <v-btn 
                    icon="mdi-lightning-bolt" 
                    variant="tonal" 
                    color="purple-accent-1" 
                    size="38" 
                    class="action-cyber-edit"
                    @click="edit(item.id)"
                   ></v-btn>
                   <v-btn 
                    icon="mdi-delete-variant" 
                    variant="tonal" 
                    color="pink-accent-2" 
                    size="38" 
                    class="action-cyber-delete"
                    @click="remove(item.id)"
                   ></v-btn>
                </div>
              </template>

              <template v-slot:no-data>
                <div class="pa-12 text-center">
                  <v-icon size="80" color="purple-darken-3">mdi-ghost-off</v-icon>
                  <h3 class="text-h6 mt-4 text-purple-lighten-2 opacity-50">No Data Found in Orbit</h3>
                </div>
              </template>
            </v-data-table>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" :fullscreen="xs" max-width="500px" persistent>
      <v-card rounded="xl" class="cyber-dialog">
        <v-toolbar color="purple-darken-4" flat>
          <v-toolbar-title class="font-weight-black text-purple-lighten-4">
            <v-icon class="me-2" color="purple-accent-2">mdi-auto-fix</v-icon>
            {{ isEditing ? 'UPDATE PROTOCOL' : 'NEW REGISTRY' }}
          </v-toolbar-title>
          <v-btn icon="mdi-close" color="white" @click="dialog = false"></v-btn>
        </v-toolbar>

        <v-card-text class="pa-8 dark-dialog-content">
          <v-form ref="form">
            <div class="cyber-label">REFERENCE_CODE_ID</div>
            <v-text-field 
              v-model="formModel.code" 
              placeholder="VEC-000" 
              variant="outlined" 
              rounded="lg"
              class="mb-4 cyber-input"
            ></v-text-field>
            
            <div class="cyber-label">CATEGORY_TH_NAME</div>
            <v-text-field 
              v-model="formModel.name_th" 
              placeholder="ENTER_DATA..." 
              variant="outlined" 
              rounded="lg"
              class="cyber-input"
            ></v-text-field>
          </v-form>
        </v-card-text>

        <v-card-actions class="pa-6 dark-dialog-actions">
          <v-spacer></v-spacer>
          <v-btn variant="text" color="purple-lighten-2" class="px-6" @click="dialog = false">ABORT</v-btn>
          <v-btn 
            color="purple-accent-3" 
            variant="elevated" 
            rounded="lg" 
            class="px-10 text-white font-weight-black cyber-save-btn"
            height="48"
            @click="save"
          >
            EXECUTE BIND
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<style scoped>
/* 🌑 1. Deep Dark Background */
.dark-dashboard-wrapper {
  background: radial-gradient(circle at 20% 30%, #2e1065 0%, #0f172a 100%);
  color: #e2e8f0;
}

/* 🌑 2. Cyber Header */
.cyber-header-card {
  background: rgba(30, 30, 46, 0.8) !important;
  backdrop-filter: blur(10px);
  border: 1px solid rgba(168, 85, 247, 0.2);
  box-shadow: 0 0 30px rgba(0, 0, 0, 0.5) !important;
}

.cyber-icon-container {
  box-shadow: 0 0 20px rgba(168, 85, 247, 0.6) !important;
  border: 2px solid rgba(255, 255, 255, 0.1);
}

.purple-glow-orb {
  position: absolute;
  top: -100px;
  right: -50px;
  width: 300px;
  height: 300px;
  background: radial-gradient(circle, rgba(168, 85, 247, 0.15) 0%, transparent 70%);
}

/* 🌑 3. Data Table & Glass Container */
.dark-glass-container {
  background: rgba(15, 23, 42, 0.6) !important;
  backdrop-filter: blur(20px);
  border: 1px solid rgba(168, 85, 247, 0.3) !important;
}

.dark-premium-table {
  background: transparent !important;
  color: #f1f5f9 !important;
}

.dark-premium-table :deep(thead th) {
  background-color: rgba(88, 28, 135, 0.2) !important;
  color: #d8b4fe !important;
  font-weight: 900 !important;
  text-transform: uppercase;
  letter-spacing: 2px;
  border-bottom: 1px solid rgba(168, 85, 247, 0.4) !important;
}

.dark-premium-table :deep(tbody tr:hover) {
  background-color: rgba(168, 85, 247, 0.1) !important;
}

.cyber-tag {
  background: linear-gradient(135deg, #7e22ce 0%, #4c1d95 100%);
  color: #fff;
  padding: 4px 12px;
  border-radius: 6px;
  font-family: 'Courier New', monospace;
  font-weight: bold;
  box-shadow: 0 0 10px rgba(126, 34, 206, 0.5);
  border: 1px solid rgba(255, 255, 255, 0.2);
}

/* 🌑 4. Buttons */
.cyber-add-btn {
  background: linear-gradient(45deg, #a855f7 0%, #ec4899 100%) !important;
  box-shadow: 0 0 20px rgba(168, 85, 247, 0.5) !important;
  transition: 0.3s;
}

.cyber-add-btn:hover {
  transform: translateY(-2px) scale(1.05);
  box-shadow: 0 0 30px rgba(168, 85, 247, 0.8) !important;
}

.cyber-search :deep(.v-field) {
  background: #1e1e2e !important;
  color: white !important;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

.action-cyber-edit:hover { background: #a855f7 !important; color: white !important; }
.action-cyber-delete:hover { background: #f43f5e !important; color: white !important; }

/* 🌑 5. Dialog & Form */
.cyber-dialog {
  background: #0f172a !important;
  border: 1px solid #a855f7;
}

.cyber-label {
  font-family: 'monospace';
  color: #a855f7;
  font-size: 0.7rem;
  font-weight: bold;
  margin-bottom: 5px;
}

.cyber-input :deep(fieldset) {
  border-color: rgba(168, 85, 247, 0.5) !important;
}

.cyber-input :deep(input) {
  color: white !important;
}

.purple-divider {
  border-color: rgba(168, 85, 247, 0.3) !important;
}

.cyber-logout-btn {
  box-shadow: 0 0 15px rgba(244, 63, 94, 0.4) !important;
}
</style>