<template>
  <div class="chat-page">
    <header class="topbar">
      <div class="brand">
        <div class="logo" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M4 19V5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
            <path d="M4 19h16" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
            <path d="M8 15l3.2-4.2 2.6 2.4L19 7" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </div>
        <div>
          <div class="brand-name">智能问数</div>
          <div class="brand-sub">用自然语言查询数据，结果实时返回</div>
        </div>
      </div>
    </header>

    <div ref="messagesEl" class="messages">
      <div v-if="messages.length === 0" class="empty">
        <div class="empty-card">
          <p class="empty-kicker">开始一次查询</p>
          <h1>想看什么数据，直接问就好</h1>
          <p class="empty-desc">描述时间、维度和指标，助手会拆解步骤并给出结果表。</p>
          <div class="suggestions">
            <button
              v-for="item in examples"
              :key="item"
              type="button"
              class="chip"
              :disabled="loading"
              @click="askExample(item)"
            >
              {{ item }}
            </button>
          </div>
        </div>
      </div>

      <div
        v-for="(msg, index) in messages"
        :key="index"
        :class="['message-row', msg.role]"
      >
        <div v-if="msg.role === 'assistant'" class="avatar assistant" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="M4 19V5" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
            <path d="M4 19h16" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" />
            <path d="M8 15l3.2-4.2 2.6 2.4L19 7" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
          </svg>
        </div>

        <div class="bubble">
          <div v-if="msg.type === 'text'" class="text">
            {{ msg.content }}
          </div>

          <div v-else-if="msg.type === 'steps'" class="steps">
            <button
              type="button"
              class="steps-toggle"
              :aria-expanded="msg.expanded"
              @click="msg.expanded = !msg.expanded"
            >
              <span class="dot" :class="progressStatus(msg)"></span>
              <span>查询进度</span>
              <span class="steps-hint">{{ progressHint(msg) }}</span>
              <svg class="chevron" :class="{ open: msg.expanded }" viewBox="0 0 24 24" aria-hidden="true">
                <path d="M6 9l6 6 6-6" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" />
              </svg>
            </button>
            <div v-if="msg.expanded" class="steps-body">
              <div v-for="(step, sIdx) in msg.steps" :key="sIdx" class="step">
                <span class="dot" :class="step.status"></span>
                <span>{{ step.text }}</span>
              </div>
              <div v-if="msg.steps.length === 0" class="step waiting">
                <span class="dot running"></span>
                <span>正在连接查询服务…</span>
              </div>
            </div>
          </div>

          <div v-else-if="msg.type === 'table'" class="table-card">
            <div class="table-meta">
              <span>查询结果</span>
              <span>{{ msg.rows.length }} 行</span>
            </div>
            <div class="table-wrap">
              <table class="result-table">
                <thead>
                  <tr>
                    <th v-for="col in msg.columns" :key="col">
                      {{ col }}
                    </th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(row, rIdx) in msg.rows" :key="rIdx">
                    <td v-for="col in msg.columns" :key="col">
                      {{ row[col] }}
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>
          </div>

          <div v-else-if="msg.type === 'error'" class="error-text">
            {{ msg.content }}
          </div>
        </div>

        <div v-if="msg.role === 'user'" class="avatar user" aria-hidden="true">我</div>
      </div>
      <div class="messages-bottom-spacer"></div>
    </div>

    <div class="input-wrapper">
      <div class="input-box" :class="{ busy: loading }">
        <input
          v-model="question"
          @keyup.enter="sendQuestion"
          placeholder="例如：上个月各地区的销售额是多少？"
          :disabled="loading"
        />
        <button type="button" @click="sendQuestion" :disabled="loading || !question.trim()">
          {{ loading ? "查询中" : "发送" }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { nextTick, ref } from "vue";

const API_URL = "/api/query";

const question = ref("");
const loading = ref(false);
const messages = ref([]);
const messagesEl = ref(null);
const examples = [
  "华北地区销售总额",
  "2025年各地区平均销售额",
  "各个地区iPhone去年卖了多少钱",
];

function askExample(text) {
  if (loading.value) return;
  question.value = text;
  sendQuestion();
}

function progressStatus(msg) {
  const last = msg.steps.at(-1);
  return last?.status || "running";
}

function progressHint(msg) {
  if (!msg.steps.length) return "连接中";
  const running = msg.steps.some((step) => step.status === "running");
  const failed = msg.steps.some((step) => step.status === "error");
  if (failed) return "查询失败";
  if (running) return `${msg.steps.length} 步进行中`;
  return `已完成 ${msg.steps.length} 步`;
}

function scrollToBottom() {
  const el = messagesEl.value;
  if (!el) return;
  el.scrollTop = el.scrollHeight;
}

async function sendQuestion() {
  if (!question.value.trim() || loading.value) return;

  const q = question.value;
  question.value = "";
  loading.value = true;

  messages.value.push({ role: "user", type: "text", content: q });

  const stepIndex =
    messages.value.push({
      role: "assistant",
      type: "steps",
      steps: [],
      expanded: false,
    }) - 1;

  await nextTick();
  scrollToBottom();

  try {
    const response = await fetch(API_URL, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      // ✅ 这里已由 question 改为 query
      body: JSON.stringify({ query: q }),
    });

    if (!response.body) throw new Error("服务器未返回流");

    const reader = response.body.getReader();
    const decoder = new TextDecoder("utf-8");
    let buffer = "";

    while (true) {
      const { value, done } = await reader.read();
      if (done) break;

      buffer += decoder.decode(value, { stream: true });
      const events = buffer.split("\n\n");
      buffer = events.pop();

      for (const evt of events) {
        const line = evt.trim();
        if (!line.startsWith("data:")) continue;

        let data;
        try {
          data = JSON.parse(line.replace(/^data:\s*/, ""));
        } catch {
          continue;
        }

        const steps = messages.value[stepIndex].steps;

        if (data.stage) {
          const last = steps.at(-1);
          if (last && last.status === "running") last.status = "success";
          steps.push({ text: data.stage, status: "running" });
        } else if (data.error) {
          const last = steps.at(-1);
          if (last) last.status = "error";
          messages.value.push({
            role: "assistant",
            type: "error",
            content: data.error,
          });
        } else if (Array.isArray(data.result)) {
          const last = steps.at(-1);
          if (last) last.status = "success";
          messages.value.push({
            role: "assistant",
            type: "table",
            columns: Object.keys(data.result[0] || {}),
            rows: data.result,
          });
        }

        await nextTick();
        scrollToBottom();
      }
    }
  } catch (e) {
    messages.value.push({
      role: "assistant",
      type: "error",
      content: e?.message || "请求失败",
    });
  } finally {
    loading.value = false;
    await nextTick();
    scrollToBottom();
  }
}
</script>

<style scoped>
.chat-page {
  height: 100%;
  display: flex;
  flex-direction: column;
  overflow: hidden;
  color: #1c2434;
  background:
    radial-gradient(900px 420px at 50% -80px, rgba(37, 99, 235, 0.14), transparent 70%),
    #eef3f8;
}

.topbar {
  flex: none;
  display: flex;
  align-items: center;
  height: 72px;
  padding: 0 28px;
  border-bottom: 1px solid rgba(28, 36, 52, 0.06);
  background: rgba(255, 255, 255, 0.72);
  backdrop-filter: blur(16px);
}

.brand {
  display: flex;
  align-items: center;
  gap: 12px;
}

.logo,
.avatar.assistant {
  display: grid;
  place-items: center;
  color: #1d4ed8;
  background: #e8f0ff;
}

.logo {
  width: 40px;
  height: 40px;
  border-radius: 12px;
}

.logo svg,
.avatar svg {
  width: 20px;
  height: 20px;
}

.brand-name {
  font-size: 16px;
  font-weight: 650;
  letter-spacing: 0.02em;
}

.brand-sub {
  margin-top: 1px;
  font-size: 12px;
  color: #6b7689;
}

.messages {
  flex: 1;
  overflow-y: auto;
  padding: 28px 24px 0;
}

.empty,
.message-row {
  width: min(860px, 100%);
  margin-left: auto;
  margin-right: auto;
}

.empty-card {
  margin-top: 8vh;
  padding: 8px 4px 4px;
}

.empty-kicker {
  margin: 0 0 8px;
  color: #1d4ed8;
  font-size: 13px;
  font-weight: 600;
  letter-spacing: 0.08em;
}

.empty-card h1 {
  margin: 0;
  font-size: 34px;
  line-height: 1.25;
  font-weight: 680;
  letter-spacing: -0.03em;
}

.empty-desc {
  max-width: 460px;
  margin: 12px 0 0;
  color: #5d697c;
  font-size: 15px;
}

.suggestions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 22px;
}

.chip {
  border: 1px solid rgba(28, 36, 52, 0.08);
  background: #fff;
  color: #243044;
  border-radius: 999px;
  padding: 10px 14px;
  font-size: 13px;
  cursor: pointer;
  box-shadow: 0 1px 2px rgba(28, 36, 52, 0.04);
}

.chip:hover:not(:disabled) {
  border-color: rgba(37, 99, 235, 0.35);
  color: #1d4ed8;
}

.chip:disabled {
  opacity: 0.55;
  cursor: not-allowed;
}

.message-row {
  display: flex;
  align-items: flex-start;
  gap: 10px;
  margin-bottom: 16px;
}

.message-row.user {
  justify-content: flex-end;
}

.avatar {
  flex: none;
  width: 34px;
  height: 34px;
  margin-top: 2px;
  border-radius: 11px;
  display: grid;
  place-items: center;
  font-size: 13px;
  font-weight: 650;
}

.avatar.user {
  order: 2;
  color: #1d4ed8;
  background: #dbe7ff;
}

.bubble {
  max-width: min(720px, calc(100% - 88px));
  padding: 12px 14px;
  border-radius: 16px;
  background: #fff;
  border: 1px solid rgba(28, 36, 52, 0.06);
  box-shadow: 0 8px 24px rgba(28, 36, 52, 0.05);
}

.message-row.user .bubble {
  background: #1d4ed8;
  border-color: transparent;
  color: #fff;
  box-shadow: none;
}

.text {
  white-space: pre-wrap;
  word-break: break-word;
  font-size: 15px;
  line-height: 1.65;
}

.table-meta {
  display: flex;
  justify-content: space-between;
  margin-bottom: 10px;
  color: #6b7689;
  font-size: 12px;
  font-weight: 600;
  letter-spacing: 0.04em;
}

.steps {
  display: flex;
  flex-direction: column;
  min-width: 240px;
}

.steps-toggle {
  display: flex;
  align-items: center;
  gap: 8px;
  width: 100%;
  margin: 0;
  padding: 2px 0;
  border: none;
  background: transparent;
  color: #526074;
  font-size: 13px;
  font-weight: 650;
  letter-spacing: 0.02em;
  cursor: pointer;
}

.steps-hint {
  margin-left: auto;
  color: #8b97a8;
  font-size: 12px;
  font-weight: 550;
}

.chevron {
  width: 16px;
  height: 16px;
  color: #8b97a8;
  transition: transform 0.16s ease;
}

.chevron.open {
  transform: rotate(180deg);
}

.steps-body {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 12px;
  padding-top: 12px;
  border-top: 1px solid #eef2f6;
}

.step {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
}

.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  flex: none;
  background: #c5ceda;
}

.dot.running {
  background: #f59e0b;
  box-shadow: 0 0 0 4px rgba(245, 158, 11, 0.16);
}

.dot.success {
  background: #16a34a;
}

.dot.error {
  background: #dc2626;
}

.table-card {
  min-width: min(520px, 70vw);
}

.table-wrap {
  max-width: 100%;
  overflow: auto;
  border: 1px solid #e6ebf2;
  border-radius: 12px;
}

.result-table {
  width: max-content;
  min-width: 100%;
  border-collapse: collapse;
}

.result-table th,
.result-table td {
  padding: 9px 14px;
  white-space: nowrap;
  font-size: 13px;
  text-align: left;
  border-bottom: 1px solid #eef2f6;
}

.result-table th {
  position: sticky;
  top: 0;
  background: #f8fafc;
  color: #526074;
  font-weight: 650;
}

.result-table tbody tr:last-child td {
  border-bottom: none;
}

.result-table tbody tr:hover td {
  background: #f8fbff;
}

.error-text {
  color: #b42318;
  font-size: 14px;
  line-height: 1.6;
}

.input-wrapper {
  flex: none;
  display: flex;
  justify-content: center;
  padding: 8px 24px 22px;
  background: linear-gradient(to top, #eef3f8 70%, rgba(238, 243, 248, 0));
}

.input-box {
  width: min(860px, 100%);
  display: flex;
  gap: 10px;
  align-items: center;
  padding: 8px 8px 8px 18px;
  border-radius: 18px;
  background: #fff;
  border: 1px solid rgba(28, 36, 52, 0.08);
  box-shadow: 0 12px 32px rgba(28, 36, 52, 0.08);
}

.input-box:focus-within {
  border-color: rgba(37, 99, 235, 0.45);
  box-shadow: 0 12px 32px rgba(37, 99, 235, 0.12);
}

.input-box input {
  flex: 1;
  min-width: 0;
  border: none;
  outline: none;
  background: transparent;
  color: #1c2434;
  font-size: 15px;
}

.input-box input::placeholder {
  color: #93a0b3;
}

.input-box button {
  border: none;
  border-radius: 12px;
  padding: 10px 18px;
  background: #1d4ed8;
  color: #fff;
  font-size: 14px;
  font-weight: 600;
  cursor: pointer;
}

.input-box button:hover:not(:disabled) {
  background: #1e40af;
}

.input-box button:disabled {
  background: #c5d4f5;
  cursor: not-allowed;
}

.messages-bottom-spacer {
  height: 12px;
}

@media (max-width: 720px) {
  .topbar {
    height: 64px;
    padding: 0 16px;
  }

  .brand-sub {
    display: none;
  }

  .empty-card {
    margin-top: 4vh;
  }

  .empty-card h1 {
    font-size: 26px;
  }

  .messages,
  .input-wrapper {
    padding-left: 14px;
    padding-right: 14px;
  }

  .bubble,
  .table-card {
    max-width: calc(100% - 44px);
    min-width: 0;
  }
}
</style>
