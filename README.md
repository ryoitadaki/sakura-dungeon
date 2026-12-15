# 少女サクラと不思議のダンジョン v0.174.0

v0.173.0までの既存改善を維持し、次の3点を修正しました。

## 変更点
- **アイテム演出**：専用の透過Canvasと独立したrequestAnimationFrame描画ループを追加し、通常のゲーム描画に演出が消されないようにしました。キャンバスサイズ・devicePixelRatioの同期、タブ復帰時の再開、アイテム使用・投擲・装備・壺操作・床置きの視覚演出を維持・接続しています。
- **ウルオッター地下水道**：生存同行仲間が4匹未満の場合、ダンジョン選択時に中央モーダルで入場条件を表示します。選択ボタンのcapture phaseと入場関数の双方で判定し、3匹以下はブロック、4匹は許可します。他ダンジョンには影響しません。
- **道具袋**：上端と下端に「閉じる」ボタンを配置。両方とも従来の閉じる処理を使用します。オープン時に最上部へスクロールし、上端ボタンへフォーカスします。

## 起動ファイル
- `index.html`: GitHub Pages等で開くメイン起動ファイル
- `sakura_dungeon_v174.html`: 同一内容の配布用HTML
- `sakura_dungeon_v174_source.txt`: 同一内容のソーステキスト

## 仕様・検証資料
- `docs/sakura_dungeon_v174_specification.txt`
- `docs/sakura_dungeon_v174_verification.txt`
- `docs/sakura_v174_test_results.json`
- `docs/run_v174_regression_tests.js`

## 検証
Node.jsによる38項目の自動回帰テストは全項目合格。Chromiumの実画面E2Eとスマートフォン実機テストは実行環境上で未完了です。詳細は検証レポートを参照してください。
