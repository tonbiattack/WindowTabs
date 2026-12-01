# 画像ビューアー・複数アプリをタブでまとめる設定と検証結果

Windows 11 で「画像を複数開いたときに、ブラウザのように 1 ウィンドウのタブで切り替える」ことを目標に、
WindowTabs の既存機能だけでどこまで実現できるかを検証した記録です。対応 Issue: #1。

- 検証日: 2026-12-01
- 検証環境: Windows 11 Pro (build 26300)、モニタ 4 枚 (1920x1080 / 1920x1080 / 1280x800 / 1536x960、いずれも 100% スケール)
- 使用ビルド: `ss_2026.11.29` 相当のソースビルド (`WtProgram\bin\Release\WindowTabs.exe`)
- 検証したアプリ: ペイント (Microsoft.Paint 11.2609.441.0)、フォト (Microsoft.Windows.Photos 2026.11090.22001.0)、エクスプローラー、メモ帳、Google Chrome (PDF)

## 結論

画像ビューアーをタブ化する目的は、**設定だけで達成できました。コード変更は不要**です。

| 確認項目 | 結果 |
| --- | --- |
| ペイントで開いた複数画像を 1 グループのタブで切り替え | 可能 (3 枚 → 3 タブ、タブクリックで前面ウィンドウが入れ替わる) |
| フォト (Windows 11) で開いた複数画像をタブ化 | 可能 (画像ごとに別ウィンドウが開く版なら 1 グループ 3 タブ) |
| ペイントとフォトなど異なるアプリを同じグループにまとめる | 可能 (`CategoryNPaths` で同一カテゴリを指定) |
| カテゴリを分けてアプリごとの別グループにする | 可能 (カテゴリ未指定ならアプリ単位でグループ化) |
| WindowTabs 再起動後のタブ復元 | 可能 (再起動後に同じグループ構成で復元される) |
| キーボードでのタブ切り替え | `EnableCtrlNumberHotKey` を有効にすると Ctrl+数字で切り替え可能 (**既定は無効**) |
| タブのホバープレビュー | 有効 (`EnableTabPreview` 既定 true、`TabPreviewDelay` 既定 500ms) |
| エクスプローラーの複数ウィンドウのタブ化 | 可能 (設定すれば 1 グループになる) |
| PDF | 既定の関連付けがブラウザ (Chrome) の場合、ブラウザのタブとして開くため WindowTabs の出番はない |

## 設定方法

設定ファイルは `%APPDATA%\WindowTabs\WindowTabsSettings.json` (ポータブル運用時は exe 隣の `WindowTabsSettings.json`)。
GUI の Programs 画面から設定するのが本来の方法ですが、JSON を直接編集する場合は次の 3 つを揃えます。

1. `IncludedPaths` … タブ化するアプリ (パスは小文字化して比較される)
2. `AutoGroupingPaths` … 同じアプリの複数ウィンドウを自動で 1 グループにまとめる
3. `Category1Paths`〜`Category10Paths` … 異なるアプリを同じグループにまとめたいときだけ指定 (同じカテゴリ番号同士が 1 グループになる)

除外したいアプリは `ExcludedPaths` に入れます (`EnableTabbingByDefault` が true のときの除外指定)。

### 推奨設定 (画像ビューアーをまとめる)

```json
{
  "IncludedPaths": [
    "c:\\program files\\windowsapps\\microsoft.paint_*_*__8wekyb3d8bbwe\\paintapp\\mspaint.exe",
    "c:\\program files\\windowsapps\\microsoft.windows.photos_*_*__8wekyb3d8bbwe\\photos.exe"
  ],
  "AutoGroupingPaths": [
    "c:\\program files\\windowsapps\\microsoft.paint_*_*__8wekyb3d8bbwe\\paintapp\\mspaint.exe",
    "c:\\program files\\windowsapps\\microsoft.windows.photos_*_*__8wekyb3d8bbwe\\photos.exe"
  ],
  "Category1Paths": [
    "c:\\program files\\windowsapps\\microsoft.paint_*_*__8wekyb3d8bbwe\\paintapp\\mspaint.exe",
    "c:\\program files\\windowsapps\\microsoft.windows.photos_*_*__8wekyb3d8bbwe\\photos.exe"
  ],
  "EnableCtrlNumberHotKey": true,
  "EnableTabPreview": true
}
```

- `docs/samples/WindowTabsSettings.image-tabs.json` に、そのまま使える完全な設定例を置いてあります。
- 既存の設定を残したまま追記したい場合は、`IncludedPaths` などの配列に追記してください (丸ごと置き換えない)。
- `Category1Paths` は `SettingsRec` には現れないキーですが、読み書きは生 JSON に対して行われるため、追記しても保持されます。

### JSON を直接編集するときの注意

- **アプリを終了してから編集する。** 起動中の編集は上書きされます。
- Windows アプリのパスは `*` を含む正規化形 (`microsoft.paint_*_*__8wekyb3d8bbwe` など) で書く。`AppPath.normalize` が実際のパスをこの形に正規化して比較します。
- JSON のパスは必ず `\\` と二重にエスケープする。`\w` のような不正なエスケープはファイル全体を壊し、WindowTabs は設定を読み込めず既定値で起動します (このとき `WindowTabsSettings.json.corrupt.<timestamp>` が残ります)。
- 壊れた場合は `%APPDATA%\WindowTabs\WindowTabsSettings.json.bak.<timestamp>` から戻せます (起動ごとに 10 世代までバックアップ)。

### ペイントとフォトの両方で開きたいとき

- 画像のダブルクリックで開くのは「既定のアプリ」です。Windows 11 の既定は**フォト**なので、ペイントで開きたいときは右クリック →「プログラムから開く」→「ペイント」を選びます。
- ペイントの実行ファイルは `C:\Program Files\WindowsApps\Microsoft.Paint_<version>_x64__8wekyb3d8bbwe\PaintApp\mspaint.exe` です。ファイルを引数に渡すと、その画像を開いた状態で起動します。

## 検証結果の詳細

### 1. ペイント (複数画像 → 1 グループ 3 タブ)

3 枚の PNG を別プロセスで開き、`IncludedPaths` + `AutoGroupingPaths` を設定したところ、1 本のタブストリップに
`img1.png / img2.png / img3.png` の 3 タブが並び、タブのクリックで前面のペイントが切り替わりました。
ストリップは対象ウィンドウの上端に重ねて描画され、最大化時はタイトルバーの領域に収まります。

### 2. フォト (画像ごとに別ウィンドウが開く版)

この環境のフォト (2026.11090.22001.0) は、画像を開くたびに**別ウィンドウ (別 PID)** を開きました
(単一インスタンスで画像が置き換わる挙動ではありませんでした)。3 枚開くと 3 タブのグループになります。

### 3. 異なるアプリの混在グループ

ペイントとフォトに同じ `Category1Paths` を指定すると、**6 タブ (フォト 5 + ペイント 1) が 1 本のストリップ**に
まとまり、アプリをまたいでタブ切り替えができました。カテゴリを指定しなければアプリ単位のグループに分かれます。

### 4. 再起動後の復元

WindowTabs を終了して再起動しても、同じグループとタブ構成が復元されました (`SavedTabGroupsForRestart`)。

### 5. キーボード操作

`EnableCtrlNumberHotKey` (既定 false) を true にすると、Ctrl+2 で 2 番目のタブへ切り替わりました。
既定のままではマウス操作のみです。

### 6. タブのホバープレビュー

`EnableTabPreview` が true (既定) なら、タブにホバーして `TabPreviewDelay` (既定 500ms) 経過後に
プレビュー用のウィンドウが生成されます (サイズは `TabPreviewSize` 既定 320)。

### 7. エクスプローラー

`IncludedPaths` + `AutoGroupingPaths` に `c:\windows\explorer.exe` を指定すると、エクスプローラーの
複数ウィンドウが 1 グループのタブになりました。ただし Windows 11 のエクスプローラーは**標準でタブ機能を持つ**ため、
WindowTabs を併用するとタブバーが二重になります。日常利用では除外 (`ExcludedPaths`) を推奨します。

## 制約・注意点

- **標準でタブを持つアプリ**(Windows 11 のエクスプローラー、メモ帳、Windows ターミナル等) は、WindowTabs のタブと
  アプリ自身のタブが二重になる。画像ビューアーだけを対象にするのが実用的。
- **非アクティブグループのタブはクリックできない**ことがある。タブストリップは描画されていても、そのグループが
  前面にないとクリックは背後のウィンドウに渡る。まずグループ内のウィンドウを前面にしてからタブを操作する。
- **フォトのウィンドウ数はバージョン依存**。単一ウィンドウで画像を置き換える版では、WindowTabs では複数タブにできない
  (その場合はペイントや別のビューアーを使う)。
- **PDF は既定アプリ次第**。既定がブラウザならブラウザのタブになり、WindowTabs の対象外でよい。
  専用ビューアー (Acrobat 等) を既定にした場合のみ、ペイントと同じ手順でタブ化できる。
- **UWP アプリ**は `ApplicationFrameHost` がホストする場合があり、タイトルやウィンドウクラスが通常の Win32 と異なる。
  フォトでは問題なくタブ化できたが、他アプリでは挙動が異なる可能性がある。
- タブのドラッグによる並べ替え・切り離し、DPI スケール 125% 以上、仮想デスクトップ、タスクバー統合は本検証では未確認。

## 未検証項目

- 高 DPI (125%/150%) 環境でのタブストリップの位置とサイズ
- 仮想デスクトップをまたぐグループの扱い
- タブのドラッグによるグループ間移動・切り離し
- タスクバー統合 (`GroupTaskbarButtons`) と画像タブの併用
- ペイント/フォト以外の画像ビューアー (IrfanView 等の外部ビューアー)
