# LBTI 恋爱人格测试 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Replace all SBTI content in index.html with LBTI love personality test content — 30 questions, 25 types, 15 dimensions, all heavy roast style.

**Architecture:** Single-file HTML app. Replace JS data objects (dimensionMeta, questions, specialQuestions, TYPE_LIBRARY, TYPE_IMAGES, NORMAL_TYPES, DIM_EXPLANATIONS, dimensionOrder) and HTML text content. Keep all CSS and JS logic unchanged.

**Tech Stack:** Vanilla HTML/CSS/JS, single file

**File:** Modify `index.html` (the only file)

---

### Task 1: Replace HTML text content

**Files:**
- Modify: `index.html` (lines 5, 690, 694-705, 713, 719, 735, 747, 752, 758, 761-768)

- [ ] **Step 1: Replace page title and intro section**

Change `<title>` from `SBTI 人格测试` to `LBTI 恋爱人格测试`.

Change hero h1 from `MBTI已经过时，SBTI来了。` to `MBTI 测性格，LBTI 测你在恋爱里有多离谱。`

Replace the author info div (lines 694-705) with:
```html
<div style="padding-top: 2rem; display: flex; flex-direction: column;">
  <span>LBTI — Love Behavior Type Indicator</span>
  <span>纯属娱乐，认真你就输了</span>
</div>
```

- [ ] **Step 2: Replace result section text**

Change `十五维度评分` to `恋爱十五维度评分`.

Replace the author-box details content (lines 761-768) with:
```html
<details class="author-box">
  <summary>关于本测试</summary>
  <div class="author-content">
    <p>LBTI（Love Behavior Type Indicator）恋爱人格测试，灵感来源于 SBTI 人格测试框架。</p>
    <p>本测试采用重度毒舌风格，平等地攻击了每一种恋爱类型，如有冒犯纯属故意。</p>
    <p>测试结果仅供娱乐，请勿用于分手、表白、相亲、法庭举证或任何严肃场合。</p>
  </div>
</details>
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: replace HTML text content for LBTI"
```

---

### Task 2: Replace dimensionMeta and dimensionOrder

**Files:**
- Modify: `index.html` — the `dimensionMeta` object and `dimensionOrder` array

- [ ] **Step 1: Replace dimensionMeta**

Replace the entire `dimensionMeta` object with:
```javascript
const dimensionMeta = {
  L1: { name: 'L1 恋爱自信', model: '恋爱自我认知' },
  L2: { name: 'L2 情感自知力', model: '恋爱自我认知' },
  L3: { name: 'L3 恋爱价值取向', model: '恋爱自我认知' },
  L4: { name: 'L4 安全感', model: '依恋与投入' },
  L5: { name: 'L5 投入深度', model: '依恋与投入' },
  L6: { name: 'L6 独立vs黏人', model: '依恋与投入' },
  L7: { name: 'L7 信任倾向', model: '恋爱观' },
  L8: { name: 'L8 忠诚vs自由', model: '恋爱观' },
  L9: { name: 'L9 恋爱意义感', model: '恋爱观' },
  L10: { name: 'L10 主动性', model: '追求/行动风格' },
  L11: { name: 'L11 决断力', model: '追求/行动风格' },
  L12: { name: 'L12 经营力', model: '追求/行动风格' },
  L13: { name: 'L13 撩人指数', model: '恋爱社交表现' },
  L14: { name: 'L14 边界感', model: '恋爱社交表现' },
  L15: { name: 'L15 真实度', model: '恋爱社交表现' }
};
```

- [ ] **Step 2: Replace dimensionOrder**

Replace `dimensionOrder` with:
```javascript
const dimensionOrder = ['L1','L2','L3','L4','L5','L6','L7','L8','L9','L10','L11','L12','L13','L14','L15'];
```

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: replace dimension system for LBTI"
```

---

### Task 3: Replace questions array (30 questions)

**Files:**
- Modify: `index.html` — the `questions` array

- [ ] **Step 1: Replace the entire questions array**

Replace with 30 love-themed questions (2 per dimension). Each question has `id`, `dim`, `text`, and `options` with 3 choices valued 1/2/3. Full content provided in implementation — all questions must use heavy roast tone with mix of serious and absurd scenario questions.

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add 30 LBTI love personality questions"
```

---

### Task 4: Replace specialQuestions (hidden trigger)

**Files:**
- Modify: `index.html` — the `specialQuestions` array

- [ ] **Step 1: Replace specialQuestions**

```javascript
const specialQuestions = [
  {
    id: 'sea_gate_q1',
    special: true,
    kind: 'drink_gate',
    text: '你手机里现在有几个聊着的暧昧对象？',
    options: [
      { label: '0个，我是正经人', value: 1 },
      { label: '1-2个吧', value: 2 },
      { label: '我自己都数不清了', value: 3 }
    ]
  },
  {
    id: 'sea_gate_q2',
    special: true,
    kind: 'drink_trigger',
    text: '你觉得同时吊着好几个人有什么问题吗？',
    options: [
      { label: '确实不太好', value: 1 },
      { label: '鱼塘嘛，多养几条怎么了', value: 2 }
    ]
  }
];
```

- [ ] **Step 2: Update DRUNK_TRIGGER_QUESTION_ID**

Change from `'drink_gate_q2'` to `'sea_gate_q2'`.

- [ ] **Step 3: Update gate question references in JS logic**

In `getVisibleQuestions()`, change `'drink_gate_q1'` to `'sea_gate_q1'`.
In the radio change handler, change `'drink_gate_q1'` to `'sea_gate_q1'` and `'drink_gate_q2'` to `'sea_gate_q2'`.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add hidden sea king trigger questions"
```

---

### Task 5: Replace TYPE_LIBRARY (25 personality descriptions)

**Files:**
- Modify: `index.html` — the `TYPE_LIBRARY` object

- [ ] **Step 1: Replace TYPE_LIBRARY with all 25 types**

Each type has `code`, `cn`, `intro`, `desc` (200-300 char heavy roast). All 23 normal types + SEA (hidden) + HAHA (fallback). Full content provided in implementation.

- [ ] **Step 2: Commit**

```bash
git add index.html
git commit -m "feat: add 25 LBTI personality type descriptions"
```

---

### Task 6: Replace TYPE_IMAGES, NORMAL_TYPES, and DIM_EXPLANATIONS

**Files:**
- Modify: `index.html` — TYPE_IMAGES, NORMAL_TYPES, DIM_EXPLANATIONS

- [ ] **Step 1: Empty TYPE_IMAGES**

```javascript
const TYPE_IMAGES = {};
```

- [ ] **Step 2: Replace NORMAL_TYPES with 23 patterns**

Each type gets a 15-char L/M/H pattern matching the dimension order L1-L15. Patterns must be designed so different answer profiles map to different types with reasonable spread.

- [ ] **Step 3: Replace DIM_EXPLANATIONS**

15 dimensions x 3 levels (L/M/H) = 45 roast-style one-liners.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add LBTI type patterns and dimension explanations"
```

---

### Task 7: Restore full matching logic and update hidden trigger

**Files:**
- Modify: `index.html` — `computeResult()` function

- [ ] **Step 1: Restore computeResult to use all NORMAL_TYPES**

Remove the `TARGET_CODES` filter that was added for the SBTI rigged version. The line:
```javascript
const TARGET_CODES = ['IMSB', 'SOLO', 'JOKE-R'];
const ranked = NORMAL_TYPES.filter(t => TARGET_CODES.includes(t.code)).map(type => {
```
Should become:
```javascript
const ranked = NORMAL_TYPES.map(type => {
```

- [ ] **Step 2: Restore full matching logic**

The line `finalType = bestNormal;` should be replaced with the full conditional:
```javascript
if (drunkTriggered) {
  finalType = TYPE_LIBRARY.SEA;
  secondaryType = bestNormal;
  modeKicker = '隐藏人格已激活';
  badge = '匹配度 100% · 海王基因已接管';
  sub = '暧昧浓度超标，系统已直接跳过常规人格审判。';
  special = true;
} else if (bestNormal.similarity < 60) {
  finalType = TYPE_LIBRARY.HAHA;
  modeKicker = '系统强制兜底';
  badge = `标准人格库最高匹配仅 ${bestNormal.similarity}%`;
  sub = '恋爱人格库对你的脑回路集体罢工了，于是系统把你强制分配给了 HAHA。';
  special = true;
} else {
  finalType = bestNormal;
}
```

- [ ] **Step 3: Update fun note text**

In `renderResult()`, update the special/normal fun note text:
- special: `'本测试仅供娱乐。隐藏人格和绝缘体兜底都属于故意埋的损招，请勿把它当成恋爱指南、分手依据或相亲简历。'`
- normal: `'本测试仅供娱乐，别拿它当恋爱指南、分手依据、相亲简历或法庭证据。你可以笑，但别太当真。'`

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: restore full matching logic for LBTI"
```

---

### Task 8: Final verification and deploy

- [ ] **Step 1: Open in browser and verify**

Open `index.html` in browser. Check:
- Intro page shows LBTI title and tagline
- Start test shows 30+ questions with love theme
- Hidden trigger question appears
- Submit shows result with correct type name, description, dimensions
- All dimension explanations render
- No JS console errors

- [ ] **Step 2: Commit any fixes and push**

```bash
git push origin main
```
