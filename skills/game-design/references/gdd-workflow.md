# Quy trình & mẫu làm việc với GDD

Tham chiếu cho skill `game-design`. File chân lý: `cat-defender-game/GDD_MeoNguHanh_ThuThanh.md` (v1.8).

## 1. Mẫu "Hồ sơ thành phố" cho 1 màn (theo mục 21.2)

Mỗi màn **phải** có đủ 9 ô sau (giữ đúng tên dòng như GDD hiện có):

| Ô | Nội dung bắt buộc |
|---|---|
| **Văn hóa <Thành phố>** | Địa danh, gam màu chủ đạo, nhạc cụ/âm thanh, chi tiết trang trí tường thành |
| **Luật sân** | 1 luật riêng, nêu rõ mốc turn kích hoạt và hệ quả bằng số |
| **Đường đi của hệ** | Chuỗi hệ theo turn (T1–3 · T4–8 · T9 Tinh Anh · T10–14 · T15 Boss · T16–19 · T20) kèm số lượng địch mỗi turn |
| **Tinh Anh T9** | Tên, hệ, HP, các đặc tính (ghi rõ hệ khắc chế) |
| **Tinh Anh T12** (từ M4) | HP = **80%** HP Tinh Anh T9 cùng màn |
| **Boss T15** | Tên, hệ, HP, bộ kỹ năng, ngưỡng Triệu Hồi/Cuồng Nộ |
| **Kẻ địch mới** | Chỉ **1 kẻ địch mới/màn** (từ M2), có HP/WDM/tốc độ/đặc tính |
| **Rương** | Số Gỗ + Bạc (T9, T12) + Vàng (T15) và tổng |
| **Đội hình gợi ý** | 4 tướng + **hệ nên bỏ** + lý do ngắn |
| **Ghi chú thiết kế** | Màn "dạy" điều gì; **Chiến thuật** gợi ý cho người chơi |

Sau khi thêm/sửa màn, cập nhật tiếp: **21.3a** (tổng quan), **21.3b** (số liệu), **21.13** (art – audio),
**21.14** (ghi chú cân bằng chiến dịch).

## 2. Công thức & phép kiểm cân bằng

**DPS thô của tướng** (GDD 6.1 — chưa nhân hệ số Ngũ Hành):

```
DPS_thô = ATK / nhịp_bắn × 1.0 (đòn thường)  +  đóng góp bị động
```

Tham chiếu nhanh (GDD 6.1): Hỏa ~47 · Thủy 26,2/mục tiêu · Kim ~24 · Thổ ~18,8 · Mộc ~15,6.

**Sát thương thực tế một đòn** (đối chiếu mục 13 và 5.2):

```
DMG = ATK × hệ_số_Ngũ_Hành × (1 − giảm_sát_thương)   // ×1.75 thì BỎ QUA giáp (GDD 5.3)
WDM_thực = WDM_loại × (1 − 0.10×có_Thổ_Miêu) × (1 − 0.10×tầng_gạch_da)   // GDD 4.3
```

**TTK kiểm tra** cho Tinh Anh/Boss:

```
TTK ≈ HP_mục_tiêu / (DPS_đội × tỉ_lệ_thời_gian_trong_tầm)
```

→ TTK phải nằm trong thời lượng turn tương ứng ở mục 3.4 (T9: 14–17s · T15: 22–28s · T20: 13–17s).
Nếu vượt → giảm HP, tăng hệ số khắc chế, hoặc thêm nguồn sát thương.

**Ngân sách thời lượng 1 màn (mục 3.4):** Bảng Tình Báo + chọn tướng 25–35s · 20 turn 200–260s ·
mở rương 24–56s · tiến hóa 0–10s · kết quả 4–6s → tổng **253–367s ≈ 5–6 phút**.

**Scale tuyến tính 10 màn (mục 21.1):** HP ×`1.00 → 1.05 → 1.10 → … → 1.50`;
WDM ×`1.00 → 1.00 → 1.05 → … → 1.25`; HP tường giữ **1000**. Số trong mục 21 là **số cuối cùng**.

**"Điểm khắc chế"** (mục 5.4): `Σ (số chuột hệ bị khắc) × trọng số` — chuột thường ×1, Tinh Anh ×15, Boss ×40.
Dùng để kiểm tra "đội hình gợi ý" có thật sự nhỉnh hơn các đội khác không.

## 3. Quy ước tăng version GDD

1. Sửa **bảng Hạng mục** ở đầu file: `Phiên bản tài liệu` + dòng `Trạng thái` mô tả thay đổi (ngắn, liệt kê mục đã sửa).
2. Thêm **1 dòng** vào **mục 20 — Lịch sử phiên bản**: `| v1.9 | <ngày> | <thay đổi chính> |`.
3. Cập nhật **Mục lục** nếu thêm/bớt mục hoặc đổi tên mục.
4. Cập nhật `README.md` nếu thay đổi luật cốt lõi (tầm bắn, slot, số tướng, mốc tiến hóa, danh sách màn).
5. Soát **tham chiếu chết**: mọi `(mục x.y)` được nhắc tới phải tồn tại.
6. Ngày trong tài liệu hiện là `23/12/2026` — dùng định dạng `dd/mm/yyyy` khi thêm dòng mới.

## 4. Danh sách hệ quả cần rà khi đổi 1 cơ chế

- [ ] 4 (cơ chế thủ thành) — sân, slot, tầm bắn, mục tiêu
- [ ] 5 (Ngũ Hành) — nếu đổi hệ số, sửa cả bảng 5.2 và ghi chú đối xứng
- [ ] 6.1 (bảng tổng quan tướng) + 6.2–6.6 (từng tướng) + 6.7 (so sánh)
- [ ] 7 (kẻ địch) + 8 (bảng 20 turn)
- [ ] 11 (rương) & 12 (danh sách buff) — nếu thêm/bớt buff
- [ ] 13 (công thức) + 17.3 (targeting) + 17.6 (schema JSON)
- [ ] 14 (wireframe/UI) + 18 (kịch bản kiểm thử)
- [ ] 21.3 / 21.13 / 21.14 (nếu ảnh hưởng nhiều màn)
- [ ] 22 (nếu đổi tạo hình, màu, kích thước sprite)

## 5. Mẫu kịch bản kiểm thử (bổ sung vào mục 18)

```
| Mã | Tình huống | Cách làm | Kết quả mong đợi |
|---|---|---|---|
| TC-xx | <tên ngắn> | <thao tác/setup cụ thể, có số> | <kết quả đo được, có số> |
```

Tiêu chí viết tốt: **đo được** (số, thời gian, trạng thái), **tái lập được** (nêu seed/đội hình/turn),
**một ý** mỗi test. Ví dụ: "Turn 9 — Tinh Anh Thủy HP 1500; đội có Thổ Miêu bậc 1 — Tinh Anh chết ≤ 17s,
`Xác Sống` không kích hoạt (đòn kết liễu là Thổ)".

## 6. Ghi chú thuật ngữ (không đổi cách viết)

`Trói` (root) · `Choáng` (stun) · `Đóng Băng` (freeze) · `Ướt` / `Chậm` (slow) · `Thiêu Đốt` (burn) ·
`Tái Sinh` · `Xác Sống` · `Lá chắn` · `WDM` · `Tinh Anh` · `Boss` · `Rương Gỗ` / `Rương Bạc` / `Rương Vàng` ·
`Thẻ Triệu Hồi Tướng` · `Thẻ Chủ Lực` · `slot ①–④` · vùng xuất quân `Bắc / Giữa / Nam` ·
hệ `Kim · Mộc · Thủy · Hỏa · Thổ` + biểu tượng `▲ ✿ ● ◆ ■` (mục 14.7 — hỗ trợ mù màu).
