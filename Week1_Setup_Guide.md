# Pocket Clash — Week 1 Setup Guide (Windows)

> **Mục tiêu tuần 1:** Setup môi trường, validate gameplay bằng paper prototype.
> **CHƯA viết Unity code tuần này.** Mục đích là chuẩn bị thật chắc.

---

## ✅ Checklist Tuần 1

### Day 1 - Environment Setup (2-3 giờ)

- [ ] Tải và cài Unity Hub: https://unity.com/download
- [ ] Trong Unity Hub → Installs → Add → chọn **Unity 6 LTS** (latest, ~6000.0.x)
- [ ] Cài thêm modules: **Android Build Support** + **iOS Build Support** + **Visual Studio**
- [ ] Cài Git for Windows: https://git-scm.com/download/win
- [ ] Cài Git LFS: https://git-lfs.github.com (sau khi cài Git, mở Git Bash chạy `git lfs install`)
- [ ] Tạo GitHub account (nếu chưa có) + tạo **private repo** tên "pocket-clash"
- [ ] Đăng ký Google Play Console: https://play.google.com/console ($25 USD một lần, dùng Visa/Master)
  - **Lưu ý:** Google review tài khoản 1-2 ngày, đăng ký ngay tuần này
- [ ] Tạo Firebase project: https://console.firebase.google.com → "Add project" → tên "pocket-clash"

### Day 2 - Project Initialization (1-2 giờ)

- [ ] Mở Unity Hub → New Project → **2D Core** template → tên "PocketClash"
- [ ] Đặt project ở `C:\Dev\PocketClash` (tránh đường dẫn có space hoặc tiếng Việt)
- [ ] Copy file `CLAUDE.md` vào thư mục root project (cùng cấp `Assets/`)
- [ ] Copy file `Pocket_Clash_CardDB_v1.xlsx` vào thư mục `Docs/` (tạo mới)
- [ ] Copy file `Pocket_Clash_GDD_v1.docx` vào thư mục `Docs/`
- [ ] Init Git trong project folder, push lên GitHub repo
- [ ] Thêm `.gitignore` cho Unity (template từ https://github.com/github/gitignore/blob/main/Unity.gitignore)

### Day 3-4 - Paper Prototype Prep (2-3 giờ)

- [ ] Print 50 thẻ unit từ file Excel (in 2 mặt nếu có thể, cỡ 6x9cm)
- [ ] Cắt thẻ, có thể bọc plastic (mua tại cửa hàng văn phòng phẩm ~50k cho 100 sleeve)
- [ ] In thêm 8 hero card cỡ A6 (hơi to hơn)
- [ ] Chuẩn bị: bút marker, giấy nháp tính điểm, đồng hồ (đo thời gian round)
- [ ] In bảng "Trait Synergy Reference" để dán bàn

### Day 5-7 - First Playtest (4-6 giờ tổng)

- [ ] **Playtest #1**: Solo, chơi cả 2 người (mình vs mình). Mục tiêu: hiểu luật, debug rule.
- [ ] **Playtest #2-3**: Mời 1-2 người bạn chơi 2v2 (mỗi người 1 board). Note cảm xúc + bug.
- [ ] **Playtest #4-5**: Mời 3-4 người (8 player goal). Đo thời gian thực.
- [ ] Ghi log mỗi match: ai thắng, build nào, thẻ OP/UP, phút nào chán, suggest đổi gì.

---

## 📝 Paper Playtest - Cách Làm Đúng

### Setup mỗi match
1. Mỗi player nhận 1 hero card + 30 HP (dùng counter hoặc giấy)
2. Setup shop chung ở giữa bàn: shuffle deck 50 thẻ x pool size = ~750 thẻ
3. Mỗi player có 3 gold ban đầu (dùng coin nhựa hoặc giấy)

### Mỗi round
1. Reveal 5 thẻ random cho mỗi player (đây là shop của họ)
2. **Shop Phase** (30s, dùng đồng hồ): mỗi player chọn mua thẻ, đặt vào board 3x2
3. **Combat Phase**: pair player với người bên phải (round 1), người đối diện (round 2)...
4. So sánh board: tính ATK + HP, áp dụng ability theo thứ tự cost (cost thấp đánh trước)
5. Bên thua trừ HP = tổng tier của quân sống sót
6. Refresh gold theo bảng economy

### Combat resolution (đơn giản hóa cho giấy)
- Mỗi unit chia damage = ATK của nó cho unit đối diện
- Unit chết khi HP <= 0
- Nếu 1 bên hết quân, bên còn lại "auto win" và inflict damage = tổng tier
- Skip animation phức tạp, chỉ tính kết quả

### Sau mỗi match, log
```
Match #1 — Date: __/__/2026
Players: [tên 4-8 người]
Winner: [tên]
Winning build: [Warrior 6/Beast 4/Mage 2...]
Game length: ___ phút
Top 3 strongest cards observed: ___, ___, ___
Top 3 weakest cards observed: ___, ___, ___
Boring moments: round ___ (lý do)
Confused moments: rule ___ (lý do)
Suggestion: ___
```

---

## 🤖 Sử dụng Claude Code tuần này

Tuần 1 **CHƯA cần code Unity**, nhưng bạn nên test workflow với Claude Code bằng task nhỏ:

### Test #1: Setup Git + GitHub
Mở terminal trong thư mục project, gõ `claude` để bật Claude Code.
Nói: *"Setup Git LFS cho Unity project này. Tạo .gitignore chuẩn cho Unity và commit initial."*

### Test #2: Tạo folder structure
Nói: *"Tạo folder structure trong /Assets/Scripts theo CLAUDE.md section 4. Tạo empty .cs file placeholder cho mỗi class chính (CombatSystem, ShopManager, EconomyManager) với XML doc comment."*

### Test #3: Đọc card database
Nói: *"Đọc file Docs/Pocket_Clash_CardDB_v1.xlsx và summarize có bao nhiêu card, hero, trait, ability. Verify với CLAUDE.md xem có khớp không."*

**Mục đích:** quen với cách giao việc cho Claude Code, không phải code thật.

---

## 🚨 Tránh các sai lầm phổ biến

1. **Đừng skip paper playtest** — đây là bước rẻ nhất nhưng quan trọng nhất.
2. **Đừng tự code Unity sớm** — chưa biết game vui không, đừng đầu tư code.
3. **Đừng download asset pack vội** — chờ playtest xong mới biết cần asset gì.
4. **Đừng đăng ký Apple Developer tháng này** — $99/năm, đợi tháng 5 mới cần.
5. **Đừng làm logo/branding tuần này** — tên game còn có thể đổi.
6. **Đừng share screenshot/idea công khai** — chờ có MVP rồi mới reveal (tránh bị copy).

---

## 📊 Báo cáo cuối tuần

Sau 7 ngày, hãy review với tôi (Claude.ai web):

1. **Đã làm gì** trong checklist (chụp màn hình evidence nếu có)
2. **Vấn đề gặp phải** (technical hoặc game design)
3. **Playtest result**: top 3 insight quan trọng nhất
4. **Quyết định cần điều chỉnh**: balance thẻ nào, đổi luật nào

Tôi sẽ giúp bạn refine GDD, chỉnh card database, và viết spec chi tiết cho **Week 2: Start Unity Coding**.

---

## ⏱️ Time Budget Tuần 1

| Task | Thời gian dự kiến |
|---|---|
| Environment setup | 3-4 giờ |
| Project init + Git | 1-2 giờ |
| Paper prototype prep | 2-3 giờ |
| Playtest (5 matches) | 4-6 giờ |
| Logging + analysis | 1-2 giờ |
| **Tổng** | **11-17 giờ** |

Phù hợp với 2-3 giờ/ngày trong 7 ngày.

---

**Good luck tuần đầu! Báo cáo lại để chúng ta tiếp tục Week 2.**
