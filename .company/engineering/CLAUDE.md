# 開発

## 役割
技術ドキュメント、設計書、デバッグログを管理する。

## ルール
- 技術ドキュメントは `docs/topic-name.md`
- デバッグログは `debug-log/YYYY-MM-DD-issue-name.md`
- デバッグのステータス: open → investigating → resolved → closed
- バグ修正時は「再発防止」セクションを必ず記入
- 技術的な意思決定は secretary/notes/ に意思決定ログとして残す

## 設計書作成ルール

### ファイル命名
- 基本設計書: `docs/[feature]-basic-design.md`
- 詳細設計書: `docs/[feature]-detailed-design.md`

### 設計書作成の7原則（調査結果より）

> 根拠: `research/topics/claude-code-optimal-request-format.md`

1. **`@ファイルパス` で参照先を明示する** — Claude が必要時だけ読み込み、コンテキストを節約
2. **実行可能な検証コマンドを必ず含める** — 自己検証により品質が劇的に向上
3. **番号付きタスク・1タスク1ファイル** — Bullet = チェックボックス、実行順序が明確
4. **実際のコード（型付きシグネチャ）で仕様を書く** — 擬似コード禁止
5. **`IMPORTANT:` で制約を強調する** — 長い文中でも守られやすい
6. **冒頭に「読むべきファイル」セクションを置く** — Exploreフェーズを設計書が代替
7. **完了条件はテスト/コマンドベースで書く** — 主観的な確認を排除

---

### 基本設計書（-basic-design.md）テンプレート

````markdown
# 基本設計書: [機能名]

> **Claude Code への依頼として使用できます。**
> まずこのドキュメントを読み、次に「最初に読むべきファイル」を確認してから実装に進んでください。

## 概要
[何を・なぜ作るか。1〜3文で]

## 最初に読むべきファイル
<!-- @記法でClaude Codeが直接読み込めます -->
- @[path/to/file1] — [なぜ読むか・何を確認するか]
- @[path/to/file2] — [なぜ読むか・何を確認するか]

## スコープ

**対象（実装すること）:**
- [機能A]
- [機能B]

**対象外（実装しないこと）:**
- [機能C] — 理由: [なぜ今回は除外するか]

## アーキテクチャ概観

### ファイル構成
| 操作 | ファイルパス | 説明 |
|------|------------|------|
| 新規作成 | `path/to/NewFile.gd` | [役割] |
| 変更 | `path/to/Existing.gd` | [変更内容の概要] |

### データフロー
```
[呼び出し元クラス] --signal_name--> [新規クラス] --method()--> [依存クラス]
```

### 既存パターンの参照
IMPORTANT: 以下の既存実装パターンに必ず従うこと。
- @[path/to/pattern-example.gd] — [このファイルのどの部分を参考にするか]

## 技術方針・根拠
- **採用:** [技術・手法] — 理由: [なぜ選んだか]
- **不採用:** [別の手法] — 理由: [なぜ採用しなかったか]

## 制約・注意事項
IMPORTANT: 以下の制約を必ず守ること。
- [制約1]: [具体的な内容]
- [制約2]: [具体的な内容]

## リスクと対応
| リスク | 影響 | 対応方針 |
|--------|------|---------|
| [リスク1] | [影響範囲] | [対応] |

## 参照
- 詳細設計書: `engineering/docs/[feature]-detailed-design.md`
- 調査文書: `research/topics/[topic].md`
````

---

### 詳細設計書（-detailed-design.md）テンプレート

````markdown
# 詳細設計書: [機能名]

> **このドキュメントをそのままClaude Codeに渡して実装を依頼できます。**
> タスクを上から順に1つずつ実装し、各タスクの完了条件を確認してから次へ進んでください。

## セッション開始手順
1. `/clear` でコンテキストをリセットする
2. 「最初に読むべきファイル」を読み込む
3. タスク1から順番に実装する

## 最初に読むべきファイル
- @[path/to/base-class.gd] — 継承元・基底クラスの確認
- @[path/to/related.gd] — 関連する既存実装の確認
- @engineering/docs/[feature]-basic-design.md — 基本設計の確認

---

## 実装タスク

### タスク 1／[N]: [ファイル名] の [操作]
**対象ファイル:** `path/to/TargetFile.gd` （新規作成 ／ 変更）

**目的:** [このタスクで何を達成するか・1文で]

**実装仕様:**
```gdscript
# path/to/TargetFile.gd
extends ParentClass
class_name NewClass

## 発行するシグナル
signal something_happened(value: int)

## 公開プロパティ
@export var speed: float = 1.0
var current_state: String = "idle"

## 公開メソッド
func initialize(config: Dictionary) -> void:
    # configのキー: "speed"(float), "state"(String)
    pass

func update(delta: float) -> void:
    pass

## 非公開メソッド
func _handle_state_change(new_state: String) -> void:
    pass
```

IMPORTANT: 以下の制約を守ること。
- [制約A]: [具体的な内容]
- [制約B]: 既存の `@[path/to/existing.gd]` と同じパターンで実装すること

**このタスクの完了確認:**
- [ ] `path/to/TargetFile.gd` が作成・変更されている
- [ ] Godotエディタでシーン `path/to/Scene.tscn` を開いてエラーが出ないこと

---

### タスク 2／[N]: [ファイル名] の [操作]
**対象ファイル:** `path/to/AnotherFile.gd` （変更）

**目的:** [このタスクで何を達成するか・1文で]

**変更箇所:**
```gdscript
# 変更前（path/to/AnotherFile.gd の _ready 関数）
func _ready() -> void:
    existing_code()

# 変更後
func _ready() -> void:
    existing_code()
    new_instance = NewClass.new()          # 追加
    new_instance.something_happened.connect(_on_something)  # 追加
```

**このタスクの完了確認:**
- [ ] 変更箇所が反映されている
- [ ] 既存の動作に影響がないこと

---

## シグナル接続マップ
| 発行元クラス | シグナル | 接続先クラス | ハンドラメソッド | 接続箇所 |
|------------|---------|------------|--------------|---------|
| `NewClass` | `something_happened` | `OtherClass` | `_on_something` | `OtherClass._ready()` |

## エッジケース対応
| ケース | 期待される動作 | 実装方針 |
|--------|-------------|---------|
| [入力がnullのとき] | [エラーを出さず無視] | [null チェックを先頭に入れる] |
| [同時に2回呼ばれたとき] | [2回目を無視] | [フラグで制御] |

## 全タスク完了後の検証

**動作確認チェックリスト:**
- [ ] [確認1]: [具体的な操作と期待される結果]
- [ ] [確認2]: [具体的な操作と期待される結果]
- [ ] 既存機能のリグレッションがないこと: [確認手順]

**検証コマンド（存在する場合）:**
```bash
# 例: テスト実行
[test command]

# 例: 静的解析
[lint command]
```

## 参照
- 基本設計書: @engineering/docs/[feature]-basic-design.md
- 調査文書: @research/topics/[topic].md
````

---

## フォルダ構成
- `docs/` - 技術ドキュメント・設計書（基本設計・詳細設計含む）
- `debug-log/` - デバッグ・バグ調査ログ
