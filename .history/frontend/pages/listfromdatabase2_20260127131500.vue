<template>
  <v-container fluid class="login-background fill-height">
    <v-row align="center" justify="center">
      <v-col cols="12" sm="8" md="4">
        
        <v-card class="glass-card pa-8" rounded="xl" elevation="24">
          
          <div class="text-center mb-6">
            <v-avatar color="indigo-darken-3" size="80" class="elevation-10 avatar-3d">
              <v-icon size="40" color="white">mdi-shield-lock</v-icon>
            </v-avatar>
            <h2 class="text-h4 font-weight-bold mt-4 text-indigo-darken-4">Welcome Back</h2>
            <p class="text-subtitle-1 text-grey-darken-1">กรุณาเข้าสู่ระบบเพื่อดำเนินการต่อ</p>
          </div>

          <v-form ref="form" @submit.prevent="login">
            <v-text-field
              v-model="email"
              label="Email Address"
              prepend-inner-icon="mdi-email-outline"
              variant="outlined"
              rounded="lg"
              class="mb-2 custom-input"
              :rules="[v => !!v || 'Required']"
            ></v-text-field>

            <v-text-field
              v-model="password"
              label="Password"
              prepend-inner-icon="mdi-lock-outline"
              :type="visible ? 'text' : 'password'"
              :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
              @click:append-inner="visible = !visible"
              variant="outlined"
              rounded="lg"
              class="mb-4 custom-input"
              :rules="[v => !!v || 'Required']"
            ></v-text-field>

            <v-fade-transition>
              <v-alert v-if="errorMessage" type="error" variant="tonal" density="compact" class="mb-4">
                {{ errorMessage }}
              </v-alert>
            </v-fade-transition>

            <v-btn
              block
              size="x-large"
              color="indigo-darken-3"
              class="login-btn text-white font-weight-bold"
              :loading="loading"
              type="submit"
              rounded="lg"
            >
              LOGIN NOW
              <v-icon end>mdi-arrow-right</v-icon>
            </v-btn>
          </v-form>

          <div class="text-center mt-6">
            <a href="#" class="text-caption text-indigo-darken-2 text-decoration-none">Forgot Password?</a>
          </div>
        </v-card>
        
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup>
import { ref } from 'vue';
import axios from 'axios';

const email = ref('');
const password = ref('');
const visible = ref(false);
const loading = ref(false);
const errorMessage = ref('');
const form = ref(null);

async function login() {
  const { valid } = await form.value.validate();
  if (!valid) return;

  loading.value = true;
  errorMessage.value = '';

  try {
    // จำลองการเรียก API
    const response = await axios.post('http://localhost:7000/api/auth/login', {
      email: email.value,
      password: password.value
    });
    alert('เข้าสู่ระบบสำเร็จ!');
  } catch (error) {
    errorMessage.value = "อีเมลหรือรหัสผ่านไม่ถูกต้อง";
  } finally {
    loading.value = false;
  }
}
</script>

<style scoped>
/* 🎨 พื้นหลังแบบ Animated Mesh Gradient */
.login-background {
  background: linear-gradient(45deg, #e0e7ff 0%, #ffffff 50%, #c7d2fe 100%);
  background-size: 200% 200%;
  animation: gradientBG 10s ease infinite;
}

@keyframes gradientBG {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

/* ✨ Glassmorphism Card พร้อมเงาแบบ 3D */
.glass-card {
  background: rgba(255, 255, 255, 0.8) !important;
  backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.3);
  box-shadow: 0 20px 50px rgba(0, 0, 0, 0.1) !important;
  transition: transform 0.3s ease;
}

.glass-card:hover {
  transform: translateY(-5px); /* เอฟเฟกต์ลอยตัวเมื่อเอาเมาส์วาง */
}

/* 🔘 ปุ่ม Login สไตล์ 3D */
.login-btn {
  background: linear-gradient(135deg, #3949ab 0%, #1a237e 100%) !important;
  box-shadow: 0 4px 15px rgba(26, 35, 126, 0.4) !important;
  transition: all 0.3s ease !important;
}

.login-btn:hover {
  transform: scale(1.02);
  box-shadow: 0 6px 20px rgba(26, 35, 126, 0.6) !important;
}

/* 🎭 Avatar 3D Animation */
.avatar-3d {
  border: 4px solid white;
  animation: float 3s ease-in-out infinite;
}

@keyframes float {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-10px); }
}

/* ⌨️ Custom Input Focus */
.custom-input :deep(.v-field--focused) {
  border-color: #3949ab !important;
  box-shadow: 0 0 10px rgba(57, 73, 171, 0.1) !important;
}
</style>