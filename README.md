# misoworksstudio.github.io(ルートの置き場所)

MisoWorks の GitHub の「一番上の場所」https://misoworksstudio.github.io/ 用のリポジトリ。
公式サイトの本体は別のリポジトリ `misoworks-site`(https://misoworksstudio.github.io/misoworks-site/ )。ここには入れない。

## 入っているもの
| ファイル | 役割 |
|---|---|
| `app-ads.txt` | AdMob の確認用(https://misoworksstudio.github.io/app-ads.txt )。「このアプリの広告枠は本当に MisoWorks のもの」と証明する 1 行。AdMob は、Google Play のストアの「ウェブサイト」のドメインの一番上にあるこのファイルを読みに来る。**中身の `pub-…` は AdMob のアカウントの番号で、公開してよいもの**(だれでも見られる場所に置くのが決まり)。同じ AdMob のアカウントなので、Pure Blocks・Monochro・これからのゲームも、この 1 行で全部まかなえる |
| `index.html` | https://misoworksstudio.github.io/ の入口のページ(「公式サイトへ」のボタン)。**自動で移らない形にしてある**(2026-12-31。Google の検索結果のサイト名を「MisoWorks」にするため。Google はこの一番上のページでサイト名を決めるので、自動で移るページに戻さない) |
| `robots.txt` | 検索エンジンに「全部見てよい」と伝え、ページの一覧(サイトマップ)の場所を教える(2026-12-31) |
| `sitemap.xml` | この場所の直下にあるゲームのページの一覧(今は Credit Breaker の `/credit-breaker/`。別のリポジトリ)。**ブラウザで遊べるゲームのページを足したら、ここにも 1 行足す**。公式サイトのページの一覧は `misoworks-site/sitemap.xml`(自動) |
| `google….html` | Google Search Console の持ち主の確認用。**消さない**(消すと確認が外れる) |
| `.nojekyll` | GitHub に、ファイルをそのまま出すように伝える(組み立てない) |

## 決まり
- **`app-ads.txt` は消さない・名前を変えない・場所を変えない**(消すと、AdMob の広告が減る)
- AdMob のアカウントが変わったとき・広告の会社を増やしたときだけ、AdMob の画面に出る行に合わせて直す
- 各ゲームの Play Console の「ウェブサイト」の欄は、`https://misoworksstudio.github.io/…` で始まる URL にする(AdMob はドメインの部分だけを見る)
- 送る(push)のは misoworksstudio のアカウントで。この PC の GitHub CLI(`gh`)は別の個人のアカウントなので使わない
