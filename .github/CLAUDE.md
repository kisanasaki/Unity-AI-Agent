# Unity Game Development — Claude Code

## プロジェクト概要

```
PROJECT_NAME=
UNITY_VERSION=
TARGET_PLATFORM=PC / Mobile / Console / WebGL
```

## 参照ファイル

| 目的                                      | パス                                 |
| ----------------------------------------- | ------------------------------------ |
| コーディング規約・パフォーマンスルール    | `.claude/rules/`                     |
| エージェント定義                          | `.claude/agents/`                    |
| スキル定義（シーン・SO・Addressables等）  | `.claude/skills/`                    |
| スラッシュコマンド定義                    | `.claude/commands/unity-commands.md` |
| MCP設定・Hooks・Instincts・チェックリスト | `.claude/contexts/unity-contexts.md` |

## 基本原則

- Research first, code second — 実装前に必ずドキュメント・既存コードを確認
- MonoBehaviour は単一責任。ロジックは純粋C#クラスへ切り離す
- GC Alloc / DrawCall / Update頻度を常に意識する
- 学習・判断・パターンは `contexts/unity-contexts.md` の Instincts に蓄積する

## セッション開始チェックリスト

```
[ ] Unityバージョンと対象プラットフォームの確認
[ ] 直前セッションの TODO / FIXME 確認（contexts参照）
[ ] 有効MCPが5個以内であることを確認
[ ] 今日のタスクを contexts/unity-contexts.md の作業メモに記録
```
