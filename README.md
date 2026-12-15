# 少女サクラと不思議のダンジョン v0.173.0

v0.172.0までの累積改善を維持し、ダンジョンの道具袋に「閉じる」ボタンを上端・下端の2か所に配置しました。

## 変更点
- 道具袋パネル最上部（タイトルより上）に「閉じる」ボタンを追加しました。
- 従来の最下部の「閉じる」ボタンも維持しています。
- 上下どちらのボタンでも、同じ既存処理で道具袋を閉じます。
- 道具袋を開いた直後はスクロール位置を最上部に戻し、上端ボタンへフォーカスします。
- 道具使用・装備・床置き・ターン処理・セーブ形式は変更していません。

## 起動ファイル
- `index.html`: GitHub Pages等で開くメイン起動ファイル（今回更新済み）
- `sakura_dungeon_v173.html`: 今回のゲーム本体
- `sakura_dungeon_v173_source.txt`: HTMLソース

## 仕様・検証
- `docs/sakura_dungeon_v173_specification.txt`
- `docs/sakura_dungeon_v173_verification.txt`
- `docs/sakura_v173_test_results.json`
- `docs/run_v173_ui_tests.js`
