# F案（A×Eミックス）を Shopify に反映する手順（新しいセッション用）

ブランチ claude/fervent-albattani-tqdqh0 の shopify/theme-f/ にファイル一式あり。

1. Shopify 接続を確認（get-shop-info → wakabafarm.com）
2. themeDuplicate(id:"gid://shopify/OnlineStoreTheme/196343366000", name:"若葉農園 F案（A×Eミックス）")  ※E案を複製。公開中テーマには触らない
3. メニュー old-shop-cats を作成：すべての商品 /collections/all、にんじんジュース・調味料・麦茶・ドリンク（コレクションID 655754002800 / 655754166640 / 655754428784 / 655756132720）
4. themeFilesUpsert で F テーマへアップロード（ファイル名の "__" は "/" に置換）
   sections/wakaba-old-header.liquid, wakaba-old-style.liquid, wakaba-old-home.liquid, wakaba-old-footer.liquid, wakaba-old-collection.liquid
   → templates/index.json, templates/collection.json
   checksumMd5 をローカルの md5 と照合
5. https://wakabafarm.com/?preview_theme_id=<新ID> と /collections/all をPC・スマホでスクリーンショット確認
6. プレビューURLを報告
