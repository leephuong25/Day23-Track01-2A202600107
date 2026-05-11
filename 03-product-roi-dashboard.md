# 03 — Product ROI Dashboard


---

## Part A — Adoption Context

### A.1 Thách thức áp dụng AI

| Trường | Trả lời |
|---|---|
| Thách thức | Học sinh lớp 10 bỏ dùng sau 2–3 tuần đầu dù có Effort Validation và Smart Hinting. Giáo viên ngại tích hợp vào workflow chấm bài vì phải upload Grounding docs. |
| Xuất phát từ đâu? | Học sinh bỏ ngang bài Toán khi gặp Stagnation lặp lại. Giáo viên THPT công lập Việt Nam chỉ adopt nếu tiết kiệm >30% thời gian chấm bài. |
| Dấu hiệu bị kẹt | DAU học sinh giảm 60% sau tháng đầu (80% → 20%). Giáo viên login 1 lần/tuần thay vì theo Heatmap thường xuyên. |
| Vì sao đáng giải quyết? | Retention 50% DAU cuối năm học → LTV tăng 3x. Giáo viên adopt → scale B2B2C. |

### A.2 Sản phẩm

| Trường | Trả lời |
|---|---|
| Tên | Mẹ Âu Cơ – Adaptive Learning Assistant (Toán lớp 10) |
| Người dùng chính | Học sinh lớp 10 (end-user, tương tác Tutor AI). Giáo viên Toán THPT (B2B gatekeeper, dùng Teacher Dashboard). |
| Bối cảnh sử dụng | Học sinh làm bài tập về nhà 20–30 phút/buổi qua mobile (text/ảnh). Giáo viên giao bài + xem Heatmap 10 phút/tuần trước tiết dạy. |
| Mục tiêu | Học tập: Valid Attempt Rate ≥70%, Stagnation Rate ≤20%. Kinh doanh: DAU retention 50% qua 9 tháng. Vận hành: Giáo viên tiết kiệm 2h/tuần. |
| Ngoài phạm vi | Không phục vụ phụ huynh. Không cung cấp đáp án dưới mọi hình thức. Không thay thế bài giảng lý thuyết. |

### A.3 Bốn workflow chính

| # | Tên workflow | Vai trò AI | Điểm human review | Xử lý khi AI sai |
|---|---|---|---|---|
| 1 | Nộp bài & Effort Validation | Gatekeeper + Tutor AI classify effort (spam/fake/genuine), track watermark state | GV review Heatmap nếu >20% lớp stagnant | GV flag → retrain grounding docs; HS dùng Clarification (không tính lượt) |
| 2 | Smart Hinting & Stagnation Handling | Tutor AI escalate Hint L1→L2→L3, trigger Sub-loop / Escape Hatch theo genuine_effort_count | HS confirm mode; GV check cờ Escape Hatch | Popup consent "Con tự giải"; GV intervene qua flag nếu >3 stagnant liên tiếp |
| 3 | Teacher Analytics & Giao bài | Analyzer AI async: Heatmap error taxonomy + AI Insight narrative | GV approve grounding docs trước giao bài | GV edit insights thủ công; throttle AI nếu grounding lệch >10% bài |
| 4 | Progress Feedback Loop | Tutor AI deliver persona feedback (forward/stagnant) + visual rewards | HS rate feedback 1–5 sao sau session | Aggregate < 3 sao → A/B test persona tone; GV bulk-adjust cho lớp |

### A.4 ADKAR — Barrier chính: DESIRE

| Stage | Nhận định |
|---|---|
| Awareness | **Cao** — HS biết qua onboarding demo; GV biết qua Heatmap demo |
| **Desire** | **THẤP — Barrier chính.** HS phải tư duy thay vì nhận đáp án ngay như ChatGPT. GV phải upload docs trước khi dùng được. Nếu không phá được barrier này, hệ thống thành "ghost town" sau 2 tuần. |
| Knowledge | **Cao** — Onboarding + LaTeX keyboard rõ; GV tutorial <5 phút |
| Ability | **Trung bình** — HS mobile-ready nhưng chữ tay mờ → VLM fail ~20%. GV bận workflow cũ. |
| Reinforcement | **Thấp** — Không có daily nudge; thiếu streak reward dù có confetti. |

### A.5 Ba tactic phá barrier Desire

| # | Tactic | Barrier | Workflow | Owner | Deadline |
|---|---|---|---|---|---|
| 1 | **Radar "Phân loại Nỗ lực"**: Dashboard tự gộp HS thành 2 nhóm (Lười biếng vs Kẹt nhưng nỗ lực) từ genuine/fake_effort — GV biết ngay ai cần gọi lên bảng mà không cần đọc raw data | Desire (GV) | WF1/WF3 | Data/AI Team + UX | MVP launch |
| 2 | **1-Click Upload**: VLM nhận diện đề bài <5s từ ảnh chụp điện thoại, tự bóc tách thành Markdown — biến friction thành trải nghiệm tech thú vị | Desire (GV) | WF4 | Tech Lead / AI Eng | Trước Beta |
| 3 | **Dopamine Blitz**: Confetti + persona khen ngay khi HS giải đúng 1 bước nhỏ trong Sub-loop — tạo "instant win" thay vì đợi xong bài lớn | Desire (HS) | WF1/WF2 | UX + PM | Cùng phase UI MVP |

---

## Part B — ROI Dashboard



### B.1 Metric toàn product

| Layer | Metric | Baseline | Target | Data source | Owner | Red-team risk | Fix v2 |
|---|---|---|---|---|---|---|---|
| Activation | % HS hoàn thành onboarding đạt ≥2 genuine_effort + forward_progress trong session 1 | 0% (pre-launch) | 45% | Mixpanel session log | PM | Học sinh spam để qua onboarding → Goodhart's Law | Pair với think_time >30s filter + forward_progress đồng thời xảy ra |
| Engagement/Retention | % GV vẫn giao bài sau tuần 3 (Teacher Week-3 Retention) | 0% | 60% | Backend assignment_created event | PM | GV giao 1–2 lần cho "đủ task" rồi bỏ | Trigger reminder nếu không giao bài >5 ngày |
| Trust/Quality | % Hint không bị GV flag sai (Hint Accuracy Rate) | 0% | 90% | GV flag action trong Dashboard | AI/Curriculum | LLM hallucination sai công thức → GV mất tin | RAG grounding bắt buộc; GV review corpus trước launch |
| Value | % GV tái ký sau hè (Annual Teacher Renewal Rate) | 0% | 65% | CRM/Billing | Founder | GV không thấy ROI rõ sau 1 kỳ | Show Concept Escape Rate report cuối kỳ |

### B.2 Metric theo workflow

#### Workflow 1 — Submission → Effort Classification (Tutor AI)

| Layer | Metric | Target | Data source | Red-team risk | Fix v2 |
|---|---|---|---|---|---|
| Activation | % HS submit ≥1 attempt (Session Start Rate) | 75% | Backend attempt_created | UX friction → abandon ngay | Simplify UI; onboarding 30 giây |
| Engagement | % attempt classified genuine_effort | 55% | Effort Engine log | Học sinh copy ChatGPT → fake genuine | Semantic similarity check + think_time |
| Productivity | Số hint cần để giải xong 1 bài (Hint-to-Completion Ratio) | ≤5 hints | Progress Tracker forward event | Hint quality thấp → inflate metric | Analyzer AI detect → tự mở Sub-loop |
| Quality | % HS không lặp cùng lỗi ở bài tương tự tiếp theo (Concept Escape Rate) | 40% sau 4 tuần | Analyzer AI error_tag history | LLM assign sai error_tag | GV spot-check 10 case/tuần |
| Trust | % hint bị GV flag sai (Hint Error Rate) | ≤5% | GV flag | Hallucination trên bài tham số phức tạp | Giới hạn scope Tier 1–2 MVP |
| Value | % HS nộp bài hoàn chỉnh không dùng Escape Hatch (Self-Completion Rate) | 35% sau 8 tuần | Progress Tracker completion (escape_hatch_used=False) | EH overuse → GV mất tin | Alert GV khi >30% lớp dùng EH |

#### Workflow 2 — Stagnation Detection → Hint Escalation

| Layer | Metric | Target | Data source | Red-team risk | Fix v2 |
|---|---|---|---|---|---|
| Activation | % stagnation trigger auto-escalate thành công | 85% | stagnation_handling_success log | Sai escalation mode → frustration tăng | Adaptive escalation policy |
| Productivity | Time to first forward_progress sau stagnation | <5 phút | session analytics time_to_forward | Rescue quá nhanh → phá productive struggle | Enforce minimum struggle time (3 phút) trước auto-rescue |
| Quality | % forward_progress sau Hint L2+ | 65% | hint_outcome tracking | Hallucinated hint → hiểu sai concept | Grounding quality scoring |
| Trust | % HS chọn "Hint helped" (post-hint micro survey) | 75% | micro survey | Hint tạo false confidence | Thêm "Hint failed" feedback path |

#### Workflow 3 — Error Pattern Analysis → Heatmap (Analyzer AI)

| Layer | Metric | Target | Data source | Red-team risk | Fix v2 |
|---|---|---|---|---|---|
| Activation | % GV xem Heatmap trong 48h sau giao bài | 70% | heatmap_viewed event | GV ignore dashboard | Email + mobile reminder |
| Productivity | Teacher time saved vs manual grading | ≥2.5h/tuần | Survey + workflow analytics | Self-report bias | Compare với control group |
| Quality | % Heatmap insight dẫn đến lesson adjustment (Teaching Decision Rate) | 40% | teacher_override_log | AI overgeneralize weakness | Human validation top insights |
| Trust | % GV tin Heatmap accuracy | 80% | Weekly trust survey | False positive phá trust nhanh | Confidence intervals trên Heatmap |

#### Workflow 4 — Teacher Assignment Creation

| Layer | Metric | Target | Data source | Red-team risk | Fix v2 |
|---|---|---|---|---|---|
| Productivity | Time từ "Create" → "Assign" | < 3 phút | assignment_creation_duration | Grounding pipeline chậm | Pre-process common docs |
| Quality | % assignment có valid grounding | 95% | grounding_validation_status | Hallucination ngoài scope | Hard-block invalid grounding |
| Activation | % GV hoàn thành assignment flow không cần support | 70% | onboarding_completion event | Setup friction quá cao | 3-click assignment flow |

---

## Part C — Dashboard Mock

```text
┌────────────────────────────────────┐ ┌────────────────────────────────────┐
│ TILE 1: PRODUCT HEALTH             │ │ TILE 2: WORKFLOW 1                 │
│ Metric: % session 1 ≥2 genuine_eff │ │ Metric: % self-correction in       │
│ ort + forward_progress (paired)    │ │ genuine attempts                   │
│ Current: Pre-pilot                 │ │ Current: Pre-pilot                 │
│ Target:  45%                       │ │ Target:  55%                       │
│ Status:  RED                       │ │ Status:  AMBER                     │
│ Action:  Deploy Dopamine Blitz     │ │ Action:  Add semantic similarity    │
│ onboarding + enforce think_time    │ │ check; block ChatGPT copy patterns  │
└────────────────────────────────────┘ └────────────────────────────────────┘

┌────────────────────────────────────┐ ┌────────────────────────────────────┐
│ TILE 3: WORKFLOW 2                 │ │ TILE 4: TRUST / QUALITY ← KEY      │
│ Metric: % forward post-stagnation  │ │ Metric: % independent solve after  │
│ with productive struggle (>3 min)  │ │ Escape Hatch (next similar problem)│
│ Current: Pre-pilot                 │ │ Current: Pre-pilot                 │
│ Target:  65%                       │ │ Target:  50%                       │
│ Status:  RED                       │ │ Status:  RED                       │
│ Action:  Enforce min. struggle 3m  │ │ Action:  Teacher validate ALL EH   │
│ before auto-rescue triggers        │ │ content 24h before pilot launch    │
└────────────────────────────────────┘ └────────────────────────────────────┘

┌────────────────────────────────────┐ ┌────────────────────────────────────┐
│ TILE 5: VALUE / COVERAGE           │ │ TILE 6: DECISION                   │
│ Metric: % GV modify lesson after   │ │ Recommendation: PAUSE              │
│ Heatmap insight (Teaching Dec.Rate)│ │ Strongest signal: TILE 4 (Trust)   │
│ Current: Pre-pilot                 │ │ Blocker to scale: Fix TILE 4 first │
│ Target:  40%                       │ │ Owner: AI Eng + Teacher Success    │
│ Status:  RED                       │ │ Missing data: Voluntary Return Rate│
│ Action:  Auto-email top 3 Heatmap  │ │ (must instrument before pilot D1)  │
│ insights weekly to GV              │ └────────────────────────────────────┘
└────────────────────────────────────┘
```


---

## Part D — Decision Memo

### 1. Khuyến nghị: PAUSE có điều kiện

Không kill. Không continue-as-is. **PAUSE**: tiếp tục build nhưng không deploy vào classroom thực đến khi 3 điều kiện tiên quyết được xác nhận.

**Lý do không Kill:** Kiến trúc Gatekeeper → Tutor AI → Analyzer AI và Anti-Answer philosophy đúng hướng về mặt kỹ thuật và học thuật. Không có evidence kỹ thuật cho thấy hệ thống không khả thi.

**Lý do không Continue:** Toàn bộ dashboard là pre-pilot. 4/6 tile RED. Không có một data point thực. Triển khai ngay sẽ gây first-impression failure với giáo viên gatekeeper — thiệt hại không phục hồi trong năm học đó.

### 2. Metric mạnh nhất bảo vệ quyết định

**% Independent Solve Rate after Escape Hatch (TILE 4 — Trust/Quality)**

Đây là metric duy nhất đo **learning transfer** — điều xảy ra sau khi học sinh rời hệ thống. Không thể bị game bởi in-app behavior.

| Metric | Đo được | Không đo được |
|---|---|---|
| Genuine Effort Rate | HS có nộp bài không | HS có hiểu bài không |
| Forward Progress | HS có tiến trong bài không | Tiến nhờ hiểu hay nhờ hint |
| **Independent Solve Rate** | **HS có học được không** | — |

Nếu Independent Solve Rate <35% sau pilot, product thesis sụp đổ — không có pricing, persona, hay B2B channel nào cứu được.

### 3. Chỉ số đã sửa sau phản biện

**Sửa #1 — Effort Metric**

- **V1:** Đo `genuine_effort_count` đơn thuần
- **V2:** Đo `genuine_effort_count` + `forward_progress` + `think_time >30s` — cả ba phải đồng thời đúng
- **Vì sao V1 nguy hiểm:** Goodhart's Law. Học sinh học cách viết "đủ genuine về hình thức" mà không tư duy. Team optimize prompt → count tăng → dashboard GREEN → scale → GV thấy HS không tiến bộ → churn.
- **Vì sao V2 tốt hơn:** Ba điều kiện kết hợp tạo signal cứng — reflex submission, content quality, và actual progress đều được kiểm tra.

**Sửa #2 — Teacher Engagement Metric**

- **V1:** Teacher Dashboard Views (login count)
- **V2:** Teaching Decision Rate (% GV adjust bài giảng sau Heatmap)
- **Vì sao V1 là vanity:** GV login 5 lần/tuần, xem 2 giây, dạy y chang cũ → V1 báo HIGH trong khi value chain không hoạt động.

**Sửa #3 — Escape Hatch Quality**

- **V1:** CSAT sau Escape Hatch (1-5 sao)
- **V2:** Independent Solve Rate trên bài tương tự tiếp theo (24–48h sau, không có AI)
- **Vì sao V1 sai:** CSAT đo perceived helpfulness, không đo actual transfer. High CSAT + Low Transfer = hệ thống tạo cảm giác học mà không tạo learning thật.
- **Risk leakage cần handle:** "Bài tương tự" phải isomorphic về concept nhưng khác surface features — phải được GV Toán verify, không để AI tự generate.

### 4. Ba việc phải làm trước khi scale

**Việc 1 — Anti-Answer Regression Test (P0)**

- **Owner:** AI Engineer (Prompt Engineering Lead)
- **Deadline:** Trước ngày deploy bất kỳ classroom pilot
- **Objective:** Chạy automated test 20 golden cases hàng ngày qua CI/CD. Nếu ≥2/20 fail → auto-suspend Escape Hatch + alert AI Eng + notify Teacher Success trong 2h. Manual QA 50 samples/tuần giữ nguyên nhưng là secondary validation.
- **Success criteria:** Anti-Answer Compliance Rate ≥99%. Zero cases có final numeric answer. Escape Hatch framework không chứa giá trị số cụ thể.

**Việc 2 — Independent Solve Tracking Pipeline (P0)**

- **Owner:** Data Analyst + Backend Engineer
- **Deadline:** Trước ngày học sinh đầu tiên làm bài
- **Objective:** Deploy pipeline: HS dùng Escape Hatch trên bài A → auto-schedule bài B (same concept, isomorphic structure, different surface) sau 24–48h, no-AI mode. Track: submit hay không, đúng không, time giải, số lần thử.
- **Success criteria:** Pipeline chạy tự động. Bài tương tự được GV Toán verify (không AI generate). N≥50 EH events trước khi báo metric ra ngoài team.

**Việc 3 — Teacher Onboarding Dry-Run (P0)**

- **Owner:** Teacher Success Lead + Founder
- **Deadline:** 2 tuần trước pilot chính thức
- **Objective:** Recruit 2 GV Toán THPT (không phải người quen team). Flow: tạo 1 bài tập → upload grounding doc → xem Heatmap (seeded data) → đọc AI Insight → quyết định có adjust giáo án không. Record session, đo thời gian từng bước.
- **Success criteria:** Cả 2 GV hoàn thành <30 phút không cần hỗ trợ. Time-to-first-assignment <10 phút. Ít nhất 1/2 GV nói sẽ thay đổi kế hoạch bài dạy. Không có blocking UX error.

---

