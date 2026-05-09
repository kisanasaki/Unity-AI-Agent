# FishNet Anti Patterns

## 禁止

- Transform.position毎Tick同期
- 巨大SyncVar
- Client authoritative重要処理
- Rigidbody同期乱用
- TickRate 60固定
- 毎フレームRPC
- 巨大Observer範囲

## 推奨

- Input同期
- Event同期
- Host authoritative
- Interest Management
- Tick削減
