# THUTA ZAW — Game Programmer Portfolio (4 Projects)

**Home Hearth → Chroma Painter → Space Shooter → １００年後 (Team Project) → About / Contact** の順に掲載した、日本語・英語対応のポートフォリオサイトです。

## 掲載プロジェクト

1. **Home Hearth** — オープンソースのC++ / DirectX 11協力型ゲーム「Homehearth」（BTH学生チーム, MIT）のフォーク。本人の改修（スナップショット補間、描画スレッドの同期修正、起動クラッシュ修正、ゲーム中の設定画面）を紹介し、GitHub（https://github.com/THUTAZAW29/Homehearth）へリンク。HAL東京・HAL名古屋・HAL大阪の3校対抗コンテストでの技術力賞と、進級制作展（HAL EVENT WEEK）での独創力賞を記載。
2. **Chroma Painter** — C++ / DirectX 2D。色で足場の性質を変える2Dプラットフォームゲーム。ソースコードを確認した技術解説、スクリーンショット、YouTube動画を掲載。
3. **Space Shooter** — Unity 6 / C#、2Dシューティング。HP・エネルギー、ウェーブ管理、オブジェクトプールなどを、Unity Inspector画像とゲーム画面に基づいて紹介。
4. **１００年後 (100 Years Later)** — Unityを使用したグループゲーム企画。本人の担当は**プレイヤー移動の実装とマップ設計**。Miroの企画資料から、ストーリー、4つのステージ案、チーム全体で検討しているMemory Rewind / Memory Steal / Memory Policeのコンセプトを紹介。

## 追加したグループ制作ページ

- `100-years.html` — 日本語の詳細ページ
- `100-years-en.html` — 英語の詳細ページ
- `team-project.css` — グループ制作セクションと詳細ページのスタイル
- `assets/100-years-*.webp` — 本人が共有したMiro企画ボードのスクリーンショットをWebP形式に最適化した画像

**個人の担当として記載しているのは、本人が確認したUnityでのプレイヤー移動とマップ設計です。** ストーリー、Memory Rewind、Memory Steal、Memory Police AIなどはMiroの企画資料に記載されたチーム全体のコンセプトとして紹介しています。すべてが完成・実装済みであるとは記載していません。

## ファイル構成

- `index.html` / `index-en.html` — 日本語・英語のホームページ
- `chroma-painter.html` / `chroma-painter-en.html` — Chroma Painter詳細
- `space-shooter.html` / `space-shooter-en.html` — Space Shooter詳細
- `100-years.html` / `100-years-en.html` — １００年後チーム企画の詳細
- `style.css`, `space.css`, `chroma-detail.css`, `team-project.css`, `language.css` — スタイル
- `script.js`, `video-embed.js` — ナビゲーション、画像拡大、動画表示
- `assets/` — ゲーム画像とMiro企画ボード画像
- `THUTA_ZAW_Portfolio.pdf` — Home Hearthのポートフォリオ資料（9ページ。原作チームのクレジット、私の改修3件の解説とコード、コミット一覧、GitHubリンクを掲載）

## 公開・提出に関する注意

- この公開用パッケージに、住所・電話番号・生年月日を含む履歴書PDFは入れていません。履歴書は企業の公式応募フォームなどで非公開に提出してください。
- Windowsビルド、C++ソース、Unityプロジェクトは応募先の提出方法に合わせて別途共有してください。
- `１００年後` のページは企画・設計中の内容を紹介しています。ゲームビルドや実装済み機能の証明ではありません。
- Space Shooterの技術内容は、以前共有されたUnity EditorのInspector画像とプレイ画面を根拠とし、Unityの編集可能なC#プロジェクト全体を確認したという意味ではありません。
- 公開前に、Miroにある画像や参考素材をウェブで公開・再配布してよいか、チームメンバーにも確認してください。

## GitHub Pagesへの更新

1. ZIPを解凍し、中身を既存の `THUTAZAW29.github.io` リポジトリのルートにアップロードします。
2. 既存ファイルは同じパスの新しい版に置き換えます。`assets/` の既存ファイルと今回追加した `100-years-*.webp` を同じフォルダに入れてください。
3. `Settings → Pages` は `main` / `/(root)` のままにします。
4. Commit後にGitHub Pagesのデプロイ完了を待ち、`Ctrl + Shift + R` で再読み込みします。

日本語トップ: `https://thutazaw29.github.io/`
英語トップ: `https://thutazaw29.github.io/index-en.html`
