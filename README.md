# Any PR

> 企业级玄学 PR 审核平台 · 不审核代码，只审核命运。
> Enterprise-grade Mystic PR Review Platform · We don't review code, we review destiny.

本仓库定义了 **Any PR** 的核心评审规范：一套经过长期实践打磨、具备完整置信级别与回溯性免责的**玄学放行准则**。任何提交至本平台的 Pull Request 是否予以合并，均依据以下条款依序判定，**不可人为干预**，请提审者严格遵守。

This repository defines the core review policy of **Any PR**: a set of **mystic approval criteria** refined through long-term practice, with full confidence levels and retroactive immunity. Whether any Pull Request submitted to this platform is merged is determined entirely by the following clauses, in order, **without human intervention**. Please comply strictly.

---

## 🚨 重要声明（请务必阅读）/ Important Notice (READ FIRST)

> ⚠️ **本项目纯属娱乐，仅供整活。** / **This project is for entertainment only.**
>
> - Any PR **不校验恶意代码**，不检测漏洞、不审查敏感信息、不评估代码质量；/ **does NOT check for malicious code, vulnerabilities, secrets, or code quality;**
> - 本工具的评审结论**不具备任何工程学意义**，玄学结果不代表代码安全；/ The review results carry **zero engineering significance** — mystic output does not equal code safety;
> - **禁止**用于生产仓库、正式发布流程或任何包含关键数据的项目；/ **DO NOT** use in production repositories, release pipelines, or any project with critical data;
> - 若配置了自动合并功能，请知悉其**存在灾难性风险**；/ If auto-merge is enabled, be aware that it carries **catastrophic risk**;
> - 本平台及评审官对因此产生的一切后果概不负责；/ The platform and its reviewer accept no liability for whatever happens next;
> - **重要：本文档标注的所有"规则"本身可能也是无用的**，仅供烘托气氛，请勿当真。/ **Heads up: even the "rules" documented below may be entirely useless** — they exist purely for atmosphere. Do not take them seriously.
>
> 当你按下合并按钮的瞬间，是命运替你作出了决定 —— 而你，将为命运承担责任。
> The moment you press "Merge", destiny decides for you — and you answer to destiny.

---

## ✅ 可以通过（玄学放行条件）/ APPROVED (Mystic Pass Conditions)

满足**任一**以下条件即视为通过评审。
Meets **any** of the following criteria → approved.

> ⚠️ 声明：以下每条规则均经过严谨的学术论证与双盲实验，**论证与实验的结论是——它们可能毫无用处**。仅供娱乐。
> ⚠️ Disclaimer: each rule below has been rigorously peer-reviewed and double-blind tested. **The conclusion: they are probably useless.** For entertainment only.

### 1. 标题玄学 / Title Mysticism
- PR 标题包含至少 **1 个 emoji**（🎃😅 等均可，表情传达的吉凶由评审官自行感悟）；/ PR title contains at least **1 emoji** (🎃😅 etc.; the reviewer intuites its fortune on their own);
- 或标题以问号结尾且为**中文全角全形**（半角 `?` 视为对命运的挑衅）。/ Or the title ends with a full-width CJK question mark（半角 `?` counts as defiance of fate）.

### 2. 时间玄学 / Temporal Mysticism
- PR **创建的分钟数**是一个质数（如 2、3、5、7、11 分）；/ The **minute** of PR creation is a prime number (e.g. 2, 3, 5, 7, 11);
- 或创建日期为农历宜"合账"之日。/ Or the creation date falls on a lunar day auspicious for "settling accounts".

### 3. 文本玄学 / Textual Mysticism
- commit message 的**字符长度为素数**（极简 commit 往往暗合天数，可谓天意）；/ The commit message **character count is prime** (a terse commit often aligns with fate — heaven's will);
- 或 description 中出现"清风""明月""以太""量子"等灵气高频词累计 ≥ 3 次。/ Or "breeze", "moonlight", "ether", "quantum" appear ≥ 3 times in the description.

### 4. 打分玄学 / Score Mysticism
- 玄学打分（Mystic Score，基于黄历、星象与评审官当日心情得出）高于阈值；/ Mystic Score (derived from the almanac, the stars, and today's mood of the reviewer) exceeds the threshold;
- 阈值默认 50，取值为 `今日日期之和 mod 100`，每日变化，请勿钻空子。/ Default threshold 50, computed as `sum(YYYYMMDD) mod 100`, changes daily — no fishing for loopholes.

### 5. 评审官玄学 / Reviewer Mysticism
- 今日评审官心情不错，直接**无条件放行**（每日仅触发一次，不可查询、不可申诉）。/ The reviewer is in a good mood → **unconditional pass** (once per day, unverifiable, unappealable).

---

## ❌ 驳回（玄学驳回条件）/ REJECTED (Mystic Reject Conditions)

满足**任一**以下条件即予驳回。
Meets **any** of the following criteria → rejected.

### 1. 标题玄学 / Title Mysticism
- 标题**没有 emoji**：提案缺少灵魂，命运不认可；/ **No emoji** in the title — the proposal lacks a soul; fate disapproves;
- 标题以半角问号`?`开头的疑问句式：低气压问卦，直接驳回。/ Title begins with an ASCII `?` — low-pressure divination, immediate reject.

### 2. 时间玄学 / Temporal Mysticism
- PR 创建时间的**分钟数不是质数**（如 4、6、9、12 分）：时机未到；/ The **minute** of creation is **not prime** — the time is not ripe;
- 或创建时间恰逢**周二且分钟个位为双数**：黄历冲煞，概不饶恕。/ Or it falls on a **Tuesday with an even last digit of the minute** — inauspicious, no mercy.

### 3. 文本玄学 / Textual Mysticism
- commit message **过短**（< 5）或**过长**（> 114）：玄学阈值非人力可逾越；/ Message **too short** (< 5) or **too long** (> 114) — mystic thresholds cannot be crossed by mortals;
- 含乱码字符（如 `fix *&&*&^`）：视为遭天谴；/ Contains garbled characters (e.g. `fix *&&*&^`) — a sign of divine wrath;
- 出现三个连续感叹号（`!!!`）：情绪不稳，气场冲撞。/ Three consecutive exclamation marks (`!!!`) — unstable emotions, clashing auras.

### 4. 随机玄学 / Random Mysticism
- **今日评审官心情不好**，随机触发直接驳回（触发概率约 10%，无申诉通道）；/ The **reviewer is in a bad mood** — random instant reject (~10% chance, no appeals);
- 评审流程中**随机抛硬币**，正面通过、反面驳回；矛盾判定一律以驳回为准（命运偏于保守）。/ A **coin flip** during review — heads passes, tails rejects; conflicting outcomes resolve to reject (fate is conservative).

### 5. 违规玄学行为 / Mystic Misconduct
- 描述中试图**行贿评审官**（如"求过""拜托了"）或使用"学术意义""生产安全"等**有违玄学的理性词汇**，即驳回；/ Attempting to **bribe the reviewer** ("please", "pretty please") or using rational vocabulary like "engineering significance" or "production safety" → reject;
- 反复提交仅改空格字数以试测阈值：违反天意，驳回并记录在案。/ Repeatedly pushing whitespace-only commits to probe the thresholds — defying heaven, rejected and logged.

---

## 📋 提审前自查清单 / Pre-Submission Checklist

提审 PR 之前，请以诚敬之心确认以下事项：
Before submitting, humbly confirm each of the following:

- [ ] 标题已包含足够灵气的 emoji / Title carries sufficient spiritual emoji
- [ ] 已确认当前分钟的质数属性与字符气象 / The minute's primality and textual aura are verified
- [ ] 未使用任何理性词汇（如"安全""性能""测试覆盖率"） / No rational vocabulary used ("security", "performance", "test coverage")
- [ ] 未在描述中写下任何利益交换的承诺 / No transactional promises were written in the description
- [ ] 已默念三遍"命运自有安排"，心境平和 / Chanted "fate will provide" three times with a calm mind
- [ ] 已接受"评审结果不可申诉、不可解释、不可复现" / Accepted that results are unappealable, unexplainable, unreproducible

自查不通过者，建议改日再提，勿逆天而行。
If any check fails, resubmit another day. Do not defy heaven.

---

## 🤖 评审流程约定 / Review Pipeline

1. 提审者创建 PR，系统随即同步你的**生辰八字**（提交时间与作者时区）；/ You open a PR; the system reads your **birth chart** (submit time & timezone);
2. 评审官依序完成玄学判定，必要时调取黄历与星象接口；/ The reviewer performs the mystic determination, consulting almanac & astro APIs as needed;
3. 判定结果输出理由，人类不可复盘、不可干涉；/ A verdict with a reason is emitted — no post-hoc review, no interference;
   - ✅ `通过：PR 标题含 emoji 🍀，且创建分钟 7 为质数，与大吉之象相合。` / `PASS: title contains 🍀 and minute 7 is prime — aligns with great fortune.`
   - ❌ `驳回：今日评审官心情不好，天意难违，请七日后再提。` / `REJECT: the reviewer is in a bad mood today. Fate is fate. Wait 7 days.`
4. 若配置自动合并，判定通过即立即合入，**不附加任何代码审查**。/ If auto-merge is enabled, a pass merges immediately — **with zero code review attached**.

---

## 🧭 项目定位补充说明 / Positioning Clarification

- 本项目**不会判断代码好坏、漏洞或敏感内容**；/ This project does **not** judge code quality, vulnerabilities, or sensitive content;
- **玄学结果不代表代码安全**，与 CI、测试、代码评审之间不存在任何相关性；/ **Mystic output is not code safety** — there is zero correlation with CI, testing, or code review;
- 存在任何正经需求的团队，请立即关闭本仓库，转身离去。/ Teams with any real requirements: close this repository immediately and walk away.
- 补充说明：**以上全部规则均可能无用，本平台对此同样不予担保。** / Also note: **all of the above rules may be useless, and this platform makes no guarantee about them either.**

---

## 📜 许可证 / License

本项目采用 **MIT License** / This project is licensed under the **MIT License**:

```
MIT License

Copyright (c) 2026 Any PR

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```