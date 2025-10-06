# 🎮 BaseSystem「Colliderの使い方」まとめ（授業用）

このページでは、BaseSystem内で使用している **当たり判定（Collider）システム** の使い方を、    
分かりやすいように図解とコード例を交えて解説します。

---

## 🧱 1. 基本構造（CColliderクラス）

`CCollider` はすべての当たり判定クラスの「親クラス」です。  
共通して以下のような情報を持ちます。

| 項目 | 内容 |
|------|------|
| `Owner()` | このコライダーを持っているオブジェクト（例：プレイヤー） |
| `Layer()` | 当たり判定レイヤー（Player / Enemy / Stage など） |
| `IsEnable()` | 当たり判定が有効/無効どちらか |
| `IsKinematic()` | 押し戻しの影響を受けるか |
| `GetWeight()` | 押し戻し計算に使う重さ |
| `Bounds()` | 広域判定用のバウンディングボックス |
| `UpdateCol()` | 行列を反映してコライダーの位置・形状を更新 |

### 💡 しくみ
- ゲーム中では、すべての `CCollider` が **CCollisionManager** に登録されます。
- マネージャは毎フレーム `UpdateCol()` を呼び出して最新座標に更新します。
- その後、`CollisionAll()` で全コライダーの組み合わせを調べます。

---

## ⚙️ 2. 各コライダーの種類と用途

| クラス名 | 形状 | 主な用途 | 更新処理（UpdateCol） |
|-----------|------|----------|----------------------|
| `CColliderLine` | 線分 | レイ判定、敵の視線など | 始点と終点をワールド変換 |
| `CColliderSphere` | 球 | アイテム・弾・丸い敵など | 中心と半径をワールド変換 |
| `CColliderCapsule` | カプセル | プレイヤーやキャラの身体 | 線分＋半径でワールド変換 |
| `CColliderTriangle` | 三角形 | 床ポリゴン・面の判定 | 3頂点をワールド変換 |
| `CColliderMesh` | メッシュ | モデル全体との当たり | 三角形群を分割して最適化 |

---

## 🏷️ 3. タグ（ETag）とレイヤー（ELayer）の仕組み

Collider同士が「**当たるかどうか**」を判断するには、  
以下の2つの条件をどちらも満たす必要があります。

| 種類 | 意味 | 設定対象 |
|------|------|-----------|
| **ETag** | コライダーを持つオブジェクトの「種類」 | オブジェクト側（Owner） |
| **ELayer** | コライダーがどの当たり判定グループに属するか | コライダー側 |

---

### 🔹 例：プレイヤーのカプセルコライダー

```cpp
// 本体のコライダーを作成
mpBodyCol = new CColliderCapsule
(
    this,    // このコライダーの持ち主のアドレス
    ELayer::ePlayer,    // 設定するレイヤー
    CVector(0.0f, BODY_RADIUS, 0.0f),    // カプセルの始点
    CVector(0.0f, BODY_HEIGHT - BODY_RADIUS, 0.0f),    // カプセルの終点
    BODY_RADIUS    // カプセルの半径
);

// 衝突する対象を設定
mpBodyCol->SetCollisionTags({ ETag::eField, ETag::eRideableObject, ETag::eEnemy });    // 衝突する相手のタグを設定
mpBodyCol->SetCollisionLayers({ ELayer::eField, ELayer::eEnemy, ELayer::eAttackCol });    // 衝突する相手のレイヤーを設定
```

この場合、プレイヤーのコライダー（`mpBodyCol`）は次のように動作します👇

| 相手のETag | 相手のELayer | 判定結果 | 説明 |
|-------------|--------------|-----------|------|
| eField | eField | ✅ ヒット | 地面との衝突。落下防止に使用 |
| eEnemy | eEnemy | ✅ ヒット | 敵本体との物理押し戻し |
| eEnemy | eAttackCol | ✅ ヒット | 敵の攻撃（ダメージ発生） |
| ePlayer | eAttackCol | ❌ 非ヒット | プレイヤー自身の攻撃とは当たらない |
| eRideableObject | eField | ✅ ヒット | 乗れるオブジェクト（足場） |

---

### 💬 仕組みのまとめ

- **ETag** は「どのオブジェクトか（誰のものか）」を識別します。  
  （例：プレイヤー・敵・地形・アイテム など）

- **ELayer** は「どの種類の当たり判定か」を示します。  
  （例：本体・攻撃・地形・センサー など）

- 衝突する条件は **Tag と Layer の両方が一致** している必要があります。

---

## 🔁 4. 衝突処理の流れ

```
1. CCollisionManager::CollisionAll()　・・・ CApplication::Updateで、CTaskManager::Update後に呼び出される 
    ↓ 
2. 各コライダー UpdateCol() 更新 
    ↓ 
3. 当たりそうなペアを検出（Bounds） 
    ↓ 
4. CCollider::Collision()で詳細判定 
    ↓ 
5. CHitInfo に結果を格納 
   [text](url) ↓ 
6. 衝突していたら、両コライダーの持ち主の衝突処理（Owner()->Collision()）を呼び出す 
```

### 💬 CHitInfoとは？
衝突結果をまとめた構造体です。

| 変数名 | 内容 |
|---------|------|
| `adjust` | 押し戻しベクトル |
| `weight` | 押し戻し割合（0～1） |
| `cross` | 衝突位置 |
| `dist` | 衝突までの距離 |
| `tris` | 当たった三角形リスト（Meshなど） |

---

## 🧮 5. 衝突の押し戻し計算

押し戻しは**両方の重さと設定に応じて分配**されます。

- `IsKinematic()` が `true` の場合 → その物体は動かない  
- `weight` が大きいほど、押し戻されにくい  

```cpp
float ratio = CCollider::CalcPushBackRatio(colA, colB);
// ratio が 0.3f なら、A は 30%、B は 70% 押し戻される
```

---

## 👀 6. デバッグ表示（可視化機能）

開発中は、キー操作でコライダーを可視化できます。

| 操作 | 内容 |
|------|------|
| **Shift + 9** | コライダー表示の ON/OFF |
| **9**（表示中） | バウンディングボックス表示の切替 |
 

* コライダー表示ON（Shift + 9）<br>
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/a29351ab-fc99-459c-ba4e-2552dd0a0eef" /><br>
※赤いコライダーは有効状態、灰色のコライダーは無効状態    
　プレイヤーの本体のコライダーは常にON、剣と正面（キック時）のコライダーは攻撃時のみONにする
<br>
 

* バウンディングボックス表示ON（コライダー表示中に「9」を押す）<br>
<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/954aeb67-58c4-4515-afcf-58c1d7897187" /><br>
※通常コライダーの周りのボックス表示がバウンディングボックス
<br>


デバッグモードでは、コライダーの描画関数 `Render()` が呼ばれます。

---

## 🧠 7. 使用例：プレイヤー vs 敵

```cpp
// 毎フレームの更新処理
CCollisionManager::Instance()->CollisionAll();

// プレイヤーの Collision コールバック
void CPlayer::Collision(CCollider* self, CCollider* other, CHitInfo hit)
{
    if (other->Layer() == ELayer::eEnemy)
    {
        CVector pos = Position() + hit.adjust * hit.weight; // 押し戻された位置を計算
        Position(pos); // 押し戻し後の位置を自身に反映
    }
}
```

---

## 🧱 8. トラブルシュート

| 症状 | 原因と対策 |
|------|-------------|
| 当たらない | `Layer` / `Tag` の設定ミスを確認 |
| めり込む | `UpdateCol()` が呼ばれていない、または行列不一致 |
| 貫通する | 高速移動時は `Capsule` を使う（線分＋半径） |
| 動かない | `IsKinematic(true)` が設定されている |
| 当たり判定が重い | `Mesh` を細かく分割しすぎている |

---

## 🏁 まとめ

- すべての当たり判定は **CCollider** を継承して作られています。  
- **CCollisionManager** が全コライダーを管理・衝突処理。  
- 衝突時に、`Owner()->Collision()` を呼び出すことで、ゲーム側へ結果が伝わります。  
- デバッグ表示を活用して、**目で見える当たり判定**を意識しよう！  


---

📅 _最終更新：2025/10/06_
