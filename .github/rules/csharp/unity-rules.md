# Unity コーディング規約

## C# スタイル

- **名前空間**: `ProjectName.Category` 形式で必ず付与
- **クラス名**: PascalCase / インターフェースは `I` プレフィックス
- **privateフィールド**: `_camelCase`、`[SerializeField]` を使いpublicフィールド禁止
- **定数**: `ALL_CAPS` または `PascalCase` の `const` / `static readonly`
- **regionブロック**: 使用禁止（分割で対応）

```csharp
// ✅ Good
namespace MyGame.Gameplay
{
    public class PlayerController : MonoBehaviour
    {
        [SerializeField] private float _moveSpeed = 5f;
        [SerializeField] private Rigidbody _rigidbody;
        private IInputProvider _inputProvider;

        private void Awake() => _inputProvider = GetComponent<IInputProvider>();
    }
}

// ❌ Bad — publicフィールド・名前空間なし・命名規則違反
public class player : MonoBehaviour
{
    public float moveSpeed = 5f;
    public Rigidbody rb;
}
```

## MonoBehaviour ルール

- `Awake()`/`Start()` で重い処理禁止 → `async` 初期化か遅延ロードへ
- `Update()` 内で `GetComponent` / `Find` 系禁止（Awakeでキャッシュ）
- `FixedUpdate()` は物理演算のみ、`LateUpdate()` はカメラ追従のみ
- コルーチンより `UniTask`（`async/await`）を優先

## パフォーマンス必須ルール

```csharp
// ❌ Update内のGC Alloc（禁止）
void Update() {
    var list = new List<Enemy>();            // 毎フレームアロケーション
    var name = "Score: " + score;           // 文字列連結
    enemies.Where(e => e.IsAlive).ToList(); // LINQ
}

// ✅ 事前確保・キャッシュ活用
private readonly List<Enemy> _enemyBuffer = new(32);
private readonly StringBuilder _sb = new();

void Update() {
    _enemyBuffer.Clear();
    _sb.Clear().Append("Score: ").Append(score);
}
```

- **Object Pooling**: 弾・エフェクト・UIアイテムは必ずプール化
- **DrawCall削減**: Static Batching / GPU Instancing / SRP Batcher 活用
- **Physics Layer**: 不要な衝突判定は Layer Collision Matrix で無効化
