# Task examples / 依頼例

Copy one example and adapt the numbers and constraints to your project.

必要な例だけをコピーし、数値や条件を自分の案件に合わせてください。

## 1. Diagnosis only / 原因の調査だけ

> The list count differs from the CSV row count. Isolate the discrepancy with synthetic data. Separate observations from hypotheses. Leave code and data unchanged.

> 一覧の件数とCSVの行数が違います。架空データで差が出る条件を絞り、確認できたことと仮説を分けてください。コードとデータは変更しないでください。

## 2. Bug fix / 不具合の修正

> An item costs 500 cents. Quantity zero currently adds 500 cents. Fix the calculation. Check zero, omitted, and three units before and after. Expect 0, 500, and 1500 cents respectively.

> 単価500円の商品で、数量がゼロのときに500円が加算されます。ゼロなら0円、省略なら500円、3個なら1,500円になるように直し、同じ3例で修正前後を検証してください。

## 3. Web interaction / Web の操作

> Opening the mobile menu hides the booking button. Keep the destination and colors. Retest at the original width and scroll position, then check desktop navigation. Stop before submitting a booking or publishing.

> スマホでメニューを開くと予約ボタンが隠れます。予約先と既存の配色を保って直してください。問題が出た画面幅とスクロール位置で再確認し、PCでも予約画面まで進めるか試してください。予約の確定や公開は不要です。

## 4. 3D fabrication / 3D・造形

> Match the bore diameter to the drawing while preserving the base silhouette. Save separate editable and STL copies. Reopen them to check scale, bore, wall thickness, and whether the mesh is closed. Report physical fit only if tested.

> 台座の外形を保ち、穴径を図面に合わせてください。編集用データと印刷用STLを別名で保存し、再読込して縮尺・穴径・肉厚・形状の閉じ具合を確認してください。実物のはめ合いは試せた場合だけ報告してください。

## 5. Video and audio / 映像・音声

> Use the supplied assets for a 15-second vertical clip. Reveal the product on the first downbeat and leave the date readable for the last two seconds. Play the full clip with sound. Compare the frames around each issue at matching timestamps.

> 支給素材で15秒の縦型動画を作ってください。最初の強拍で商品を見せ、最後の2秒は日付を読めるようにしてください。音付きで全編を再生し、違和感のある時刻の前後を修正前後で比較してください。

## 6. Refactoring / 動作を保つ改修

> Consolidate duplicate pricing logic. Record normal, discount boundary, and rounding cases first. Check the same outputs after the change. Report suspected issues in existing behavior separately.

> 料金計算の重複を整理してください。通常、割引境界、端数の結果を変更前に記録し、変更後も同じ入力で一致することを確認してください。既存仕様に疑問があれば別件として報告してください。

## 7. Performance / 性能改善

> Measure search time repeatedly with the same device, data, and queries. Report median and spread before and after. Preserve record count, order, and access controls. Treat differences within measurement noise as inconclusive.

> 同じ端末・データ・検索語で一覧の検索時間を複数回測り、改善前後の中央値とばらつきを示してください。件数・並び順・閲覧権限を維持してください。差が測定のばらつきに埋もれる場合は改善と断定しないでください。

## 8. Instruction evaluation / 指示の比較

> Vary one rule while holding the starting state, task, model, and reasoning settings fixed. Include a relevant case and a similar case where the rule should stay inactive. Score actual outputs, diffs, and unnecessary actions. Ask before incurring extra charges.

> 同じ開始状態・依頼文・モデル・推論設定で、候補の指示を一つだけ変えてください。適用すべき例と、似ていても適用すべきでない例を試し、成果物・差分・余計な操作で評価してください。追加費用は事前承認が必要です。

## 9. Time limit and handoff / 時間制限と引き継ぎ

> Update three existing screens to match the specification. Exercise primary actions and error states. Spend at most 90 minutes. No extra charges or publishing. If interrupted, record verified results, evidence locations, remaining work, and the next step.


> 既存の3画面を仕様に合わせ、各画面の主要操作とエラー表示を試してください。上限は90分、追加費用と公開は不可です。途中で終了するときは、検証済みの結果、証拠の場所、残件と再開時の一手を残してください。
