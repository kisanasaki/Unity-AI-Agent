# FishNet Review Checklist

## Authority

- Host authoritativeか
- Client authoritative重要処理がないか
- Ownership設定は適切か

## Sync

- Input同期になっているか
- Event同期になっているか
- Transform同期乱用がないか
- SyncVar最小化されているか

## RPC

- 毎Tick RPCしていないか
- 不要なObserversRpcがないか
- Payloadが大きすぎないか

## Tick

- TickRate適切か
- 30tick以下検討したか
- FixedUpdate依存していないか

## Architecture

- Domain分離されているか
- FishNet依存を隔離しているか
- Network層が分離されているか

## Optimization

- Observer範囲適切か
- Interest Management利用しているか
- 不要同期削減しているか
