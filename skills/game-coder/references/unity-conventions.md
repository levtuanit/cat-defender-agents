# Quy ước lập trình Unity — Mèo Ngũ Hành Thủ Thành

Tham chiếu nhanh cho skill `game-coder`. Mọi con số cân bằng **phải** lấy từ
`cat-defender-game/GDD_MeoNguHanh_ThuThanh.md` (v1.8) và ghi comment `// GDD <mục>`.

## 1. Môi trường

| Thành phần | Giá trị |
|---|---|
| Unity | 6000.3.31f1 (Unity 6.3 LTS) |
| Pipeline | URP 2D (`Assets/Settings/Renderer2D.asset`) |
| Input | Input System 1.20.2 — `Assets/Settings/InputSystem_Actions.inputactions` |
| Animation | `com.unity.2d.animation` 13.0.6 (rig xương 2D dùng chung — GDD 22.7) |
| Import art | Aseprite Importer 3.0.2 · PSD Importer 12.0.2 · 2D Sprite |
| Test | `com.unity.test-framework` 1.6.0 |
| UI | uGUI 2.0.0 (TextMeshPro đi kèm uGUI 2.0) |

Không cài thêm package ngoài `Packages/manifest.json` khi chưa được duyệt.

## 2. Đặt tên

- Namespace gốc: `MeoNguHanh`; phân tầng `MeoNguHanh.Core`, `.Data`, `.Gameplay`, `.Presentation`, `.UI`, `.Tests`.
- Class: `PascalCase` hậu tố nói rõ loại — `*Data` (ScriptableObject), `*View` (MonoBehaviour trình chiếu), `*System` (logic thuần), `*Modal` (UI), `*Tests`.
- Trường private: `_camelCase`; property public: `PascalCase`; hằng: `UPPER_SNAKE_CASE` kèm comment GDD.
- File = tên class. Một class public / file.
- Asset: `cat_fire`, `enemy_rat_wood`, `buff_wall_gach_da`, `stage_01_hanoi` — theo `id` trong GDD 17.6.
- Sprite: `char_cat_fire_form0_idle_00.png` (theo GDD 22.7: Mèo 320×320, Chuột thường 256×256, Tinh Anh 384×384, Boss 512×512, chân dung 512×640).

## 3. ScriptableObject mẫu (khớp GDD 17.6)

```csharp
// Assets/Scripts/Data/CatData.cs
using UnityEngine;

namespace MeoNguHanh.Data
{
    [CreateAssetMenu(menuName = "MeoNguHanh/Cat Data", fileName = "cat_new")]
    public sealed class CatData : ScriptableObject
    {
        [Header("Định danh (GDD 17.6)")]
        public string id;                 // "cat_fire"
        public string displayName;        // "Lôi Hỏa Miêu"
        public ElementType element;       // FIRE
        public int defaultSlot = 2;       // GDD 4.1 — ② → ③ → ① → ④

        [Header("Chỉ số (GDD 6.1)")]
        public int atk = 52;              // GDD 6.1
        public float attackInterval = 1.4f; // GDD 6.1
        public float range = 7f;          // GDD 4.2 — tầm theo chiều sâu sân (ô)
        public RangeType rangeType = RangeType.DepthBand; // GDD 17.6 — depthBand

        [Header("Tiến hóa (GDD 6.8)")]
        public int[] evoThresholds = { 4, 9 };
        public Sprite[] formSprites = new Sprite[3];
    }
}
```

JSON import/export (tùy chọn): `JsonUtility` chỉ ánh xạ được kiểu `[Serializable]` — dùng DTO riêng,
không serialize trực tiếp `ScriptableObject`.

## 4. Kiến trúc khuyến nghị

```
UI / Presentation  ──đọc──►  GameState (snapshot)  ◄──ghi──  Core simulation (pure C#)
        │                                                        ▲
        └────────── lệnh người chơi (PlaceCat, StartTurn, ────────┘
                     CastActive, PickChestCard, PickSummon)
```

- `TurnEngine.Tick(float dt)` — `dt = 1/60f` cố định (GDD 17.2), không đọc `Time.deltaTime`.
- Mọi hiệu ứng/khống chế (`Thiêu Đốt`, `Ướt`, `Đóng Băng`, `Choáng`, `Trói`, `Tái Sinh`, lá chắn) là
  struct/class trong `Core/Statuses/`, tick theo danh sách cố định (pooled list — tránh alloc).
- Bảng Ngũ Hành 5×5 để ở một chỗ duy nhất (`ElementChart`), khớp GDD 5.2; `×1.75` kích hoạt hiệu ứng
  "Khắc Chế" (GDD 5.3: bỏ qua giáp, chặn hồi sinh, ngắt tái sinh Thủy 4 giây).
- Sát thương: `DamageCalc.Compute(attacker, target, stacks)` theo công thức GDD 13; làm tròn theo GDD 13.
- RNG: `Rng` tự viết (xorshift/PCG) + `runSeed` + `rngState` lưu vào save (GDD 17.4, 17.5).

## 5. Test

- Thư mục `Assets/Tests/EditMode/` (asmdef: `MeoNguHanh.Tests.EditMode`, tham chiếu `Core`)
  và `Assets/Tests/PlayMode/`.
- Không đặt tên test bằng tiếng Việt có dấu; dùng tiếng Anh mô tả luật:
  `ElementChart_MetalVsWood_Is175_AndIgnoresArmor()`
  `Targeting_PicksNearestEnemy_WithinDepthBand()`
  `Evolution_FourthPrivateBuff_BecomesTier1()`
  `Chest_Timeout_PicksUniformRandomCard()`
  `Wall_ThoMieuPresence_ReducesWdmBy10Percent()`
- Bộ test tối thiểu bám GDD 18 trước khi viết thêm cơ chế mới.

## 6. Build iOS / Android

- **Android**: `Scripting Backend = IL2CPP`, `Target Architectures = ARM64` (+ ARMv7 nếu cần thiết bị cũ),
  `Minimum API Level` theo `ProjectSettings`, xuất **AAB** cho Google Play, **APK** để test nội bộ.
- **iOS**: `IL2CPP`, `Target SDK = Device SDK`, bật `Strip Engine Code`, xuất Xcode project rồi build
  bằng Xcode; xử lý `safe area` (Dynamic Island / tai thỏ) cho UI và vùng chạm.
- Cả hai nền tảng: bật `Canvas Scaler → Scale With Screen Size` (tham chiếu 1080×1920 hoặc theo art spec),
  test tỉ lệ 16:9 · 19.5:9 · 20:9; kiểm tra anchor của 4 slot tướng và mép xuất quân.
- Không dùng `System.Reflection` nặng / `dynamic` — IL2CPP dễ lỗi và chậm.

## 7. Lệnh kiểm chứng trên Windows (PowerShell)

```powershell
# Tìm Unity đã cài
Get-ChildItem 'C:\Program Files\Unity\Hub\Editor' -Directory -ErrorAction SilentlyContinue

# Chạy EditMode test headless
& 'C:\Program Files\Unity\Hub\Editor\6000.3.31f1\Editor\Unity.exe' `
  -batchmode -nographics `
  -projectPath 'd:\Coding\AI-Projects\cat-defender-game' `
  -runTests -testPlatform EditMode `
  -testResults 'd:\Coding\AI-Projects\cat-defender-game\TestResults\editmode.xml' `
  -logFile -
```

Không có Unity Editor? Soát tĩnh kỹ: `using` đầy đủ, kiểu dữ liệu khớp, tên trường khớp
`ScriptableObject`, không gọi API chỉ có ở package chưa cài. Nói rõ trong báo cáo là chưa compile thật.
