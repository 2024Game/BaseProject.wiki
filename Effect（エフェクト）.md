# Effect（エフェクト）

ゲーム内で使用する「見た目系」オブジェクト群のまとめです。ここでは **エフェクト共通の土台** から、
**線分エフェクト（トレイル）**、**ビルボード（常にカメラを向く板ポリ）**、**テクスチャ付き3Dイメージ** までを整理します。
各クラスの責務・主要API・描画挙動・アニメーション対応を把握できるように構成しています。

---

## ベース：CEffect
エフェクト系の基底クラス。
- タスク優先度：`eEffect`
- ポーズ種別：`eGame`
- `Update` / `Render` は空実装（派生クラスでオーバーライド）

---

## 線分エフェクト：CLineEffect
「点列」をつないで帯状ポリゴンを生成し、**トレイル**や**ビーム**のような表現を行うクラス。

<img src="https://github.com/user-attachments/assets/857d6169-8ae6-42c8-82cb-767de0790f54" width="400">

### 概要
- `CEffect` 派生クラス
- 各頂点は `CLinePoint`：位置・幅・経過時間・アルファを保持
- テクスチャ (`CTexture`) とアニメーション (`TexAnimData`) 対応
- ブレンド：**加算合成 (`glBlendFunc(GL_ONE, GL_ONE)`)**

### 主なAPI
- `AddPoint(pos, startWidth, endWidth)`：頂点追加
- `RemovePoint(index)`：頂点削除
- `SetTexture(texName)`：テクスチャ設定
- `SetAnimData(TexAnimData*)`：スプライトアニメ設定
- `CalcPos()`：オーナーの座標＋回転を反映

### 描画
- 2点以上で描画実行
- 深度書き込みOFF、ライティングOFF、ブレンドON
- 始点/終点の幅補間あり
- 各区間の法線を平均化してスムーズに接続

> 🔆 **用途例**：剣の軌跡、ビーム、魔法の残光

---

## 軌跡エフェクト：CTrailEffect
`CLineEffect` を継承した **自動追尾トレイル**。時間・距離間隔で頂点を自動生成し、フェードアウト管理を行います。

<img src="https://github.com/user-attachments/assets/27f4bd81-961b-4c2f-a27b-b11644401856" width="400">

### 概要
- 追従対象：オブジェクト or 行列（`CMatrix`）＋オフセット
- コンストラクタで2点を初期追加
- 頂点は `showTime` 経過でフェードし、寿命が尽きると削除
- 頂点が1点以下になると自壊 (`Kill`)

### 主な設定
- `updateInterval`：時間間隔（秒）
- `updateDistance`：距離間隔
- `startWidth` / `endWidth`：帯表示開始時の幅と、表示終了時の幅（showTimeに近づくほど終了時の幅に近づいていく）
- `showTime`：軌跡の1帯ごとの表示時間

### 使用例
```cpp
auto* trail = new CTrailEffect(
    ETag::eEffect, sword, nullptr,
    CVector(0,0,0),
    0.03f, 0.1f,  // 時間間隔・距離間隔
    0.22f, 0.05f, // 始端幅・終端幅
    0.40f         // 表示時間
);
trail->SetTexture("res/tex/trail.png");
```

> 🔆 **用途例**：ダッシュ残像、剣の軌跡、飛翔弾の尾

---

## ビルボード（無地）：CBillboard
カメラへ常に正対する四角形を描画する軽量クラス。マテリアル色のみ。

### 特徴
- `SetSize(CVector2)` で板サイズ指定
- ビュー行列の逆回転で常にカメラ正対
- 深度書き込みOFF、ライティングOFF

> 🔆 **用途例**：的マーカー、ヒットサイン、3Dラベル

---

## ビルボード画像：CBillboardImage
`CImage3D` をビルボードモードで初期化した簡易クラス。
- コンストラクタで画像読込＋正対設定済み。

> 🔆 **用途例**：パーティクル風スプライト、ポップアイコン

---

## テクスチャ付き板ポリ：CImage3D
テクスチャ付きの板ポリを3D空間に配置する基本クラス。

### 特徴
- ビルボードON/OFF切替可能
- UV指定・スプライトアニメ対応
- 深度テスト／マスク／ライティング制御可
- アライメント指定（左上、中央下など）

### 使用例
```cpp
auto* img = new CImage3D("res/tex/poster.png");
img->SetBillboard(false);
img->SetAlignment(EAlignment::eUpperLeft);
img->SetDepthTest(true);
img->SetLighting(true);
```

> 🔆 **用途例**：ダメージ数字、看板、魔法エフェクトスプライト

---

## まとめ
| クラス名 | 機能概要 | 主な用途 |
|-----------|-----------|-----------|
| **CEffect** | エフェクトの基底クラス | 共通インターフェース |
| **CLineEffect** | 点列を帯状ポリに変換 | ビーム、剣の軌跡 |
| **CTrailEffect** | 自動追尾トレイル（フェード付） | 残像、軌跡 |
| **CBillboard** | カメラ正対板 | マーカー、UI表示 |
| **CBillboardImage** | 画像付きビルボード | パーティクル、アイコン |
| **CImage3D** | テクスチャ付き板ポリ | スプライト、UI、看板 |

---

## 注意点
- 各描画後は OpenGL 状態（ブレンド/ライティング/デプス）を必ず復帰
- テクスチャアニメは行列(row/col)とUV計算を正しく設定
- 頂点幅補間・継ぎ目平均処理により滑らかなトレイルを実現
