# Bài 1: Ghi Chú Thách Thức Áp Dụng AI & Case Evidence Matrix

## 1. Thách thức áp dụng AI cá nhân / nhóm
Dựa trên quan sát môi trường thực tế **(EdTech THPT Việt Nam - Mẹ Âu Cơ AI Tutor)**:

| Thành viên | Tình huống AI bị kẹt | Dấu hiệu bị kẹt | Giả thuyết ban đầu |
|---|---|---|---|
| **Cá nhân/Nhóm** | Triển khai **Mẹ Âu Cơ AI Tutor** cho học sinh Toán lớp 10 với **Anti-Answer Policy**. | **Pre-pilot internal test**: Học sinh **không tự giải được bài tương tự** sau khi dùng **Escape Hatch**. **Session 1 meaningful progress thấp**. | - **AI hallucination** trong Escape Hatch tạo "Khung tư duy" sai<br>- **Grounding docs** giáo viên upload chất lượng thấp → AI lệch kiến thức chuẩn<br>- **Productive struggle** quá dài → **frustration** → học sinh **rage quit**<br>- **Thiếu dopamine onboarding** → session 1 activation thấp |

## 2. Nhóm các thách thức thành Pattern
Từ tình huống **Mẹ Âu Cơ**, rút ra **3 patterns** khiến AI adoption fail:

| Pattern | Tình huống liên quan | Vì sao đáng chọn cho lab? |
|---|---|---|
| **Trust & Learning Transfer Failure** | Học sinh dùng **Escape Hatch** nhưng **không solve được bài concept-equivalent** sau đó. | **Core philosophy fail**: Anti-answer AI phải chứng minh **durable learning** (transfer learning), không chỉ **session engagement**. **Tương tự IBM Watson**: guideline concordance cao nhưng **doctor override cao**. |
| **Goodhart's Law - Engagement Gaming** | **Genuine effort classification risk**: Optimize **"trông có effort"** thay vì **hiểu bài thật**. Học sinh học cách **"đủ genuine để qua Gatekeeper"**. | **Fatal metric trap**: **Engagement metrics** (genuine effort count) **lừa team** rằng product healthy, trong khi **learning outcome** vẫn fail. |
| **Onboarding Friction Kill** | **Session 1 activation thấp**: **Không có dopamine hit** → **không quay lại**. | **Product death in Week 1**: **EdTech đặc biệt cần "instant win"** vì học sinh so sánh trực tiếp với **ChatGPT instant answer** trong 10s. |

***

**Thách thức nhóm chọn để làm lab (Product ROI Dashboard):**
> **Mẹ Âu Cơ AI Tutor** gặp **Trust/Quality crisis**: Học sinh dùng **Escape Hatch** nhưng **không thể independent solve** bài **concept-equivalent** sau đó. **Root cause**: **Escape Hatch hallucination** + **grounding docs kém** → học sinh **distrust vĩnh viễn** → **B2B reputation suicide** nếu pilot fail. 
