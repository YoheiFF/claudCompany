---
created: "2026-05-08"
topic: "Claude Code への最適な開発依頼フォーマット"
status: completed
tags: [claude-code, best-practices, design-doc]
---

# 調査: Claude Code への最適な開発依頼フォーマット

## 目的
設計部門が作成する設計書を、Claude Code への開発依頼として最大限機能させるための
フォーマット・構成ルールを明らかにする。

---

## 調査結果

### 1. コンテキストウィンドウが最大の制約

> "Most best practices are based on one constraint: Claude's context window fills up fast,
> and performance degrades as it fills."
> — Claude Code 公式ドキュメント

**設計書への示唆:**
- 1つの設計書に詰め込みすぎない。タスクは分割して1ファイル1変更を目安にする
- `@path/to/file` 記法でファイル参照を明示 → Claude が必要時だけ読み込む
- 長い説明文より箇条書き（bullet）を優先する

### 2. 「探索→計画→実装」の順序を明示する

公式推奨ワークフロー:
```
1. Explore（plan modeでファイルを読む・質問する）
2. Plan（実装計画を作る）
3. Implement（コードを書く・テストを通す）
4. Commit（PR作成）
```

**設計書への示唆:**
- 設計書の冒頭に「まず読むべきファイル」を `@` 記法で列挙する
- 設計書自体が「Explore済みの成果物」であることを示す
- 実装タスクを「Plan → Implement」の順に番号付きで記述する

### 3. 検証条件が最も高いレバレッジ

> "Claude performs dramatically better when it can verify its own work."
> "This is the single highest-leverage thing you can do."

良い例:
```
write a validateEmail function.
example test cases: user@example.com → true, invalid → false.
run the tests after implementing.
```

悪い例:
```
implement a function that validates email addresses
```

**設計書への示唆:**
- 完了条件は「実行できる確認手順」で書く（テストコマンド・期待出力）
- 可能なら `Bash` コマンドで確認できる形にする
- 「動くように見える」ではなく「テストが通る」「コマンドが成功する」を基準にする

### 4. ファイル参照は `@` 記法を使う

Claude Code では `@path/to/file` でファイルを直接参照できる。
設計書内で使うと Claude が自動的に読み込む。

```markdown
## 最初に読むべきファイル
- @scripts/enemies/Enemy.gd — 基底クラス（継承元）
- @scripts/managers/WaveManager.gd — 敵の登録フロー
```

### 5. 重要な制約は `IMPORTANT:` / `YOU MUST` で強調

> "You can tune instructions by adding emphasis (e.g., 'IMPORTANT' or 'YOU MUST')
> to improve adherence."

**設計書への示唆:**
- 守らないと問題になる制約は `IMPORTANT:` で始める
- 「やってはいけないこと」を明示する（否定形で書く）

### 6. PRD / 設計書の推奨構成要素

以下がClaude Codeで機能するPRDの必須要素（chatprd.ai, Medium記事より):
1. **Problem Statement** — 何を解決するか
2. **Explicit file structure** — 作成・変更するファイルのパス一覧
3. **Coding patterns** — 従うべき既存パターンの参照
4. **API contracts** — 関数シグネチャ・入出力の例
5. **Test cases** — ユニット/統合テストのケース
6. **Sequenced build order** — 実装の順番（依存関係順）
7. **Verification commands** — 完了を確認するコマンド

### 7. 1タスク = 1ファイル変更・原子的に分割

> "Bullets act like discrete checkboxes Claude can 'tick' in its implementation."

- 段落（文章）ではなく箇条書きで要件を列挙
- 1つのタスクに複数ファイルを混ぜない
- 依存関係のあるタスクは順番を明示する

### 8. Writer/Reviewer パターン

実装後に別セッションでレビューさせると品質が上がる。
設計書に「レビュー指示」セクションを用意しておくと活用しやすい。

---

## 結論：設計書フォーマットの原則（優先順）

| # | 原則 | 理由 |
|---|------|------|
| 1 | `@ファイルパス` で参照先を明示 | Claude が必要時だけ読み込み、コンテキストを節約 |
| 2 | 実行可能な検証コマンドを必ず含める | 自己検証により品質が劇的に向上 |
| 3 | 番号付きタスク・1タスク1ファイル | Bullet = チェックボックス、実行順序が明確 |
| 4 | 実際のコード（シグネチャ・型付き）で仕様を書く | 擬似コードは解釈ブレを起こす |
| 5 | `IMPORTANT:` で制約を強調 | 長い説明の中でも守られやすい |
| 6 | 設計書冒頭に「読むべきファイル」セクション | Explore フェーズを設計書が代替する |
| 7 | 完了条件はテスト/コマンドベースで書く | 主観的な「動くように見える」を排除 |

---

## ネクストアクション
- [x] 設計書テンプレートを上記原則で全面更新（engineering/CLAUDE.md）

## 情報源
- [Best practices for Claude Code - 公式ドキュメント](https://code.claude.com/docs/en/best-practices)
- [Using spec-driven development with Claude Code - Medium](https://heeki.medium.com/using-spec-driven-development-with-claude-code-4a1ede5d9f29)
- [Best Practices for Using PRDs with Claude Code](https://www.chatprd.ai/learn/PRD-for-Claude-Code)
- [Claude Code Best Practices: 12 Patterns Agentic Engineers Use](https://levelup.gitconnected.com/claude-code-best-practices-12-patterns-agentic-engineers-use-65264e3eb919)
- [Spec-driven development workflow - GitHub](https://github.com/Pimzino/claude-code-spec-workflow)
