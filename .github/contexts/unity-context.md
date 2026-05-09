# Unity コンテキスト設定

## MCP設定

```json
{
  "mcpServers": {
    "unity-docs": {
      "command": "fetch",
      "args": ["https://docs.unity3d.com/ScriptReference/"],
      "enabled": true
    },
    "github": { "command": "gh", "enabled": true },
    "filesystem": { "enabled": true }
  },
  "disabled": [
    "slack",
    "notion",
    "jira",
    "linear",
    "supabase",
    "vercel",
    "kubernetes"
  ]
}
```

> 有効なMCPは常に3〜5個以内に保つこと。

## Hooks

```json
{
  "hooks": [
    {
      "event": "PostToolUse",
      "matcher": { "tool": "Write", "file": "**/*.cs" },
      "command": "grep -n 'new List\\|new Dictionary\\|\\.Where\\|\\.Select' {file} && echo '⚠️ GC Alloc候補を確認してください'",
      "description": "C#保存時にGC Alloc候補を警告"
    },
    {
      "event": "PostToolUse",
      "matcher": { "tool": "Write", "file": "**/*.cs" },
      "command": "grep -n 'GameObject.Find\\|FindObjectOfType\\|GetComponent' {file} | grep -v '//' | grep -v 'Awake\\|Start\\|OnEnable' && echo '⚠️ Update内のFind/GetComponentは禁止'",
      "description": "Update内のFind系呼び出しを検出"
    },
    {
      "event": "PostToolUse",
      "matcher": { "tool": "Write", "file": "**/*.cs" },
      "command": "grep -n 'public [A-Z]' {file} | grep -v 'class\\|interface\\|enum\\|static\\|const\\|readonly' | grep -v '//' && echo '⚠️ publicフィールドは[SerializeField] privateに変更を検討'",
      "description": "publicフィールドの使用を検出"
    },
    {
      "event": "PreCommit",
      "command": "grep -rn 'Debug.Log\\|Debug.LogWarning' Assets/Scripts/Runtime/ | grep -v 'Editor\\|Test' | grep -v '//' | head -20",
      "description": "コミット前にDebug.Log残留を確認"
    }
  ]
}
```

## Instincts（蓄積された学習パターン）

### [INSTINCT-001] NullReferenceException の根本対策

- 現象: Awake の実行順序依存で null 参照が多発
- 学習: 依存コンポーネントは Awake でキャッシュ、他オブジェクト参照は Start 以降
- 適用: 全 MonoBehaviour の Awake/Start 実装時

### [INSTINCT-002] Mobile でのフレームレート低下

- 現象: Android 実機で Update 処理が重い
- 学習: `Time.deltaTime` チェックで間引き / メインスレッド外は Job System or async
- 適用: モバイル向けコード実装時

### [INSTINCT-003] Addressables のメモリリーク

- 現象: シーン遷移後もアセットがメモリに残存
- 学習: AsyncOperationHandle は必ず Release / シーンアンロード時に cleanup
- 適用: Addressables 使用箇所のレビュー時

---

## 作業メモ（セッション間引き継ぎ）

```
# 最終更新:
# 担当者:

## 進行中
-

## 次回やること
-

## 判断ログ（なぜこの実装にしたか）
-
```
