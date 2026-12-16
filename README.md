# 少女サクラと不思議のダンジョン v0.180.0

GitHub Pages向けの単一HTMLゲームです。リポジトリ直下の `index.html` を公開してください。

## 今回の変更
指輪5種類（命の指輪、会心の指輪、しあわせの指輪、ハラモチの指輪、ワナよけの指輪）について、強化値ごとの効果量を個別設定しました。詳細は `docs/sakura_dungeon_v180_specification.txt` を参照してください。

## セーブ互換性
セーブ形式v1、ポータブルバックアップ形式v2を維持しています。

## 検証
`docs/sakura_dungeon_v180_verification.txt` と `docs/sakura_v180_validation_results.json` を参照してください。
ブラウザで起動後、開発者コンソールから `window.runSakuraV180RingEnhancementChecks()` を実行すると指輪強化のゲーム内診断を実行できます。
