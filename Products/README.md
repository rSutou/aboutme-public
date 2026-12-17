今までに制作したものをある程度の確認をしながら少しずつ追加します。
(いずれ別リポジトリに分けるかもしれません)

大学での研究が忙しく、あまり整理できていません。

コンパイルされた実行形式のファイルを含めるのはセキュリティ的に含めたくないので、各自環境での実行をお願いします。(整理する余裕があれば簡単なデモを動画かスライドなどで作りたいです。)


## 個人プロダクト一覧
- Lex_Parse https://github.com/rSutou/lex_parse_by_ocaml \
    字句解析、構文解析ファンクタの実装。現状は文法定義が膨大になってしまう問題があるが、いくつかのML風の文法例の構文解析、評価ができている。
- grass_interpreter https://github.com/rSutou/aboutme-public/tree/main/Products/OCaml/grass_interpreter \
    難解プログラミング言語 Grassのインタプリタを OCaml で実装した。
- PropositionalFormula https://github.com/rSutou/aboutme-public/tree/main/Products/csharp/PropositionalFormula \
    命題論理式を解釈するプログラムを C# で実装した。
- StatisticNote https://github.com/rSutou/StatisticNote \
    統計学の授業の学習で作成した統計分布と仮説検定を行う Python プログラム。
- SimpleTimer https://github.com/rSutou/SimpleTimer3 \
    発表->質疑応答->交代->発表... のようにループできるタイマーが必要になったので3時間くらいで作った。Asset/Papers/ に説明用PDFが格納されています
- nanpure-haskell https://github.com/rSutou/nanpure-haskell \
    HaskellのBrilloパッケージを利用したナンプレのシミュレータGUIアプリ。
- nanpure-webapp https://github.com/rSutou/nanpure-webapp\
  ナンプレの問題と解答の検証を題材として、DBサーバの実装や、通信API設計の例を確認するために作ったwebアプリ。\
  設計のメインテーマは、フロントとサーバサイドの情報の分離、裏テーマとして、AIを活用した開発とDockerによる起動構成の学習を目的としている。そのため、このプロダクトはClaude(Anthropic) のチャット機能を利用している。


## 共同プロダクト  
- Sparcl についての研究開発 https://github.com/rSutou/sparcl-array \
学部卒業研究「高階関数型部分可逆言語における配列操作」と、修士研究(進行中)の間に開発した高階型変数と型クラスの実装(pr/higher-kinded ブランチ、元リポジトリにプルされている)。\
指導教員(fork元リポジトリの作者)との共同開発。


## 未公開プロダクト(授業の課題に該当するもの、見せられるほど整備していないもの、権利関係の問題のあるもの(のうち、存在の公開くらいはしてもよさそうなもの))
- ML風言語インタープリタ(+テスタ)\
OCamlで実装したML風の関数型言語の処理系。所属研究室の課題扱いなので公開不可
- 関数型言語コンパイラ\
大学の授業内でOCamlで制作したコンパイラ。授業の課題であるので、公開不可。

- リバーシアプリサーバ\
本当に基礎的なサーバの応答システムを実践しただけのプロダクト。独自のプロトコルで、表示等はターミナル。(現在もかはわからないが)授業の課題の回答を含みうるので公開不可。

- 自作言語インタプリタ\
ほぼ上記のOCamlによるインタプリタと一致するため面白みはない。ただ、OCamlだと実装上の制限が厳しいので、Rustへの移行を考えている。(そのためにRustの勉強を継続中である)

- 自作日本語フォント\
フリーで使えるフォントは多いので別に必要ないが、すべての権利問題に不安点を残したくないときに使うための、基本記号＋仮名、常用漢字(2000くらい?)の文字を表示できるフォント。特に工夫点はなく、手書きの画像から機械的にSVG抽出した後に、フリーの変換ツール(<-これの規約は丁寧に確認した)でttfに変換しただけで、線が細くて見づらいという理由で公開できずにいる。アルファベットだけは見える程度に線を太く修正した。
