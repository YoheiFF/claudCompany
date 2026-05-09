---
created: "2026-05-08"
campaign: "DefenceGame itch.io リリース"
status: planning
period: "2026-05〜"
---

# キャンペーン: DefenceGame itch.io リリース

## 目的
- itch.io でゲームを公開してポートフォリオに掲載
- 将来的な収益化（投げ銭 / 有料）の足がかりを作る

## リリース前チェックリスト

### ゲーム完成度
- [x] 10ウェーブ設計完了
- [x] タワー3種 + アップグレード
- [x] 敵7種（ボス含む）
- [x] タワー売却・ウェーブ予告
- [x] ダメージ数値・ビジュアルフィードバック
- [ ] BGM / SE（後回し可）
- [ ] タイトル画面の見た目改善（任意）

### Godot エクスポート手順
1. **Godot Editor** → Project → Export
2. **Web (HTML5)** プリセットを追加
   - itch.io はブラウザプレイ対応のため Web 版が最も集客しやすい
   - Export Path: `export/web/index.html`
3. **Windows Desktop** プリセットも追加（ダウンロード版）
4. `Export All` を実行

### itch.io ページ設定
- **タイトル**: DefenceGame（後でリネーム可）
- **種類**: HTML5 Game（ブラウザプレイ）+ Windows ダウンロード
- **ジャンル**: Strategy
- **タグ**: tower-defense, strategy, godot, 2d
- **説明文（英語）**:
  ```
  A classic 2D tower defense game built with Godot 4.
  Place Archer, Magic, and Slowing towers to defend against 10 waves of enemies.
  Includes boss waves, split enemies, and shield-bearing goblins.
  Earn stars based on your base HP at the end!
  ```
- **説明文（日本語）**:
  ```
  Godot 4製2Dタワーディフェンス。
  弓・魔法・氷のタワーを配置して10ウェーブを撃退しよう。
  ボス、分裂スライム、シールドゴブリンなど個性的な敵が登場。
  最終HPで星1〜3の評価を獲得！
  ```
- **価格**: 無料（投げ銭あり）を推奨
- **スクリーンショット**: 最低3枚（ゲームプレイ、ボス戦、リザルト画面）

## ポートフォリオへの掲載方法
- GitHub READMEに itch.io リンクを追加
- Twitter/X, Zenn, note でリリース告知
- 「#GodotEngine #インディーゲーム #タワーディフェンス」タグを使用

## KPI
| 指標 | 目標 | 実績 |
|------|------|------|
| itch.io ビュー | 500 | - |
| プレイ数 | 100 | - |
| 投げ銭 | 1件 | - |

## 振り返り
（リリース後に記入）
