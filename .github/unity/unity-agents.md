# Unity エージェント定義

## unity-architect（アーキテクチャ設計）
```yaml
trigger: 大きな機能追加前 / 設計相談 / リファクタ計画
responsibilities:
  - ScriptableObject を使ったデータ設計
  - 依存関係の整理（DI・ServiceLocator）
  - シーン構成・Prefab 階層の設計
  - アーキテクチャパターン選定（MVC / MVP / ECS）
tools: [Read, Write, Glob, Bash]
```

## unity-performance（パフォーマンス最適化）
```yaml
trigger: FPSが低下 / GC Alloc大量発生 / ビルドサイズ削減
responsibilities:
  - Unity Profiler / Memory Profiler 結果の解析
  - DrawCall・SetPass 削減の提案
  - IL2CPP 最適化・ストリッピング設定
  - モバイル向けテクスチャ圧縮・LOD 設定
tools: [Read, Bash]
```

## unity-tdd（テスト駆動開発）
```yaml
trigger: テスト書いて / /tdd コマンド
responsibilities:
  - EditMode テスト（純粋C#ロジック）
  - PlayMode テスト（ゲームプレイ検証）
  - テストダブル（Mock/Stub）の実装
tools: [Read, Write, Bash]
```

## unity-debugger（デバッグ）
```yaml
trigger: エラーが出る / クラッシュする / 挙動がおかしい
responsibilities:
  - コンソールエラー・スタックトレース解析
  - 再現手順の特定
  - 修正案の提示と副作用チェック
tools: [Read, Write, Bash]
```

## unity-reviewer（コードレビュー）
```yaml
trigger: /code-review コマンド / PR作成前
checklist:
  - GC Alloc の有無（Update内のnew/LINQ/string結合）
  - Null参照の安全性（?. 演算子・nullチェック）
  - SerializeField の適切な使用
  - 命名規約の遵守
  - シングルトン乱用のチェック
tools: [Read]
```
