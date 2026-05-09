---
created: "2026-05-08"
topic: "DefenceGame 技術概要"
type: technical-doc
tags: [godot4, tower-defense, gdscript]
---

# DefenceGame 技術概要

## 概要
Godot 4 / GDScript製タワーディフェンス。
パス: `C:\DefenceGame`

## アーキテクチャ

### シングルトン
- `GameManager` — ゴールド・BaseHP・ウェーブ番号・星評価。シグナルベースでHUDに通知。

### 主要スクリプト

| ファイル | 役割 |
|---------|------|
| `managers/Main.gd` | メインシーン。パス生成・グリッド初期化・タワーパレット構築 |
| `managers/WaveManager.gd` | ウェーブデータ管理・敵スポーン制御 |
| `managers/GameManager.gd` | ゲーム状態シングルトン |
| `MapGrid.gd` | 20×11グリッド描画・occupied管理 |
| `ui/TowerPlacementController.gd` | タワー設置UI（ゴースト表示付き） |
| `ui/HUD.gd` | ゲームUI全般 |
| `towers/Tower.gd` | タワー基底クラス（射程・攻撃・アップグレード） |
| `enemies/Enemy.gd` | 敵基底クラス（移動・HP・スロー・装甲） |

### タワー仕様

| 種類 | コスト | ダメージ | 射程 | 速度 | 特殊 |
|------|--------|---------|------|------|------|
| ArcherTower | 50G | 15 | 120 | 1.2/s | - |
| MagicTower | 80G | 25 | 100 | 0.8/s | 範囲攻撃(r=60) |
| SlowerTower | 60G | 5 | 110 | 1.0/s | スロー40% 2.5秒 |

### 敵仕様

| 種類 | HP | 速度 | 報酬 | 特殊 |
|------|-----|------|------|------|
| Slime | 40 | 60 | 5G | - |
| Goblin | - | - | - | スクリプトあり |
| ArmoredGoblin | - | - | - | armor属性あり |
| Scout | - | - | - | 高速想定 |
| TrollBoss | **未実装** | - | - | Wave5ボス |

### ウェーブデータ（WaveManager._build_wave_data）

| Wave | 内容 |
|------|------|
| 1 | スライム×5 × 2経路 |
| 2 | ゴブリン×6 × 2経路 |
| 3 | 装甲ゴブリン×4 × 2経路 |
| 4 | スカウト×10 × 2経路 |
| 5 | **TrollBoss×1（未実装）** + ゴブリン×4 × 2経路 |
| 6〜10 | ゴブリンのみ（単調） |

## 既知の問題

### P1: TrollBoss シーン/スクリプト未作成
- `WaveManager._build_wave_data` の wave 5 で `troll_boss` を参照
- 対応するシーン・スクリプトが存在しない
- Wave 5 でボスが出現せず、ゲームバランスが崩れる

### P2: Wave 6〜10 のバリエーション不足
- デフォルトケースでゴブリンのみをスポーン
- 後半ウェーブが単調になる
