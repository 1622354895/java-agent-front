<template>
  <div class="app-shell">
    <aside class="sidebar">
      <div class="brand-panel">
        <div class="avatar-frame">
          <img src="@/assets/logo.png" alt="云诊助手" />
        </div>
        <h1>云诊助手</h1>
        <p class="assistant-subtitle">
          <span class="status-dot"></span>
          北京协和医院 | 智能伴诊助手
        </p>
      </div>

      <el-button class="new-chat-button" type="primary" @click="newChat">
        <i class="fa-solid fa-circle-plus"></i>
        <span>开启新会话</span>
      </el-button>

      <nav class="nav-menu" aria-label="功能导航">
        <button
          :class="['nav-item', { active: activeView === 'chat' }]"
          type="button"
          @click="activeView = 'chat'"
        >
          <i class="fa-solid fa-comments"></i>
          <span>智能咨询</span>
        </button>
        <button
          :class="['nav-item', { active: activeView === 'guide' }]"
          type="button"
          @click="activeView = 'guide'"
        >
          <i class="fa-solid fa-book-medical"></i>
          <span>就医指南</span>
        </button>
      </nav>

    </aside>

    <main class="main-content">
      <section v-show="activeView === 'chat'" class="chat-panel" aria-label="聊天窗口">
        <header class="chat-header">
          <div>
            <p class="eyebrow">YUNZHEN MEDICAL ASSISTANT</p>
            <h2>智能医疗咨询</h2>
          </div>
        </header>

        <div class="message-list" ref="messaggListRef">
          <div
            v-for="(message, index) in messages"
            :key="index"
            :class="message.isUser ? 'message user-message' : 'message bot-message'"
          >
            <div class="message-icon">
              <i :class="message.isUser ? 'fa-solid fa-user' : 'fa-solid fa-robot'"></i>
            </div>
            <div class="message-bubble">
              <span v-html="formatMessage(message.content)"></span>
              <span
                class="loading-dots"
                v-if="message.isThinking || message.isTyping"
                aria-label="正在生成"
              >
                <span class="dot"></span>
                <span class="dot"></span>
              </span>
            </div>
          </div>
        </div>

        <footer class="composer">
          <el-input
            v-model="inputMessage"
            class="message-input"
            placeholder="请输入描述您的不适症状或疑问..."
            @keyup.enter="sendMessage"
          ></el-input>
          <el-button
            class="send-button"
            @click="sendMessage"
            :disabled="isSending"
            type="primary"
            aria-label="发送"
          >
            <i class="fa-solid fa-paper-plane"></i>
            <span>发送</span>
          </el-button>
        </footer>
        <p class="disclaimer">AI 生成内容仅供参考，不作为最终诊断依据</p>
      </section>

      <section v-if="activeView === 'guide'" class="guide-panel" aria-label="就医指南">
        <header class="guide-hero">
          <p class="eyebrow">PEKING UNION MEDICAL COLLEGE HOSPITAL</p>
          <h2>北京协和医院</h2>
          <p>就诊地址、开放时间、热线电话、乘车路线与科室信息汇总。</p>
        </header>

        <div class="guide-grid">
          <article class="guide-card address-card">
            <h3><i class="fa-solid fa-location-dot"></i> 医院地址</h3>
            <ul>
              <li><strong>东单院区</strong>：北京市东城区帅府园一号，邮编：100730</li>
              <li><strong>西单院区</strong>：北京市西城区大木仓胡同41号，邮编：100032</li>
            </ul>
          </article>

          <article class="guide-card">
            <h3><i class="fa-solid fa-clock"></i> 门诊开放时间</h3>
            <ul>
              <li>工作日：8:00 - 17:30</li>
              <li>急诊：24小时开放</li>
            </ul>
          </article>

          <article class="guide-card">
            <h3><i class="fa-solid fa-phone"></i> 服务热线</h3>
            <ul>
              <li>东单院区：010-69151188</li>
              <li>西单院区：010-69158100</li>
            </ul>
          </article>
        </div>

        <article class="guide-card guide-wide">
          <h3><i class="fa-solid fa-hospital"></i> 医院简介</h3>
          <p>
            北京协和医院是集医疗、教学、科研于一体的现代化综合三级甲等医院，是国家卫生健康委指定的全国疑难重症诊治指导中心，最早承担外宾医疗任务的医院之一，也是高等医学教育和住院医师规范化培训国家级示范基地，临床医学研究和技术创新的国家级核心基地。以学科齐全、技术力量雄厚、特色专科突出、多学科综合优势强大享誉海内外。在国家三级公立医院绩效考核中排名第一。
          </p>
        </article>

        <div class="route-grid">
          <article class="guide-card">
            <h3><i class="fa-solid fa-route"></i> 东单院区乘车路线</h3>
            <ol>
              <li>106、108、110、111、116路，到东单路口北</li>
              <li>41、104路，快到东单路口南</li>
              <li>1、52、728、802路，到东单路口西</li>
              <li>10、20、25、37、39路，到东单路口东</li>
              <li>103、104、420、803路，到新东安市场</li>
              <li>地铁1号线或5号线到东单站，A或B出口向北</li>
            </ol>
          </article>

          <article class="guide-card">
            <h3><i class="fa-solid fa-route"></i> 西单院区乘车路线</h3>
            <ol>
              <li>68路到辟才胡同东口</li>
              <li>22、46、102、105、109、603、604、626、690、808、826路，到西单商场</li>
              <li>1、10、37、52、70、728、802路，到西单路口东</li>
              <li>地铁1号线或4号线到西单站，F1或G出口向北</li>
            </ol>
          </article>
        </div>

        <article class="guide-card guide-wide">
          <h3><i class="fa-solid fa-ticket"></i> 预约号取号地点</h3>
          <div class="pickup-grid">
            <div>
              <h4>东单院区</h4>
              <p>东院区老门诊楼一层大厅挂号窗口或新门诊楼各楼层挂号/收费窗口取号。</p>
            </div>
            <div>
              <h4>西单院区</h4>
              <p>西院区门诊楼一层大厅挂号窗口取号。</p>
            </div>
          </div>
        </article>

        <article class="guide-card guide-wide department-card">
          <h3><i class="fa-solid fa-stethoscope"></i> 科室详细介绍</h3>
          <section>
            <h4>1. 内科学系</h4>
            <p>心内科、呼吸与危重症医学科、消化内科、肾内科、血液内科、风湿免疫科、感染内科、全科医学科（普通内科）、肿瘤内科、MICU、老年医学科、内分泌科、重症医学科（ICU）、儿科、神经内科、心理医学科、皮肤科、变态（过敏）反应科、急诊科、中医科、康复医学科、临床营养科、罕见病医学科。</p>
          </section>
          <section>
            <h4>2. 外科学系</h4>
            <p>基本外科、骨科、心外科、胸外科、泌尿外科、神经外科、血管外科、整形美容外科、乳腺外科、肝脏外科、麻醉科。</p>
          </section>
          <section>
            <h4>3. 其他科室</h4>
            <p>妇产科、眼科、耳鼻喉科、口腔科、超声医学科、病理科、检验科、放射科、放射治疗科、核医学科、输血科、药剂科、病案科、国际医疗部、健康医学部（体检中心）、临床药理研究中心。</p>
          </section>
        </article>
      </section>
    </main>

    <aside class="info-panel">
      <section class="info-card">
        <h3>
          <i class="fa-solid fa-star"></i>
          就医必读
        </h3>
        <dl>
          <dt>实名就医：</dt>
          <dd>请携带患者本人身份证件。</dd>
          <dt>预约号源：</dt>
          <dd>App 每日 16 点更新号源。</dd>
        </dl>
      </section>

      <section class="info-card">
        <h3>
          <i class="fa-solid fa-circle-question"></i>
          常见问题
        </h3>
        <ul class="faq-list">
          <li>
            <span>如何修改挂号信息？</span>
            <small>与云诊助手对话进行修改。</small>
          </li>
          <li>
            <span>缴费支持哪些方式？</span>
            <small>支持院内窗口、自助机及线上支付，以医院实际开通方式为准。</small>
          </li>
          <li>
            <span>如何打印发票？</span>
            <small>完成缴费后可在院内自助机或收费窗口按就诊记录打印。</small>
          </li>
        </ul>
      </section>

      <section class="emergency-card">
        <i class="fa-solid fa-phone-volume"></i>
        <span>急诊热线</span>
        <strong>010-69151188</strong>
        <small>24 小时全天候服务</small>
      </section>
    </aside>
  </div>
</template>

<script setup>
import { nextTick, onMounted, ref, watch } from 'vue'
import axios from 'axios'
import { v4 as uuidv4 } from 'uuid'

const messaggListRef = ref()
const isSending = ref(false)
const uuid = ref()
const inputMessage = ref('')
const messages = ref([])
const activeView = ref('chat')

onMounted(() => {
  initUUID()
  watch(messages, () => scrollToBottom(), { deep: true })
  hello()
})

const scrollToBottom = async () => {
  await nextTick()
  if (messaggListRef.value) {
    messaggListRef.value.scrollTop = messaggListRef.value.scrollHeight
  }
}

const hello = () => {
  sendRequest('你好')
}

const sendMessage = () => {
  if (inputMessage.value.trim() && !isSending.value) {
    sendRequest(inputMessage.value.trim())
    inputMessage.value = ''
  }
}

const sendRequest = (message) => {
  isSending.value = true
  const userMsg = {
    isUser: true,
    content: message,
    isTyping: false,
    isThinking: false,
  }
  if (messages.value.length > 0) {
    messages.value.push(userMsg)
  }

  const botMsg = {
    isUser: false,
    content: '',
    isTyping: true,
    isThinking: false,
  }
  messages.value.push(botMsg)
  const lastMsg = messages.value[messages.value.length - 1]
  scrollToBottom()

  axios
    .post(
      '/api/xiaozhi/chat',
      { memoryId: uuid.value, message },
      {
        responseType: 'stream',
        onDownloadProgress: (e) => {
          const fullText = e.event.target.responseText
          const newText = fullText.substring(lastMsg.content.length)
          lastMsg.content += newText
          scrollToBottom()
        },
      }
    )
    .then(() => {
      messages.value.at(-1).isTyping = false
      isSending.value = false
    })
    .catch((error) => {
      console.error('流式错误:', error)
      messages.value.at(-1).content = '请求失败，请重试'
      messages.value.at(-1).isTyping = false
      isSending.value = false
    })
}

const initUUID = () => {
  let storedUUID = localStorage.getItem('user_uuid')
  if (!storedUUID) {
    storedUUID = uuidToNumber(uuidv4())
    localStorage.setItem('user_uuid', storedUUID)
  }
  uuid.value = storedUUID
}

const uuidToNumber = (uuid) => {
  let number = 0
  for (let i = 0; i < uuid.length && i < 6; i++) {
    const hexValue = uuid[i]
    number = number * 16 + (parseInt(hexValue, 16) || 0)
  }
  return number % 1000000
}

const formatMessage = (output) => {
  return output
    .replace(/&/g, '&amp;')
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/\n/g, '<br>')
    .replace(/\t/g, '&nbsp;&nbsp;&nbsp;&nbsp;')
}

const newChat = () => {
  localStorage.removeItem('user_uuid')
  window.location.reload()
}
</script>

<style scoped>
:global(*) {
  box-sizing: border-box;
}

.app-shell {
  --brand-blue: #0b6ecb;
  --brand-blue-dark: #075bb0;
  --brand-cyan: #26d2ea;
  --text-main: #14233b;
  --text-muted: #6b7890;
  --line-soft: #dfeaf5;
  --surface: rgba(255, 255, 255, 0.92);
  display: grid;
  grid-template-columns: 292px minmax(0, 1fr) 292px;
  min-height: 100vh;
  color: var(--text-main);
  font-family:
    "Microsoft YaHei",
    "PingFang SC",
    "Noto Sans CJK SC",
    sans-serif;
  background:
    radial-gradient(circle at 18% 18%, rgba(38, 210, 234, 0.18), transparent 28%),
    radial-gradient(circle at 84% 12%, rgba(11, 110, 203, 0.12), transparent 30%),
    linear-gradient(135deg, #f8fbff 0%, #eef7ff 52%, #ffffff 100%);
  overflow: hidden;
}

.sidebar,
.info-panel {
  min-height: 100vh;
  border-color: var(--line-soft);
  background: rgba(255, 255, 255, 0.78);
  backdrop-filter: blur(18px);
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 22px;
  padding: 34px 22px 24px;
  border-right: 1px solid var(--line-soft);
}

.brand-panel {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.avatar-frame {
  width: 164px;
  aspect-ratio: 1;
  padding: 8px;
  border-radius: 36px;
  background: linear-gradient(145deg, rgba(38, 210, 234, 0.18), rgba(11, 110, 203, 0.08));
  box-shadow: 0 18px 45px rgba(42, 137, 222, 0.18);
}

.avatar-frame img {
  display: block;
  width: 100%;
  height: 100%;
  object-fit: cover;
  border-radius: 30px;
}

.brand-panel h1 {
  margin: 24px 0 8px;
  font-size: 26px;
  line-height: 1.1;
  font-weight: 800;
  letter-spacing: 0;
}

.assistant-subtitle {
  display: flex;
  align-items: center;
  gap: 7px;
  margin: 0;
  color: #1f314c;
  font-size: 13px;
  line-height: 1.5;
}

.status-dot {
  width: 9px;
  height: 9px;
  border-radius: 999px;
  background: #35d486;
  box-shadow: 0 0 0 5px rgba(53, 212, 134, 0.16);
}

.new-chat-button {
  width: 100%;
  height: 52px;
  border: 0;
  border-radius: 12px;
  font-size: 16px;
  font-weight: 700;
  background: linear-gradient(135deg, var(--brand-blue), #0d86e8);
  box-shadow: 0 12px 26px rgba(11, 110, 203, 0.28);
}

.new-chat-button span {
  margin-left: 8px;
}

.nav-menu {
  display: flex;
  flex-direction: column;
  gap: 12px;
  margin-top: 6px;
}

.nav-item {
  display: flex;
  align-items: center;
  gap: 12px;
  width: 100%;
  min-height: 44px;
  padding: 0 16px;
  border: 0;
  border-radius: 12px;
  color: #0e213b;
  font: inherit;
  font-size: 15px;
  font-weight: 700;
  text-align: left;
  background: transparent;
  cursor: pointer;
  transition: background-color 160ms ease, color 160ms ease, transform 160ms ease;
}

.nav-item:hover,
.nav-item.active {
  color: var(--brand-blue-dark);
  background: rgba(11, 110, 203, 0.08);
  transform: translateX(2px);
}

.nav-item i {
  width: 18px;
}

.main-content {
  min-width: 0;
  min-height: 100vh;
  padding: 28px 28px 20px;
}

.chat-panel {
  display: flex;
  flex-direction: column;
  min-height: calc(100vh - 48px);
  max-height: calc(100vh - 48px);
  overflow: hidden;
}

.chat-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  padding: 4px 6px 22px;
}

.eyebrow {
  margin: 0 0 6px;
  color: var(--brand-blue);
  font-size: 12px;
  font-weight: 800;
  letter-spacing: 0;
}

.chat-header h2 {
  margin: 0;
  font-size: 28px;
  line-height: 1.2;
}

.message-list {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 18px;
  min-height: 0;
  overflow-y: auto;
  padding: 8px 8px 24px;
  scrollbar-color: #c6d7e8 transparent;
}

.message {
  display: flex;
  align-items: flex-start;
  gap: 14px;
  animation: message-in 220ms ease both;
}

.user-message {
  justify-content: flex-end;
}

.user-message .message-icon {
  order: 2;
}

.user-message .message-bubble {
  color: #071a32;
  background: rgba(255, 255, 255, 0.95);
}

.bot-message .message-bubble {
  background: var(--surface);
}

.message-icon {
  display: grid;
  place-items: center;
  flex: 0 0 42px;
  width: 42px;
  height: 42px;
  border-radius: 14px;
  color: #061b32;
  background: rgba(255, 255, 255, 0.88);
  box-shadow: 0 10px 28px rgba(20, 69, 113, 0.12);
}

.message-bubble {
  max-width: min(760px, 78%);
  padding: 18px 22px;
  border: 1px solid rgba(213, 228, 242, 0.86);
  border-radius: 18px;
  font-size: 16px;
  line-height: 1.8;
  white-space: normal;
  word-break: break-word;
  box-shadow: 0 14px 34px rgba(42, 137, 222, 0.12);
}

.composer {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 16px 0 6px;
  border-top: 1px solid rgba(211, 226, 241, 0.75);
}

.message-input {
  flex: 1;
}

.message-input :deep(.el-input__wrapper) {
  min-height: 58px;
  padding: 0 18px;
  border-radius: 18px;
  box-shadow: 0 0 0 1px #152238 inset, 0 12px 30px rgba(20, 69, 113, 0.08);
}

.message-input :deep(.el-input__inner) {
  font-size: 16px;
}

.send-button {
  flex: 0 0 auto;
  width: 96px;
  height: 58px;
  border: 0;
  border-radius: 18px;
  font-weight: 800;
  background: linear-gradient(135deg, #1285ee, #42a2ff);
  box-shadow: 0 12px 26px rgba(18, 133, 238, 0.26);
}

.send-button i {
  margin-right: 7px;
}

.disclaimer {
  margin: 6px 0 0;
  color: #40516c;
  font-size: 12px;
  font-weight: 700;
  text-align: center;
}

.guide-panel {
  max-height: calc(100vh - 48px);
  overflow-y: auto;
  padding: 6px 10px 36px;
  scrollbar-color: #c6d7e8 transparent;
}

.guide-hero {
  padding: 26px 30px;
  border: 1px solid rgba(213, 228, 242, 0.9);
  border-radius: 22px;
  background:
    linear-gradient(135deg, rgba(255, 255, 255, 0.96), rgba(226, 246, 255, 0.82)),
    var(--surface);
  box-shadow: 0 18px 38px rgba(42, 137, 222, 0.12);
}

.guide-hero h2 {
  margin: 0;
  font-size: 32px;
  line-height: 1.2;
}

.guide-hero p:last-child {
  margin: 12px 0 0;
  color: var(--text-muted);
  font-size: 16px;
}

.guide-grid,
.route-grid,
.pickup-grid {
  display: grid;
  gap: 18px;
}

.guide-grid {
  grid-template-columns: 1.35fr 1fr 1fr;
  margin-top: 18px;
}

.route-grid,
.pickup-grid {
  grid-template-columns: repeat(2, minmax(0, 1fr));
}

.route-grid {
  margin-top: 18px;
}

.guide-card {
  padding: 22px;
  border: 1px solid rgba(213, 228, 242, 0.9);
  border-radius: 18px;
  background: rgba(255, 255, 255, 0.88);
  box-shadow: 0 14px 32px rgba(42, 137, 222, 0.1);
}

.guide-wide {
  margin-top: 18px;
}

.guide-card h3 {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0 0 16px;
  font-size: 19px;
}

.guide-card h3 i {
  color: var(--brand-blue);
}

.guide-card h4 {
  margin: 0 0 8px;
  color: #0f2947;
  font-size: 16px;
}

.guide-card p,
.guide-card li {
  color: #263750;
  font-size: 15px;
  line-height: 1.75;
}

.guide-card p {
  margin: 0;
}

.guide-card ul,
.guide-card ol {
  margin: 0;
  padding-left: 20px;
}

.guide-card li + li {
  margin-top: 8px;
}

.department-card section + section {
  margin-top: 18px;
  padding-top: 18px;
  border-top: 1px dashed #c9dbea;
}

.info-panel {
  display: flex;
  flex-direction: column;
  gap: 24px;
  padding: 34px 18px 24px;
  border-left: 1px solid var(--line-soft);
}

.info-card,
.emergency-card {
  border-radius: 18px;
  box-shadow: 0 14px 30px rgba(42, 137, 222, 0.12);
}

.info-card {
  padding: 22px;
  border: 1px solid #dce8f4;
  background: rgba(255, 255, 255, 0.82);
}

.info-card h3 {
  display: flex;
  align-items: center;
  gap: 10px;
  margin: 0 0 18px;
  font-size: 18px;
}

.info-card h3 i {
  color: #f2a51b;
}

.info-card dl {
  margin: 0;
}

.info-card dt {
  margin-top: 14px;
  font-weight: 800;
}

.info-card dt:first-child {
  margin-top: 0;
}

.info-card dd {
  margin: 4px 0 0;
  color: #253650;
  line-height: 1.55;
}

.faq-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.faq-list li {
  position: relative;
  padding: 11px 12px;
  border: 1px solid #eef3fa;
  border-radius: 10px;
  font-size: 14px;
  background: rgba(250, 252, 255, 0.9);
  cursor: default;
  transition: border-color 160ms ease, box-shadow 160ms ease, transform 160ms ease;
}

.faq-list li:hover {
  border-color: rgba(11, 110, 203, 0.28);
  box-shadow: 0 10px 22px rgba(42, 137, 222, 0.12);
  transform: translateY(-1px);
}

.faq-list span,
.faq-list small {
  display: block;
}

.faq-list small {
  max-height: 0;
  overflow: hidden;
  color: #58708f;
  line-height: 1.55;
  opacity: 0;
  transition: max-height 180ms ease, margin-top 180ms ease, opacity 180ms ease;
}

.faq-list li:hover small {
  max-height: 76px;
  margin-top: 8px;
  opacity: 1;
}

.emergency-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  min-height: 158px;
  padding: 24px 18px;
  border: 1px solid rgba(255, 75, 93, 0.75);
  color: #df1735;
  text-align: center;
  background:
    linear-gradient(135deg, rgba(255, 75, 93, 0.08), rgba(255, 255, 255, 0.94)),
    #fff7f7;
}

.emergency-card i {
  margin-bottom: 8px;
}

.emergency-card span {
  font-size: 17px;
  font-weight: 800;
}

.emergency-card strong {
  margin-top: 12px;
  font-size: 28px;
  letter-spacing: 0;
}

.emergency-card small {
  margin-top: 8px;
  color: #ff6675;
}

.loading-dots {
  display: inline-flex;
  gap: 5px;
  padding-left: 8px;
  vertical-align: middle;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background-color: var(--brand-blue);
  animation: pulse 1.2s infinite ease-in-out both;
}

.dot:nth-child(2) {
  animation-delay: -0.6s;
}

@keyframes pulse {
  0%,
  100% {
    transform: scale(0.6);
    opacity: 0.38;
  }

  50% {
    transform: scale(1);
    opacity: 1;
  }
}

@keyframes message-in {
  from {
    opacity: 0;
    transform: translateY(8px);
  }

  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@media (max-width: 1180px) {
  .app-shell {
    grid-template-columns: 260px minmax(0, 1fr);
  }

  .info-panel {
    display: none;
  }
}

@media (max-width: 768px) {
  .app-shell {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    overflow: hidden;
  }

  .sidebar {
    min-height: 0;
    flex-direction: row;
    align-items: center;
    gap: 14px;
    padding: 12px;
    border-right: 0;
    border-bottom: 1px solid var(--line-soft);
  }

  .brand-panel {
    flex: 1;
    min-width: 0;
    flex-direction: row;
    gap: 12px;
    text-align: left;
  }

  .avatar-frame {
    flex: 0 0 58px;
    width: 58px;
    padding: 4px;
    border-radius: 16px;
  }

  .avatar-frame img {
    border-radius: 13px;
  }

  .brand-panel h1 {
    margin: 0;
    font-size: 20px;
  }

  .assistant-subtitle {
    display: none;
  }

  .new-chat-button {
    width: auto;
    min-width: 118px;
    height: 42px;
    padding: 0 14px;
    font-size: 14px;
  }

  .nav-menu,
  .chat-header,
  .disclaimer {
    display: none;
  }

  .main-content {
    flex: 1;
    min-height: 0;
    padding: 12px;
  }

  .chat-panel {
    min-height: 100%;
    max-height: calc(100vh - 84px);
  }

  .guide-panel {
    max-height: calc(100vh - 84px);
    padding: 0 0 18px;
  }

  .guide-hero,
  .guide-card {
    padding: 18px;
    border-radius: 16px;
  }

  .guide-hero h2 {
    font-size: 24px;
  }

  .guide-grid,
  .route-grid,
  .pickup-grid {
    grid-template-columns: 1fr;
    gap: 12px;
  }

  .message-list {
    padding: 6px 2px 14px;
  }

  .message-icon {
    flex-basis: 34px;
    width: 34px;
    height: 34px;
    border-radius: 11px;
  }

  .message-bubble {
    max-width: 82%;
    padding: 13px 14px;
    border-radius: 15px;
    font-size: 14px;
  }

  .composer {
    padding-top: 10px;
  }

  .message-input :deep(.el-input__wrapper) {
    min-height: 48px;
    border-radius: 14px;
  }

  .send-button {
    width: 52px;
    height: 48px;
    border-radius: 14px;
  }

  .send-button span {
    display: none;
  }

  .send-button i {
    margin-right: 0;
  }
}
</style>
