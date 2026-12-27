# NIDMEGENT OFFICIAL STORE - redesign

## 更新内容
- 参考サイトのような、白を基調にしたクリーンなオンラインストア構成
- 上部ナビゲーション、ヒーロー、PICK UP、カテゴリー、商品一覧、ABOUT、ご購入案内
- PC / スマートフォン対応
- 既存の Apps Script 商品API・商品検索・カテゴリー絞り込み・詳細モーダル・外部販売先リンクを維持
- 管理画面（admin.html / admin.js）は変更していません

## GitHub Pagesへの反映
1. ZIPを展開
2. `index.html`、`style.css`、`script.js`、`logo.png` を現在のGitHubリポジトリの同名ファイルと置き換える
3. `admin.html` と `admin.js` はそのまま維持
4. GitHubへ commit / push
5. 公開ページを再読み込み（必要なら強制再読み込み）

## 商品表示について
商品は既存のApps Script APIから取得します。Productsシートに公開設定済みの商品がない場合、商品一覧は空になります。管理画面から商品を登録し、「商品を公開する」をONにしてください。

## 注意
- Apps ScriptのURLは既存の `script.js` に設定済みのものを維持しています。
- Apps ScriptのCode.gsはこのZIPでは変更していません。
- `logo.png` は既存ファイルをそのまま使用しています。
