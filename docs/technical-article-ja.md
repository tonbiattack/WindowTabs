# 別アプリのウィンドウをタブでまとめるWindowTabsの実装を読む

## はじめに

ブラウザーのタブは、同じアプリの中で表示を切り替えます。一方、別々のアプリのウィンドウを一つのタブ列で扱うには、対象ウィンドウの移動、前面・背面、終了といった変化を外側から追う必要があります。

この記事では[WindowTabs](https://github.com/standard-software/WindowTabs)の実装を読み、Windowsのイベント通知を受ける仕組みと、ウィンドウ位置を調整する際の境界を整理します。タブの表示自体だけでなく、通知の購読解除や座標計算をどうテストしているかも扱います。

WindowTabsは私が最初から開発したアプリではありません。元のWindowTabsを複数の開発者がフォークし、[Standard-Software版](https://github.com/standard-software/WindowTabs)をSatoshi Yamamotoさんが保守しています。私の[フォーク](https://github.com/tonbiattack/WindowTabs)では、既存機能を使った画像ビューアーの設定と確認結果を[PR #2](https://github.com/tonbiattack/WindowTabs/pull/2)として記録しました。この記事はそのフォークのコミット[`4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7`](https://github.com/tonbiattack/WindowTabs/tree/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7)を読むもので、以下の仕組みを私自身が新規実装したという意味ではありません。

## 別々のウィンドウに共通のタブ操作を付ける

WindowTabsの本体はF#を中心に実装され、Win32 APIを呼び出すC#の補助コードとWindows Formsを使います。プロジェクトの対象は[.NET Framework 4.7.2](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/WtProgram.fsproj#L1-L12)です。READMEではWindows 10・11を対象に、MSIとZIPでの配布を案内しています。技術を選んだ当時の理由までは確認できていません。

```mermaid
flowchart LR
  Windows[管理対象のウィンドウ] -->|WinEvent| Pump[専用メッセージループ]
  Pump --> Hub[購読管理と振り分け]
  Hub -->|非同期通知| Groups[グループのスレッド]
  Groups --> Tabs[タブ表示と操作]
  Groups --> Placement[対象ウィンドウの位置調整]
```

ここでは、アプリを別のプロセスとして保ったまま、ウィンドウをグループとして扱います。[画像ビューアーの確認記録](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/docs/image-viewer-tabs.ja.md#L75-L95)には、特定のWindows 11環境でペイントやフォトの複数ウィンドウをグループ化した結果があります。フォトが画像ごとに別ウィンドウを開くかはバージョンに依存するため、同じ操作が常に同じタブ数になるとは限りません。

## WinEventを専用スレッドで受けて振り分ける

[WinEventHooks](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/Win32.fs#L102-L169)は`SetWinEventHook`でWindowsの通知を登録します。コールバックのデリゲートは`GCHandle`で保持し、`UnhookWinEvent`が成功したときに解放します。解除に失敗したフックを無条件に解放せず、所有したままにする実装です。

フックの登録と管理は、UIやタブグループとは別の[WinEventPump](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/Invoker.fs#L167-L200)で行います。購読者への処理は、購読時に取得した`Invoker`へ`BeginInvoke`を使って非同期に渡します。これによりフックの受信処理と、グループ側の状態更新を同じコールスタックに置かない構成です。

[WinEventHub](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/WinEventHub.fs#L35-L79)は、イベント番号に加えてウィンドウハンドル、スレッド、プロセスの条件で購読先を絞ります。登録条件が変わったときはフックを組み替えますが、通知の切り替え時には短い重複が起こり得ます。古いフックを500ミリ秒後に解除する経路も、ネイティブの通知キューが完全に空になる保証ではありません。

イベントが届いたことは、対象ウィンドウの現在の状態がその通知と一致する保証ではありません。別のアプリは通知後にも状態を変えられます。そのため、通知をきっかけとして扱い、必要な場面で現在の状態を読み直す設計になっています。

## 解除済みの購読に古い通知を渡さない

通知を非同期でUI側へ送ると、処理がキューに入った後で購読が解除される場合があります。解除時にフックを外すだけでは、すでに送った処理を取り消せません。

[QueuedSubscription](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/QueuedSubscription.fs#L6-L18)は、解除されたかを`Interlocked.Exchange`で先に記録し、ネイティブの解除処理は登録と同じキューへ送ります。

```fsharp
let active() = Volatile.Read(&disposed) = 0
// 登録前に解除された場合は購読しない
post (fun () -> if active() then subscription <- Some(subscribe active))
```

[通知の配送側](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/Win32.fs#L190-L219)も、受信側へ送る前と実際に実行する前に`active()`を確認します。さらに全体の無効化と再有効化をまたいだ古い通知は、世代番号で判別します。ただし、すでに実行を開始した処理を遡って取り消す仕組みではありません。

実際のOSフックを登録しなくても、[テスト](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/QueuedSubscription.Tests.fsx#L9-L34)では登録前の解除、配送可否の即時変更、解除処理が一度だけ実行されることを確認できます。別の[Hubテスト](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/WinEventHub.Tests.fsx#L35-L79)は登録関数や時刻を差し替え、共有フックの振り分けを検証しています。いずれもネイティブの配送順序そのものを実測するテストではありません。

## グループ内の位置変更をウィンドウごとに直列化する

ウィンドウをまとめた後は、前面のウィンドウに合わせて他のメンバーの位置も調整します。対象アプリが応答中とは限らないため、すべてを同じ処理として扱うと一つの移動が他の操作を待たせる可能性があります。

[FollowerPlacementQueue](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/FollowerPlacementQueue.fs#L12-L38)は、ウィンドウハンドルごとに処理を直列化し、まだ実行されていない要求は新しいものに置き換えます。リビジョンを比較して古い要求を実行しないようにしています。ただし、すでにネイティブ操作を始めた処理を強制停止するものではありません。

対象ウィンドウが消えた場合に加え、ハンドルの再利用を考慮してプロセスIDとスレッドIDを再確認します。移動元の位置がスナップショットから変化した場合や、DPI・モニターなどの条件が変わった場合は、グループ側へ戻して現在の状態から補正する経路があります。[呼び出し元](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/WindowGroup.fs#L2528-L2581)は再試行を無限に繰り返さないよう、同期処理で一度補正します。

非同期経路はすべての移動に使うわけではありません。前面かどうか、最小化、共有デスクトップ、DPI、モニターなどの条件を確認し、適用できない場合は別経路へ進みます。別アプリの応答やOSの制約まで、このキューが解決するわけではありません。

## スナップ先の計算をOS操作から分ける

[SnapGeometry](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Shared/SnapGeometry.fs#L41-L60)は作業領域の2本の対角線を基準に、マウス位置が左右上下のどの領域に入るかを決めます。座標はデバイスピクセルで扱い、負の座標や大きな値でも差分と積があふれにくいよう、演算前に`decimal`へ変換しています。

```fsharp
let px = decimal x - decimal areaX
let py = decimal y - decimal areaY
let d1 = px * h - py * w
let d2 = px * h + py * w - w * h
```

対角線上は左右を優先し、中央の交点では右を選びます。計算をWindows APIから分けたことで、[テスト](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/Tools/SnapGeometry.Tests.fsx#L29-L98)では縦長画面、境界上、負の座標、大きな座標をウィンドウを動かさずに確認できます。

実際の配置では[タブ用の余白](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/Desktop.fs#L220-L259)も考慮します。また、[マニフェスト](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/WtProgram/app.manifest#L5-L31)では`asInvoker`とPer-Monitor DPIの設定を宣言しています。純粋な座標テストが通っても、異なるDPIの画面や対象アプリで実際に意図した位置に置けることまでは証明できません。

## テストと実機確認の範囲

記事の作成時に`dotnet fsi`で、WinEventHubの70チェック、QueuedSubscriptionの8チェック、SnapGeometryの118チェックを実行し、いずれも成功しました。OSフックは差し替えで検証しており、WindowTabsの起動、別アプリの操作、インストーラーや全テストの確認は行っていません。今回の作業ではビルドやパフォーマンス比較も行っていません。

一方、[画像ビューアーの検証記録](https://github.com/tonbiattack/WindowTabs/blob/4270fd3affb2cef4dd69deaf78c17f0b91c6c4f7/docs/image-viewer-tabs.ja.md#L3-L25)には、Windows 11 Pro build 26300、4画面とも100%スケールという条件での操作結果があります。異なるDPIや別バージョンのアプリまで一般化せず、利用環境で確認する必要があります。

## まとめ

WindowTabsは別アプリのウィンドウをまとめるため、OS通知の受信、グループへの配送、位置調整を分けています。非同期処理では解除済みの購読や古い位置要求を扱い、座標計算はOS操作から切り離してテストしています。

ただし、テスト用に差し替えた通知と、実際のWindowsや他アプリの動作は同じではありません。特にDPI、権限、対象アプリのウィンドウ構造や応答状態は、利用する環境で確認する必要があります。
