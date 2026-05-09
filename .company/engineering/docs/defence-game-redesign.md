---
created: "2026-05-08"
topic: "DefenceGame 再設計仕様"
type: technical-doc
tags: [godot4, tower-defense, redesign]
---

# DefenceGame 再設計仕様

## 設計方針
調査結果より「タワーの役割分担の明確化」「敵のバリエーション」「ウェーブのテーマ化」の3点を優先する。
既存アーキテクチャ（Enemy基底・Tower基底）は維持し、拡張で対応する。

---

## 1. 敵の再設計

### 既存敵の役割整理
| 敵 | 役割 | 調整方針 |
|----|------|---------|
| Slime | 入門・大量出現 | 現状維持 |
| Goblin | 標準バランス型 | 現状維持 |
| ArmoredGoblin | 物理耐性（装甲） | 現状維持 |
| Scout | 高速突破型 | 現状維持（HPは低く設定） |

### 新規追加敵（優先度順）

#### TrollBoss（P1 必須・Wave5ボス）
```gdscript
# scripts/enemies/TrollBoss.gd
enemy_name = "トロルボス"
max_hp = 500.0
move_speed = 35.0
gold_reward = 30
base_damage = 5
armor = 5.0
# 特殊: HP30%以下でHPを毎秒10回復するリジェネ発動
```
- 高HP・重装甲・低速
- HP30%以下でリジェネ開始（プレイヤーへのプレッシャー）
- 随伴ゴブリンで単体集中を妨害

#### ShieldGoblin（P2 推奨・Wave7〜）
```gdscript
# scripts/enemies/ShieldGoblin.gd
enemy_name = "盾ゴブリン"
max_hp = 80.0
move_speed = 55.0
# 特殊: 最初の1回の攻撃を無効化するシールド
```
- 1発無効化シールド → 単体高火力タワーの価値を上げる

#### SplitSlime（P2 推奨・Wave6〜）
```gdscript
# scripts/enemies/SplitSlime.gd
enemy_name = "分裂スライム"
max_hp = 100.0
move_speed = 50.0
# 特殊: 死亡時にSlime×2を同じ位置にスポーン
```
- AoEタワー（MagicTower）の価値を高める

---

## 2. タワーの再設計

### 既存タワーの調整
| タワー | 現状 | 調整 |
|--------|------|------|
| ArcherTower | 50G 15dmg | 現状維持。汎用単体DPS |
| MagicTower | 80G 25dmg AoE | 現状維持。範囲特化 |
| SlowerTower | 60G 5dmg スロー | 現状維持。ユーティリティ |

### 新規タワー案（将来）

#### CannonTower（砲台）
- 100G・50dmg・低射速・貫通射撃（列上の全敵にダメージ）
- ArmoredGoblinに有効な装甲無視効果

---

## 3. ウェーブ再設計（10ウェーブ）

調査より「ウェーブにテーマを持たせる」「後半は複数種混在」が重要。

```gdscript
# WaveManager._build_wave_data の改訂版
match wave:
    1:  # チュートリアル: スライムのみ
        data.append({"type": "slime", "path": "A", "count": 6, "interval": 1.2})
        data.append({"type": "slime", "path": "B", "count": 6, "interval": 1.2})
    2:  # スピード入門: ゴブリン
        data.append({"type": "goblin", "path": "A", "count": 8, "interval": 1.0})
        data.append({"type": "goblin", "path": "B", "count": 8, "interval": 1.0})
    3:  # 装甲入門: 装甲ゴブリン
        data.append({"type": "armored_goblin", "path": "A", "count": 5, "interval": 1.5})
        data.append({"type": "armored_goblin", "path": "B", "count": 5, "interval": 1.5})
    4:  # 速攻: スカウト大量
        data.append({"type": "scout", "path": "A", "count": 12, "interval": 0.4})
        data.append({"type": "scout", "path": "B", "count": 12, "interval": 0.4})
    5:  # ボスウェーブ1: トロルボス + 随伴
        data.append({"type": "troll_boss", "path": "A", "count": 1, "interval": 0.5})
        data.append({"type": "goblin", "path": "A", "count": 5, "interval": 0.7})
        data.append({"type": "goblin", "path": "B", "count": 5, "interval": 0.7})
    6:  # 分裂: 分裂スライム（AoE必須）
        data.append({"type": "split_slime", "path": "A", "count": 6, "interval": 1.2})
        data.append({"type": "split_slime", "path": "B", "count": 6, "interval": 1.2})
    7:  # 混成: 装甲 + スカウト同時
        data.append({"type": "armored_goblin", "path": "A", "count": 6, "interval": 1.2})
        data.append({"type": "scout", "path": "B", "count": 10, "interval": 0.5})
    8:  # 盾: 盾ゴブリン（単体DPSが必要）
        data.append({"type": "shield_goblin", "path": "A", "count": 8, "interval": 1.0})
        data.append({"type": "shield_goblin", "path": "B", "count": 8, "interval": 1.0})
    9:  # カオス: 全種混在
        data.append({"type": "split_slime", "path": "A", "count": 4, "interval": 1.0})
        data.append({"type": "armored_goblin", "path": "B", "count": 4, "interval": 1.2})
        data.append({"type": "scout", "path": "A", "count": 8, "interval": 0.5})
        data.append({"type": "shield_goblin", "path": "B", "count": 4, "interval": 1.0})
    10: # ファイナル: トロルボス×2 + 全種
        data.append({"type": "troll_boss", "path": "A", "count": 1, "interval": 1.0})
        data.append({"type": "troll_boss", "path": "B", "count": 1, "interval": 1.0})
        data.append({"type": "scout", "path": "A", "count": 8, "interval": 0.5})
        data.append({"type": "split_slime", "path": "B", "count": 4, "interval": 1.0})
```

---

## 4. 実装優先度

| 優先度 | 対応内容 | 工数目安 |
|--------|---------|---------|
| P1 | TrollBoss スクリプト + シーン作成 | 小 |
| P1 | WaveManager ウェーブデータ更新 | 小 |
| P2 | SplitSlime（死亡時分裂ロジック） | 中 |
| P2 | ShieldGoblin（シールドロジック） | 中 |
| P3 | CannonTower 追加 | 中 |
| P4 | BGM/SE | 大 |

---

## 参考
- 調査文書: `research/topics/tower-defense-game-design.md`
- 現状分析: `engineering/docs/defence-game-overview.md`
