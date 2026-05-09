# RPC Patterns

## Input同期

```csharp
[ServerRpc]
private void MoveInputServerRpc(Vector2 move)
{
}
```

## Attack同期

```csharp
[ServerRpc]
private void AttackServerRpc(int skillId)
{
}
```

## Effect通知

```csharp
[ObserversRpc]
private void PlayEffectObserversRpc()
{
}
```

## Spawn同期

```csharp
ServerManager.Spawn(obj);
```

## 原則

- Inputだけ送る
- Eventだけ送る
- Position同期を減らす
