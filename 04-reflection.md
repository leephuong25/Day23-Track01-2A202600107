# 04: Tự Phản Biện (Reflection)

## 1. Sự dịch chuyển tư duy: Từ "Vanity" sang "Cognitive Metrics"

Trước khi thiết kế dashboard này, nhóm tập trung vào việc **đo lường tương tác bề mặt (Surface Engagement)**. Giả định ban đầu là: "Nếu học sinh dùng AI nhiều (High DAU) và giáo viên đăng nhập thường xuyên (High Views), sản phẩm đang thành công".

Tuy nhiên, quá trình xây dựng ROI Dashboard đã bóc trần một sự thật phũ phàng: **Tương tác với AI không đồng nghĩa với việc tạo ra giá trị.** * Chúng ta đã dịch chuyển từ đo lường *số lần thử (Attempts)* sang đo lường *nỗ lực sinh ra nhận thức (Engaged Learning)*.

* Chúng ta dịch chuyển từ đo lường *số lượt xem báo cáo (Dashboard Views)* sang *tỷ lệ thay đổi hành động giảng dạy (Teaching Decision Rate)*.

## 2. Khoảnh khắc "Aha!": Cái bẫy của sự thỏa mãn (CSAT vs. Learning)

Bài học lớn nhất đến từ việc định nghĩa lại thành công của luồng Escape Hatch (giải cứu khi học sinh kẹt).

Ban đầu, nhóm định dùng điểm đánh giá 5 sao (CSAT) làm thước đo Quality. Phản biện Red-Team đã chỉ ra rằng: AI có thể nhận điểm CSAT tuyệt đối chỉ vì nó giúp học sinh giải tỏa áp lực (anxiety relief) bằng cách mớm pattern giải bài, chứ không phải vì học sinh thực sự hiểu. **Sự thỏa mãn của người dùng (CSAT) có thể tỷ lệ nghịch với kết quả học tập (Learning Outcome) nếu AI làm thay phần tư duy nặng nhọc.**

Điều này dẫn đến việc chốt hạ metric sống còn: **Independent Solve Rate** (Tỷ lệ tự giải bài tương tự không cần AI). Nếu học sinh không tự làm được bài tiếp theo, AI của chúng ta chỉ là một "chiếc nạng" công nghệ, không phải một gia sư thực thụ.

## 3. Goodhart’s Law và Hệ lụy trong Product Design

> *"Khi một thước đo trở thành mục tiêu, nó không còn là một thước đo tốt."*

Chúng ta đã suýt rơi vào bẫy này với chỉ số `genuine_effort_count` (đếm số lần nỗ lực nộp bài). Nếu dùng nó làm mục tiêu, học sinh sẽ nhanh chóng "hack" hệ thống bằng cách gõ những câu trả lời vô nghĩa nhưng đủ dài để vượt qua bộ lọc của VLM/LLM.

Quyết định kết hợp `genuine_effort` + `forward_progress` + `think_time > 30s` là minh chứng cho việc thiết kế metric phòng thủ (defensive metrics). Chúng ta phải thiết kế hệ thống đo lường sao cho cách duy nhất để người dùng "hack" được metric là... họ thực sự phải học.

## 4. Cam kết chiến lược (Moving Forward)

Từ quá trình này, Product Team thống nhất 3 nguyên tắc bất di bất dịch cho các phase AI tiếp theo:

1. **Không Scale khi thiếu Evidence:** Các giả thuyết về sản phẩm (Product Hypotheses) dù hay đến đâu cũng không phải là bằng chứng (Evidence). Sẽ không có đợt rollout diện rộng nào nếu `Tile 4 (Trust/Quality)` vẫn báo đỏ.
2. **AI là công cụ nhận thức, không phải công cụ tự động hóa (cho End-user):** Mọi tính năng AI build cho học sinh phải phục vụ "Productive Struggle", tuyệt đối không tối ưu cho tốc độ hoàn thành bài tập (Completion Speed).
3. **Mọi Insight phải Actionable:** Bất kỳ dashboard, heatmap hay report nào AI tạo ra cho giáo viên (B2B Gatekeeper) mà không dẫn đến một quyết định cụ thể (thay đổi giáo án, gọi tên học sinh) đều bị coi là lãng phí tài nguyên compute và sẽ bị loại bỏ.