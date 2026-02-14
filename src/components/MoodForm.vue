<template>
  <div class="container">
    <div class="card">
      <h2>🧠 Mood Check-in</h2>
      <p class="subtitle">Connect with your AI Wellness Advisor</p>
      
      <div class="form">
        <input v-model="name" placeholder="Your Full Name" class="input-field" />
        <textarea v-model="mood" placeholder="How are you feeling today?" class="input-field"></textarea>
        
        <button @click="submitMood" :disabled="loading" class="btn">
          <span v-if="loading" class="spinner"></span>
          {{ loading ? 'Analyzing...' : 'Get AI Advice' }}
        </button>
      </div>

      <div v-if="errorMessage" class="error-msg">
        ⚠️ {{ errorMessage }}
      </div>

      <transition name="fade">
        <div v-if="aiMessage" class="response">
          <strong>Latest AI Advisor Insight:</strong> 
          <p>{{ aiMessage }}</p>
        </div>
      </transition>

      <div v-if="history.length > 0" class="history-section">
        <h3>📜 Mood History</h3>
        <div v-for="(item, index) in history" :key="index" class="history-item">
          <div class="history-header">
            <strong>{{ item.name }}</strong>
            <small>{{ item.time }}</small>
          </div>
          <p class="history-mood">"{{ item.mood_text }}"</p>
          <p class="history-ai">🤖 {{ item.ai_response }}</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import api from '../services/api';

export default {
  data() {
    return { 
      name: '', 
      mood: '', 
      aiMessage: '', 
      loading: false,
      errorMessage: '',
      history: [] // Stores previous check-ins
    };
  },
  methods: {
    async submitMood() {
      if (!this.name || !this.mood) {
        this.errorMessage = "Please enter both your name and your mood.";
        return;
      }

      this.loading = true;
      this.errorMessage = '';

      try {
        const res = await api.post('/mood', {
          full_name: this.name,
          mood_text: this.mood
        });
        
        this.aiMessage = res.data.ai_message;

        // Add to history list (Extra Credit)
        this.history.unshift({
          name: this.name,
          mood_text: this.mood,
          ai_response: this.aiMessage,
          time: new Date().toLocaleTimeString()
        });

        // Clear only the mood text for the next entry
        this.mood = '';
        
      } catch (err) {
        this.errorMessage = "Connection error. Ensure Lab 4 is running on port 3000.";
      } finally {
        this.loading = false;
      }
    }
  }
};
</script>

<style scoped>
.container { display: flex; justify-content: center; padding: 20px; font-family: 'Inter', sans-serif; }
.card { background: white; padding: 30px; border-radius: 16px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); width: 100%; max-width: 500px; }
.input-field { width: 100%; padding: 12px; margin-bottom: 15px; border: 1px solid #e2e8f0; border-radius: 8px; box-sizing: border-box; }
textarea { height: 80px; resize: none; }
.btn { width: 100%; padding: 14px; background: #42b983; color: white; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; display: flex; justify-content: center; align-items: center; gap: 10px; }
.response { margin: 20px 0; padding: 15px; background: #f0fff4; border-left: 4px solid #42b983; border-radius: 4px; text-align: left; }

/* History Styles */
.history-section { margin-top: 30px; border-top: 1px solid #edf2f7; padding-top: 20px; text-align: left; }
.history-item { background: #f8fafc; padding: 12px; border-radius: 8px; margin-bottom: 10px; border: 1px solid #e2e8f0; }
.history-header { display: flex; justify-content: space-between; font-size: 0.85rem; color: #4a5568; }
.history-mood { font-style: italic; margin: 5px 0; color: #2d3748; }
.history-ai { font-size: 0.9rem; color: #38a169; margin: 0; }

.fade-enter-active { transition: opacity 0.5s; }
.fade-enter-from { opacity: 0; }
.spinner { width: 16px; height: 16px; border: 2px solid #ffffff; border-top: 2px solid transparent; border-radius: 50%; animation: spin 0.8s linear infinite; }
@keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
</style>