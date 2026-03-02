# /thongphan-post — CORE ENGINE v22.0

> ✍️ Nhà máy sản xuất content theo tiêu chuẩn Thông Phan.
> Voice DNA + Anti-AI + QA System.

## Tổng quan

Đây là **CORE ENGINE** viết bài của Thông Phan — hệ thống sản xuất content chuyên nghiệp bao gồm:

- **Voice DNA**: Giọng văn độc quyền, không thể copy
- **Anti-AI Detection**: Kỹ thuật viết thoát khỏi pattern AI
- **Word Compression**: Nén từ ngữ, mỗi chữ đều gánh nghĩa
- **QA System**: Hệ thống kiểm tra chất lượng bài viết 200 điểm
- **12 Nguyên Tắc Vàng**: Domain skill + tri thức ẩn + quan hệ với reader

## 6 Dạng Bài (structures/)

| Dạng | File | Độ dài | Mục đích |
|------|------|--------|----------|
| **PASTOR** | [pastor.md](structures/pastor.md) | 1500-2000 từ | Khái niệm + framework + chuyển đổi |
| **LIST** | [list.md](structures/list.md) | 800-1200 từ | Danh sách thực tế, dễ save/share |
| **HOT-TAKE** | [hot-take.md](structures/hot-take.md) | 500-800 từ | Góc nhìn ngược, gây tranh luận |
| **MICRO** | [micro.md](structures/micro.md) | 300-500 từ | Khoảnh khắc, insight nhanh |
| **SALE** | [sale.md](structures/sale.md) | 1500-3000 từ | Bán hàng / kêu gọi hành động |
| **DONT** | [dont.md](structures/dont.md) | 400-500 từ | 1 điều nên tránh mỗi ngày |

## Content Calendar — 3 bài/ngày

```
Bài 1 (CỐ ĐỊNH): PASTOR — bài nặng, ngày nào cũng có
Bài 2: MICRO / HOT-TAKE / LIST — đan xen
Bài 3: MICRO / HOT-TAKE / LIST — đan xen (khác dạng bài 2)
```

## Cách sử dụng

### Với AI Agent (OpenClaw / Gemini / Claude)

1. Copy thư mục này vào skills directory của agent
2. Gọi lệnh:
```
/thongphan-post [topic]                     → hỏi chọn dạng
/thongphan-post [topic] --structure pastor  → PASTOR
/thongphan-post [topic] --structure micro   → MICRO
/thongphan-post [topic] --structure list    → LIST
/thongphan-post [topic] --structure hot-take → HOT-TAKE
/thongphan-post [topic] --structure sale    → SALE
/thongphan-post [topic] --structure dont    → DONT
```

### Quy trình viết bài

```
1. Đọc CORE ENGINE (SKILL.md) → nắm Voice DNA + Rules + QA
2. Đọc structure file tương ứng → nắm cấu trúc bài
3. Viết bài
4. DỪNG — chạy MECHANICAL SCAN (QA Phase)
5. Sửa nếu fail → scan lại
6. Chấm điểm → ship
```

## Cài đặt

```bash
git clone https://github.com/thongphan23/thongphan-post.git

# Copy vào skills directory (tuỳ hệ thống)
cp -r thongphan-post ~/.openclaw/skills/social/thongphan-post
```

## Cấu trúc thư mục

```
thongphan-post/
├── README.md           ← Bạn đang đọc file này
├── SKILL.md            ← CORE ENGINE v22.0 (Voice DNA, QA, Rules)
└── structures/
    ├── pastor.md       ← Bài PASTOR (nặng nhất)
    ├── list.md         ← Bài LIST
    ├── hot-take.md     ← Bài HOT-TAKE
    ├── micro.md        ← Bài MICRO (#learnrandom)
    ├── sale.md         ← Bài SALE
    └── dont.md         ← Bài DONT (#dont)
```

## License

Proprietary — Thông Phan. Được chia sẻ cho mục đích nghiên cứu và học hỏi.
