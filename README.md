# AtelierLifeBug

https://github.com/yito000/AtelierLifeBug-pub/releases/tag/release

AtelierLifeBug は Unreal Engine 5.7 を使った映像制作・映像内ゲーム撮影用プロジェクトです。

UE5 上で動くシンプルなゲームプレイ、フェーズ切り替え、HUD/Input 切り替え、Cinematic Capture による撮影プロファイル管理を組み合わせ、映像素材やゲーム画面内の演出ショットを作るための作業場として構成しています。

## プロジェクト概要

- UE プロジェクト本体: `src/AtelierLifeBug/AtelierLifeBug.uproject`
- UE バージョン: Unreal Engine `5.7`
- 既定マップ: `/Game/Maps/Top.Top`
- 既定 GameMode: `/Script/AtelierLifeBug.AtelierGameMode`
- C++ モジュール:
  - `AtelierLifeBug`: Runtime モジュール
  - `AtelierLifeBugTests`: Editor Automation Test 用モジュール

このリポジトリには CCGS / Codex 用の開発支援ファイルも含まれていますが、ゲーム・映像制作プロジェクト本体は `src/AtelierLifeBug` 以下です。

## 実装概要

### フェーズ制御

`Source/AtelierLifeBug/Public/Atelier/Phase` を中心に、撮影・ゲーム進行中の状態を GameplayTag ベースで切り替える仕組みを実装しています。

- `UAtelierPhaseDefinition`: フェーズごとの Pawn、Input Mapping Context、HUD、既定 Control Mode を定義する DataAsset
- `UAtelierPhaseSubsystem`: 現在フェーズ、フェーズ定義、Runtime Override スタックを管理する WorldSubsystem
- `AAtelierGameMode`: フェーズ定義を登録し、初期フェーズへ遷移する GameMode
- `AAtelierPlayerController`: フェーズ変更に応じて Pawn、Enhanced Input、HUD、入力可否などを適用
- `UAtelierCaptureBridgeSubsystem`: CinematicCapture の撮影ライフサイクルと Atelier 側 Runtime Override を接続

撮影中はプレイヤー入力停止、HUD 非表示、フェーズ遷移ロックなどを Runtime Override として積めるため、通常操作状態と撮影状態を同じレベル内で切り替えやすくしています。

### Cinematic Capture

`src/AtelierLifeBug/Plugins/CinematicCapture` は、このプロジェクト用の撮影支援プラグインです。

- Shot / Render / Variation Profile を DataAsset で管理
- Movie Render Queue と Movie Render Graph の両方に対応
- DataLayer、Actor Visibility、Material Override、Spawner などの Variation Rule を提供
- Runtime / Editor / Core の3モジュール構成
- サンプル・検証用アセットを `Content/CinematicCaptureTest` とプラグイン Content に保持

日常シーンは `UCineShotProfile`、`UCineVariationProfile`、`LevelSequence` に集約し、`/Game/Atelier/Common` 以下の共通アセットを使います。日常シーン用に `UAtelierSceneDefinition` / `AAtelierSceneDirector` / `UCineSceneSetupProfile` を追加せず、日常シーンは GameFeature 化しません。GameFeature Plugin として分離するのはゲーム本体だけです。撮影フローでは撮影前後の Reset を重視し、連続 Preview / Capture に前回状態を残さない方針です。

MRG / DataAsset の詳細は `src/AtelierLifeBug/docs/CinematicCapture/MRG_Asset_Guide.md` を参照してください。

### ゲームプレイ・UI

UE Third Person Template 系の実装をベースに、撮影用の検証に使える小さなゲームプレイ要素を残しています。

- `TP_ThirdPerson`: Third Person ベース実装
- `Variant_Combat`: Combat 検証用の Character、AI、Damageable、HUD、StateTree 関連
- `Variant_Platforming`: Platforming 検証用の Character / GameMode / Input
- `Variant_SideScrolling`: Side Scrolling 検証用の Character、AI、Interactable、UI
- `Debug`: BP デバッグ表示やログ出力用の WorldSubsystem
- `SelectionStateSubsystem`: UI 選択状態を GameInstance 寿命で保持する最小 Subsystem

これらは完成ゲームの本体というより、映像内ゲーム画面や撮影テストに使う素材・挙動確認用の実装です。

## フォルダ構成

```text
src/AtelierLifeBug/
  AtelierLifeBug.uproject        UE プロジェクトファイル
  Config/                        Engine / Input / GameplayTags などの設定
  Content/                       マップ、キャラクター、撮影テスト、フェーズ用アセット
    Atelier/Phase/               フェーズ DataAsset、E2E 用マップ、HUD
    CinematicCaptureTest/        CinematicCapture 検証用マップ、Sequence、Profile
    Maps/                        Top / Main などのエントリマップ
    Variant_Combat/              Combat テンプレート系アセット
    Variant_Platforming/         Platforming テンプレート系アセット
    Variant_SideScrolling/       Side Scrolling テンプレート系アセット
  Source/
    AtelierLifeBug/              Runtime C++ 実装
    AtelierLifeBugTests/         Editor Automation Test
  Plugins/
    CinematicCapture/            撮影プロファイル・MRQ/MRG 連携プラグイン
    BlueprintHandoffExporter/    Blueprint を Markdown / JSON / PlantUML に出力する Editor プラグイン
    VRM4U/                       VRM 関連プラグイン同梱物
  docs/
    CinematicCapture/            撮影アセット・MRG 関連メモ
    Diagrams/                    C++ 構造図・依存図
    Blueprints*/                 Blueprint エクスポート結果
  Scripts/                       C++ 検証・図生成スクリプト
```

リポジトリ直下の `docs/`、`plugins/ccgs-game-studio/`、`production/`、`work/` などは主に AI 開発支援・作業履歴・CCGS 変換資産です。UE プロジェクトを開く場合は `src/AtelierLifeBug/AtelierLifeBug.uproject` を使用します。

## UE 側の依存プラグイン

`AtelierLifeBug.uproject` で有効化している主なプラグインは以下です。

| Plugin | 用途 |
|---|---|
| `ModelingToolsEditorMode` | UE Editor 上でのモデリング支援 |
| `AgentIntegrationKit` | Agent Integration Kit 連携 |
| `BlueprintHandoffExporter` | Blueprint ドキュメント出力 |
| `CinematicCapture` | 撮影プロファイル、Variation、MRQ/MRG 連携 |
| `StateTree` | AI / 状態制御の基盤 |
| `GameplayStateTree` | Gameplay 向け StateTree 連携 |

`CinematicCapture` プラグイン側では `MovieRenderPipeline` を有効化し、`MoviePipelineMaskRenderPass` を optional 依存として扱っています。

`Plugins/VRM4U` はリポジトリに同梱されていますが、現在の `.uproject` では明示的に有効化されていません。VRM モデルの取り込みやキャラクター撮影で使う場合は、UE Editor 側で有効化状態を確認してください。

## C++ モジュール依存

`AtelierLifeBug` Runtime モジュールは主に以下の UE モジュールへ依存しています。

- `Core`
- `CoreUObject`
- `Engine`
- `InputCore`
- `EnhancedInput`
- `GameplayTags`
- `UMG`
- `AIModule`
- `StateTreeModule`
- `GameplayStateTreeModule`
- `CinematicCaptureRuntime`
- `Slate`
- `SlateCore`

`AtelierLifeBugTests` は Editor Automation Test 用に `CinematicCaptureCore` / `CinematicCaptureRuntime` と Runtime モジュール本体へ依存しています。

## 開き方

1. Unreal Engine 5.7 を用意します。
2. `src/AtelierLifeBug/AtelierLifeBug.uproject` を開きます。
3. 初期マップは `/Game/Maps/Top.Top` です。

C++ のビルド検証と図生成は、UE プロジェクトルートから以下を実行します。

```powershell
.\Scripts\VerifyCppAndGenerateDiagrams.bat
```

生成された図は `src/AtelierLifeBug/docs/Diagrams/Generated` に出力されます。
