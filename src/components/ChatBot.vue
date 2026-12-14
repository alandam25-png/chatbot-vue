<script setup>
import { ref, nextTick } from 'vue'
import { marked } from 'marked'
import DOMPurify from 'dompurify'

const API_URL = import.meta.env.VITE_API_URL || 'http://127.0.0.1:8000/api/chatbot'
const MAX_HISTORY = 20 // el backend rechaza más de 20 mensajes

marked.setOptions({ breaks: true })
const render = (text) => DOMPurify.sanitize(marked.parse(text))

const open = ref(false)
const input = ref('')
const loading = ref(false)
const box = ref(null)
const messages = ref([
  { from: 'bot', text: 'Kaixo! Mantentze-lanetako laguntzailea naiz. Zertan lagun dezaket?' },
])

async function scrollDown() {
  await nextTick()
  if (box.value) box.value.scrollTop = box.value.scrollHeight
}

async function send() {
  const text = input.value.trim()
  if (!text || loading.value) return

  messages.value.push({ from: 'user', text })
  input.value = ''
  loading.value = true
  scrollDown()

  try {
    const historial = messages.value
      .slice(1) // sin el saludo inicial
      .filter(m => !m.error) // sin mensajes de error
      .slice(-MAX_HISTORY)
      .map(m => ({
        role: m.from === 'bot' ? 'model' : 'user',
        text: m.text,
      }))

    const res = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json', Accept: 'application/json' },
      body: JSON.stringify({ messages: historial }),
    })

    const data = await res.json()
    if (!res.ok || !data.answer) throw new Error(data.message || 'Error')

    messages.value.push({ from: 'bot', text: data.answer })
  } catch (e) {
    console.error(e)
    messages.value.push({ from: 'bot', text: 'Errore bat gertatu da. Saiatu berriro.', error: true })
  } finally {
    loading.value = false
    scrollDown()
  }
}
</script>

<template>
  <div class="chatbot">
    <div v-if="open" class="panel">
      <div class="messages" ref="box">
        <div v-for="(m, i) in messages" :key="i" :class="['msg', m.from]">
          <div v-if="m.from === 'bot'" class="md" v-html="render(m.text)"></div>
          <template v-else>{{ m.text }}</template>
        </div>
        <div v-if="loading" class="msg bot">...</div>
      </div>
      <div class="row">
        <input v-model="input" @keyup.enter="send" placeholder="Idatzi zure galdera..." />
        <button @click="send" :disabled="loading">Bidali</button>
      </div>
      <small class="aviso">Chatbot automatikoa da. Ez du teknikari baten lana ordezkatzen.</small>
    </div>
    <button class="toggle" @click="open = !open">💬</button>
  </div>
</template>

<style scoped>
.chatbot { position: fixed; bottom: 20px; right: 20px; z-index: 1000; display: flex; flex-direction: column; align-items: flex-end; gap: 10px; }
.toggle { font-size: 24px; border-radius: 50%; width: 56px; height: 56px; border: none; cursor: pointer; }
.panel { width: 320px; background: #fff; color: #000; border: 1px solid #888; border-radius: 12px; padding: 10px; }
.messages { height: 280px; overflow-y: auto; display: flex; flex-direction: column; gap: 6px; }
.msg { padding: 6px 10px; border-radius: 10px; max-width: 85%; white-space: pre-wrap; word-break: break-word; }
.msg.user { background: #0d6efd; color: #fff; align-self: flex-end; }
.msg.bot { background: rgba(128, 128, 128, 0.25); align-self: flex-start; }
.md :deep(p) { margin: 0 0 6px; }
.md :deep(ul), .md :deep(ol) { margin: 0 0 6px; padding-left: 18px; }
.md :deep(table) { display: block; overflow-x: auto; font-size: 12px; }
.md :deep(th), .md :deep(td) { border: 1px solid #888; padding: 2px 4px; }
.row { display: flex; gap: 6px; margin-top: 8px; }
.row input { flex: 1; }
.aviso { display: block; margin-top: 6px; opacity: 0.7; }
</style>