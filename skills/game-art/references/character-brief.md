# Mẫu brief nhân vật, prompt & thông số sản xuất

Tham chiếu cho skill `game-art`. Nguồn: GDD mục 22, 6.1–6.6, 7.4/7.5/7.8, 14.7, 21.13.

## 1. Mẫu brief nhân vật (1 file `docs/art/<id>.md`)

```markdown
# <Tên nhân vật> — `<id>` (ví dụ: Lôi Hỏa Miêu — `cat_fire`)

| Hạng mục | Nội dung |
|---|---|
| Loại | Tướng mèo / Chuột thường / Tinh Anh / Boss / Bối cảnh / UI / VFX |
| Hệ + biểu tượng | Hỏa `#C8452B` + `◆` |
| Giới tính (H8) | Nam / Nữ — dấu hiệu: <dáng, vai, trang phục> |
| Giống mèo (H9) | Mỹ lông ngắn — dấu hiệu: <tai, mõm, lông, đuôi> |
| Bậc | form 0 / 1 / 2 (tên hình thái tiến hóa nếu có) |
| Xuất hiện | Màn nào / turn nào |
| GDD tham chiếu | 6.5, 22.3 H1–H9, 22.4, 22.7 |

## 1. Ba lớp đọc hình (H6)
1. **Màu hệ:** ...
2. **Biểu tượng:** ...
3. **Đạo cụ/vũ khí:** ...

## 2. Silhouette
<Mô tả dáng đứng, tỉ lệ đầu–thân–chân, hướng nhìn, đuôi chiếm vị trí nào>

## 3. Trang phục (H2, H3, H4)
- Áo/quần/giáp: ...
- Mũ (nếu có): **hở mặt & tai**
- Lỗ đuôi: ... · đuôi biểu cảm ra sao

## 4. Màu (hex)
| Vùng | Hex |
|---|---|
| Ink | #241C1A |
| Màu hệ | #C8452B |
| Lông/nền | ... |
| Bóng đổ | ... |

## 5. Thông số Unity (GDD 22.7)
| Hạng mục | Giá trị |
|---|---|
| Khung sprite | 320×320 (Mèo) / 256 / 384 / 512 |
| Xuất | @2×, PNG nền trong suốt |
| Pivot | Chân (bàn chân chạm đất) |
| Animation | 12 fps — Idle 6–8, Đi 8, Đòn đánh 6–8, Trúng đòn 2, Chết 6–8, Chủ động 8–12 |
| Atlas | 1 atlas/hệ |
| Tên file | char_cat_fire_form0_idle_00.png |

## 6. Kiểm thử đọc hình (22.8)
- 0,75×: đạt/chưa đạt · phân biệt phe trong 1 giây: đạt/chưa đạt
```

## 2. Mẫu prompt sinh ảnh (tiếng Anh)

```
2D hand-drawn cartoon character, <ROLE: anthropomorphic cat warrior / zombie rat soldier>,
<BREED or SPECIES features: British Shorthair, round chubby cheeks, small round ears, dense blue-grey fur,
copper eyes, thick tail>, standing upright on two hind legs, four-fingered hands,
wearing <OUTFIT in Vietnamese folk style>, <ACCENT COLOR = element color #HEX> dominant on clothes,
element symbol <SYMBOL> on chest/armor, <PROP/WEAPON>,
face and tail clearly visible and never covered, tail expressive,
style: Don't Starve Together gritty ink outlines (#241C1A, hand-wobbled, overlapping strokes,
diagonal cross-hatching in deep shadows), muted desaturated palette, flat hard-edged shadows,
12 fps stop-motion feel, slight exaggeration in proportions, big expressive eyes,
clean plain background (character layer only), no 3D, no neon, no soft gradients, no photorealism
--ar 1:1 --style raw
```

**Negative prompt (dùng khi công cụ hỗ trợ):**
`3D render, smooth gradients, neon glow, glossy plastic, photoreal, chibi glossy anime, covered face, hooded face, hidden tail, copy of existing copyrighted character, text, watermark`

**Prompt bối cảnh (màu nước Ghibli):**
```
Soft warm watercolor background painting of <THÀNH PHỐ + ĐỊA DANH>, Vietnam,
<GAM MÀU ở 21.13>, gentle morning light, low detail in the middle battle lane,
wet-edge watercolor washes, distant misty layer separating background from play field,
hand-painted 2D game background, no characters, no text, no 3D, no photo
```

## 3. Bảng màu chuẩn (GDD 22.2)

| Hạng mục | Giá trị |
|---|---|
| Ink | `#241C1A` (không đen tuyệt đối); viền 2–3 px @2×, nét trong 1 px |
| Da/lông | xám ấm, kem đục — **không** xanh/tím cho da |
| Kim | `#C9A227` + `▲` |
| Mộc | `#4F7A3A` + `✿` |
| Thủy | `#2E7F9B` + `●` |
| Hỏa | `#C8452B` + `◆` |
| Thổ | `#7B5233` + `■` |

Màu chủ đạo bảng 21.13 theo màn: M1 đỏ gạch – vàng son – xanh hồ · M2 đỏ phượng – xanh biển – xám thép ·
M3 tím – vàng son – xanh sông Hương · M4 vàng cầu Rồng – xanh biển – trắng đá · M5 xanh ngọc – đỏ gạch Chăm – vàng nắng ·
M6 trắng sương – hồng hoa – xanh thông · M7 xanh biển – trắng hải đăng – vàng nắng · M8 neon vàng – đỏ – xanh đô thị ·
M9 xanh lúa – vàng trái cây – nâu ghe · M10 đỏ gạch – vàng son – xanh Hồ Gươm.

## 4. Khung sprite & animation (GDD 22.7)

| Loại | Khung | Ghi chú |
|---|---|---|
| Chuột thường | 256×256 | cao ≈ 1 ô trong game |
| Tinh Anh | 384×384 | hiển thị 2× chuột thường |
| Boss | 512×512 | hiển thị 4× chuột thường |
| Mèo (tướng) | 320×320 | đủ chỗ cho đuôi, vũ khí, hào quang; cao ≈ 1,2 ô |
| Chân dung | 512×640 | nền trong suốt; viền vàng nếu đã tiến hóa; bán thân 3/4, luôn thấy mặt + đoạn đuôi |

Animation **12 fps**: Idle 6–8 frame · Đi/bay 8 · Đòn đánh 6–8 · Trúng đòn 2 · Chết/tan 6–8 · Chủ động 8–12.
Số bộ sprite cần: 5 mèo × 3 bậc = 15 · 7 chuột thường + 9 chuột theo màn = 16 · 10 Tinh Anh + 10 Boss = 20
(dùng lại rig, đổi trang phục + màu + đạo cụ). Thứ tự làm: **M1 (Hà Nội) trước**.

## 5. SVG concept — quy ước nhanh

```xml
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 320" width="640" height="640">
  <defs>
    <pattern id="hatch" width="6" height="6" patternTransform="rotate(45)"
             patternUnits="userSpaceOnUse">
      <line x1="0" y1="0" x2="0" y2="6" stroke="#241C1A" stroke-width="1" opacity="0.5"/>
    </pattern>
  </defs>
  <g id="flat">   <!-- tô mảng màu phẳng --> </g>
  <g id="shade">  <!-- vùng tối: fill="url(#hatch)" --> </g>
  <g id="ink" fill="none" stroke="#241C1A" stroke-width="3" stroke-linejoin="round"> </g>
</svg>
```

- Lưu ở `ArtSource/Concepts/<id>_form<0|1|2>.svg`; không import thư mục này vào Unity.
- SVG chỉ để chốt **concept & tỉ lệ**; sprite cuối vẽ tay/scan (Aseprite, Photoshop, Procreate) rồi import
  qua Aseprite Importer / PSD Importer của Unity.
