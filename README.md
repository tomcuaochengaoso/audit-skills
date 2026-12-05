# Facebook Content Skills

18 reusable skills tiếng Việt để viết, duyệt, vận hành và phân tích nội dung Facebook/social. Mỗi thư mục trong `skills/` là một skill độc lập, có `SKILL.md` làm hướng dẫn chính.

Mới dùng lần đầu? Đọc [hướng dẫn 15 phút](docs/huong-dan-15-phut.md) kèm prompt mẫu.

Sau khi cài, chỉ cần nói tự nhiên. Skill phù hợp tự kích hoạt, ví dụ:

```text
Use $brand-voice-check to compare this caption with tone-of-voice.md.
Use $facebook-humanizer in audit mode for this post.
Use $post-performance-audit to rank posts in insights.csv by lift and share rate.
```

## Cài đặt

### Claude.ai hoặc Claude Desktop

1. Push repository này lên GitHub.
2. Trong **Skills**, chọn **Add from GitHub**.
3. Dán `<github-user>/<repository>`.
4. Bắt đầu một cuộc trò chuyện mới.

### Claude Code

Sau khi push repo lên GitHub, chạy trong Claude Code:

```text
/plugin marketplace add <github-user>/<repository>
/plugin install facebook-content-skills@facebook-content-skills
```

Hoặc cài từ bản clone cục bộ:

```text
/plugin marketplace add .
/plugin install facebook-content-skills@facebook-content-skills
```

### Bất kỳ agent nào đọc SKILL.md

Clone repo, sau đó copy nguyên thư mục `skills/<skill-name>/` vào thư mục skills của agent. Cài toàn bộ cho Claude Code bằng PowerShell:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME\.claude\skills"
Copy-Item '.\skills\*' "$HOME\.claude\skills" -Recurse
```

Hoặc chỉ cài một skill:

```powershell
Copy-Item '.\skills\brand-voice-check' "$HOME\.claude\skills\brand-voice-check" -Recurse
```

## Skill có sẵn

| Nhóm | Skills |
| --- | --- |
| Viết và duyệt copy | `brand-voice-check`, `facebook-humanizer`, `hook-rewriter`, `facebook-caption-preview`, `tone-risk-check`, `ab-variant-generator`, `facebook-compliance-check` |
| Vận hành nội dung | `community-replies`, `content-calendar-planner`, `content-pillar-mapper`, `social-asset-checker` |
| Phân tích | `post-performance-audit`, `content-autopsy`, `social-content-audit`, `competitor-benchmark`, `social-engagement-roi`, `weekly-social-report`, `winning-patterns` |

## Đầu vào nên chuẩn bị

- `tone-of-voice.md`: tính cách thương hiệu, từ nên/không nên dùng, 5–10 bài mẫu.
- Brand kit: logo, màu, font và quy tắc dùng ảnh/video.
- Export Facebook Insights/CSV: ngày đăng, format, reach, reactions, comments, shares, clicks, spend và doanh thu/lead nếu có.
- Content pillars, mục tiêu và tỷ trọng mục tiêu theo tháng.

Các skill không tự bịa dữ liệu thương hiệu, performance hay claim. Cung cấp những file trên để kết quả có thể hành động được.

## Cấu trúc repository

```text
.
├── README.md
└── skills/
    ├── brand-voice-check/
    │   └── SKILL.md
    ├── facebook-humanizer/
    │   └── SKILL.md
    └── ...
```

Thư mục `agents/` nằm trong một số skill chỉ cung cấp metadata cho Codex; Claude Code có thể bỏ qua nó.
