# 証明の読み解きガイド
## Lean 4によるリーマン予想・一般化リーマン予想の形式的証明

> **文書の位置づけ**
>
> この文書は、[lsernau/grh-lean](https://github.com/lsernau/grh-lean) のLeanソース、README、GUIDEを読み解くための日本語解説である。元の証明を独立に再証明したものでも、数学者による査読済み論文でもない。数式や証明の説明は、元リポジトリに記述された命題とコメントに沿って整理している。元コードの形式検査が通ったという報告と、数学界で証明が受け入れられたという評価は区別する。

**対象リポジトリ：** [lsernau/grh-lean](https://github.com/lsernau/grh-lean)  
**対象エディション：** 主に読みやすい版 \`grh/\`  
**確認日：** 2026年12月5日

---

## 要旨

本稿は、Lean 4でリーマン予想（RH）およびディリクレL関数に対する一般化リーマン予想（GRH）を形式化した研究成果 \`grh-lean\` の証明構造を、人間が追える形で説明することを目的とする。

この証明の中心的な戦略は、L関数の零点の位置に関する問題を、素数・素数冪に関する重み付き和の誤差評価へ結び付けることである。まず、ある種の素数和の誤差項に対する一方向の上界が得られれば、対応するディリクレL関数が実部 \(1/2\) より右側で消えないことを示す判定法を用いる。次に、その上界を得るため、保型形式、テータ持ち上げ、Hecke作用素、格子、行列式、高さ、ガロア表現などを組み合わせた大規模な評価を構成する。

証明の中心には、(A) 大きさを制御した形式の構成、(B) 目標空間をほぼ埋めるだけの形式の存在、(C) 整数性を持つ形式に対する下界、という三つの結果がある。これらを同じ量の上界・下界として比較すると主項が相殺され、素数和の誤差項に対する評価が得られる。その評価を一方向判定法に代入することで、L関数の非零性が導かれる。最後に関数等式による零点の対称性を使い、臨界帯内の零点が実部 \(1/2\) にあることを示す。

元リポジトリはLeanによる機械検査や独立検査ツールによる確認を報告している。一方で、証明全体を数学者が通読して検証したわけではないとも明記している。本稿では、形式検証の意味と、人間による数学的な検証に残されている作業を分けて述べる。

---

## 1. 何が証明対象なのか

### 1.1 リーマンゼータ関数

リーマンゼータ関数を \(\zeta(s)\) とする。リーマン予想は、ゼータ関数の非自明な零点がすべて

\[
\operatorname{Re}(s)=\frac12
\]

という直線上に存在する、という主張である。

ここで \(s\) は複素数であり、\(\operatorname{Re}(s)\) はその実部を表す。ゼータ関数には負の偶数にある自明な零点や \(s=1\) の極があるため、これらを区別して扱う必要がある。

### 1.2 ディリクレL関数

ディリクレ指標 \(\chi\) に対応するL関数を \(L(s,\chi)\) とする。一般化リーマン予想は、ディリクレL関数の非自明な零点についても、リーマンゼータ関数と同様に実部が \(1/2\) になると主張する。

元リポジトリの \`Statements.lean\` は、概ね次の命題を定義している。

\[
\begin{aligned}
&0 < \operatorname{Re}(s) < 1,\\
&L(s,\chi)=0
\end{aligned}
\quad\Longrightarrow\quad
\operatorname{Re}(s)=\frac12.
\]

この命題は、すべての正の法 \(N\) と、その法に対するすべてのディリクレ指標 \(\chi\) に対して述べられている。原始指標だけに限定した命題も別途用意されている。

### 1.3 Leanコード上の5つの定理

公開リポジトリの \`grh/src/Main.lean\` では、以下の5つの定理が最終結果としてまとめられている。

| Lean上の名前 | 数学的な内容 |
|---|---|
| \`riemannHypothesis\` | Mathlibで定義されたリーマン予想を証明する。 |
| \`riemannZeta_eq_zero_re\` | ゼータ関数の自明な零点と極を除き、零点の実部が \(1/2\) であることを述べる。 |
| \`LFunction_ne_zero_of_half_lt_re\` | 主指標の \(s=1\) を例外として、\(\operatorname{Re}(s)>1/2\) でディリクレL関数が消えないことを述べる。 |
| \`LFunction_eq_zero_re\` | \(0<\operatorname{Re}(s)<1\) にあるディリクレL関数の零点は、実部が \(1/2\) であることを述べる。 |
| \`LFunction_eq_zero_re_of_isPrimitive\` | 原始ディリクレ指標に限定した上記の特別な場合を述べる。 |

重要なのは、**証明の中核となる命題は「実部が \(1/2\) より大きい領域でL関数が消えない」という形で導かれている**ことだ。臨界帯全体の零点の位置は、その非零性と関数等式を組み合わせて得る。

---

## 2. 証明全体の見取り図

証明の依存関係を、人間向けに単純化すると次のようになる。

\[
\boxed{\text{素数和の誤差項に上界を与える}}
\]

\[
\Downarrow
\]

\[
\boxed{\text{一方向判定法により、L関数の右半平面での非零性を得る}}
\]

\[
\Downarrow
\]

\[
\boxed{\text{関数等式による零点の対称性を使う}}
\]

\[
\Downarrow
\]

\[
\boxed{\text{臨界帯の零点は実部 }1/2\text{ にある}}
\]

このうち、最も大きく、独自の数学的構成を含む部分が、最初の「素数和の誤差項に上界を与える」段階である。

---

## 3. 最終段階：非零性から零点の位置へ

最終段階は、元コードでは比較的短い。

### 3.1 まず右半平面に零点がないことを示す

中核となる命題は、次の形である。

\[
\operatorname{Re}(s)>\frac12
\quad\Longrightarrow\quad
L(s,\chi)\ne0,
\]

ただし、主指標に対応する \(s=1\) の極は例外として扱う。

Leanではこの結果が \`New.grh\` として証明され、最終定理 \`LFunction_ne_zero_of_half_lt_re\` に渡される。

### 3.2 関数等式で零点を反対側へ移す

ディリクレL関数には、概念的には \(s\) と \(1-s\) を結び付ける関数等式がある。適切な条件のもとでは、ある指標 \(\chi\) に対する零点 \(s\) から、逆指標 \(\chi^{-1}\) に対応する \(1-s\) の零点が得られる。

ここで \(0<\operatorname{Re}(s)<1\) とする。仮に \(s\) が零点なら、右半平面の非零性を適用して

\[
\operatorname{Re}(s)\le\frac12
\]

となる。また、反射した零点 \(1-s\) にも同じ非零性を適用すると

\[
\operatorname{Re}(1-s)\le\frac12.
\]

複素数の実部について

\[
\operatorname{Re}(1-s)=1-\operatorname{Re}(s)
\]

だから、

\[
1-\operatorname{Re}(s)\le\frac12
\quad\Longrightarrow\quad
\operatorname{Re}(s)\ge\frac12.
\]

両方を合わせると

\[
\boxed{\operatorname{Re}(s)=\frac12}
\]

が得られる。

### 3.3 ゼータ関数の場合

リーマンゼータ関数についても、完成ゼータ関数の対称性を利用する。負の偶数に対応する自明な零点や、ガンマ因子の極に関係する例外を適切に除外して、同じ考え方を適用する。

**対応するLeanファイル：**

- [New/Main.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Main.lean)
- [Main.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/Main.lean)

---

## 4. 零点の問題を素数和の問題へ変換する

ここからが証明の中心部分である。

### 4.1 重み付き素数和

元コードは、素数そのものだけでなく素数冪も含めて扱うため、フォン・マンゴルト関数 \(\Lambda(n)\) を使う。

素数 \(d\) と法 \(q\) を考える。概念的には、次の重みを定義する。

\[
\lambda_{d,q}(n)=
\begin{cases}
\Lambda(n)\left(1-\left(\frac nd\right)\right)
& n\equiv1\pmod q,\\
0 & \text{それ以外}.
\end{cases}
\]

ここで \(\left(\frac nd\right)\) はルジャンドル記号である。これは \(d\) を法とする二次指標の値を表す。

この重みを使うことで、合同条件を満たす数に注目しながら、二次指標による情報も組み込んだ和を作る。

### 4.2 誤差項 \(R_q(x)\)

証明で重要になる量は、次の形の誤差項である。

\[
R_q(x)=
\sum_{n\le x}\lambda_{d,q}(n)
\left(\frac1n-\frac1x\right)
-\frac{\log x}{\varphi(q)}-c_q.
\]

- \(\varphi(q)\) はオイラーのトーシェント関数。
- \(c_q\) は対応する定数で、元コードでは対数微分の平均値から構成される。
- 和には \(n\le x\) の素数冪に由来する項が含まれる。

最初の大きな目標は、この \(R_q(x)\) が十分小さいことを示すことである。

ただし、必要なのは絶対値の小ささではなく、まずは**上側からの評価**である。すなわち、

\[
R_q(x)\le x^{\beta-1}
\]

という形の一方向評価を得ることが重要になる。

### 4.3 なぜ一方向の上界でよいのか

ここでは、Landauの補題に基づく一方向判定法が使われる。

元コードの \`Zeros/Criterion.lean\` は、適切な法 \(q_0\)、剰余類に属する素数 \(d\)、そして \(\beta>1/2\) に対して、十分大きな \(x\) で

\[
R_{q_0}(x)\le x^{\beta-1}
\]

が成り立つなら、法 \(q_0\) のすべてのディリクレ指標に対応するL関数は

\[
\operatorname{Re}(s)>\beta
\]

でゼロにならないことを示す。

この判定法の証明では、二次指標による捻り（twist）を使って、ある領域内に零点がないような補助的な素数 \(d\) を選ぶ。そのうえで、誤差項の積分変換が持つ極の留数を、L関数の零点の位数と結び付ける。

留数の非負性と誤差項の一方向評価を組み合わせ、Landauの補題を適用することで、対象領域の零点が排除される。

ここは解析的整数論の専門的な段階であり、単に「素数の数を数えた」だけではない。積分変換の解析接続、極、留数、零点の位数が関係する。

**対応するLeanファイル：**

- [Zeros/Criterion.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/Zeros/Criterion.lean)
- [Lib/Analytic/Landau.lean](https://github.com/lsernau/grh-lean/tree/main/grh/src/Lib/Analytic)

---

## 5. 素数和の上界を作る主要不等式

一方向判定法に必要な \(R_q(x)\) の上界を得るために、プロジェクトでは非常に大きな構成を作っている。その中心が \`star_inequality\` である。

### 5.1 何を比較しているのか

証明では、数体上の保型形式の空間や、その間の写像・持ち上げを構成する。形式を別の空間へ移したときの大きさ、整数性、次元、格子の指数、共体積などを評価する。

直感的には、同じ数学的対象について、

- 上から評価する方法
- 下から評価する方法

を別々に作り、両者を比較するという考え方である。

元コードの \`MainInequality.lean\` は、次の三つの主要な結果を組み合わせる。

### 5.2 定理A：短い形式の大きさと指数の上界

主な命題は次の二つ。

- \`span_short_integralRamified_eq_top\`
- \`indexLe_normalizedPoincare\`

ここでいう「短い形式」は、必要な整数性条件を満たし、特定のノルムが十分小さい形式である。

証明では、短い形式が元の空間を張ること、さらにPoincaré級数から作られる写像やテータ持ち上げを通じて、その像の大きさを制御できることを示す。

また、正規化された写像の像に関する格子の指数も上から評価する。

つまり定理Aは、**空間を十分に生成する形式を用意し、その形式を移した先での大きさと格子の損失を抑える役割**を担う。

### 5.3 定理B：十分な数の形式が存在すること

主な命題は \`enough_forms\`。

目標空間の次元を \(d_T\)、元になる形式空間の次元を \(d_S\) と考える。定理Bは、有限群の中から比較的少数の変換を選び、その変換で得られる像を合わせると、目標空間のほぼ全体を張るだけの次元が得られることを示す。

コード上の評価は概ね次の形である。

\[
\#t\cdot\dim(S)
\le
5\,\dim(T)\log(1+2b^2)
\]

かつ

\[
\dim\left(\sum_{s\in t}\operatorname{range}(s\mathfrak p)\right)
\ge
\left(1-\frac4{b^2}\right)\dim(T).
\]

ここで \(t\) は選ばれた変換の集合、\(b\) は構成に使うパラメータ、\(\mathfrak p\) は元の形式を目標空間へ送る写像である。

直感的には、**あまり多くない変換だけで、目標空間のほぼ全体をカバーできる**ことを保証する結果である。

### 5.4 定理C：整数性を持つ形式に対する下界

主な命題は \`integral_forms_long\`。

定理A・Bが大きさや指数の上界を与えるのに対し、定理Cは、一定の整数性を持つ形式の族について、共体積と指数を組み合わせた量に下界を与える。

この下界の構成には、次のものが使われる。

- 補助形式を加えて基底を完成させること
- 指標の捻りを使った形式の族
- テータ持ち上げの単射性
- 行列式の比の高さ評価
- 格子の共体積と指数に関する不等式

ここで行列式は、写像が空間をどの程度拡大・圧縮するかを測る量として働く。

直感的には、**整数性を満たす形式は、いくらでも小さくできるわけではない**という下側からの制約を与えている。

### 5.5 三つの結果を組み合わせる

定理AとBから、目標空間の十分大きな部分を張る形式の族を用意し、その共体積や指数に上界を与える。定理Cは、同じような族に対する下界を与える。

そのため、上界と下界を比較できる。

元コードのコメントでは、比較の際に「主項（main amount）が相殺される」と説明されている。これは偶然の計算ではなく、各段階の評価が最終的な比較に合うように設計されていることを意味する。

結果として、

\[
\boxed{
m\cdot \mathrm{rem}
\le
f\,a\,(\log b)^5
}
\]

という主要不等式が得られる。Lean上の名前は \`star_inequality\` である。

ここで \(m\)、\(f\)、\(a\)、\(b\)、\(\mathrm{rem}\) は証明用データに含まれるパラメータや誤差量であり、任意に独立して選べる数ではない。

### 5.6 誤差の大きさ

元コードの説明では、主な誤差源は次のように整理されている。

| 誤差の種類 | 主な由来 | 目安 |
|---|---|---|
| サイズ | 定理Aの形式のノルム評価 | \(f a(\log b)^4\) |
| 指数 | 定理A・Bの格子指数 | \(20\log(1+2b^2)\,f a(\log b)^3\) |
| 共体積 | 定理Cの下界との比較 | \(3 f a(\log b)^4\) |

これらの損失をまとめ、選ばれる形式の個数に関する評価を使うことで、主要不等式の右辺に \((\log b)^5\) が現れる。

**対応するLeanファイル：**

- [Reduction/ShortAndEnough.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/ShortAndEnough.lean)
- [Determinant/Twist/LongForms.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Determinant/Twist/LongForms.lean)
- [Reduction/MainInequality.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/MainInequality.lean)

---

## 6. 主要不等式から素数和の評価へ

### 6.1 誤差項の再構成

\`PrimeSums.lean\` では、各場所での重み付き素数和、期待される主項、そしてそれらの差を定義する。

それらを足し合わせた量が \`totalRemainder\` である。重要なのは、この合計誤差が、先ほどの \(R_q(x)\) と、より大きな切断点 \(x_1\) における誤差に分解できることだ。

元コードの \`Data.primeRemainder_le\` は、概ね次の評価を与える。

\[
R_{q_0}(x)
\le
\frac{\varphi(q_0)(\log b)^6}{m}
+
|R_{q_0}(x_1)|
+
(\log b)|R_1(x_1)|.
\]

この式の第1項は主要不等式から得られる。残りの二つは、より大きな切断点 \(x_1\) での誤差である。

### 6.2 パラメータを適切に選ぶ

証明では、\(x\)、\(x_1\)、\(b\)、\(m\) などを一定の大小関係を満たすように選ぶ。

例えば、

\[
(\log b)^{100}\le x,\qquad
x^{10^6}\le x_1,\qquad
x_1^{10^6}\le b
\]

といった関係を課す。

また、\(m\) はおおよそ \(\sqrt{x}\) の範囲に選ばれる。

このように切断点を大きく離しておくことで、主要不等式から得られる項と、より大きな切断点での誤差評価を両立させる。

### 6.3 素数定理を使って遠い切断点の誤差を小さくする

元コードは、素数定理に基づく評価を用いて、十分大きな \(x_1\) での誤差を小さくする。

これらを組み合わせると、任意の \(0<\varepsilon<1/100\) に対して、十分大きい \(x\) で

\[
R_{q_0}(x)
\le
(64\varphi(q_0)+3)\,
x^{-1/2+6\varepsilon}
\]

という評価が得られるとコード上で証明されている。

指数の \(6\varepsilon\) は、パラメータの選び方や \(\log b\) の上界から生じる余裕である。

### 6.4 一方向判定法へ戻す

\(\varepsilon\) を十分小さく取れば、右辺の指数は \(-1/2\) にいくらでも近づけられる。

したがって、任意の \(\beta>1/2\) に対して、十分大きな \(x\) で

\[
R_{q_0}(x)\le x^{\beta-1}
\]

という形の評価を用意できる。

これを第4章の一方向判定法へ代入することで、L関数が \(\operatorname{Re}(s)>\beta\) で消えないことが分かる。さらに \(\beta>1/2\) を任意に選べるため、\(\operatorname{Re}(s)>1/2\) での非零性が得られる。

**対応するLeanファイル：**

- [Reduction/PrimeSums.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/PrimeSums.lean)
- [Reduction/OneSidedBound.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/OneSidedBound.lean)
- [Reduction/Zeros/PrimeNumberTheorem.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/Zeros/PrimeNumberTheorem.lean)

---

## 7. 証明のコード構成を読む順番

次の順番で読むと、最終結果から逆向きに依存関係をたどりやすい。

| 順番 | ファイル | 読む目的 |
|---:|---|---|
| 1 | [src/Statements.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/Statements.lean) | 最終的に何を主張しているかを確認する。 |
| 2 | [src/Main.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/Main.lean) | 5つの定理がどの補題から導かれるかを見る。 |
| 3 | [src/New/Main.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Main.lean) | 非零性から関数等式を通じて零点の位置を得る部分を読む。 |
| 4 | [src/New/Reduction/OneSidedBound.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/OneSidedBound.lean) | 主要不等式から素数和の上界を導き、GRHの半平面形へつなぐ部分を読む。 |
| 5 | [src/New/Reduction/Zeros/Criterion.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/Zeros/Criterion.lean) | 素数和の一方向評価がなぜL関数の非零性を意味するか確認する。 |
| 6 | [src/New/Reduction/MainInequality.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/MainInequality.lean) | 証明の中心となる主要不等式を読む。 |
| 7 | [src/New/Reduction/ShortAndEnough.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/ShortAndEnough.lean) | 定理A・Bの具体的な内容を確認する。 |
| 8 | [src/New/Determinant/Twist/LongForms.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Determinant/Twist/LongForms.lean) | 定理Cと行列式・高さの評価を確認する。 |
| 9 | [src/New/Reduction/PrimeSums.lean](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/PrimeSums.lean) | 主項と合計誤差の定義、素数和との対応を確認する。 |
| 10 | [src/New/Reduction/Data/](https://github.com/lsernau/grh-lean/tree/main/grh/src/New/Reduction/Data) | パラメータや数体、場所、スケールの定義を確認する。 |

これは理解のための推奨順であり、実際のファイルのimport順や依存関係と完全に同じとは限らない。元リポジトリの \`GUIDE.md\` には、さらに細かい読解順序と用語集がある。

---

## 8. 主要な数学用語

| 用語 | この証明での役割 |
|---|---|
| リーマンゼータ関数 | リーマン予想の対象となる複素関数。 |
| ディリクレL関数 | 一般化リーマン予想の対象。合同条件と素数分布を結ぶ。 |
| フォン・マンゴルト関数 \(\Lambda(n)\) | 素数と素数冪を重み付き和に組み込む関数。 |
| ルジャンドル記号 | 二次剰余かどうかを表す指標。 |
| 保型形式 | 対称性や変換則を持つ関数。数論的情報を関数空間として扱う。 |
| テータ持ち上げ | ある形式空間から別の形式空間へ写す操作。 |
| Poincaré級数 | 群の作用を用いて形式を構成する方法。 |
| Hecke作用素 | 保型形式に作用する線形作用素。固有値が算術情報を持つ。 |
| 格子 | 整数性を持つ離散的な部分構造。指数・共体積の評価に使う。 |
| 共体積 | 格子が空間内で占める体積に対応する量。 |
| 行列式 | 線形写像による体積の変化を測る。 |
| 高さ | 代数的な量の大きさを複数の絶対値でまとめて評価する概念。 |
| ガロア表現 | 数論的な対称性を線形代数として表現する道具。 |
| Selmer群 | ガロアコホモロジーの局所条件を課した群。補助的な持ち上げや合同条件の議論に登場する。 |
| Landauの補題 | 解析関数の極・留数と係数や積分変換の符号条件を結び付ける道具。 |

---

## 9. 形式検証は何を保証するのか

### 9.1 Leanのカーネルが確認すること

Leanでは、定義・命題・証明が形式言語で表現される。証明項が型検査に成功すると、Leanの論理体系のルールに従って、その命題が導かれていることが確認される。

この方式の利点は、通常の文章による証明では見落としやすい推論の飛躍や未完成の証明を、機械的に検出できることにある。

元プロジェクトは、指定されたLeanとMathlibの環境で全ファイルがコンパイルされ、証明に \`sorry\` が残されていないと説明している。また、五つの最終定理が依存する公理は次の三つと報告されている。

| 公理 | おおまかな意味 |
|---|---|
| \`propext\` | 命題の論理的同値性に基づく拡張性 |
| \`Classical.choice\` | 古典論理における選択原理 |
| \`Quot.sound\` | 商型における同値類の等式に関する原理 |

### 9.2 独立した検査ツール

読みやすい版では、Leanのカーネル検査に加えて、nanoda、con-leche、con-ronという独立した検査ツールが証明を受け入れたと報告されている。

コンパクト版についてもカーネルによる再検査やComparatorによる確認が記載されている。

これらは機械検査の信頼性を補強する情報である。ただし、複数の検査器が同じ形式化された命題を受け入れたからといって、その命題が人間の意図した数学的主張と完全に一致することまで自動的に保証するわけではない。

### 9.3 機械検証と数学的な査読は別である

少なくとも次の問いは、区別して検討する必要がある。

1. Leanの命題は、意図したリーマン予想・一般化リーマン予想を正確に表現しているか。
2. 定義、前提条件、例外条件、量化の範囲に誤りはないか。
3. 証明が依存する背景理論や補助結果は、適切に形式化されているか。
4. 元の数学的議論は、人間の専門家が読んでも正しいと判断できるか。
5. 既存の数学文献との関係や新規性は、独立した研究者によって適切に評価されているか。

元リポジトリ自身は、数学者による証明全体の通読がまだ行われていないこと、査読付き論文が付属していないことを明記している。そのため、本成果を「機械検査を通過した形式証明」と表現することはできるが、「数学界で正式に証明が確立した」と断定するのは適切でない。

---

## 10. 人間による検証で優先すべき点

人間が証明の妥当性を評価する場合、30万行を最初から最後まで同じ密度で読むより、最終命題と中心的な論理の接続を重点的に確認する方が効率的である。

### 10.1 最終命題の対応

まず \`Statements.lean\` の命題が、通常の数学でいうRH・GRHと正確に対応しているか確認する。

特に、次の点が重要である。

- 法 \(N\) の範囲
- ディリクレ指標の範囲
- 原始指標・非原始指標の扱い
- \(s=1\) の極の例外
- 自明な零点と臨界帯の定義
- 完成L関数、ガンマ因子、関数等式の扱い

### 10.2 一方向判定法の確認

\`Zeros/Criterion.lean\` は、素数和の上界をL関数の非零性へ変換する重要な接続部分である。

ここでは、積分変換が持つ極と留数、捻りに使う素数の選び方、Landauの補題を適用する条件、実零点や極に関する例外を重点的に確認する必要がある。

### 10.3 主要不等式の確認

\`MainInequality.lean\` と、その入力になる定理A・B・Cが、この証明の独自性を支える中心部分である。

とりわけ、

- 短い形式が必要な空間を張ること
- 変換後の形式の大きさと格子指数の評価
- 十分な次元を持つ形式の族の存在
- 整数性と行列式・高さから得られる下界
- 上界と下界を比較した際の主項の相殺
- 最終的な誤差項の定数と指数

を独立に検討する必要がある。

### 10.4 背景理論と引用文献

\`Lib\` 以下にはMathlibに不足する背景理論が形式化されている。ガロア表現、p進Hodge理論、保型形式、Siegel–Weil公式など、多数の分野にまたがる。

それぞれの定理の仮定・結論・引用元が一致しているか、必要な場合は元文献と比較する必要がある。元プロジェクトの \`REFERENCES.md\` は出典一覧と、出典との比較についての説明を含む。

---

## 11. 再現可能性

読みやすい版をビルドするには、元READMEに記載されたLean v4.35.0と、指定されたMathlibのコミットを使用する。

プロジェクトのディレクトリで、次のコマンドを実行する。

\`\`\`bash
lake exe cache get
lake build
lake env lean scripts/PrintAxioms.lean
\`\`\`

- \`lake exe cache get\`：利用可能なビルドキャッシュを取得する。
- \`lake build\`：プロジェクトをビルドし、形式証明を検査する。
- \`PrintAxioms.lean\`：最終定理が依存する公理を表示する。

元READMEでは、12コア・メモリ24GBの環境で約1〜2時間のビルド時間が目安として示されている。キャッシュがない場合は追加の時間が必要になる。実際の所要時間は環境によって変わる。

読みやすい版のREADMEには、コンパイル済みモジュールをカーネルで再検査する \`leanchecker\` の利用方法も記載されている。

なお、ここで示したコマンドは元プロジェクトの再現方法であり、日本語解説リポジトリ自体をビルドするコマンドではない。

---

## 12. 結論

\`grh-lean\` の証明は、単にゼータ関数の零点を計算して確認するものではない。素数和の一方向評価を作り、その評価からL関数の零点の存在可能領域を排除するという解析的な戦略を採用している。

素数和の評価を実現するために、保型形式、Poincaré級数、テータ持ち上げ、Hecke作用素、格子、行列式、数体、指標の捻り、ガロア表現などが組み合わされる。証明の核心では、形式の大きさや格子指数に関する上界と、行列式・高さに基づく下界を比較し、主要項を相殺して誤差の上界を得る。

その後、一方向判定法によってL関数の \(\operatorname{Re}(s)>1/2\) での非零性を導き、関数等式による対称性で臨界帯の零点が実部 \(1/2\) にあることを示す。

このプロジェクトの大きな意義は、高度な数論の議論をLean 4で機械検査可能な形に落とし込んだ点にある。一方で、形式検査の成功と、人間の専門家による独立した数学的検証・学術的受容は別の段階である。今後の重要な作業は、命題と意図の一致、中心的な数学的議論、背景理論、引用文献を専門家が独立して検討できるようにすることである。

---

## 参考資料

### 元の証明

1. [lsernau/grh-lean — リポジトリ全体](https://github.com/lsernau/grh-lean)
2. [grh/README.md — 定理一覧・ビルド・検証状況](https://github.com/lsernau/grh-lean/blob/main/grh/README.md)
3. [grh/GUIDE.md — 読解順序・用語集・証明構成](https://github.com/lsernau/grh-lean/blob/main/grh/GUIDE.md)
4. [Statements.lean — 最終命題の定義](https://github.com/lsernau/grh-lean/blob/main/grh/src/Statements.lean)
5. [Main.lean — 5つの最終定理](https://github.com/lsernau/grh-lean/blob/main/grh/src/Main.lean)
6. [MainInequality.lean — 主要不等式](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/MainInequality.lean)
7. [OneSidedBound.lean — 素数和の一方向評価とGRHの半平面形](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/OneSidedBound.lean)
8. [Zeros/Criterion.lean — 一方向判定法](https://github.com/lsernau/grh-lean/blob/main/grh/src/New/Reduction/Zeros/Criterion.lean)
9. [Levent Alpögeによる元の証明資料](https://alpo.ge/remark.pdf)

### 本稿の注意

本稿は公開ソースに基づく二次的な解説である。元の証明の完全な翻訳ではなく、独立した数学的検証、査読、または著者による正式な論文ではない。証明の正当性についての最終的な評価は、元のLeanソースと依存ライブラリ、数学的な定義・補題・証明、および専門家による独立検証に基づいて行われるべきである。
