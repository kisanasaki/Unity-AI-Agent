# Infrastructure Layer

## 含めるもの

- FishNet
- Database
- SaveData
- External API

## 原則

外部依存を隔離。

## 禁止

Domainから直接FishNet呼び出し。

```md
# FishNet Review Checklist

- Host authoritativeか
- Input同期か
- TickRate適切か
- RPC spamしていないか
- Observer範囲適切か
- Domain分離されているか
- Network依存を閉じ込めているか
- SyncVar最小化されているか
- Prediction必要か
```
