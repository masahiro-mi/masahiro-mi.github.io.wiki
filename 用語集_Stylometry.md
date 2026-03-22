<!-- start_breadcrumbs -->
[Index](https://individuality.jp/wiki/Index) → [用語集](https://individuality.jp/wiki/用語集) → [Stylometry](https://individuality.jp/wiki/用語集_Stylometry)
<!-- end_breadcrumbs -->
# Stylometry

## 要約
Stylometryは，文章の文体的特徴を数量化し，統計的・計算的手法で比較する研究分野である．
とくに匿名文書や帰属未確定文書の著者推定でよく知られるが，年代推定，ジャンル比較，剽窃検出，法言語学にも応用される．
現代の研究では，機能語，高頻度語，文字や語のn-gram，句読法，文長など，話題依存性の比較的低い特徴が重視される．
一方で，話題，ジャンル，編集過程，データ量，前処理条件に結果が左右されやすく，結論は確率的推定として扱う必要がある．

## 定義
Stylometryは，書き手の文体を定量的な特徴量に変換し，類似度計算や分類によって比較・記述する方法，およびその研究分野である．Ederらは，Stylometryを，文章の書き方と著者・時代・ジャンルなどのメタデータとの関係を扱う計算的研究として位置づけている（Eder, Rybicki, & Kestemont, 2015）[^1]．Laramée（2018）も，文体を計算的な遠読みによって分析し，著者帰属を含む問題に応用する方法として解説している[^2]．

## 背景
Stylometryの歴史は，文書の真正性や著者同定をめぐる研究に由来する．Laramée（2018）によれば，初期の代表例としてMendenhallの単語長分布による分析があり，20世紀にはFederalist Papersの著者帰属研究が象徴的事例となった[^2]．近年はデジタル・ヒューマニティーズ，自然言語処理，法言語学の接点で発展し，大規模コーパスと機械学習を用いた研究も増えている（Eder et al., 2015; Wikipedia contributors, 2026）[^1]．

## 主な手法と特徴量
Stylometryでは，文章内容そのものよりも，書き手が半ば無意識に示す使用傾向が重視される．Laramée（2018）は，機能語が話題依存性の低い特徴であり，著者の癖を捉えるうえで有利だと説明している[^2]．Ederら（2015）も，現代のStylometryでは高頻度語，機能語，文字・語のn-gramのような，自動抽出しやすい浅い特徴量が広く用いられると述べている[^1]．代表的な特徴量には次がある．

- 高頻度語・機能語の相対頻度
- 文字または語のn-gram
- 平均文長，平均語長，語彙多様性
- 句読法や接続表現の使い方
- 品詞列や構文的パターン

代表的な分析手法としては，単語長分布，比較コーパス間のカイ二乗距離，BurrowsのDelta，主成分分析，階層クラスタリング，さらに教師あり分類法が用いられる（Laramée, 2018; Eder et al., 2015）[^2][^1]．ただし，Laramée（2018）が指摘するように，どの特徴量をどの範囲まで採用するかという設定は結果に影響しうるため，単一条件の出力だけで断定するのは危うい[^2]．

## 主な用途
最もよく知られた用途は著者帰属である．匿名文書，偽名作品，共著の疑いがある作品について，候補著者の既知コーパスと比較し，どの文体に近いかを推定する．
ただし用途はそれに限られない．Ederら（2015）は，著者性だけでなく，年代，ジャンル，性別などのメタデータとの関係もStylometryの対象に含めている[^1]．またLaramée（2018）は，剽窃検出や文体変化の検出にも応用できると説明している[^2]．Wikipediaの概説でも，文学研究，歴史研究，情報検索，法言語学，ソースコード分析などへの展開が整理されているが，個別事例の信頼性は用いたデータと手法に依存するため，一般化には注意が必要である（Wikipedia contributors, 2026）[^4]．

## 主要論点の整理
- 文体は測定可能か
  Stylometryは，文体そのものを直接測るのではなく，観測可能な言語的痕跡を特徴量として近似する立場をとる．
- なぜ機能語が重視されるか
  話題語よりも内容依存性が低く，書き手の習慣を反映しやすいと考えられるためである（Laramée, 2018）．
- なぜ再現性が課題になるか
  ベンチマーク用データの不足，著作権・プライバシー制約，前処理やパラメータ設定の差が，研究間比較を難しくするからである（Eder et al., 2015）．
- 機械学習で解決できるか
  性能向上は期待できるが，話題混入やデータ偏り，説明可能性の低下という問題は残る[^1]．したがって，統計的結果と文献学的解釈の往復が依然として重要である．

## 限界と未解決点
Stylemetryの結果は，通常，確率的な近似であり，単独で最終証拠になるとは限らない．少量データ，強い編集介入，翻訳，OCR誤り，作者自身の文体変化は，いずれも判定を不安定にしうる（Eder et al., 2015; Wikipedia contributors, 2026）[^1][^4]．
さらに，GröndahlとAsokan（2019）は，欺瞞や著者秘匿をめぐる研究では，あるデータ集合で有効に見える特徴が別の領域へ一般化しないこと，また意味を保ったまま確実に文体を隠す技法はまだ十分に確立していないことを指摘している[^3]．このため，Stylometryは万能な犯人当ての技術ではなく，条件つきで有効な比較推論として理解するのが妥当である．

## 参考文献・参照URL
- Eder, M., Rybicki, J., & Kestemont, M. (2015). [Stylometry](https://individuality.jp/wiki/用語集_Stylometry)<!--add_autolink--> with R: A package for computational text analysis. The R Journal, 8(1), 107-121. https://doi.org/10.32614/RJ-2016-007
- Gröndahl, T., & Asokan, N. (2019). Text analysis in adversarial settings: Does deception leave a stylistic trace? arXiv. https://doi.org/10.48550/arXiv.1902.08939
- Laramée, F. D. (2018). Introduction to stylometry with Python. Programming Historian, 7. https://doi.org/10.46430/phen0078
- Wikipedia contributors. (2026, March 12). [Stylometry](https://individuality.jp/wiki/用語集_Stylometry)<!--add_autolink-->. Wikipedia. https://en.wikipedia.org/wiki/[Stylometry](https://individuality.jp/wiki/用語集_Stylometry)<!--add_autolink-->

^1]: Eder, M., Rybicki, J., & Kestemont, M. (2015). [[Stylometry](https://individuality.jp/wiki/用語集_Stylometry)<!--add_autolink--> with R: A package for computational text analysis. The R Journal, 8(1), 107-121. https://doi.org/10.32614/RJ-2016-007
[^2]: Laramée, F. D. (2018). Introduction to stylometry with Python. Programming Historian, 7. https://doi.org/10.46430/phen0078
[^3]: Gröndahl, T., & Asokan, N. (2019). Text analysis in adversarial settings: Does deception leave a stylistic trace? arXiv. https://doi.org/10.48550/arXiv.1902.08939
^4]: Wikipedia contributors. (2026, March 12). [[Stylometry](https://individuality.jp/wiki/用語集_Stylometry)<!--add_autolink-->. Wikipedia. https://en.wikipedia.org/wiki/[Stylometry](https://individuality.jp/wiki/用語集_Stylometry)<!--add_autolink-->

<!-- start_footer -->
<!-- end_footer -->
