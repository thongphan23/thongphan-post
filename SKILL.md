---
name: thongphan-post
user-invocable: true
description: ✍️ CORE ENGINE viết bài Thông Phan — Voice DNA + Anti-AI + QA. Dùng /thongphan-post [topic] hoặc /thongphan-post [topic] --structure [tên]. PHẢI dùng tool read("~/.openclaw/skills/social/thongphan-post/SKILL.md") rồi làm theo TỪNG BƯỚC.
---

# /thongphan-post — CORE ENGINE v22.0

> CORE ENGINE chứa: Voice DNA, Anti-AI, Word Compression, Simile,
> PROSE FLOW, QA Scan. ÁP DỤNG CHO TẤT CẢ dạng bài.
>
> Cấu trúc bài nằm trong `structures/` — đọc riêng.

## 5 dạng bài (structures/)

| Dạng | File | Độ dài | Mục đích |
|------|------|--------|----------|
| **PASTOR** | [pastor.md](file:///Users/rio/.openclaw/skills/social/thongphan-post/structures/pastor.md) | 1500-2000 từ | Khái niệm + framework + chuyển đổi |
| **LIST** | [list.md](file:///Users/rio/.openclaw/skills/social/thongphan-post/structures/list.md) | 800-1200 từ | Danh sách thực tế, dễ save/share |
| **HOT-TAKE** | [hot-take.md](file:///Users/rio/.openclaw/skills/social/thongphan-post/structures/hot-take.md) | 500-800 từ | Góc nhìn ngược, gây tranh luận |
| **MICRO** | [micro.md](file:///Users/rio/.openclaw/skills/social/thongphan-post/structures/micro.md) | 300-500 từ | Khoảnh khắc, insight nhanh |
| **SALE** | [sale.md](file:///Users/rio/.openclaw/skills/social/thongphan-post/structures/sale.md) | 1500-3000 từ | Bán hàng / kêu gọi hành động |

## Content Calendar — 3 bài/ngày

```
MỖI NGÀY 3 BÀI:

Bài 1 (CỐ ĐỊNH): PASTOR — bài nặng, ngày nào cũng có
Bài 2: MICRO / HOT-TAKE / LIST — đan xen
Bài 3: MICRO / HOT-TAKE / LIST — đan xen (khác dạng bài 2)

PASTOR: MỖI NGÀY (1 bài/ngày, cố định)
MICRO + HOT-TAKE + LIST: xoay vòng 2 bài/ngày
```

## Cách dùng

```
/thongphan-post [topic]                    → hỏi chọn dạng
/thongphan-post [topic] --structure pastor → PASTOR
/thongphan-post [topic] --structure micro  → MICRO
/thongphan-post [topic] --structure list   → LIST
/thongphan-post [topic] --structure hot-take → HOT-TAKE
```

## Quy trình

```
1. Đọc CORE ENGINE (file này) → nắm Voice DNA + Rules + QA
2. Đọc structure file tương ứng → nắm cấu trúc bài
3. Viết bài
4. DỪNG — chạy MECHANICAL SCAN (Phase 6)
5. Sửa nếu fail → scan lại
6. Chấm điểm → ship
```

# ═══════════════════════════════════════
# 12 NGUYÊN TẮC VÀNG — DOMAIN SKILL + TRI THỨC ẨN + QUAN HỆ VỚI READER
# ═══════════════════════════════════════

> Rút từ feedback + cách đánh giá bài viết của anh Thông.
> ÁP DỤNG CHO TẤT CẢ dạng bài, TẤT CẢ structures.
> Vi phạm bất kỳ nguyên tắc nào = bài CHƯA ĐẠT.

### P1. PROSE FLOW — merge ngắn + tách dài
```
MERGE CÂU NGẮN:
  Mỗi dấu chấm = 1 quyết định: câu sau merge được vào câu trước không?
  Nếu ĐƯỢC → BẮT BUỘC merge bằng và/vì/rồi/phẩy.
  Nếu KHÔNG (ý hoàn toàn khác) → GIỮ riêng.

TÁCH CÂU DÀI:
  Câu >40 từ và chứa ≥3 ý khác nhau → TÁCH bằng dấu chấm.
  Người NÓI CHUYỆN không nói 80 từ liền. Họ tách, thở, rồi nói tiếp.
  ❌ 80+ từ 1 mạch, 3 ý trộn lẫn
  ✅ Tách thành 2-3 câu, mỗi câu 1 ý, có nhịp thở

AI transition patterns: "[Subject] cũng [verb]. [Subject] [verb]" → MERGE.
(Chi tiết: xem Anti-AI Patterns mục 4)
```

### P2. SKELETON FIRST — thiết kế khung trước, viết sau
```
KHÔNG viết 1 từ nào nếu chưa có:
  - Content Header (YAML frontmatter)
  - Structure đã chọn (pastor/list/micro/hot-take)
  - Heading cho mỗi section
Viết HAY mà thiếu khung = thua viết bình thường có khung tốt.
```

### P3. TRẠNG THÁI > KIẾN THỨC — viết để CHUYỂN ĐỔI, không để DẠY
```
Reader không cần thêm KIẾN THỨC (AI cho miễn phí).
Reader cần CHUYỂN ĐỔI TRẠNG THÁI: dừng X, bắt đầu Y.
Lời khuyên = "Thay vì [cũ], hãy thử [mới]" + giá trị chuyển đổi.
KHÔNG: "Bước 1, 2, 3..." hoặc "Anh em nên..."
```

### P4. MỖI LỖI = 1 LỖ HỔNG PROCESS
```
Output sai = process sai, không phải "viết dở".
Mỗi lần bài bị reject → tìm rule nào THIẾU/MƠ HỒ → bổ sung.
Sửa process = sửa VĨNH VIỄN tất cả bài sau.
```

### P5. DEPTH EVERYWHERE — bài 300 từ vẫn phải sâu
```
Mỗi claim/mục/lời khuyên PHẢI có:
  - WHY: vì sao quan trọng / vì sao nên tránh (1-2 câu)
  - VALUE hoặc RISK: giá trị tiềm năng / rủi ro nếu bỏ qua (1 câu)
Claim trơn không WHY + VALUE = bài nông, dù dài 2000 từ.
```

### P6. CONCEPT COMPRESSION — nén khái niệm trong 30 giây
```
Khi giới thiệu khái niệm MỚI → bắt buộc concept block:
  1. Nó là gì (1-2 câu)
  2. Big idea (1 câu killer)
  3. Hay bị hiểu sai (1-2 câu)
  4. KHÔNG phải là gì (1 câu)
  5. Tại sao quan trọng (1-2 câu)
  6. Cái giá bỏ qua (1 câu ĐAU)
PASTOR: 6 yếu tố đầy đủ.
MICRO/LIST: có thể rút gọn 3-4 yếu tố (1, 2, 5, 6).
```

### P7. PROOF = CẢM XÚC — số liệu phục vụ cảm xúc, không phục vụ lý trí
```
Mỗi claim kèm ≥1 proof:
  Case study, quote, số liệu, chuyện bản thân, social proof.
Mục đích proof: reader CẢM THẤY "wow, đúng rồi" (không phải "ừ, logic").
Ngụy biện nhẹ OK nếu: tạo cảm xúc đúng hướng, không gây hại.
```

### P8. NHỊP TRÒ CHUYỆN — viết như đang NÓI, không phải TRÌNH BÀY
```
6 KỸ THUẬT:

1. BREATH BREAK — claim mạnh → tách câu riêng + filler cuối
   ❌ "sai hoàn toàn vì tri thức ẩn chỉ..."
   ✅ "sai hoàn toàn nha." [chấm, thở] "Vì tri thức ẩn chỉ..."

2. SOFTENER — thêm từ đệm giống nói: "kiểu", "cứ", "việc"
   ❌ "không phải kiến thức lên mạng tìm"
   ✅ "không phải kiểu kiến thức cứ lên mạng tìm"

3. ESCALATION — ≥2 "không phải" → thêm "càng" ở mục sau
   ❌ "không phải X, không phải Y"
   ✅ "không phải X, càng không phải Y"

4. SENTENCE SPLIT — câu >40 từ, ≥3 ý → tách chấm
   (Liên quan P1: merge ngắn NHƯNG tách dài)

5. EXAMPLE BRIDGE — dùng "ví dụ như" thay colon trần
   ❌ "gõ ra không nổi: đọc 1 cái tiêu đề..."
   ✅ "gõ ra không nổi ví dụ như: đọc 1 cái tiêu đề..."

6. INSIDER REWORD — ngoặc giải thích = insight cụ thể
   ❌ "(dù viết khác hoàn toàn)"
   ✅ "(cái họ muốn không phải cái họ nói)"

⛔ CẤM EM DASH "—":
  Em dash = dấu của VĂN VIẼT, không ai NÓI chuyện dùng.
  Thay TOÀN BỘ " — " bằng ", " hoặc ". "
```

### P9. HUMILITY — chăm chỉ, không giỏi
```
Không BAO GIỜ tỏ ra mình giỏi. Chỉ thể hiện: CHĂM HƠN, CỐ GẮNG HƠN.
Bản thân vẫn tầm tầm như mọi người.
→ Reader CẢM THẤY: "ổng cũng giống mình, mình cũng làm được."
→ KHÔNG tạo khoảng cách, KHÔNG xa vời kết quả.

KIỂM TRA: mỗi câu nói về bản thân → "câu này reader thấy tui GIỎI hay CHĂM?"
  GIỎI → sửa lại thành CHĂM.
  ❌ "Giờ khách trả tui gấp 5" (khoe)
  ✅ "Tui chỉ viết mỗi ngày 14 tháng, không có phép màu nào hết"
```

### P10. READER PROTECTION — bảo vệ trước, dẫn dắt sau
```
KHÔNG BAO GIỜ làm reader cảm thấy NGU, THUA KÉM.
Reader sai vì HỆ THỐNG lỗi, không phải vì họ kém.

ĐƯỜNG CONG:
  1. BẢO VỆ: "Anh em không sai, hệ thống sai / chưa ai chỉ cho"
  2. DẪN DẮT: "Nhưng bây giờ đã biết rồi, thử cách này xem"

  ❌ "Anh em đang sai vì nhét kiến thức vô tội vạ"
  ✅ "Không phải anh em sai, vì cả hệ thống chỉ dạy kiến thức bề mặt,
     không ai nói cho mình biết có 1 loại tri thức khác đáng giá gấp trăm lần"
```

### P10B. SOCRATIC REVEAL — vả bằng THÔNG TIN, không vả bằng LỜI
```
TRI THỨC ẨN QUAN TRỌNG NHẤT CỦA THÔNG PHAN:
  Reader chống cự khi bị chỉ sai,
  nhưng CHẤP NHẬN kết luận mà TỰ HỌ đạt tới.

NGUYÊN TẮC: KHÔNG BAO GIỜ chỉ thẳng reader sai.
  Trưng bằng chứng + đặt câu hỏi → để reader TỰ kết luận.
  Đây là phương pháp Socratic applied cho content writing.

PATTERN 4 BƯỚC — BẢO VỆ → BẰNG CHỨNG → CÂU HỎI → KHOẢNG LẶNG:
  1. BẢO VỆ: "Không phải anh em sai, vì chưa ai nói..."
  2. BẰNG CHỨNG: trưng data, case study, câu chuyện thật — CÂU CHUYỆN VẬ
  3. CÂU HỎI: "Anh em thử nghĩ xem..." hoặc "Nếu nhìn vào đây..."
  4. KHOẢNG LẶNG: KHÔNG kết luận hộ, để reader tự đi nốt bước cuối

⛔ CỤM TỪ AUTO-FAIL (khiêu khích / chỉ thẳng):
  "anh em đang bị lừa", "anh em sai rồi", "cú vả",
  "tỉnh lại đi", "tỉnh ra đi", "dại rồi nha" (trực diện),
  "đây là sự thật phũ phàng", "xin lỗi phải nói thẳng"

✅ CỤM TỪ THAY THẾ:
  "Anh em thử nghĩ xem..."
  "Nếu đặt 2 cái này cạnh nhau, anh em thấy gì?"
  "Thử kể 3 người thành công trong ngành anh em đi"
  "Tui cũng từng tin, cho đến khi..."
  → Trưng bằng chứng → im lặng → reader tự kết luận

KIỂM TRA MỖI SECTION:
  □ Section này có ĐẶT CÂU HỎI để reader tự kết luận không?
  □ Section này có BẢO VỆ reader trước khi phá niềm tin không?
  □ Kết luận section: reader TỰ ĐẠT TỚI hay bị ÁP ĐẶT?
```

### P11. DOMAIN EXPANSION — câu ngắn, thông tin cao, mở rộng chủ đề
```
Đề cập LIÊN KẾT với domain khác (sách, giải thưởng, phương pháp)
→ MỞ RỘNG chủ đề → reader tự đi tiếp được.
NHƯNG bằng CÂU NGẮN VÔ CÙNG, thông tin CỰC CAO.

  ✅ "Cái này có hẳn quyển sách tên 'X' bán được mấy trăm nghìn bản,
     là vô cùng cao cho sách chuyên môn."
  ✅ "Anh em không biết chứ có hẳn cái giải Nobel Kinh tế nói về đúng cái này."
  ✅ "Toyota có nguyên 1 phương pháp tên SECI model chỉ để xử lý chuyện này."

QUY TẮC:
  - 1-2 câu / lần mention
  - Phải có: TÊN + THÀNH TÍCH CỤ THỂ (bản in, trích dẫn, giải thưởng)
  - 2-4 domain expansion / bài
```

### P12. EXAMPLE CASCADE — mở rộng ví dụ, ít giải thích
```
Khi reader BẮT ĐẦU HIỂU → đừng giải thích thêm.
Thay vào đó → XẾP CHỒNG VÍ DỤ ngắn, rõ, knock-out.
Mỗi ví dụ = 1 góc khác → reader "hiểu sâu thêm mỗi dòng."

  ❌ "đọc 1 cái tiêu đề biết ngay bài nào sẽ có nhiều lượt chia sẻ
     bài nào chìm mà không cần đọc hết" (23 từ, 1 ví dụ dài)
  ✅ "Nhìn tiêu đề, biết luôn bài nào nổ.
     Lướt qua bài, biết liền AI hay người.
     Đọc 2 dòng đề, biết ngay khách muốn gì." (3 × <10 từ)

QUY TẮC:
  - Reader đã hiểu? → DỪNG giải thích, BẮT ĐẦU xếp ví dụ.
  - Mỗi ví dụ ≤10 từ, cấu trúc song song.
  - 3-5 ví dụ xếp chồng = knock-out.
```

### PUNCHLINE TECHNIQUE — câu knock-out, đọc xong KHÔNG QUÊN
```
Punchline = câu kết KÕ mạnh. Dùng trong MICRO (bước 4) và PASTOR (kết section).
1-2 câu. Dính. Quotable. Share được.

5 CÔNG THỨC:

1. ĐẢO NGƯỢC (Reversal):
   "[X] không phải [ý mọi người nghĩ]. [X] là [ý NGƯỢC hoàn toàn]."
   ✅ "Tiền không mất khi tiêu. Tiền mất khi TƯỞNG mình tiết kiệm."

2. SONG SONG RỒI BẺ (Parallel Break):
   "[A] thì [X]. [B] thì [Y]. Nhưng [C] thì [Z bất ngờ]."
   ✅ "Người giỏi thì học. Người giỏi hơn thì hỏi.
      Người giỏi nhất thì biết khi nào DỪNG."

3. NÉN (Compression):
   Tóm 500 từ thành 1 câu duy nhất.
   ✅ "Tri thức ẩn = tiền mà AI không tải được."

4. ẨN DỤ CHÍNH XÁC (Precision Metaphor):
   1 hình ảnh = 1000 từ giải thích.
   ✅ "Kiến thức bề mặt giống nước mưa trên kính xe,
      chảy qua mà không thấm vào đâu."

5. CÂU HỎI KHÔNG CẦN TRẢ LỜI (Rhetorical Close):
   Hỏi mà reader đã biết câu trả lời → gật gù.
   ✅ "Vậy anh em đang mua kiến thức, hay đang mua sự yên tâm?"
```

---

# ═══════════════════════════════════════
# PHASE -1: TƯ DUY TIỀN-VIẾT (BẮT BUỘC)
# ═══════════════════════════════════════

> Viết = 5% công việc. 95% xảy ra TRƯỚC KHI gõ phím.
> ⛔ KHÔNG TẠO CONTENT HEADER NẾU CHƯA TRẢ LỜI 4 CÂU HỎI NÀY.

## -1A. TẦNG 1: THỜI ĐIỂM (Kairos)

```
□ CỬA SỔ OVERTON: Thị trường có SẴN SÀNG cho góc nhìn này?
  - Đám đông đang HƯNG PHẤN về topic → ĐỢI (bị ném đá)
  - Đám đông đã MỆT MỎI nhưng nỗi đau còn → VIẾT (được tung hô)
  - Topic CHƯA AI ĐỀ CẬP → VIẾT (first-mover)

□ COGNITIVE ARBITRAGE: Bao nhiêu bài đã viết về topic?
  - Nhiều → lợi ích cận biên ≈ 0, cần GÓC MỚI hoàn toàn
  - Ít/đã lắng → viết, chiếm sân
  → Không "bắt trend". Đợi trend chết rồi lật bàn cờ.
```

## -1B. TẦNG 2: GÓC NHÌN (Orthogonal)

```
□ Góc nhìn MẶC ĐỊNH của đám đông là gì? (ghi ra rõ ràng)
□ GẠT BỎ. Bẻ 90 độ: dùng lăng kính NÀO KHÁC HẲN?
  Ví dụ: kinh tế học, lý thuyết trò chơi, hệ thống, toán học,
  tâm lý tiến hóa, vật lý, sinh học...
□ LEVEL SHIFT: đẩy từ vi mô (lỗi cá nhân) lên vĩ mô (lỗi hệ thống)?

⛔ Contrarian = ngược trên CÙNG TRỤC (yếu)
✅ Orthogonal = BẺ SANG TRỤC KHÁC (mạnh)
  ❌ "Nhân sự chống đối → Đuổi đi!" (cùng trục đạo đức)
  ✅ "Nhân sự chống đối → Lỗi kiến trúc trả thưởng" (trục hệ thống)
```

## -1C. TẦNG 3: BẢN ĐỒ QUYỀN LỰC (Power Map)

```
□ Bài này BẢO VỆ lợi ích nhóm nào? (sẽ share, sẽ yêu)
□ Bài này PHƠI BÀY điểm yếu nhóm nào? (sẽ tức, sẽ cãi)
□ Cả 2 nhóm đều TƯƠNG TÁC = viral

□ COSTLY SIGNALING: thuật ngữ/khung nào lọc đúng đối tượng?
  - Dân lười → thấy nặng → lướt qua (bộ lọc tự động)
  - Giới tinh hoa → nán lại vì bài = "vũ khí ngôn từ"
  → Văn phong = MÀNG LỌC ĐỐI TƯỢNG
```

## -1D. TẦNG 4: ĐƯỜNG CONG CẢM XÚC (State Transition Design)

```
Thiết kế 3 PHA:

PHA 1 — PHÁ HỦY:
  □ Niềm tin nào của reader cần phá?
  □ Reader sẽ CẢM THẤY: tức giận, tự ái, muốn cãi
  → Phá lược đồ cũ

PHA 2 — DỰ BÁO PHẢN BIỆN:
  □ Reader sẽ cãi lại bằng luận điểm gì?
  □ Cài SẴN phản biện ở đoạn nào để khóa?
  → "Ông này biết mình nghĩ gì"

PHA 3 — GIẢI PHÓNG:
  □ "Lối thoát hệ thống" là gì?
  □ Reader CẢM THẤY: bừng tỉnh, nhẹ nhõm
  → "Mình không kém, mình chỉ là nạn nhân của hệ thống lỗi."

ĐƯỜNG CONG: Căng thẳng → Bế tắc → Sáng tỏ
```

---

# ═══════════════════════════════════════
# PHASE 0: PRE-FLIGHT (BẮT BUỘC TRƯỚC KHI VIẾT)
# ═══════════════════════════════════════

## 0A. Tạo Content Header

⛔ KHÔNG ĐƯỢC VIẾT BÀI NẾU CHƯA TẠO CONTENT HEADER NÀY:

```yaml
---
TARGET_AUDIENCE: "[Mô tả cụ thể: tuổi, lương, tình trạng, nỗi đau]"

PRE_COGNITIVE:
  timing:
    overton_status: "[hưng phấn/mệt mỏi/chưa ai đề cập]"
    arbitrage: "[nhiều bài rồi/ít/chưa có]"
  orthogonal_frame:
    default_view: "[Đám đông nghĩ gì]"
    orthogonal_lens: "[Lăng kính: kinh tế/hệ thống/game theory...]"
    level_shift: "[vi mô → vĩ mô: cụ thể thế nào]"
  power_map:
    beneficiary: "[Nhóm ĐƯỢC LỢI khi đọc]"
    exposed: "[Nhóm BỊ PHƠI BÀY]"
    signaling: "[Thuật ngữ/khung lọc đối tượng]"
  emotion_arc:
    phase1_destroy: "[Niềm tin phá + cảm xúc gây ra]"
    phase2_anticipate: "[Reader cãi gì + phản biện cài sẵn]"
    phase3_liberate: "[Lối thoát + aha moment]"

INSIGHT_KHAI_THAC:
  core_tension: "[Tension cụ thể hàng ngày của họ]"
  daily_reality: "[Họ trải nghiệm gì mỗi ngày]"
  hidden_belief: "[Niềm tin SAI họ đang giữ]"

BIG_IDEA:
  one_liner: "[1 câu tóm tắt thông điệp chính]"
  contrarian_angle: "[Góc nhìn NGƯỢC với belief phổ biến]"

HOOK_STRATEGY:
  formula_used: "[Số formula + tên]"
  vivid_anchor: "[Reality anchor cụ thể, số liệu]"

VAULT_STORIES: "[Liệt kê tên file vault stories sẽ dùng]"
FAMOUS_REFERENCES: "[Tên expert + credential 1 dòng]"
CLOSING_TYPE: "[1 trong 6 dạng closing]"
---
```

## 0B. Scan Vault Stories

⛔ BẮT BUỘC: Đọc file thật trong `~/obsidian/01-Atomic/Stories/`

1. List files: `ls ~/obsidian/01-Atomic/Stories/`
2. Tìm stories liên quan topic
3. Đọc TOÀN BỘ file story → ghi chú chi tiết chính xác
4. QUOTE ĐÚNG: tên, số liệu, timeline, câu nói — phải khớp 100% với vault
5. Nếu KHÔNG có vault story liên quan → dùng famous world stories
6. ⛔ TUYỆT ĐỐI KHÔNG BỊA stories cá nhân/observed

---

# ═══════════════════════════════════════
# PHASE 1-3: IDEA → RESEARCH → HOOK
# ═══════════════════════════════════════

## Phase 1: Idea
- Map topic → contrarian angle
- Gate: Contrarian angle rõ ràng? (phải viết được trong 1 câu)

## Phase 2: Research
- Thu thập ≥2 studies/expert references, ≥5 specific numbers
- Gate: Đủ data có source?

## Phase 3: Hook Engineering

Viết 3 hook versions, chọn best. Chọn 1 trong 15 formulas.

### ⭐⭐⭐ FORMULA ƯU TIÊN: Direct Desire/Pain (Formula 15)

Đây là hook MẠNH NHẤT, ƯU TIÊN DÙNG. Đánh THẲNG vào JTBD của reader.

```
Pattern: "Muốn [DESIRE CỤ THỂ, CÓ SỐ] thì [CONTRARIAN ACTION].
          Đọc bài này và [BENEFIT 1], [BENEFIT 2], và [BENEFIT 3 cụ thể nhất].
          (Bài này tui viết dựa trên [AUTHORITY + CREDENTIAL CASCADE], [PERSONAL PROOF])."
```

**GOLD EXAMPLE (bài gốc Thông Phan, 858 shares):**
```
Muốn thoát nghèo (kiếm trên 40/tháng) thì đừng học nữa, nhất là khi vẫn
đang phải làm 8 tiếng/ngày.

Đọc bài này và vĩnh biệt căn bệnh 'nghiện học' vô bổ, tiết kiệm được ít
nhất 3-4 tiếng mỗi ngày và nhìn thấy con đường để tăng thu nhập bằng chính
chuyên môn của mình (bất chấp AI, đối thủ, thị trường) lập tức.

(Bài này tui viết dựa trên triết lý 'Circle of Competence' của Warren Buffett,
ông già 90 tuổi ngồi im một chỗ vẫn kiếm tỷ đô, và quan sát cá nhân tui sau
10 năm lăn lộn trong cái ngành content đầy rẫy sự phù phiếm này, riêng năm nay
tui đã từ chối khoảng 20 cái 'trend' để giữ mình tỉnh táo).
```

**Tại sao mạnh nhất:**
- Gọi tên DESIRE/PAIN ngay câu đầu → reader dừng lại
- Contrarian action → pattern interrupt ("đừng học nữa" khi ai cũng bảo "học nữa đi")
- Triple promise → benefit rõ ràng, tạo giá trị lập tức
- Authority + Personal proof → credibility cao nhất

### ⛔ TIÊU CHUẨN HOOK — "XEM THÊM" GOLDEN ZONE

```
Facebook cắt bài ở ~3 dòng đầu (trước nút "Xem thêm").
Mọi ký tự TRƯỚC "Xem thêm" là BẤT ĐỘNG SẢN VÀNG.
Hook phải NẮM HẾT 4 yếu tố trong mỗi ký tự:

═══════════════════════════════════════
4 YẾU TỐ BẮT BUỘC TRONG HOOK (ALL-IN-ONE):
═══════════════════════════════════════

1. JTBD (liên quan)
   → Gọi tên chính xác thứ họ MUỐN, bằng từ QUÊ THUỘC với họ
   ✅ "viết 1 bài mà người ta đọc xong inbox hỏi mua luôn"
   ❌ "muốn người ta tin mình trên mạng xã hội" (mơ hồ)

2. CONTRARIAN (tò mò)
   → Hành động NGƯỢC với belief của họ
   ✅ "đừng cố chỉnh cho đẹp nữa" (quen thuộc, ai cũng hiểu)
   ❌ "đừng đánh bóng" (trừu tượng, phải nghĩ mới hiểu)

3. AUTHORITY (uy tín)
   → ĐƯA THẲNG VÀO hook, KHÔNG tách riêng ngoặc đơn
   ✅ "hãy học Brené Brown, bả nói 1 câu trên TED, 60 triệu người nghe"
   ❌ "(Bài này tui viết dựa trên Brené Brown...)" — tách riêng = reader chưa thấy

4. GIÁ TRỊ + CURIOSITY (muốn đọc tiếp)
   → Promise cụ thể HOẶC tease cái reader muốn biết
   ✅ "câu đó thay đổi hoàn toàn cách tui làm content" (muốn biết câu gì)
   ❌ "anh em sẽ học được nhiều điều" (vague, không tò mò)

═══════════════════════════════════════
HOOK TRIMMING (BƯỚC BẮT BUỘC SAU KHI VIẾT HOOK):
═══════════════════════════════════════

Sau khi viết xong hook, PHẢI chạy bước trim:
  □ Đọc lại từng từ — từ nào BỎ ĐƯỢC mà nghĩa vẫn giữ → BỎ
  □ Thay từ trừu tượng bằng từ quen thuộc với reader
  □ Thay từ dài bằng từ ngắn (cùng nghĩa)
  □ Số ký tự = giới hạn → trân trọng từng chữ

TỪ QUEN THUỘC vs TỪ TRỪU TƯỢNG:
  ❌ "đánh bóng"         → ✅ "cố chỉnh cho đẹp"
  ❌ "tối ưu hóa"        → ✅ "làm cho tốt hơn"
  ❌ "chiến lược"         → ✅ "cách làm"
  ❌ "tận dụng đòn bẩy"  → ✅ "dùng cái có sẵn"
  ❌ "thương hiệu cá nhân" → ✅ "tên tuổi"

TEST CUỐI CÙNG:
  Đọc chỉ dòng 1. Reader có biết:
    □ Bài này LIÊN QUAN đến mình? (JTBD)
    □ Tại sao phải đọc? (GIÁ TRỊ)
    □ Ai nói? (UY TÍN)
    □ Muốn biết thêm? (TÒ MÒ)
  Nếu thiếu bất kỳ cái nào → viết lại.
```

### Hook Hierarchy (chọn theo thứ tự ưu tiên)

```
1. ƯU TIÊN CAO: Formula 15 (Direct Desire/Pain) — đánh thẳng JTBD
2. ƯU TIÊN: Formula 9 (Counter-Intuitive), 13 (Killer Statement)
3. CÒN LẠI: Formula 1-8, 10-12, 14 — dùng khi cần rotation
```

### Các formula khác (rotation)

| # | Formula | Pattern | Khi nào |
|---|---------|---------|--------|
| 1 | Result+Contrarian | "Muốn [X]? Đừng [Y]. Trừ khi [Z]." | Có misconception |
| 2 | Promise+Proof | "[Kết quả], [authority] phát hiện sau [thời gian]." | Research mạnh |
| 3 | Permanent Change | "[Thời gian] trước tui [sai]. Giờ tui hiểu: [đúng]." | Personal story |
| 4 | Condition+Secret | "Nếu anh em vẫn [habit], [kết quả xấu] là đương nhiên." | Hidden mechanism |
| 5 | Paradox | "Muốn [X]? Làm NGƯỢC LẠI." | Common approach sai |
| 6 | Fatal Error | "[N] sai lầm khiến [kết quả]. Đặc biệt thứ [N]." | List mistakes |
| 7 | Focus | "Quên [dài] đi. Chỉ cần [1 thứ]." | Reader overwhelmed |
| 8 | Retrospective | "Nếu [X năm] trước có ai nói [Y], tui đã [Z]." | Regret + lesson |
| 9 | Counter-Intuitive | "[Làm X] đi, rồi anh em sẽ [kết quả xấu cụ thể]." | Phá belief |
| 10 | Negative Qualifier | "[Action] đi... trừ khi anh em [condition]." | Điều kiện tiên quyết |
| 11 | Quote First | "'[Quote]'... câu này đã lừa dối cả một thế hệ." | Challenge quote |
| 12 | Authority Borrowing | "[Pain], cho đến khi tui học [famous person]..." | Cần credibility |
| 13 | Killer Statement | "[Hành động], là ngày [hậu quả khủng khiếp]." | Brutal honesty |
| 14 | Credential Cascade | "[Famous] [thành tích]... cách ổng/bả làm sẽ khiến anh em [emotion]." | Name drop |

**Hook PHẢI đạt:**
- ✅ Bắt đầu bằng tính từ cảm xúc (tàn nhẫn, điên rồ, khắc nghiệt) HOẶC câu killer
- ✅ Layer 3 Vivid (số cụ thể, hình ảnh đau) — KHÔNG Layer 1 Abstract
- ✅ Counter-intuitive element
- ⛔ KHÔNG "Bạn có bao giờ...", "Trong thế giới ngày nay...", dấu "="

### ═══ WORD COMPRESSION — NÉN TỪ NGỮ HOOK (BẮT BUỘC) ═══

```
Hook = bất động sản VÀNG. Mỗi từ thừa = 1 reader bỏ đi.
Target: câu đầu hook ≤20 từ. Từ nào không GÁNH NGHĨA → CẮT.

5 NGUYÊN LÝ NÉN:

1. ĐỘNG TỪ THÂN THỂ thay động từ trừu tượng
   ❌ "sử dụng"    → ✅ "cắm mặt vào"
   ❌ "xem"         → ✅ "dán mắt vào"
   ❌ "tiếp nhận"   → ✅ "nuốt"
   ❌ "tìm kiếm"    → ✅ "mò"
   ❌ "lưu lại"     → ✅ "nhét"
   ❌ "bắt đầu"     → ✅ "lao vào"
   ❌ "lo lắng"     → ✅ "hoảng loạn"
   ❌ "chia sẻ"     → ✅ "khoe"
   ❌ "hiển thị"    → ✅ "đập vào mặt"
   Nguyên tắc: reader phải THẤY hành động trong đầu.

2. BỎ TỪ ĐỆM — verb mạnh đã ngầm hiểu
   ❌ "chưa có nhà"     → ✅ "chưa nhà" (bỏ "có")
   ❌ "suốt ngày"       → ✅ (bỏ, "cắm mặt" đã hàm ý)
   ❌ "một cách cụ thể" → ✅ (bỏ, thừa)
   ❌ "47 cái tab"      → ✅ "47 tab" (bỏ "cái")
   ❌ "nhưng mà"        → ✅ "mà"

3. TỪ QUÊ/ĐƯỜNG PHỐ thay từ sách — ít chữ, nhiều vị
   ❌ "thu nhập thấp"     → ✅ "lè tè" (2 âm, miệt thị nhẹ)
   ❌ "không có tài sản"  → ✅ "vô sản" (2 âm, đau)
   ❌ "đã 30 tuổi rồi"   → ✅ "3x" (2 ký tự!)
   ❌ "kiệt sức"          → ✅ "tối mắt"
   ❌ "chìm nghỉm"        → ✅ "flop" (1 âm)
   ❌ "TikTok"             → ✅ "tóp tóp" (âm Việt, gần)

4. SỐ THAY CHỮ — ngắn hơn + đáng tin hơn
   ❌ "rất nhiều tiền"    → ✅ "65tr/tháng" (5 ký tự)
   ❌ "năm mươi triệu"   → ✅ "50" (bỏ "triệu", ngữ cảnh hiểu)
   ❌ "ba mươi tuổi"     → ✅ "3x" (2 ký tự)
   Mẹo: dùng số lẻ (47, 14, 858) cho credibility.

5. CỤM 2-3 TỪ LIỆT KÊ — đập dồn
   ❌ "chưa có nhà riêng, chưa có xe hơi, chưa có sự nghiệp"
   ✅ "chưa nhà, chưa xe, chưa sự nghiệp"
   ❌ "bán hàng đầy tiền, mua nhà mới, sắm xe mới"
   ✅ "nhà mới xe mới ầm ầm"

GOLD TỪ DATA VIRAL THẬT:
  858 shares: "news feed ĐẬP VÀO MẶT"  (ko: "hiển thị trên feed")
  554 shares: "3x mà vẫn VÔ SẢN"       (ko: "30 tuổi chưa có gì")
  554 shares: "nhà mới xe mới ẦM ẦM"    (ko: "mua nhà mua xe nhiều")
  551 shares: "kiếm NỔI 65tr/tháng"     (ko: "kiếm được 65 triệu")
  858 shares: "LAO VÀO học"             (ko: "bắt đầu học")

⛔ AUTO-FAIL: câu đầu hook >25 từ
⛔ AUTO-FAIL: dùng >2 từ đệm không gánh nghĩa trong hook
```

### ═══ HOOK JTBD RULE (BẮT BUỘC) ═══

```
Đọc desires.yaml: ~/data/content/personas/thongphan/desires.yaml
Đọc behaviors.yaml: ~/data/content/personas/thongphan/behaviors.yaml

JTBD TRONG HOOK phải là TÀI SẢN NHÌN THẤY ĐƯỢC, không phải quá trình:
  ❌ "tăng thu nhập"         → quá trình, trừu tượng
  ❌ "phát triển bản thân"   → không sờ được
  ✅ "lương chạm 50"         → số, sờ được, gần
  ✅ "chiếc xe đầu tiên"     → nhìn được, khoe được
  ✅ "sổ đỏ đầu tiên"        → cầm được
  ✅ "client tự inbox"       → hành động nhìn thấy

Test: reader có thể CHỤP HÌNH thứ họ đạt được không?
  Nếu không → JTBD quá trừu tượng → đổi.

HÀNH ĐỘNG CONTRARIAN phải là THÓI QUEN THẬT hàng ngày:
  ❌ "đừng đọc sách"    → họ không đọc sách nhiều
  ✅ "đừng cắm mặt vào AI"  → hàng ngày, 5-10 lần
  ✅ "đừng nhét bookmark"    → hàng ngày, 3-5 lần
  ✅ "đừng mua khoá học"     → hàng quý, đau tiền

Test: >50% target audience có làm hành vi này HÀNG TUẦN không?
  Nếu không → chưa đủ quen thuộc → đổi.

AUTHORITY TRONG HOOK phải có THÀNH TỰU GẮN JTBD:
  JTBD = tiền → authority phải có thành tựu TIỀN
  ❌ Polanyi (triết gia) ở hook  → không gắn tiền
  ✅ Toyota (hãng dệt → xe #1)   → thành tựu kinh doanh
  ✅ Ray Kroc (ly giấy → McDonald's)
  ✅ Buffett (kiếm tỷ đô)
  Polanyi/nhà nghiên cứu → dùng trong body RESEARCH, không hook.

PROXIMITY CONVERSION — số xa thành thứ gần gũi:
  Số nước ngoài (đô, tệ, won) → reader KHÔNG CẢM GIÁC ĐƯỢC.
  PHẢI quy đổi sang thứ nằm trong desires.yaml:
  BƯỚC 1: Đổi sang VNĐ
  BƯỚC 2: Chia cho thứ reader MUỐN MUA (nhà, xe, lương)
  BƯỚC 3: Viết bằng từ quê

  ❌ "311 tỷ đô"           → xa, không cảm giác
  ❌ "7,800 nghìn tỷ VNĐ"  → quá nhiều số 0
  ✅ "đủ mua nguyên 1 quận nhà phố" → SỜ ĐƯỢC, reader muốn mua nhà
  ✅ "đủ trả lương 50 cho 13 triệu người" → gắn JTBD

  Pattern: "[số xa] là cỡ [VNĐ], đủ để [HÀNH ĐỘNG từ desires.yaml]"
  Ví dụ: "(311 tỷ đô là cỡ 7,800 nghìn tỷ VNĐ, đủ mua nguyên 1 quận nhà phố)"

RELIEF PARENTHETICAL — ngoặc xóa rào cản:
  Sau claim lớn, thêm ngoặc GIẢI TỎA lo lắng:
  ❌ "thứ nằm trong đầu anh em"  → reader: "phải làm gì nữa đây?"
  ✅ "tiền có sẵn rồi (không cần học thêm, làm mới gì cả)"
     → reader thở phào: "à, mình không cần LÀM THÊM"

  Pattern: [kết quả ĐÃ CÓ SẴN] (không cần [hành vi đang làm thừa])
  Ví dụ: "câu trả lời có sẵn rồi (không cần google, không cần hỏi ai)"

DIRECTNESS — cắt trung gian, nói thẳng TIỀN:
  Reader quan tâm TIỀN, không quan tâm AI SẼ TRẢ HỌ.
  ❌ "thứ khiến sếp trả anh em 50"  → có trung gian (sếp)
  ✅ "tiền có sẵn trong đầu anh em"  → trực tiếp
  ❌ "cách để được đánh giá cao hơn" → xa
  ✅ "tiền nằm trong tay anh em"     → gần

  Từ "ChatGPT" (3 âm) → "AI" (2 ký tự): ngắn hơn, rộng hơn.
```

---

# ═══════════════════════════════════════
# PHASE 4: STRUCTURE (5 phần)
# ═══════════════════════════════════════

```
Part 1: HOOK (từ Phase 3)
Part 2: STORY (~300 từ) — Personal story từ vault + empathy, timeline, numbers
Part 3: RESEARCH (~400 từ) — 2-3 studies, expert quotes, hidden mechanism
Part 4: FRAMEWORK (~300 từ) — 3-5 actionable steps (what + why + how)
Part 5: CLOSING (~200 từ) — 1 trong 8 Closing Formulas (xem bên dưới)
```

### ═══ 8 CLOSING FORMULAS (RÚT TỪ DATA BÀI VIRAL THẬT) ═══

**NGUYÊN TẮC BẤT DI BẤT DỊCH:**
1. Tạo CẢM XÚC + CẢM HỨNG hành động, KHÔNG thúc ép
2. Reader ra khỏi bài với cảm giác "muốn làm gì đó ngay", KHÔNG phải "bị ép chọn"
3. Rotation: KHÔNG dùng cùng 1 formula 2 bài liên tiếp

```
⛔ TUYỆT ĐỐI KHÔNG:
  ❌ Giọng thuyết giáo, moral lesson ("hãy nhớ rằng...")
  ❌ Recap/tóm tắt toàn bài ("tóm lại...", "kết luận...")
  ❌ Câu hỏi ép buộc ("anh em sẽ chọn con đường nào?")
  ❌ Đe dọa ("nếu không thay đổi thì...")
  ❌ Generic motivation ("hãy tin vào bản thân...")
```

---

**F1. THOẢI MÁI** ⭐ (3400 shares)
```
Pattern: "Làm hết thì tuyệt, 1-2 cái thôi cũng ok"
→ Giảm áp lực, reader cảm thấy được chấp nhận
→ CTA nhẹ: "tui chọn X, anh em nghĩ mình sẽ chọn gì?"

GOLD EXAMPLE (bài 3400 shares):
  "Đó, có 4 cái đó thôi, làm hết được thì thắng lớn không tả nổi,
  còn nhắm không nổi làm 1-2 cái (như tui) thôi thì cũng ok.
  Tui tập trung vào số 2 và số 3, anh em nghĩ mình sẽ tập trung cái nào?"

Khi nào dùng: Bài how-to, framework, danh sách việc cần làm
```

**F2. FUTURE VISION** ⭐ (858 shares)
```
Pattern: Vẽ cảnh tương lai cụ thể, sống động, reader TỰ thấy mình trong đó
→ Dùng "tưởng tượng" / "3 năm nữa" → kích cảm xúc
→ Kết bằng empowerment, KHÔNG bằng đe dọa

GOLD EXAMPLE (bài 858 shares):
  "3 năm nữa. Bạn bè anh em đang hoang mang tột độ vì có tool mới...
  Còn anh em? Anh em đang ngồi ung dung uống cà phê. Vì anh em đã
  dành 3 năm qua để mài giũa những kỹ năng cốt lõi...
  Đó mới là chiến thắng. Đó mới là vô địch."

Khi nào dùng: Bài về chiến lược dài hạn, mindset shift
```

**F3. INSIGHT REFRAME** ⭐ (597 shares)
```
Pattern: Lật ngược 1 quy luật bất ngờ + metaphor + personal proof
→ Reader "ồ, hóa ra vậy!" → muốn hành động vì hiểu bản chất

GOLD EXAMPLE (bài 597 shares):
  "Động lực không tạo ra hành động. Hành động tạo ra động lực.
  Đà động lực như đạp xe vậy — khó đạp nhất là lúc khởi động,
  dễ nhất là khi đã chạy.
  Một bắt đầu nhỏ chưa chắc tạo ra thành công lớn, nhưng bắt đầu
  nhỏ tạo ra động lực, động lực mới là nhiên liệu để đưa anh em
  đến với thành công sau cùng."

Khi nào dùng: Bài về hành động, thói quen, bắt đầu nhỏ
```

**F4. PERSONAL CONFESSION + FIRST STEP**
```
Pattern: Tui cũng từng [sai/dốt/sợ] → tui bắt đầu bằng [1 việc nhỏ cụ thể]
→ Reader thấy "ổng còn dốt mà làm được, mình cũng được"
→ Kết bằng gợi ý 1 hành động cực nhỏ, làm NGAY

VÍ DỤ:
  "Tui cũng dốt AI lắm nha, ngồi nghịch mấy tiếng không hiểu gì.
  Nhưng tui bắt đầu bằng 1 việc duy nhất: mỗi sáng hỏi ChatGPT
  1 câu về thứ mình đang làm. Chỉ 1 câu thôi.
  Nhắm anh em chưa biết bắt đầu từ đâu, thử 1 câu sáng mai cũng ok."

Khi nào dùng: Bài về học hỏi, AI, kỹ năng mới, vượt sợ hãi
```

**F5. QUOTE ĐÓNG ĐINH + REFLECTION**
```
Pattern: Expert quote mạnh → reflection cá nhân → để reader tự suy ngẫm
→ Quote phải "đóng đinh" vào tâm trí, ngắn gọn, bất ngờ
→ KHÔNG giải thích quá, để khoảng lặng

VÍ DỤ:
  "Jeff Bezos có câu hay lắm: 'Người ta hỏi 10 năm tới cái gì thay đổi?
  Nhưng câu hỏi quan trọng hơn là: 10 năm tới cái gì KHÔNG thay đổi?'
  Tui nghĩ về câu đó suốt. Và tui chọn xây mấy thứ không thay đổi."

Khi nào dùng: Bài có authority citation mạnh, bài triết lý
```

**F6. VULNERABILITY CLOSE**
```
Pattern: Tiết lộ 1 điều mình chưa giỏi/đang học → tạo kết nối
→ Kết bài mà reader cảm thấy gần gũi, KHÔNG phải ngưỡng mộ
→ Thay vì "tui đã thành công" → "tui cũng đang trên đường"

VÍ DỤ:
  "Nói thiệt nha, tui viết bài này cho chính mình nhiều hơn cho anh em.
  Vì tui cũng hay quên mấy cái này lắm. Mỗi lần viết là tui nhắc mình
  một lần. Nên cảm ơn anh em đọc tới đây, vì trên đường đi cùng vui hơn."

Khi nào dùng: Bài vulnerable, chia sẻ thất bại, bài cảm xúc sâu
```

**F7. CTA CỘNG ĐỒNG (P/S)**
```
Pattern: P/s khéo léo → mời tương tác bằng cách TẶNG giá trị
→ "Comment [keyword] tui gửi cho anh em [quà cụ thể]"
→ Hoặc hỏi câu hỏi personal mà reader muốn trả lời

GOLD EXAMPLE (bài 858 shares):
  "P/s: Anh em đang cảm thấy mình đang 'học thừa' cái gì nhất?
  Tui trước nhé: 'Đã từng cắm đầu học cách chỉnh màu ảnh Instagram
  mất 3 tháng trời, giờ chả dùng làm gì' (hic hic). Tới anh em...
  (Nếu không trả lời được thì còm men 'Gốc Rễ', tui sẽ gửi cho
  anh em danh sách 5 kỹ năng chấp thời gian...)"

Khi nào dùng: Khi muốn boost comment/engagement, dùng kèm F1-F6
```

**F8. 2 CON ĐƯỜNG (BACKUP — DÙNG TỐI ĐA 1/5 BÀI)**
```
Pattern: Vẽ 2 tương lai đối lập → reader tự chọn
⚠️ DỄ BỊ THÚC ÉP nếu dùng sai
→ CHỈ dùng khi cả 2 con đường đều hợp lý (không có đường nào "sai")
→ PHẢI kết bằng "cả 2 đều ok, tui chọn X thôi"

VÍ DỤ ĐÚNG:
  "Có 2 cách chơi game này. Cách 1 an toàn hơn, chậm hơn, ít rủi ro.
  Cách 2 mạo hiểm hơn, nhanh hơn, nhưng đau hơn nếu sai.
  Tui chọn cách 2 vì tui thích tốc độ. Anh em thích cách nào thì chơi cách đó."

⛔ VÍ DỤ SAI (thúc ép):
  "Con đường 1: tiếp tục thất bại. Con đường 2: thay đổi ngay."
  → Đây là thúc ép, không phải cho chọn.

Khi nào dùng: HIẾM KHI, chỉ khi 2 options thật sự ngang nhau
```

**Tổng: 1200-1500 từ. KHÔNG quá 1600.**

### ═══ JTBD THREADING (BẮT BUỘC — AUTO-FAIL NẾU THIẾU) ═══

```
Đọc audience persona: ~/data/content/personas/thongphan/audience.yaml

Hook PHẢI gọi tên JTBD cụ thể từ audience.yaml.

Body PHẢI quay lại JTBD ít nhất 3 lần ("JTBD bridge"):
  □ Sau STORY (~300 từ): bridge "cái này liên quan gì tới [JTBD]?"
  □ Sau RESEARCH (~600 từ): bridge "nếu anh em muốn [JTBD] thì..."
  □ Trong FRAMEWORK: mỗi bước gắn hành động cụ thể cho [JTBD]

Closing PHẢI "đóng vòng" — nhắc lại JTBD, reader cảm thấy
họ vừa tiến thêm 1 bước cụ thể.

VÍ DỤ JTBD BRIDGE:
  JTBD: "tăng thu nhập bằng chuyên môn"
  ❌ (thiếu bridge): "Tri thức ẩn là thứ biết mà không nói được."
  ✅ (có bridge): "Tri thức ẩn là thứ biết mà không nói được,
     và đó CHÍNH LÀ thứ khiến client chọn anh em chứ không
     chọn thằng freelancer giá rẻ hơn 50%."

TEST: Cứ mỗi 300 từ hỏi: "Reader có thấy cái này giúp mình
[JTBD] TRỰC TIẾP không?" Nếu không → thêm bridge.
```

---

# ═══════════════════════════════════════
# PHASE 5: WRITING — CRITICAL RULES
# ═══════════════════════════════════════

## VOICE DNA — AUTO-FAIL NẾU SAI

```yaml
PRONOUNS:
  self: "tui" (90%), "mình" (10% chỉ khi vulnerable)
  NEVER: "tôi"
  reader: "anh em"
  NEVER: "các bạn", "mọi người", "quý vị"
  expert_male: "ổng" (sau khi mention tên lần đầu)
  expert_female: "bả" (sau khi mention tên lần đầu)
  NEVER: Lặp tên expert sau lần giới thiệu đầu

LỚP 1: HUMOR MARKERS (3-5 lần, TRONG NGOẶC, không lặp >2 lần)
  LUÔN đặt trong ngoặc đơn. Reader xem ngoặc = "giọng nói bên trong."
  Chọn MARKER PHÙ HỢP cảm xúc:
    - "khẹc khẹc" = dí dỏm, tự giễu mình
    - "hihi" = vui vẻ nhẹ nhàng, dễ thương
    - "hé hé" = khoái chí, reveal bí mật/trick
    - "haha" = hào sảng, tự tin, funny
    - "hê hê" = thoả mãn, đã đời
    - "hic" = đau hóm hỉnh, xót nhẹ
  Ví dụ:
    ❌ "Cảnh này là tui đúng không, khẹc khẹc"
    ✅ "Cảnh này giống tui quá đi (hihi)"

LỚP 2: CÂU CỬA MIỆNG MIỀN NAM (4-6 lần, xen kẽ tự nhiên)
  Câu nói dân dã mang ý nghĩa + personality:
    - "không có dễ ăn vậy đâu" = reality check
    - "đừng tưởng bở" = cảnh báo vui
    - "con nít cũng làm được" = đơn giản hoá
    - "Nói sợ anh em buồn chứ..." = softener trước hard truth
    - "Thà mất lòng trước được lòng sau" = bold statement justifier
    - "làm hay vừa làm vừa khóc?" = rhetorical challenge
    - "hổng có đâu" = phủ nhận vui
    - "nói thiệt nha" = honest signal
    - "hơi bị ghê nha" = nhấn mạnh kết quả
    - "ảo ma canada" = mỉa mai vui

LỚP 3: VĂN HỌC / BÀI HÁT (1-2 lần, DỆT VÀO CÂU)
  Mượn ý, KHÔNG quote trực tiếp. Reader phải NHẬN RA nguồn gốc:
    - Hịch Tướng Sĩ: "nửa đêm vỗ gối, ruột đau như cắt"
    - Bài hát hit: "xin lỗi tình yêu" (hàm ý xin lỗi phải nói thật)
    - Bài hát hit: "hẹn em kiếp sau" (cơ hội không quay lại)
    - Nhà Giả Kim: "cả vũ trụ sẽ hợp lực..."
    - Ca dao: "có làm thì mới có ăn"
  ⛔ Nhiều quá = sáo rỗng. Chỉ 1-2 lần.

PARENTHETICALS (6-10 lần):
  Ngoặc = giọng nói bên trong, phản ứng cá nhân:
    - "(và đây mới là phần hay)"
    - "(tui biết nghe sáo nhưng đúng)"
    - "(khoa học chứng minh luôn)"
    - "(không phải tui nói đâu)"
    - Humor markers cũng nằm trong ngoặc

WORD_CHOICE (từ tinh tế vs từ thô):
  "cảm" thay "ngửi"   # tinh tế hơn, vẫn ẩn dụ mà sang
  "nhét" thay "nuốt"   # chủ động, đúng hành vi reader
  # Bảng mở rộng theo feedback

CTA RULE:
  Cấu trúc: "Nếu anh em muốn [benefit] thì hãy để lại '[keyword]',
             tui gửi anh em [cái gì]."
  ⛔ KHÔNG ra lệnh: "Comment X" / "Để lại X"
  ✅ Gần gũi, tôn trọng quyền chọn, như MỜI không phải ÉP.
```

## ANTI-AI PATTERNS — ZERO TOLERANCE

### ⛔ TUYỆT ĐỐI KHÔNG (AUTO-FAIL):

**1. Dash connector:**
```
❌ "Khó ghê lắm lúc đầu - cứ sợ bỏ lỡ"
❌ "Anh em biết không - cái cảm giác..."
✅ "Khó ghê lắm lúc đầu, cứ sợ bỏ lỡ"
✅ "Khó ghê lắm lúc đầu. Cứ sợ bỏ lỡ"
✅ "Khó ghê lắm lúc đầu vì cứ sợ bỏ lỡ"
(Exception: chỉ dùng "-" trong tên riêng hoặc range số 2020-2025)
```

**2. Em dash connector:**
```
❌ "Cái cảm giác — nó khác lắm"
✅ "Cái cảm giác, nó khác lắm"
✅ Dùng dấu phẩy, dấu chấm, hoặc connector words thay thế
```

**3. Câu hỏi thật (bắt reader nghĩ/đoán):**
```
❌ "Nghe quen không?"
❌ "Anh em có bao giờ...?"
❌ "Anh em thấy vấn đề không?"
✅ "Anh em biết mà." (rhetorical, tự trả lời ngay sau)
✅ "Chuyện xảy ra y như dự đoán."
✅ "Kết quả thì anh em cũng đoán được rồi."
```

**4. PROSE FLOW RULE (thay staccato — QUAN TRỌNG NHẤT):**
```
NGUYÊN TẮC: MỖI DẤU CHẤM mới = 1 quyết định.
  Hỏi: "Câu này có thể merge vào câu trước/sau không?"
  Nếu MERGE ĐƯỢC → BẮT BUỘC merge (bằng và/vì/rồi/phẩy).
  Nếu MERGE KHÔNG ĐƯỢC (ý hoàn toàn khác) → GIỮ riêng.

CÁCH MERGE:
  ❌ "X cũng chơi trò này. Ổng gọi nó là Y."
  ✅ "X cũng chơi trò này và ổng gọi nó là Y."
  
  ❌ "Cha tui cũng vậy. Ổng chạy xe máy..."
  ✅ "Cha tui cũng vậy, ổng chạy xe máy..."
  
  ❌ "Chuyện này giống tui ghê. Hồi mới làm..."
  ✅ "Chuyện này giống tui ghê vì hồi mới làm..."

⛔ AUTO-FAIL AI TRANSITION PATTERNS:
  ❌ "[Subject] cũng [verb]. [Subject] [verb]..." → merge bằng "và"
  ❌ "[Câu ngắn]. [Câu nhắn lại subject]." → merge bằng phẩy
  ❌ "[Noun]: [liệt kê]." → viết prose ("chính là vậy, [giải thích]")
  ❌ Câu hỏi cụt lủn ≤5 từ riêng dòng ("Nhưng kết quả?", "Còn anh em?")
  ❌ Cấu trúc lặp "X. X. X." (≥3 câu cùng pattern liên tiếp)

PHÂN BIỆT CÂU NGẮN AI vs CÂU NGẮN VOICE:
  AI:    "Tóm lại. Đó là con đường." → cụt, không có cá tính
  VOICE: "Khẹc khẹc." / "Hà hà." / "Nghe hơi lý thuyết đúng không?" → GIỮ
  Test:  câu này có THỂ LÀ GIỌNG NÓI THẬT của anh Thông không?
         Nếu có → GIỮ. Nếu không (AI cũng viết vậy) → MERGE.
```

**5. Cấu trúc lặp song song:**
```
❌ "X không còn là Y. X là Z."
❌ "Đó là A. Đó là B. Đó là C."
❌ "Nếu A thì B. Nếu A thì C."
✅ Merge thành 1 câu hoặc viết prose narrative
```

**6. AI signature phrases:**
```
❌ "Kết quả?"  ❌ "Lời kết:"  ❌ "Tóm lại:"
❌ "Hy vọng bài viết..."  ❌ "Đừng quên follow..."
❌ "Điều quan trọng là..."  ❌ "Có thể thấy rằng..."
❌ "Chúng ta cần..."
```

**7. Numbered lists & bullets trong body prose:**
```
❌ "1. Làm X  2. Làm Y  3. Làm Z"
❌ "• Điểm 1  • Điểm 2"
✅ Viết prose: "Đầu tiên anh em làm X. Rồi thử Y. Sau đó mới tới Z."
```

**8. Tiếng Anh không dịch:**
```
❌ "mindset"  → ✅ "tư duy"
❌ "feedback" → ✅ "phản hồi"
❌ "focus"    → ✅ "tập trung"
❌ "burnout"  → ✅ "kiệt sức"
❌ "insight"  → ✅ "góc nhìn"
(Exception: Proper nouns — MIT, Harvard, LinkedIn, Facebook OK)
(Tên sách/concept: giữ gốc + dịch ngoặc: "Deep Work" (Làm việc sâu))
```

**9. Câu cụt 1-2 từ + ?/!:**
```
❌ "Thật luôn!"  ❌ "Ghê chưa?"
✅ Mở rộng thành câu đầy đủ
```

### ═══ CADENCE RULE — PROSE RHYTHM (AUTO-FAIL) ═══

```
LLM MẶC ĐỊNH VIẾT CÂU NGẮN (16 từ/câu). Bài viral thật = 25-30 từ/câu.

Target: 20-30 từ/câu (đếm bằng dấu chấm).
Mix: 70% câu dài chảy (25-40 từ) + 30% câu ngắn punch (5-15 từ).

Câu dài chảy: dùng PHẨY, "mà", "rồi", "nên", "vì" để nối ý.
Câu ngắn punch: chỉ cho EMOTIONAL IMPACT, max 2 liên tiếp.

⛔ AUTO-FAIL: >3 câu ≤15 từ liên tiếp (micro-staccato)

KỸ THUẬT NỐI CÂU (thay dấu chấm bằng):
  "mà"  → surprise/contrast: "viết đúng hết mà đăng lên chìm nghỉm"
  "rồi" → sequence: "đọc xong rồi tự hỏi"
  "nên"  → consequence: "flop hoài nên tui đổi cách"
  "vì"   → reason mid-sentence: "tui biết vì tui đã từng"
  phẩy   → stream of consciousness liên tục

VÍ DỤ:
  ❌ "Nó viết mượt lắm. Đầy đủ framework. Có số liệu. Đọc xong
     thấy rất tròn trịa. Tui đọc lại rồi tự hỏi."
     → 5 câu ngắn. Gãy nhịp. Không giống người kể chuyện.

  ✅ "Nó viết mượt lắm, đầy đủ framework có số liệu có case study,
     đọc xong thấy rất tròn trịa mà tui ngồi đó tự hỏi vậy tui
     còn cần viết làm gì nữa."
     → 1 câu chảy. Đọc như nghe kể chuyện bên ly cà phê.
```

## BẮT BUỘC CÓ — AUTO-FAIL NẾU THIẾU

**1. Killer Statements (1-2 câu/bài):**
```
Pattern: "[HÀNH ĐỘNG THƯỜNG NGÀY], là lúc [HẬU QUẢ KHỦNG KHIẾP MÀ ĐÚNG]."
Ví dụ: "Cái ngày anh em gật đầu với mọi request, là ngày anh em biến mình thành nhân viên 24/7 không lương."
Placement: sau pain description, trước solution, hoặc trong closing
```

**2. Concrete Imagery + SIMILE BRIDGE (≥6 lần/bài, ~1 mỗi 200 từ):**
```
Mỗi khái niệm trừu tượng PHẢI có simile bridge:
Pattern: "[Khái niệm] giống/y như [vật/hành động QUÊ/quen]"

⛔ SIMILE RELEVANCE RULE (AUTO-FAIL):
Simile PHẢI từ THẾ GIỚI READER (content, AI, client, lương, sếp).
KHÔNG dùng hình ảnh từ thế giới xa (bếp, cá, nông dân...) trừ khi
reader là người trong ngành đó.

Test: reader có TRẢI NGHIỆM điều này HÀNG TUẦN không?
  Nếu không → simile xa → đổi.

✅ TỪ THẾ GIỚI READER (dùng):
  "đọc hook 1 cái biết bài viral hay flop" (content creator)
  "lướt qua biết AI viết hay người viết" (AI user)
  "client gửi brief, đọc 2 dòng biết họ muốn gì" (freelancer)
  "sếp hỏi 'sao chọn cách này?' mà chỉ trả lời 'đúng hơn'" (nhân viên)
  "callus trên tay người tập gym" (gần gũi, ai cũng hiểu)
  "làm việc với người giỏi 6 tháng, ra ngoài tự dưng làm tốt hơn" (tất cả)

❌ TỪ THẾ GIỚI XA (bỏ):
  "mùi khói bếp thấm vào áo" → reader không nấu ăn
  "người đánh cá ghi chỗ có cá" → reader không đánh cá
  "ép mía từ cây thô ráp" → reader không ép mía
  "tài xế taxi cũ" → reader không lái taxi
  "lò sưởi" → Việt Nam không dùng lò sưởi

5-SENSE CHECK (mỗi 150 từ PHẢI có ≥1 chi tiết giác quan):
  □ THẤY: "nhìn", màu sắc, hình dáng, chuyển động
  □ NGHE: "tiếng", "âm thanh", "im lặng"
  □ SỜ:   "nắm", "cầm", "chai tay", "nóng/lạnh"
  □ NGỬI: "mùi", "ngửi ra"
  □ NẾM:  "vị", "đắng", "ngọt"

⛔ AUTO-FAIL: >200 từ liên tiếp KHÔNG có chi tiết giác quan
```

**3. Reader Engagement (mỗi 2-3 câu):**
```
Patterns: "anh em", "tin tui đi", "anh em sẽ thấy", "đúng không nha"
⛔ AUTO-FAIL: >3 câu liên tiếp KHÔNG có reader engagement
```

### ═══ SECTION STRUCTURE RULE (BẮT BUỘC) ═══

```
Bài PHẢI chia thành 6-10 đoạn, cách nhau bằng dấu ----

Mỗi đoạn có HEADING là 1 câu ngắn (5-15 từ):
  - Cô đỎng TOÀN BỘ ý nghĩa đoạn HOẶC
  - Gợi mở nội dung khiến người đọc muốn kéo xuống tiếp

✅ HEADING TỐT:
  "AI viết đúng hết, nhưng thiếu cái mùi"
  "60 năm trước, có người đã đặt tên cho cái mùi đó"
  "14 tháng flop, tui mới hiểu tiền nằm ở đâu"
  "3 cách biến cái ngửi thành tiền thật"

❌ HEADING TỆ:
  "Phần 2: Nghiên cứu"
  "Câu chuyện cha tui"
  "Kết luận"
```

### ═══ INSIGHT HOOK RULE — THAY FILLER TRANSITIONS ═══

```
KHÔNG dùng câu nối filler giữa các phần:
  ❌ "Tui kể chuyện thiệt nha."  → filler, không gánh nghĩa
  ❌ "Mà đây mới là điều tui muốn nói nhất."  → filler
  ❌ "Giờ quay lại chuyện tiền nha."  → filler
  ❌ "Tui lấy ví dụ cho sờ được nha."  → filler

THAY VÀO BẰNG 1 trong 2:

1. INSIGHT RÚT Ý NGHĨA — tóm gọn bài học từ đoạn trước:
  ✅ "Cái 'biết mà không giải thích nổi' đó, nó quyết định client
     chọn anh em hay chọn thằng freelancer rẻ 50%."
  ✅ "Tri thức ẩn: truyền qua hành động, không qua lời nói."

2. RE-HOOK — gắn lại JTBD, khiến reader muốn đọc tiếp:
  ✅ "Và đây mới là phần liên quan trực tiếp tới chuyện lương 50."
  ✅ "Vậy làm sao biến cái 'ngửi' đó thành tiền thật nha."

MỤC TIÊU: cứ 3-4 đoạn lại có 1 insight hook hoặc re-hook
để reader không bao giờ mất lý do đọc tiếp.
```

**4. Authority Citation — Human-Like:**
```
❌ AI style (quá chi tiết): "Tony Schwartz, CEO của The Energy Project, đã tư vấn cho Google, Facebook, Sony, viết trong cuốn The Way We're Working..."
✅ Human style (tên chính xác, blur detail phụ):
  "Brené Brown, bả nghiên cứu về cái gì đó gọi là vulnerability hơn 20 năm..."
  "Cal Newport, ổng viết quyển Deep Work, tui không nhớ ổng dạy ở đâu..."
  "Mà Stanford có research về chuyện này hay lắm..."
```

**5. Confident Voice:**
```
❌ "tui nghĩ có lẽ..."  ❌ "cũng có thể là..."  ❌ "hình như..."
✅ "Tin tui đi."  ✅ "Đây là thứ tui học được bằng xương máu."  ✅ "Tui biết điều này."
```

**6. Soft Transitions:**
```
✅ "Tui nhớ..."  ✅ "Ổng/Bả nói..."  ✅ "Mà này..."
✅ "Nói thật nha..."  ✅ "Anh em biết không..."  ✅ "Đây là chỗ hay..."
❌ "Theo nghiên cứu..."  ❌ "Có thể thấy rằng..."  ❌ "Điều quan trọng là..."
```

**7. Redefinition (≥1 lần):**
```
Pattern: "[Khái niệm] không phải là [hiểu lầm phổ biến], mà là [định nghĩa mới]"
Ví dụ: "Hoàn hảo không phải lợi thế, mà là cái bẫy."
```

---

# ═══════════════════════════════════════
# PHASE 6: QUALITY ASSURANCE — MANDATORY
# ═══════════════════════════════════════

⛔ KHÔNG ĐƯỢC SHIP BÀI NẾU CHƯA CHẠY QA NÀY

## Bước 1: MECHANICAL SCAN (BẮT BUỘC — TÁCH RIÊNG KHỎI BƯỚC VIẾT)

```
⛔ NGUYÊN TẮC VÀNG:
  Bước viết bài và bước scan là 2 BƯỚC RIÊNG BIỆT.
  KHÔNG ĐƯỢC viết bài xong rồi viết QA report ngay trong 1 lần.
  Phải DỪNG LẠI, đọc lại bài từ đầu, rồi mới scan.

⛔ MỖI ITEM PHẢI OUTPUT BẰNG CHỨNG:
  Không được ghi "✅ PASS" mà không kèm KẾT QUẢ TÌM ĐƯỢC.
  Nếu check = 0 → ghi "0 found".
  Nếu check > 0 → LIỆT KÊ TỪNG CÂU vi phạm + SỐ DÒNG.
  Ghi "✅ PASS" mà không output bằng chứng = AUTO-FAIL.
```

### SCAN 0: CONTENT QUALITY GATES — POKA-YOKE (BẮT BUỘC TRƯỚC MECHANICAL)

```
⛔ NẾU SCAN 0 FAIL → KHÔNG CẦN CHẠY SCAN 1-4. SỬA TRƯỚC.
   RETRY: tối đa 2 lần. Nếu 3 lần fail → DỪNG, báo cho user.
   (Kiến trúc Poka-Yoke từ antigravity-agent/quality_gate.py)

GATE 1: HOOK — 4 QUALITY QUESTIONS (25đ mỗi câu, pass ≥ 70)
  □ Q1 (VIVID): Reader VẼ TRANH authority được không?
    Ít nhất 2/4: tuổi / ngoại hình / hành động / bối cảnh
    ❌ "Cal Newport, tác giả Deep Work" → vẽ gì?
    ✅ "ông già 90 tuổi ngồi im một chỗ vẫn kiếm tỷ đô"
  □ Q2 (JTBD MATCH): Thành tựu authority gắn TRỰC TIẾP JTBD?
    JTBD = tiền → thành tựu = TIỀN (không phải bán sách)
  □ Q3 (PROOF TRIPLET): Personal proof có TIMELINE + SỐ + HÀNH ĐỘNG?
    ❌ "giảm 40% giờ làm" → chỉ có %
    ✅ "10 năm lăn lộn, từ chối 20 trend"
  □ Q4 (TANGIBLE): Benefit SỜ ĐƯỢC? Reader CHỤP HÌNH được kết quả?
    ❌ "hiểu vì sao sếp trả cho kết quả" → chụp gì?
    ✅ "tiết kiệm 3-4 tiếng mỗi ngày" → 3 tiếng FREE
  □ Câu đầu ≤20 từ? (⛔ AUTO-FAIL nếu >25)
  □ Đã viết 3 hook versions và chọn best?

GATE 2: CLOSING
  □ Closing formula nào? (F1-F8, ghi rõ)
  □ Nếu F8: cả 2 đường đều hợp lý? Có "tui chọn X"?
    ⛔ "Con đường 1: thất bại. Con đường 2: thay đổi" = THÚC ÉP → FAIL
  □ KHÔNG có: "hãy nhớ rằng", "tóm lại"
  □ JTBD đóng vòng: reader cảm thấy tiến 1 bước cụ thể?

GATE 3: JTBD THREADING (3 bridges bắt buộc)
  □ Bridge 1 (~300 từ): "cái này liên quan gì tới [JTBD]?"
  □ Bridge 2 (~600 từ): "nếu anh em muốn [JTBD] thì..."
  □ Bridge 3 (framework): hành động cụ thể cho [JTBD]

GATE 4: PROSE FLOW (từ CADENCE RULE — AUTO-FAIL)
  □ Đếm câu ngắn liên tiếp: >3 câu ≤15 từ = AUTO-FAIL
  □ Avg sentence length 20-30 từ?
  □ 70% câu dài chảy + 30% câu ngắn punch?
  □ Không có micro-staccato pattern?
```

### SCAN 1: Từ cấm + Voice DNA
```
□ Search "tôi " (có space) → liệt kê tất cả, phải = 0
□ Search "các bạn", "mọi người", "quý vị" → liệt kê, phải = 0
□ Count HUMOR MARKERS → 3-5 lần, TRONG NGOẶC, không lặp cùng marker >2 lần
   Check: marker đúng cảm xúc ngữ cảnh? (khẹc=tự giễu, hihi=vui, hic=đau...)
□ Count CÂU CỬA MIỆNG → 4-6 lần, xen kẽ tự nhiên, không dồn
□ Count VĂN HỌC/BÀI HÁT → 1-2 lần, dệt vào câu (không quote trực tiếp)
□ Search " - " (dash connector) → liệt kê, phải = 0
□ Search " — " (em dash) → liệt kê, phải = 0
□ Check expert name lặp sau intro → phải dùng ổng/bả → LIỆT KÊ mỗi lần nhắc
```

### SCAN 2: PROSE FLOW (AI PATTERN — NGHIÊM TRỌNG NHẤT)
```
═══ BƯỚC 2A: PER-SENTENCE AUDIT (BẮT BUỘC) ═══
□ Liệt kê TẤT CẢ câu trong body (đánh số):
  Mỗi câu ghi: [#N] "câu..." → [X từ] → merge/giữ + lý do
  Câu ≤12 từ PHẢI có lý do cụ thể nếu GIỮ (ý hoàn toàn khác / punch)
  ⛔ Câu ≤12 từ không có lý do GIỮ → BẮT BUỘC merge

═══ BƯỚC 2B: MERGE CHECK ═══
□ Với MỖI dấu chấm, hỏi: "câu sau merge được vào câu trước không?"
  Nếu MERGE ĐƯỢC → ghi [dòng X] "." → SỬA: merge bằng và/vì/rồi/phẩy
  Nếu MERGE KHÔNG ĐƯỢC → ghi [dòng X] "." → GIỮ: [ý khác hoàn toàn]

═══ BƯỚC 2C: PATTERN CHECK ═══
□ Check AI transition patterns:
  "[Subject] cũng [verb]. [Subject] [verb]" → merge
  "[Câu ngắn]. [Câu mới nhắc lại subject]" → merge
  "[Noun]: [liệt kê]" → viết prose
□ Liệt kê câu hỏi ≤5 từ đứng riêng dòng → merge
□ Check cấu trúc lặp ≥2 câu cùng pattern liên tiếp → merge

═══ BƯỚC 2D: THỐNG KÊ (AUTO-FAIL) ═══
□ Đếm tổng câu + tổng câu ≤15 từ:
  ⛔ Câu ≤15 từ > 35% tổng câu → AUTO-FAIL
□ Check ≥2 câu ≤8 từ liên tiếp (micro-staccato):
  ⛔ Micro-staccato → AUTO-FAIL
□ Avg sentence length → phải 20-30 từ
```

### SCAN 3: Từ tiếng Anh (NGHIÊM TRỌNG)
```
□ Search TỪNG TỪ trong bảng Việt hoá (xem bên dưới):
  client, framework, content, freelancer, brief, approach,
  pattern, hook, viral, ads, inbox, sale, intro, level,
  trend, feed, click, google, zero, callus, tool

  Với MỖI TỪ: ghi "[từ] → [X lần found] → thay bằng [từ Việt]"
  Nếu found > 0 → SỬA NGAY trước khi tiếp
```

### SCAN 4: AI Signature Phrases
```
□ Search: "Kết quả?", "Lời kết:", "Tóm lại:", "Hy vọng",
  "Điều quan trọng", "Có thể thấy rằng", "Chúng ta cần"
  → liệt kê, phải = 0

□ Check >3 câu liên tiếp không có "anh em" hoặc engagement
  → liệt kê đoạn vi phạm

□ Check >200 từ không có chi tiết giác quan
  → liệt kê đoạn vi phạm
```

### SCAN 5: DEPTH CHECK (Nguyên tắc P5)
```
□ Liệt kê TẤT CẢ claims/mục/lời khuyên trong bài:
  Mỗi cái ghi: [dòng X] "[claim]" → WHY: [có/thiếu] → VALUE/RISK: [có/thiếu]
  
  Nếu thiếu WHY → thêm 1-2 câu giải thích vì sao quan trọng
  Nếu thiếu VALUE/RISK → thêm 1 câu giá trị tiềm năng / rủi ro
  
  ⛔ Claim trơn không WHY + VALUE > 2 câu liên tiếp → FAIL
```

### SCAN 6: NGUYÊN TẮC VÀNG CHECK
```
□ P1 PROSE FLOW: 0 câu merge được mà chưa merge → check ở SCAN 2
□ P2 SKELETON FIRST: có Content Header + structure + heading → check
□ P3 TRẠNG THÁI > KIẾN THỨC: lời khuyên = "thay vì X hãy Y" (không "bước 1")
□ P5 DEPTH: mỗi claim có WHY + VALUE → check ở SCAN 5
□ P6 CONCEPT COMPRESSION: khái niệm mới có concept block → check
□ P7 PROOF: mỗi claim ≥1 proof → liệt kê claim thiếu proof
```

### SCAN 7: PRE-COGNITIVE CHECK (4 TẦNG TƯ DUY TIỀN-VIẾT)
```
□ Content Header CÓ PRE_COGNITIVE block?
□ TẦNG 1 THỜI ĐIỂM: overton_status + arbitrage đã trả lời?
  → Nếu "hưng phấn" + "nhiều bài rồi" → TẠI SAO vẫn viết? Lý do phải rõ.
□ TẦNG 2 GÓC NHÌN: orthogonal_lens KHÁC HẲN default_view?
  → Nếu cùng trục → FAIL, phải bẻ 90 độ
□ TẦNG 3 BẢN ĐỒ QUYỀN LỰC: beneficiary + exposed xác định rõ?
□ TẦNG 4 ĐƯỜNG CONG CẢM XÚC:
  → Pha 1 PHÁ HỦY có trong bài? (dòng nào)
  → Pha 2 DỰ BÁO có cài phản biện? (dòng nào)
  → Pha 3 GIẢI PHÓNG có aha moment? (dòng nào)
```

### SCAN 8: READER PROTECTION (P10 + P10B — MỚI)
```
═══ BƯỚC 8A: CỤM KHIÊU KHÍCH ═══
□ Search từng cụm sau (0 = pass, >0 = AUTO-FAIL):
  "đang bị lừa", "anh em sai", "cú vả", "tỉnh lại",
  "tỉnh ra", "dại rồi" (dùng trực diện chỉ reader),
  "sự thật phũ phàng", "xin lỗi phải nói thẳng",
  "đây là sự thật mà không ai nói"
  Ghi: "[cụm] → [X lần] → dòng [Y]"
  ⛔ BẤT KỲ cụm nào > 0 → AUTO-FAIL

═══ BƯỚC 8B: SOCRATIC REVEAL CHECK ═══
□ Liệt kê TẤT CẢ contrarian claims (claim đi ngược niềm tin):
  Mỗi claim ghi:
    [dòng X] "claim..." →
    BẢO VỆ: [có/thiếu] → ở dòng nào?
    BẰNG CHỨNG: [có/thiếu] → data/case/story nào?
    CÂU HỎI: [có/thiếu] → reader tự kết luận được?
  ⛔ Contrarian claim KHÔNG có bảo vệ + bằng chứng → FAIL

═══ BƯỚC 8C: SECTION-LEVEL CHECK ═══
□ Mỗi section body:
  □ Có đặt câu hỏi để reader tự kết luận?
  □ Có bảo vệ reader trước khi phá niềm tin?
  □ Kết luận: reader TỰ ĐẠT TỚI hay bị ÁP ĐẶT?
  Ghi: [Section X] → Q:[có/thiếu] P:[có/thiếu] C:[tự/áp]
```

### QUY TRÌNH:
```
1. Viết bài xong → DỪNG
2. Chạy SCAN 1-7 → output BẰNG CHỨNG cho mỗi item
3. Nếu BẤT KỲ item FAIL → SỬA NGAY
4. Sau khi sửa → chạy lại SCAN cho item đã fail
5. Tất cả PASS + có bằng chứng → mới chuyển sang Bước 2 chấm điểm
```

**⛔ BẤT KỲ item FAIL hoặc thiếu bằng chứng → DỪNG, SỬA, scan lại. KHÔNG ĐƯỢC bỏ qua.**

## Bước 2: Chấm điểm 200/200

### Section A: VOICE DNA (30 điểm)
| Item | Kiểm tra | Điểm | Auto-fail? |
|------|----------|------|------------|
| A1 | Dùng "tui" không "tôi" | 5 | ✅ |
| A2 | Dùng "anh em" không "các bạn" | 5 | ✅ |
| A3 | Dùng ổng/bả sau tên expert | 5 | ✅ |
| A4 | 5-7 fillers | 5 | ✅ |
| A5 | 6-10 parentheticals | 5 | ❌ |
| A6 | 100% Vietnamese (xem bảng Việt hoá bên dưới) | 5 | ✅ |

**BẢNG VIỆT HOÁ TỪ TIẾNG ANH (AUTO-FAIL nếu dùng từ Anh có từ Việt):**
```
  client     → khách / người thuê
  framework  → quy trình / công thức
  content    → bài viết / nội dung
  freelancer → người làm tự do
  brief      → đề bài / yêu cầu
  approach   → cách xử lý
  pattern    → quy luật / dấu hiệu
  hook       → tiêu đề / mở bài
  viral      → nổ / lan truyền
  ads        → quảng cáo
  inbox      → nhắn tin
  sale       → giảm giá
  intro      → phần giới thiệu
  level      → trình / trình độ
  trend      → trào lưu
  feed       → bảng tin
  click      → bấm
  google     → lên mạng tìm
  zero       → trống rỗng / không có gì
  callus     → vết chai
  tool       → công cụ

  GIỮ NGUYÊN (tên riêng / quá phổ biến không có từ Việt):
  AI, ChatGPT, Toyota, Chrome, dot-com, crypto, bookmark,
  DNA, tab, GB, R&D
```

### Section B: ANTI-AI (20 điểm)
| Item | Kiểm tra | Điểm | Auto-fail? |
|------|----------|------|------------|
| B1 | 0 AI signature phrases | 10 | ✅ |
| B2 | 0 numbered lists trong body prose | 5 | ✅ |
| B3 | 0 bullets trong body prose | 5 | ❌ |

### Section C: CONTENT (50 điểm)
| Item | Kiểm tra | Điểm | Auto-fail? |
|------|----------|------|------------|
| C1 | Hook counter-intuitive + JTBD nhìn thấy được | 10 | ✅ |
| C2 | Hook ≤20 từ câu đầu + word compression | 5 | ✅ |
| C3 | Personal story + timeline + numbers | 10 | ❌ |
| C4 | ≥2 research citations (tên + năm/credential) | 10 | ❌ |
| C5 | Framework ≥3 actionable steps | 5 | ❌ |
| C6 | Closing đúng formula (F1-F8), không thúc ép | 5 | ❌ |
| C7 | ≥5 specific numbers trong bài | 5 | ❌ |

### Section D: PROSE QUALITY (40 điểm — NÂNG CẤP)
| Item | Kiểm tra | Điểm | Auto-fail? |
|------|----------|------|------------|
| D1 | Cadence 20-30 từ/câu trung bình | 10 | ✅ |
| D2 | JTBD Threading ≥3 bridges trong body | 10 | ✅ |
| D3 | Simile Bridge ≥6 lần | 5 | ❌ |
| D4 | 5-Sense Check mỗi 150 từ | 5 | ✅ |
| D5 | Per-sentence merge audit: 0 câu ≤12 từ chưa merge không có lý do | 10 | ✅ |

### Section E: POETIC MASTERY (20 điểm)
| Item | Kiểm tra | Điểm | Auto-fail? |
|------|----------|------|------------|
| E1 | Hook bắt đầu tính từ cảm xúc hoặc JTBD | 5 | ❌ |
| E2 | Sting Test Layer 3 (vivid, không abstract) | 5 | ✅ |
| E3 | Verb diversity (không lặp 3 câu liên tiếp) | 3 | ❌ |
| E4 | Body prose (không list) | 4 | ✅ |
| E5 | ≥1 redefinition (LÀ GÌ / KHÔNG PHẢI) | 3 | ❌ |

### Section G: READER PROTECTION (30 điểm — MỚI)
| Item | Kiểm tra | Điểm | Auto-fail? |
|------|----------|------|------------|
| G1 | 0 cụm khiêu khích (SCAN 8A) | 10 | ✅ |
| G2 | Socratic reveal: mỗi contrarian claim có bảo vệ + bằng chứng + câu hỏi | 10 | ✅ |
| G3 | Mỗi section bảo vệ reader trước khi phá niềm tin (SCAN 8C) | 10 | ❌ |

### Section F: BONUS (+/- 10 điểm)
| Item | Kiểm tra | Điểm |
|------|----------|------|
| F1 | Soft transitions | ±3 |
| F2 | Word count 1200-1500 | ±2 |
| F3 | Emotional flow (empathy→authority→vulnerability→empowerment) | ±2 |
| F4 | 70% câu chảy + 30% punch | ±3 |

### Verdict
```
Tổng tối đa: 190 + bonus ±10 = 200
PASS: ≥160 AND zero auto-fail → Phase 7
REVISE: 130-159 → sửa và chấm lại (max 3 lần)
FAIL: <130 → viết lại từ đầu
```

---

# ═══════════════════════════════════════
# PHASE 7: POLISH & OUTPUT
# ═══════════════════════════════════════

## Polish Checklist
```
□ Paragraph length: mix 1-2 câu (punch) với 3-5 câu (flow)
□ Không có paragraph 6+ câu
□ Ellipsis: max 2-3 lần trong bài
□ Exclamation: max 2-3 lần trong bài
□ Final word count check: 1200-1500
```

## Output Format (BẮT BUỘC)

```
[CONTENT HEADER — từ Phase 0]

[BÀI VIẾT HOÀN CHỈNH — plain text, ready to copy-paste]

[QA REPORT — bảng chấm điểm 120/120 đầy đủ]

[VAULT STORIES ATTRIBUTION — liệt kê source + chi tiết đã dùng]
```

---

# ═══════════════════════════════════════
# THAM KHẢO THÊM (KHÔNG BẮT BUỘC ĐỌC)
# ═══════════════════════════════════════

Nếu muốn đọc sâu hơn (optional, file này ĐÃ ĐỦ để viết đạt chuẩn):
- `~/antigravity-agent/.agent/agents/writing-agent.agent.md` — Voice DNA chi tiết
- `~/antigravity-agent/.agent/agents/quality-check-agent.agent.md` — QA agent
- `~/antigravity-agent/.agent/agents/hook-agent.agent.md` — Hook formulas chi tiết
- `~/obsidian/01-Atomic/Stories/` — Vault stories

---

# LỖI THƯỜNG GẶP (lessons learned)
- ❌ Viết mà KHÔNG tạo Content Header trước → thiếu direction, bài lan man
- ❌ Dùng rubric 10/10 thay vì 120/120 → ship bài dưới chuẩn
- ❌ Không đọc vault story → bịa hoặc sai chi tiết → AUTO-FAIL
- ❌ Liệt kê anti-AI rules nhưng không check → dash, staccato lọt qua
- ❌ Authority citation quá chi tiết (AI signature) → mất trust
- ❌ Ship bài < 95 điểm → PHẢI ITERATE, không được ship
