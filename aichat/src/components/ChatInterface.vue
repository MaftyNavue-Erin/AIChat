<template>
  <div class="chat-interface">
    <!-- API Key 配置区域 -->
    <div v-if="!apiKey" class="api-key-setup">
      <div class="api-key-card">
        <h3>🔑 配置 API Key</h3>
        <p>请输入你的 DeepSeek API Key 开始对话</p>
        <input
          v-model="tempApiKey"
          type="password"
          placeholder="sk-xxxxxxxxxxxxxxxx"
          class="api-key-input"
          @keyup.enter="saveApiKey"
        />
        <button @click="saveApiKey" :disabled="!tempApiKey.trim()" class="save-btn">
          保存并开始
        </button>
        <p class="api-key-note">
          💡 API Key 仅保存在本地浏览器，不会上传到任何服务器
        </p>
      </div>
    </div>

    <!-- 主对话界面 -->
    <div v-else class="chat-container">
      <!-- 顶部工具栏 -->
      <div class="chat-header">
        <h2>🤖 AI 助手</h2>
        <div class="header-actions">
          <button @click="clearChat" class="clear-btn">清空对话</button>
          <button @click="resetApiKey" class="reset-key-btn">重置API Key</button>
        </div>
      </div>

      <!-- 消息列表 -->
      <div class="messages-container" ref="messagesContainer">
        <div v-if="messages.length === 0" class="empty-state">
          <div class="empty-icon">💬</div>
          <p>开始你的第一个对话吧！</p>
        </div>
        
        <div
          v-for="(message, index) in messages"
          :key="index"
          :class="['message', message.role]"
        >
          <div class="message-content">
            <div v-if="message.role === 'user'" class="user-message">
              {{ message.content }}
            </div>
            <div v-else class="ai-message" v-html="renderMarkdown(message.content)"></div>
          </div>
          <div class="message-time">
            {{ formatTime(message.timestamp) }}
          </div>
        </div>

        <!-- 加载状态 -->
        <div v-if="isLoading" class="message assistant">
          <div class="message-content">
            <div class="ai-message loading">
              <div class="typing-indicator">
                <span></span>
                <span></span>
                <span></span>
              </div>
              正在思考...
            </div>
          </div>
        </div>
      </div>

      <!-- 输入区域 -->
      <div class="input-container">
        <div class="input-wrapper">
          <textarea
            v-model="currentInput"
            placeholder="输入你的问题..."
            class="message-input"
            rows="1"
            @keydown="handleKeyDown"
            @input="autoResize"
            ref="textareaRef"
          ></textarea>
          <button
            @click="sendMessage"
            :disabled="!currentInput.trim() || isLoading"
            class="send-btn"
          >
            <span v-if="isLoading">⏳</span>
            <span v-else>🚀</span>
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, nextTick, onMounted } from 'vue'
import { marked } from 'marked'

// 类型定义
interface Message {
  role: 'user' | 'assistant'
  content: string
  timestamp: Date
}

// 响应式数据
const apiKey = ref<string>('')
const tempApiKey = ref<string>('')
const messages = ref<Message[]>([])
const currentInput = ref<string>('')
const isLoading = ref<boolean>(false)
const messagesContainer = ref<HTMLElement>()
const textareaRef = ref<HTMLTextAreaElement>()

// 不需要特殊配置，使用默认设置

// 初始化
onMounted(() => {
  loadApiKey()
  loadMessages()
})

// API Key 管理
const loadApiKey = () => {
  const savedKey = localStorage.getItem('deepseek_api_key')
  if (savedKey) {
    apiKey.value = savedKey
  }
}

const saveApiKey = () => {
  if (tempApiKey.value.trim()) {
    apiKey.value = tempApiKey.value.trim()
    localStorage.setItem('deepseek_api_key', apiKey.value)
    tempApiKey.value = ''
  }
}

const resetApiKey = () => {
  apiKey.value = ''
  localStorage.removeItem('deepseek_api_key')
}

// 消息管理
const loadMessages = () => {
  const savedMessages = localStorage.getItem('chat_messages')
  if (savedMessages) {
    try {
      const parsed = JSON.parse(savedMessages)
      messages.value = parsed.map((msg: any) => ({
        ...msg,
        timestamp: new Date(msg.timestamp)
      }))
    } catch (e) {
      console.error('Failed to load messages:', e)
    }
  }
}

const saveMessages = () => {
  localStorage.setItem('chat_messages', JSON.stringify(messages.value))
}

const clearChat = () => {
  messages.value = []
  localStorage.removeItem('chat_messages')
}

// 发送消息
const sendMessage = async () => {
  if (!currentInput.value.trim() || isLoading.value) return

  const userMessage: Message = {
    role: 'user',
    content: currentInput.value.trim(),
    timestamp: new Date()
  }

  messages.value.push(userMessage)
  currentInput.value = ''
  autoResize()
  saveMessages()
  scrollToBottom()

  isLoading.value = true

  try {
    await callDeepSeekAPI(userMessage.content)
  } catch (error) {
    console.error('API调用失败:', error)
    const errorMessage: Message = {
      role: 'assistant',
      content: '抱歉，发生了错误。请检查网络连接或API Key是否正确。',
      timestamp: new Date()
    }
    messages.value.push(errorMessage)
    saveMessages()
  } finally {
    isLoading.value = false
    scrollToBottom()
  }
}

// 调用 DeepSeek API
const callDeepSeekAPI = async (userMessage: string) => {
  const response = await fetch('https://api.deepseek.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${apiKey.value}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      model: 'deepseek-chat',
      messages: [
        ...messages.value.map(m => ({
          role: m.role,
          content: m.content
        })),
        { role: 'user', content: userMessage }
      ],
      stream: false,
      max_tokens: 2000,
      temperature: 0.7
    })
  })

  if (!response.ok) {
    throw new Error(`API请求失败: ${response.status}`)
  }

  const data = await response.json()
  const aiMessage: Message = {
    role: 'assistant',
    content: data.choices[0].message.content,
    timestamp: new Date()
  }

  messages.value.push(aiMessage)
  saveMessages()
}

// 工具函数
const renderMarkdown = (content: string): string => {
  try {
    const result = marked(content)
    if (typeof result === 'string') {
      return result
    }
    return content
  } catch (error) {
    console.error('Markdown render error:', error)
    return content
  }
}

const formatTime = (timestamp: Date): string => {
  return timestamp.toLocaleTimeString('zh-CN', {
    hour: '2-digit',
    minute: '2-digit'
  })
}

const scrollToBottom = () => {
  nextTick(() => {
    if (messagesContainer.value) {
      messagesContainer.value.scrollTop = messagesContainer.value.scrollHeight
    }
  })
}

const autoResize = () => {
  nextTick(() => {
    if (textareaRef.value) {
      textareaRef.value.style.height = 'auto'
      textareaRef.value.style.height = Math.min(textareaRef.value.scrollHeight, 120) + 'px'
    }
  })
}

const handleKeyDown = (event: KeyboardEvent) => {
  if (event.key === 'Enter' && !event.shiftKey) {
    event.preventDefault()
    sendMessage()
  }
}
</script>

<style scoped>
.chat-interface {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}

/* API Key 配置样式 */
.api-key-setup {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
  padding: 20px;
}

.api-key-card {
  background: white;
  padding: 40px;
  border-radius: 16px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  text-align: center;
  max-width: 400px;
  width: 100%;
}

.api-key-card h3 {
  margin: 0 0 16px 0;
  color: #333;
  font-size: 24px;
}

.api-key-card p {
  margin: 0 0 24px 0;
  color: #666;
  line-height: 1.5;
}

.api-key-input {
  width: 100%;
  padding: 12px 16px;
  border: 2px solid #e1e5e9;
  border-radius: 8px;
  font-size: 16px;
  margin-bottom: 20px;
  transition: border-color 0.3s;
}

.api-key-input:focus {
  outline: none;
  border-color: #667eea;
}

.save-btn {
  width: 100%;
  padding: 12px 24px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 16px;
  cursor: pointer;
  transition: background-color 0.3s;
}

.save-btn:hover:not(:disabled) {
  background: #5a67d8;
}

.save-btn:disabled {
  background: #cbd5e0;
  cursor: not-allowed;
}

.api-key-note {
  font-size: 14px;
  color: #888;
  margin-top: 16px;
}

/* 主界面样式 */
.chat-container {
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: white;
  margin: 20px;
  border-radius: 16px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
  overflow: hidden;
}

.chat-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px 24px;
  background: #f8fafc;
  border-bottom: 1px solid #e2e8f0;
}

.chat-header h2 {
  margin: 0;
  color: #2d3748;
  font-size: 20px;
}

.header-actions {
  display: flex;
  gap: 12px;
}

.clear-btn, .reset-key-btn {
  padding: 8px 16px;
  border: 1px solid #e2e8f0;
  background: white;
  border-radius: 6px;
  cursor: pointer;
  font-size: 14px;
  transition: all 0.2s;
}

.clear-btn:hover, .reset-key-btn:hover {
  background: #f7fafc;
  border-color: #cbd5e0;
}

.messages-container {
  flex: 1;
  overflow-y: auto;
  padding: 20px;
  scroll-behavior: smooth;
}

.empty-state {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  height: 100%;
  color: #a0aec0;
}

.empty-icon {
  font-size: 48px;
  margin-bottom: 16px;
}

.message {
  margin-bottom: 24px;
  display: flex;
  flex-direction: column;
}

.message.user {
  align-items: flex-end;
}

.message.assistant {
  align-items: flex-start;
}

.message-content {
  max-width: 80%;
  word-wrap: break-word;
}

.user-message {
  background: #667eea;
  color: white;
  padding: 12px 16px;
  border-radius: 18px 18px 4px 18px;
  font-size: 16px;
  line-height: 1.5;
}

.ai-message {
  background: #f7fafc;
  color: #2d3748;
  padding: 16px 20px;
  border-radius: 18px 18px 18px 4px;
  border: 1px solid #e2e8f0;
  font-size: 15px;
  line-height: 1.6;
}

.ai-message.loading {
  display: flex;
  align-items: center;
  gap: 12px;
}

.message-time {
  font-size: 12px;
  color: #a0aec0;
  margin-top: 4px;
  padding: 0 4px;
}

/* 输入区域样式 */
.input-container {
  padding: 20px;
  background: #f8fafc;
  border-top: 1px solid #e2e8f0;
}

.input-wrapper {
  display: flex;
  gap: 12px;
  align-items: flex-end;
}

.message-input {
  flex: 1;
  padding: 12px 16px;
  border: 2px solid #e2e8f0;
  border-radius: 12px;
  font-size: 16px;
  resize: none;
  min-height: 48px;
  max-height: 120px;
  line-height: 1.5;
  transition: border-color 0.3s;
}

.message-input:focus {
  outline: none;
  border-color: #667eea;
}

.send-btn {
  padding: 12px 16px;
  background: #667eea;
  color: white;
  border: none;
  border-radius: 12px;
  cursor: pointer;
  font-size: 20px;
  min-width: 48px;
  height: 48px;
  transition: background-color 0.3s;
}

.send-btn:hover:not(:disabled) {
  background: #5a67d8;
}

.send-btn:disabled {
  background: #cbd5e0;
  cursor: not-allowed;
}

/* 打字指示器动画 */
.typing-indicator {
  display: flex;
  gap: 4px;
}

.typing-indicator span {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #667eea;
  animation: typing 1.4s infinite ease-in-out;
}

.typing-indicator span:nth-child(1) {
  animation-delay: -0.32s;
}

.typing-indicator span:nth-child(2) {
  animation-delay: -0.16s;
}

@keyframes typing {
  0%, 80%, 100% {
    transform: scale(0);
    opacity: 0.5;
  }
  40% {
    transform: scale(1);
    opacity: 1;
  }
}

/* 代码高亮样式 */
.ai-message :deep(pre) {
  background: #2d3748;
  color: #e2e8f0;
  padding: 16px;
  border-radius: 8px;
  overflow-x: auto;
  margin: 12px 0;
  font-family: 'Fira Code', 'Monaco', 'Consolas', monospace;
}

.ai-message :deep(code) {
  background: #edf2f7;
  color: #2d3748;
  padding: 2px 6px;
  border-radius: 4px;
  font-family: 'Fira Code', 'Monaco', 'Consolas', monospace;
}

.ai-message :deep(pre code) {
  background: transparent;
  color: inherit;
  padding: 0;
}

.ai-message :deep(blockquote) {
  border-left: 4px solid #667eea;
  padding-left: 16px;
  margin: 16px 0;
  color: #4a5568;
  font-style: italic;
}

.ai-message :deep(ul), .ai-message :deep(ol) {
  padding-left: 20px;
  margin: 12px 0;
}

.ai-message :deep(li) {
  margin: 4px 0;
}
</style>
