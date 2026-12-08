# BXAI Beijing Chapter

北京支部のイベントの記録と予定を載せる、英語の静的サイト。GitHub Pages の Jekyll で組み立てる。1イベントを1ファイルに書くと、トップページの「Upcoming」と「Past events」の一覧は自動で作られる。

## 構成

| 場所 | 中身 |
|---|---|
| `_events/` | イベントのファイル。1イベント1ファイル（Markdown） |
| `_config.yml` | サイト名、冒頭の文、ロゴ、公開先の設定 |
| `index.html` | トップページ。一覧は `_events/` から作るので、カードを手で足さない |
| `_layouts/` | ページのひな形（全体、イベントの詳細ページ） |
| `_includes/` | ヘッダー、フッター、日付やポスターの部品 |
| `assets/css/style.css` | デザイン。全ページで共通 |
| `assets/images/posters/` | ポスター画像 |
| `assets/images/events/<イベント名>/` | イベントの写真 |

外部のフォント・画像・スクリプトは読み込まない。中国本土で読み込めず、表示が遅くなるため。

## イベントを足す

1. `_events/` の既存のファイルをコピーし、名前を変える（例：`spring-hiking-2027.md`）。ファイル名が URL になる（`/events/spring-hiking-2027/`）
2. 先頭の `---` で囲まれた部分を書き換える（下の「項目」を参照）。`status: upcoming` にする
3. 2つ目の `---` より下に、イベントの説明を普通の文章で書く
4. ポスターを `assets/images/posters/` に置き、`poster:` にその場所を書く

日時や場所が決まったら、このファイルの該当の行だけを直す。トップのカードと詳細ページの両方に反映される。

## イベントが終わったら

1. `status: upcoming` を `status: past` に変える。カードは自動で「Past events」に移る
2. `stage:` と `rsvp:` の行を消す
3. 下の説明を、実際にどうだったかの振り返りに書き換える（参加人数、やったこと、印象に残ったこと、協力団体への謝辞）
4. 写真を `assets/images/events/<イベント名>/` に置き、`photos:` に並べる

URL（ファイル名）は変えない。WeChat に貼ったリンクが切れるため。

## 項目

| 項目 | 内容 | 例 |
|---|---|---|
| `title` | イベント名 | `Dumpling Making & Cultural Exchange` |
| `status` | `upcoming`（予定）か `past`（過去） | `past` |
| `stage` | 予定の段階。カードに小さく出る。終わったら消す | `In planning` / `RSVP open` |
| `category` | 種類。過去のイベントの日付の横に出る | `Volunteer Day` |
| `date` | 日付。並び順にも使う | `2026-05-24` |
| `date_label` | 日付が未定のときの表示。決まったら消して `date` を書く | `To be announced` |
| `time` | 時間（任意） | `2–6 PM` |
| `venue` | 場所。空なら「To be announced」と出る | `Shucun Park, Haidian, Beijing` |
| `summary` | トップのカードに出る一文 | |
| `poster` | ポスター画像の場所 | `/assets/images/posters/volunteer-day-2026.jpg` |
| `poster_alt` | ポスターの説明（画像が出ないときや読み上げ用） | |
| `poster_draft` | 仮のポスターなら `true`（「Draft event poster」と出る） | `true` |
| `participants` | 参加人数（任意） | `18 scholars and alumni` |
| `schedule` | 時間割（任意） | `volunteer-day-2026.md` を参照 |
| `photos` | 写真（任意）。`src`・`alt`・`caption` を1枚ずつ | `volunteer-day-2026.md` を参照 |
| `rsvp` | 出欠の案内。予定のときだけ出る | |

`poster` がないと、イベント名を書いた仮の枠が出る。

## 写真

- 載せる前に、本人の了承を取る
- 子どもが写っている写真は載せない。奥に小さく写っているだけなら、モザイクで隠す
- 長い辺 1200px 程度に縮小し、位置情報（GPS）を消してから置く
- 1枚 300KB 程度までを目安にする
- ファイル名は `photo-01.jpg` のように連番にする（例：`assets/images/events/2026_volunteer_frisbee/`）
- 撮ったままの元の写真は、リポジトリ直下の `_originals/<イベント名>/` に置く。このフォルダーは `.gitignore` で外してあり、GitHub には送られない

## 書き方の注意

- 先頭の `---` の部分では、`:` のあとに半角スペースを入れる。`:` や `#` を含む文は `"` で囲む
- 字下げは半角スペース。タブは使わない
- 書き間違えるとサイトの組み立てが止まる。GitHub の「Actions」タブで、赤い印が出ていないか確かめる

## 公開（GitHub Pages）

- 公開先：https://yseita21.github.io/bxai-beijing/
- リポジトリ：https://github.com/Yseita21/bxai-beijing （公開）
- `main` に送ると、GitHub が1〜2分で組み立て直して公開する。中国から送るときは `git -c http.version=HTTP/1.1 push`（途中で切れることがあるため。失敗したら再送する）
- 手元のフォルダーは個人サイトのフォルダーの中にあるが、個人サイトとは別のリポジトリ。個人サイト側では `.git/info/exclude` で除外してある

新しく別の場所で公開し直すときは、このフォルダーの中身をリポジトリのいちばん上に置く。

1. `_config.yml` の `baseurl` を公開先に合わせる
   - `https://<アカウント名>.github.io/<リポジトリ名>/` で公開するなら `baseurl: "/<リポジトリ名>"`
   - リポジトリ名が `<アカウント名>.github.io` なら `baseurl: ""`
2. GitHub の Settings > Pages で、Source を「Deploy from a branch」、ブランチを `main`、フォルダーを `/ (root)` にして保存する
3. 1〜2分待ってから、公開先の URL を開いて確かめる

`.nojekyll` は置かない（置くと Jekyll が動かず、一覧が作られない）。

無料プランでは、公開リポジトリでないと GitHub Pages を使えない。リポジトリの中身と変更の履歴は誰でも見られるので、個人の連絡先や、了承のない写真を入れない。

`_config.yml` の `noindex: true` で、検索エンジンに載らないようにしてある。URL を知っている人は誰でも開ける。

公開したら、中国国内から開けるかを確かめる。VPN を切ったスマホで、携帯回線・学内の Wi-Fi・WeChat の中の3通りを試す。
