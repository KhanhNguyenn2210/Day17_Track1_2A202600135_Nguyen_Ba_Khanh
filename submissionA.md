# Day 17 Submission
**Student:** [Nguyen Ba Khanh]
**Date:** [2026-04-24]
**Product idea:** [Ứng dụng AI hỗ trợ quyết toán thuế TNCN ]

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> [Người dùng sẵn sàng chia sẻ chứng từ nhạy cảm (CCCD, sao kê) với một ứng dụng noname mới ra mắt.]

**In-Scope** (tối đa 3):
- Tính năng nhận diện văn bản (OCR) — test giả định:  Quét qua ảnh giấy tờ về luật pháp, giấy tờ như cccd, các trang báo liên quan tới luật pháp
- Tính năng trả lời câu hỏi thông qua AI về các quy định luật pháp — test giả định: Đưa ra các câu trả lời và giải thích dựa trên thông tin đã quét

**Out-of-Scope:**
- Truy xuất thông tin khách hàng dựa trên mã số thuế và cccd — lý do bỏ: Không đảm bảo được tính bảo mật của khách hàng 
- Báo cáo về kết quả nộp thuế — lý do bỏ: Cần có , nhưng chưa phù hợp ở thời điểm ban đầu 


**Non-Goals:**
- Chatbot hỏi đáp với các quy định luật pháp — Chưa có am hiểu về luật pháp để xây dựng chuẩn xác
- Tính năng kết nói với nhân viên thuế - quá mất thời gian và chưa có đủ ngân sách và nhân sự để vận hành 

---

## 2. PRD Skeleton

### Problem Statement
> [1 câu: Ai, đang gặp vấn đề gì, hậu quả kinh tế / vận hành là gì]
Những cá nhân đang gặp khó khăn trong việc tra cứu về các quy định thuế, không muốn sử dụng quá nhiều thời gian cho việc tra thuế, khai thuế và không có nhu cầu quá cao để thuê kế toán cá nhân dẫn tới khai thuế thiếu chuẩn xác và không đảm bảo được quyền lợi của mình.
### Target User
> [Chân dung cụ thể — nối từ Customer Segment Card Day 16]
Người làm công ăn lương bận rộn và freelancer có dòng tiền phức tạp nhưng không có kế toán riêng.

### User Stories
**Story 1:**
> As a [], I want [...], so that [...]
- Là một nhân viên văn phòng tôi muốnm có một phần mềm có thể tự động làm hồ sơ và quyết toán thuế giúp tôi, từ đó tôi có thể dành thời gian cho công việc mà vẫn không quên nghĩa vụ thuế của mình 
**Story 2:**
> As a [], I want [...], so that [...]
- Là một freelancer thu nhập không ổn định, tôi muốn có một phần mềm có thể giúp tôi tính toán mức giảm trừ gia cảnh tối ưu nhất, từ đó tôi có thể tối ưu được số thuế TNCN của mình
### AI-Specific
**Model Selection:**
- Model: [Gemini 2.5 Pro]
- Lý do chọn: [Model có khả năng hiểu và xử lý ngôn ngữ tự nhiên tốt, hỗ trợ đa ngôn ngữ]
- Trade-offs chấp nhận: Giá tiền hợp lý ( $1.25 / 1 triệu tokens) , xử lý tốt đối với các văn bản ngôn ngữ tự nhiên ( mạnh hơn gpt 4o )
- Trade-offs không chấp nhận: [...]

**Data Requirements:**
- Nguồn: [Cổng thông tin chính phủ Việt Nam]
- Owner: [Tổng cục thuế và các ban liên quan ]
- Update frequency: [Theo năm]

**Fallback UX:**
- Chiến lược: [AI muốn thay đổi thông tin hồ sơ ( khi có điều chỉnh thuế, quy định pháp luật mới ) ]
- Trigger: [Khi luật mới được đưa và bộ dữ liệu ]
- Hành động: [AI sẽ hỏi user muốn thay đổi theo hướng nào và có đồng ý thay đổi không ]
- User options: [User sẽ có thể đồng ý thay đổi hoặc giữ nguyên và có thể cải tiến thêm liên hệ tới nhân viên thuế ( có thể cải tiến )]

### Success Metrics
- Primary metric: Số lượng hồ sơ 
- Ngưỡng thành công: 80% người tải sử dụng tính năng làm hồ sơ quyết toán thuế sau 1 tháng
- Timeframe đo lường: Đạt được MVP sẽ làm tiếp tục các giai đoạn tiếp theo

### Dependencies & Constraints
- Thời gian: 4 tuần
- Tài chính: 10 tr (Sẽ cải tiến ở giai đoạn sau)

---

## 3. Hypothesis Table

### Hypothesis 1 (cho tính năng In-Scope #1)
> "Chúng tôi tin rằng [X] sẽ giúp [Y] đạt được [Z].
> Chúng tôi sẽ biết mình đúng khi thấy [metric] đạt [ngưỡng] trong [thời gian]."
 - Chúng tôi tin rằng [OCR quét chứng từ tự động] sẽ giúp [người dùng] đạt được [tính năng làm hồ sơ quyết toán thuế trong 15 phút với sự hỗ trợ của chuyên gia ảo (AI)].
 - Chúng tôi sẽ biết mình đúng khi thấy [số lượng hồ sơ] đạt [80% người tải sử dụng tính năng làm hồ sơ quyết toán thuế sau 1 tháng]."
Riskiest assumption: [Người dùng sẵn sàng chia sẻ chứng từ nhạy cảm (CCCD, sao kê) với một ứng dụng noname mới ra mắt.]
Cách test cheapest: [Tạo landing page với mô phỏng tính năng, chạy quảng cáo ]

### Hypothesis 2 (nếu có)
> Chúng tôi tin rằng [chatbot AI hỏi đáp] sẽ giúp [người dùng] đạt được [tính năng làm hồ sơ quyết toán thuế trong 15 phút với sự hỗ trợ của chuyên gia ảo (AI)].
> Chúng tôi sẽ biết mình đúng khi thấy [số lượng hồ sơ] đạt [80% người tải sử dụng tính năng làm hồ sơ quyết toán thuế sau 1 tháng]."
Riskiest assumption: [Người dùng chưa tin tưởng vào AI để trả lời về các quy định luật pháp]
Cách test cheapest: [Tạo landing page với mô phỏng chatbot hỏi đáp, chạy quảng cáo, nếu có lượng người dùng quan tâm thì tiếp tục ]
                                                    
---

## 4. PMF Scorecard
**Aha Moment:**
> [Mô tả hành vi cụ thể — không phải cảm giác]
Người dùng upload thành công ảnh chứng từ khấu trừ thuế đầu tiên và thấy toàn bộ các con số (thu nhập, tiền thuế) tự động điền chính xác vào các trường thông tin trên màn hình.
**Actionable Metric:**
> [Tên metric + cách đo]
Số lượng người dùng quay lại sử dụng sau 1 tháng và số hồ sơ được hoàn thành > 3 hồ sơ / tháng 
**PMF Method:**

-  [Sean Ellis]
-  Ngưỡng thành công: [ > 40% người dùng sẽ rất thất vọng nếu không còn sử dụng sản phẩm nữa]

**Vanity Metrics tôi sẽ không dùng:**
- Số lượng người tải ứng dụng
- Số lượt mở ứng dụng
- Thời gian sử dụng ứng dụng mà chưa có hồ sơ được tạo 

---

## 5. AI Critique Log

**Điểm AI chỉ ra:**
1. [Issue 1] — Action: Accept / Reject / Partial — Lý do: [...]
2. [Issue 2] — Action: Accept / Reject / Partial — Lý do: [...]
3. [Issue 3] — Action: Accept / Reject / Partial — Lý do: [...]

**Thay đổi lớn nhất giữa Version A và Version B:**
> [Mô tả điều gì thay đổi và tại sao]

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary  PRD  Hypothesis  PMF] bạn đang yếu nhất?
> [Trả lời thật]

Open questions bạn muốn giải đáp tiếp:
1. [...]
2. [...]