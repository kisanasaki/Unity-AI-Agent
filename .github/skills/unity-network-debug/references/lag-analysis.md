# Lag Analysis

## 確認項目

- RTT
- Packet Size
- TickRate
- RPC Frequency

## 原因

- 毎Tick同期
- 巨大SyncVar
- Observer過多

## 改善

- Tick削減
- Input同期
- Observer最適化
