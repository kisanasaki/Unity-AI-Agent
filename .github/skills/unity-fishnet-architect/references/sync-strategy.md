# FishNet Sync Strategy

## 基本原則

同期は最小限にする。

送るべきもの:

- Input
- Event
- State Change

送らないもの:

- 毎フレーム位置
- エフェクト
- 小物Physics

## 推奨同期方式

### CharacterController

推奨。

理由:

- Deterministic問題が少ない
- Predictionしやすい
- 軽量

### Rigidbody

高難易度。

問題:

- Desync
- Rubberbanding
- Prediction難易度高い

## Host方式

Player1をHostとして扱う。

Host:

- 敵AI
- 当たり判定
- ゲーム進行
- State管理

Client:

- Input送信
- 表示
