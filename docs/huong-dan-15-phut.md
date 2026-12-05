# Bắt đầu trong 15 phút

Hướng dẫn này dành cho người mới hoàn toàn. Bạn không cần biết code. Mục tiêu là dùng AI để làm một bài Facebook rõ ràng, đúng giọng và ít "mùi AI" hơn.

## 0–3 phút: Cài bộ skill

Nếu repo đã có trên GitHub, mở Claude Desktop hoặc claude.ai/code:

1. Mở **Skills** ở thanh bên.
2. Chọn **Add from GitHub**.
3. Dán tên repo theo dạng `ten-github/ten-repo`.
4. Mở cuộc trò chuyện mới.

Nếu bạn dùng Claude Code, xem phần **Cài đặt** trong [README](../README.md).

## 3–6 phút: Chuẩn bị thông tin cho AI

AI càng có nguyên liệu thật thì bài càng tốt. Tạo hoặc dán 3 thứ này vào chat:

```text
Thương hiệu: Tiệm bánh Mây
Khách hàng: học sinh, sinh viên quanh quận 3
Giọng: thân thiện, vui, nói ngắn; xưng "Mây" và gọi khách là "bạn".
Không dùng: "đỉnh cao", "best", "chốt đơn", viết hoa toàn bộ.
Mục tiêu: mời mọi người thử bánh tiramisu mới cuối tuần này.
Thông tin thật: giá 39.000đ, bán từ thứ Sáu đến Chủ nhật, số lượng mỗi ngày có hạn.
```

Đừng đưa số liệu, review hay lời hứa mà bạn không chắc là thật.

## 6–10 phút: Viết bài đầu tiên

Dán prompt này vào Claude:

```text
Viết một bài Facebook cho Tiệm bánh Mây.
Khách hàng: học sinh, sinh viên quanh quận 3.
Giọng: thân thiện, vui, câu ngắn; xưng "Mây", gọi người đọc là "bạn".
Không dùng: "đỉnh cao", "best", "chốt đơn", viết hoa toàn bộ.
Mục tiêu: mời mọi người thử bánh tiramisu mới cuối tuần này.
Thông tin thật: giá 39.000đ, bán từ thứ Sáu đến Chủ nhật, số lượng mỗi ngày có hạn.
Cho 2 phiên bản, mỗi phiên bản dưới 100 từ.
```

Bạn không bắt buộc phải gõ tên skill. Nếu muốn gọi chính xác, thêm dòng này ở đầu prompt:

```text
Use $hook-rewriter and $ab-variant-generator.
```

## 10–13 phút: Kiểm tra bài trước khi đăng

Chọn phiên bản bạn thích, rồi dán tiếp:

```text
Use $brand-voice-check and $facebook-humanizer.
Kiểm tra bài này có đúng giọng Tiệm bánh Mây không, chỉ ra chỗ nghe như AI,
rồi sửa nhẹ nhất có thể. Không được thay đổi giá, ngày bán hoặc bịa thêm thông tin.

[DÁN BÀI Ở ĐÂY]
```

Nếu sợ người khác hiểu sai hoặc bài nói về chủ đề nhạy cảm, dùng:

```text
Use $tone-risk-check and $facebook-compliance-check.
Kiểm tra câu nào có thể bị hiểu sai, claim nào quá đà và đề xuất bản sửa an toàn hơn.
```

## 13–15 phút: Đăng và học cho bài sau

Đọc lại 4 câu trước khi đăng:

1. Giá, thời gian và thông tin có đúng không?
2. Câu đầu có khiến bạn muốn đọc tiếp không?
3. Bài có nghe giống người của thương hiệu nói không?
4. Có câu nào hứa quá mức hoặc làm người đọc khó chịu không?

Sau khi đăng 3–7 ngày, ghi lại reach, lượt chia sẻ, comment và link bài. Dùng prompt:

```text
Use $post-performance-audit.
Đây là bảng 10 bài gần nhất của tôi gồm ngày đăng, reach, reactions, comments và shares.
Hãy tìm bài vượt mức trung bình, tính shares/reach, và nêu 3 điều nên thử lại.
Không kết luận nguyên nhân chắc chắn nếu dữ liệu không đủ.
```

## 5 việc thường gặp

| Bạn muốn làm gì? | Gõ gì vào Claude? |
| --- | --- |
| Bài nghe quá máy móc | `Use $facebook-humanizer to make this sound natural while keeping every fact.` |
| Câu đầu chán | `Use $hook-rewriter to give me 3 stronger opening lines for this post.` |
| Kiểm tra phần trước "Xem thêm" | `Use $facebook-caption-preview to check the first 150 characters of this caption.` |
| Trả lời bình luận khó | `Use $community-replies to draft a kind, on-brand reply. Do not promise a refund.` |
| Lập lịch tháng sau | `Use $content-calendar-planner to plan 12 Facebook posts for next month.` |

## Quy tắc an toàn

- AI chỉ là người hỗ trợ viết. Bạn là người quyết định đăng.
- Không đưa mật khẩu, số thẻ, địa chỉ nhà, thông tin khách hàng hoặc tin nhắn riêng tư vào chat.
- Không dùng bài AI viết để bịa review, giảm giá, kết quả sức khỏe/tài chính hoặc thông tin chưa kiểm chứng.
- Nếu không chắc, hỏi người lớn/chủ thương hiệu trước khi đăng.
