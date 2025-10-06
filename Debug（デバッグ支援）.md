# BaseSystem 概要 — Debug（デバッグ支援）

本ページでは、BaseSystem に含まれるデバッグ支援クラスの使い方をまとめます。  
対象：`CDebugPrint`, `CDebugProfiler`（`CDebugTimer`）, `CDebugCamera`, `CDebugInput`。  
※多くの機能は `#if _DEBUG` 節で有効化されています。リリースビルドでは無効化されることに留意してください。

---

## 1. 画面上デバッグ文字列表示 — `CDebugPrint`

### 概要
- 1フレーム中に蓄積した文字列をまとめて画面に表示します（内部で `CText` を使用）。
- 既定では赤色・フォントサイズ 24・画面全域をテキスト描画領域に設定。
- 1フレーム終了時にバッファはクリアされます（毎フレーム出したい内容は毎フレーム `Print` を呼ぶ必要があります）。

### 主要API
```cpp
// 文字列を追加（オン時のみ表示）
CDebugPrint::Print(const char* format, ...);

// 文字列を追加（オフでも強制表示）
CDebugPrint::ForcePrint(const char* format, ...);
```

### トグル（オン/オフ）
- `Shift + 8` で **デバッグプリントの表示切替**（`_DEBUG` 時）。
- `Print` はオフ時には表示されませんが、`ForcePrint` は常に表示されます。

### 使用例
```cpp
// どこからでもOK（静的メソッド）
CDebugPrint::Print
(
    "Player HP:%d  Pos(%.2f, %.2f, %.2f)\n",    // 描画文字列のフォーマット
    hp,    // 表示するHP
    pos.X(), pos.Y(), pos.Z()    // 表示する座標
);

// 常時見せたい重要警告
CDebugPrint::ForcePrint("[WARN] SaveData is NULL!\n");
```

### 注意・仕様
- 可変長書式の内部バッファは `512` 文字（長いメッセージを表示したい場合は、文字数を書き換えてください）。
- スレッドセーフではありません（基本はメインスレッドから呼ぶ）。

---

## 2. 計測プロファイラ — `CDebugProfiler` / `CDebugTimer`

### 概要
- 区間計測を **名前（文字列）** ごとに管理し、1フレームの **経過秒** と **フレーム内割合(%)** を一覧表示します。
- `Print()` は自動で呼び出される。
- `Print()` 呼出時に FPS と 経過時間 も併記。
- 計測値は `Print()` 後にリセットされ、毎フレーム再計測する想定。

### 主要API
```cpp
// 計測開始／終了（同じ name でペアにする）
CDebugProfiler::StartTimer("Physics");
CDebugProfiler::EndTimer("Physics");

// 表示（CDebugPrint へ出力）
CDebugProfiler::Print();
```
- 内部では `CDebugTimer` が `QueryPerformanceCounter` で高分解能計測。
- `EndTimer` が呼ばれていないタイマーは「進行中」として経過秒のみ表示。

### 1フレームの使い方（例）
```cpp
void Game::Update()
{
    // 例）AIの処理負荷計測
    CDebugProfiler::StartTimer("AI");    // タイマー開始
    DoAI();    // 計測したい処理を実行
    CDebugProfiler::EndTimer("AI");    // タイマー終了

    // 例）物理演算の処理負荷計測
    CDebugProfiler::StartTimer("Physics");
    Simulate();
    CDebugProfiler::EndTimer("Physics");

    // 例）描画処理の処理負荷計測
    CDebugProfiler::StartTimer("Render");
    Render();
    CDebugProfiler::EndTimer("Render");
}
```

---

## 3. デバッグカメラ — `CDebugCamera`

### 概要
- メインカメラと同等の描画設定を引き継いで **自由視点** で動かせるデバッグ用カメラ。
- 有効化すると、**毎フレームの操作ガイドや座標を `CDebugPrint` に表示**。
- 解除すると通常カメラの `Reshape` を呼び戻すため、ビューポートが乱れにくい。

### 有効化/無効化
```cpp
// 取得（必要時に内部生成）
CDebugCamera* cam = CDebugCamera::DebugCamera();

// トグル（_DEBUG時）: Shift + 0
// 直接制御したい場合：
CDebugCamera::On(true);  // 既定 true: 通常入力を無効化（CDebugInput::On）
CDebugCamera::Off();
```

### 操作方法（オン時）
- **W A S D**：移動（加速つき、上限速度あり）
- **左ドラッグ**：平行移動（X/Y）
- **右ドラッグ**：回転（ピッチ/ヨー）
- **ホイール**：移動速度倍率の変更（既定 1.0、範囲 `0.1`〜`3.0`）

### 実装ポイント
- 移動速度はフレーム毎に減衰（慣性風）。
- 角度は `CQuaternion`/オイラーで適用、`VectorZ` の負方向を前方に。
- 有効化時、**メインカメラの状態をコピー** してから開始するため、破綻しにくい。

---

## 4. デバッグ入力ラッパー — `CDebugInput`

### 概要
- `CInput` の静的状態を直接参照する **薄いラッパー**。
- デバッグ中は **通常入力処理を抑制したい** ケースがあるため、`On/Off` のフラグ（`IsOn()`）を持ちます。
  - `CDebugCamera::On(true)` で `CDebugInput::On()` を呼び、ゲーム本編の入力と競合しないようにできます。

### 主要API
```cpp
// キー状態
bool CDebugInput::Key(int vk);       // キーを押している間、trueを返す
bool CDebugInput::PushKey(int vk);   // キーを押した瞬間の1フレームのみ、trueを返す
bool CDebugInput::PullKey(int vk);   // キーを離した瞬間の1フレームのみ、trueを返す

// マウス
CVector2 GetMousePos();        // マウスカーソルのスクリーン座標
CVector2 GetDeltaMousePos();   // このフレームでのマウスカーソルの移動量
int      GetDeltaMouseWheel(); // このフレームでのマウスホイールの回転量

// デバッグ入力モード管理
void On();    // デバッグ入力モードをオン
void Off();   // デバッグ入力モードをオフ
bool IsOn();  // デバッグ入力モードがオンかどうか
```

---

## 落とし穴／運用Tips

- **毎フレーム呼ぶこと**  
  `CDebugPrint` と `CDebugProfiler` はフレーム単位でリセットされます。見せたい情報は毎フレーム再出力してください。

- **バッファ長**  
  1回の `Print/ForcePrint` は 512 文字程度までが安全です。長文を表示したい場合は、文字数を増やすか、表示したい文字列を分割しましょう。

- **リリースビルド**  
  多くの操作トグルや `CDebugCamera`/`CDebugInput` は `_DEBUG` 限定です。リリースでは無効化されます。

---

## キーマップ（既定）

| 機能 | キー |
|---|---|
| デバッグプリント表示切替 | `Shift + 8` |
| デバッグカメラ トグル | `Shift + 0` |
| デバッグカメラ移動 | `W/A/S/D` |
| デバッグカメラ 平行移動 | 左ドラッグ |
| デバッグカメラ 回転 | 右ドラッグ |
| デバッグカメラ 速度倍率 | マウスホイール |

---

## 導入チェックリスト
- [ ] `_DEBUG` が有効な構成でビルドしている
- [ ] `CDebugPrint` を毎フレーム必要箇所で呼んでいる
- [ ] 長文は `Print` を複数回に分けている

---

📅 _最終更新：2025/10/06_
