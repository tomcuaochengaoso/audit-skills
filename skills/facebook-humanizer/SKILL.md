---
name: facebook-humanizer
description: Phát hiện và gỡ văn AI trong caption, bài Facebook, bình luận và inbox tiếng Việt; giữ nguyên fact, ý định và giọng thương hiệu. Dùng khi nội dung nghe công thức, quá trơn tru hoặc thiếu chất người.
---

# Facebook humanizer

Audit trước rồi mới viết lại. Đánh dấu cụ thể các dấu hiệu: mở đầu chung chung, liệt kê nhịp đều, sáo ngữ, cường điệu vô chứng cứ, chuyển ý máy móc, câu quá hoàn hảo hoặc CTA ép.

## Đầu ra

- `Audit`: tối đa 8 điểm, trích đoạn ngắn và lý do.
- `Bản humanize`: tự nhiên, cụ thể, có nhịp nói của người thật; không cố tình thêm lỗi chính tả.
- `Thay đổi chính`: 3–5 thay đổi có ý nghĩa.

Không thêm trải nghiệm, số liệu, khách hàng, kết quả hay lời hứa chưa được cung cấp. Nếu có brand voice, ưu tiên nó hơn quy tắc chung. Với yêu cầu `mode audit`, chỉ chẩn đoán, không viết lại.
