---
name: post-performance-audit
description: Xếp hạng các bài Facebook đã đăng theo mức vượt baseline và tỷ lệ chia sẻ trên reach; tìm outlier có thể hành động. Dùng khi có export Insights/CSV hoặc bảng số liệu bài viết.
---

# Post performance audit

Dùng median của nhóm so sánh đồng nhất (cùng khoảng thời gian, format và mục tiêu) thay vì tổng trung bình dễ bị outlier chi phối. Tính `share rate = shares / reach`; chỉ tính khi reach > 0. Báo rõ missing data, organic/paid lẫn nhau và mẫu quá nhỏ.

Xếp hạng theo hai cột: `vượt median` và `share rate`; không gộp thành một điểm nếu người dùng không xác nhận trọng số. Trả bảng có post, reach, shares, share rate, baseline, lift và nhãn outlier. Kết luận 3 pattern đáng kiểm chứng, không kết luận nhân quả chỉ từ tương quan.
