---
created: "2026-05-08"
topic: "タワーディフェンスゲームデザイン調査"
status: completed
tags: [tower-defense, game-design, research]
---

# 調査: タワーディフェンスゲームデザイン

## 目的
DefenceGameの再設計に向け、成功しているTDゲームのデザイン要素を調査する。

## 調査内容

### 成功するTDゲームの共通要素

#### 1. タワー設計
- 各タワーに「固有のギミック」を持たせる（単なる強化版ではない）
- Kingdom Rush: 弓・魔法・バリケード・砲台の4系統が基本
- Bloons TD6: 18種類のモンキーが各2系統のアップグレード
- **重要**: 単体高火力・範囲・スロー・バリア（足止め）の4役割が最低限必要

#### 2. 敵バリエーション
- 装甲（物理耐性）・魔法耐性・高速・高HP・グループの組み合わせが基本
- 優れたゲームは「特殊行動」を持つ敵を追加（盾を持つ・死亡時分裂・HP回復・透明化）
- ボス敵は「単体高火力タワー」が有効になる設計が望ましい（AoEに頼りすぎない戦略を強制）
- 敵の視覚的な識別しやすさが重要（色・シルエットで直感的に種類がわかる）

#### 3. ウェーブデザイン
- 序盤: 単一種類でチュートリアル的役割
- 中盤: 複数種類の混在でカウンター戦略を要求
- ボスウェーブ: 高HP + 随伴ユニット（5の倍数波が定番）
- 後半: 速攻敵と重装敵の同時出現でプレイヤーを追い詰める
- **動的難易度調整**: プレイヤーのHP残量に応じてウェーブ強度を微調整する手法も存在

#### 4. 戦略的深度
- タワー配置スロットの制限（スパム防止）→ 配置の意思決定を重視
- アップグレード vs 新設置の選択肢
- リソース管理（いつ使うか）
- 情報の提供: 敵ステータス・タワー射程・ダメージ数値の可視化が重要

#### 5. 現代的なトレンド
- **ローグライト要素**: ウェーブ間にランダムなアップグレード選択（Vampire Survivorsの影響）
- **メタ進行**: ゲームをまたいだ解放要素（新タワー・難易度）
- **マルチパス**: 複数経路の同時防衛で戦略の複雑さを増す

### itch.io インディーTDの傾向
- 独自コンセプト（宇宙・農業・料理など）でジャンルに新鮮さを加えるタイトルが高評価
- シンプルながら深みのある設計が評価される（「10分で始められるが100時間遊べる」）
- Game Jamでの評価基準: 楽しさ・革新性・ビジュアル/サウンド・総合点

### 参考タイトル分析
| タイトル | 特徴 | 参考にすべき点 |
|---------|------|--------------|
| Kingdom Rush | 4タワー×4アップグレード分岐、ボス戦 | 分岐アップグレード、豊富なボス種類 |
| Bloons TD 6 | 18種類×深いアップグレード | タワーの独自性、チャレンジモード |
| Plants vs Zombies | キャラクターの個性、初心者フレンドリー | ビジュアルの明快さ、カウンター関係 |
| Mindustry | リソース生産と防衛の融合 | 独自コンセプト |

## 結論

**DefenceGameに今すぐ追加すべき要素:**
1. TrollBoss実装（HP高・装甲・HP回復能力）
2. Wave 6〜10の敵バリエーション（複数種混在・テーマ付け）
3. 特殊能力持ち敵の追加（最低1〜2種）
4. タワーの明確な役割分担の強化

**将来的に検討すべき要素:**
- ウェーブ間アップグレード選択（ローグライト要素）
- タワーのアップグレード分岐（2択）
- 2面目以降のマップ追加

## ネクストアクション
- [ ] 再設計仕様書の作成（engineering/docs/）
- [ ] TrollBoss実装
- [ ] Wave 6〜10 リデザイン

## 情報源
- [Tower Defense Game Rules (Part 1) - Game Developer](https://www.gamedeveloper.com/design/tower-defense-game-rules-part-1-)
- [Tower Defense Design Guide](https://www.designthegame.com/learning/tutorial/tower-defense-design-guide)
- [What Makes A Good Tower Defense Game? - Stardock](https://www.stardock.com/games/article/495008/siege-of-centauri-dev-journal-what-makes-a-good-tower-defense-game)
- [Optimizing Tower Defense for FOCUS and THINKING - Defender's Quest](https://www.fortressofdoors.com/optimizing-tower-defense-for-focus-and-thinking-defenders-quest/)
- [Kingdom Rush level design analysis - Game Developer](https://www.gamedeveloper.com/design/kingdom-rush---the-wonderful-campaign-level-design)
- [The Metrics Behind Successful Tower Defense Games - GameAnalytics](https://www.gameanalytics.com/blog/metrics-behind-successful-tower-defense-games)
