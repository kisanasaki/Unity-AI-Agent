# Unity スラッシュコマンド

## /unity-new-script `<ClassName>` `<Category>`

新規C#スクリプトを標準テンプレートで作成。

- 名前空間自動付与 / `[SerializeField]` スタイル / `using` 文整理

## /unity-perf-audit

パフォーマンス問題の自動チェック。

- Update内のアロケーション検索
- public フィールド一覧
- Find系メソッドのUpdate内使用検索

## /unity-test `<TargetClass>`

対象クラスの EditMode テストを自動生成。

- `[Test]` / `[UnityTest]` の適切な選択
- Arrange / Act / Assert 構造 / 境界値テストの追加

## /unity-review

`unity-reviewer` エージェントを起動してコードレビュー実行。

## /unity-pool `<ObjectName>`

ObjectPool の実装テンプレートを生成。

- `UnityEngine.Pool.ObjectPool<T>` ベース
- Prefab参照・初期サイズ設定 / Get・Release・Clear のラッパー

## /unity-so `<SOName>`

ScriptableObject の定義テンプレートを生成。

- `[CreateAssetMenu]` 付き
- よく使うフィールド型（int / float / string / Sprite / AudioClip）
