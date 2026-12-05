# 元アーカイブ版Lean証明の構造解析
## Tomodovodoo/Riemann の実ソースに基づく追加解説

> **重要な位置づけ**
>
> 本資料は [Tomodovodoo/Riemann](https://github.com/Tomodovodoo/Riemann) の公開README、Leanソース、プロジェクト設定を読んで構造を整理した日本語解説である。このリポジトリのREADMEは、Levent Alpögeによるリーマン予想の主張をLeanでミラーしたものと説明している。一方で、**このミラーにはビルド結果やLeanカーネル検査結果が含まれていない**とも明記されている。
>
> したがって、本稿はコードの構造や数学的な狙いを説明するものであり、このリポジトリの全ソースがコンパイル・検査に成功したと保証するものではない。

**対象：** [Tomodovodoo/Riemann](https://github.com/Tomodovodoo/Riemann)  
**確認したブランチ：** `main`  
**確認日：** 2026年12月5日

---

## 1. このリポジトリは何なのか

先に扱った [lsernau/grh-lean](https://github.com/lsernau/grh-lean) と、今回の [Tomodovodoo/Riemann](https://github.com/Tomodovodoo/Riemann) は、関係はあるものの同じプロジェクトではない。

- **Tomodovodoo/Riemann：** Levent Alpögeによる元の主張・証明アーカイブをLean形式でミラーした、大規模なソース集合。
- **lsernau/grh-lean：** Alpögeの証明を土台に、Claudeとの協働で短く書き直した研究成果。読みやすい版とコンパクト版を持ち、元READMEではLeanのビルドと独立検査の結果が報告されている。

つまり、今回のリポジトリを読む価値は、単に説明が長いことではない。元アーカイブの広範な数学的基盤、巨大な依存関係、最終定理に至る別の構成を調べられる点にある。

ただし、**ソース量の大きさは、証明の正しさや検証済みであることを意味しない。** これは最初に押さえておきたい点である。

## 2. 規模と開発環境

元リポジトリのREADMEは、アーカイブのスナップショットについて次の数値を掲載している。

| 項目 | READMEに記載された値 |
|---|---:|
| Leanソースファイル数 | 175,187 |
| Leanソース行数 | 17,374,215行 |
| 展開後のLeanソース | 約1.03 GB |
| 元の圧縮アーカイブ | 14分割、合計約239.3 MB |
| Lean | 4.33.1 |

この数字は、READMEが説明する `src/` 以下のスナップショットに関する値である。GitHubの画面上で表示されるリポジトリ容量や、APIで一度に取得できるファイル数とは異なる。

### 2.1 LeanとMathlibのバージョン

`lean-toolchain` は次を指定している。

```text
leanprover/lean4:v4.33.1
```

`lakefile.toml` はMathlibを次のコミットに固定している。

```text
0df444a360eaa60ab8c11dca51a86af692955474
```

さらに、ビルド設定では大きな証明を処理するため、スレッドスタックやheartbeatの上限などが大きく設定されている。

- `--tstack=400000`
- `maxHeartbeats = 4000000`
- `maxSynthPendingDepth = 3`
- `autoImplicit = false`

これは、一般的なLeanの小規模プロジェクトに比べて、型クラス探索や証明タクティクスにかなり大きな計算資源を割り当てる設定である。

### 2.2 ビルド結果について

READMEは、このミラーにビルド結果やカーネル検査結果を含めていないと明記している。

したがって、現時点でこのリポジトリについて言えるのは、**証明を主張するLeanソースとプロジェクト設定が公開されている**ということまでである。全175,187ファイルが指定環境でコンパイルできる、最終定理がカーネル検査を通過した、ということは、このREADMEだけからは確認できない。

---

## 3. ソースコード全体の構造

ルートの `src/` には、最終定理だけでなく、それを支える数学理論や補助定理が多数収録されている。主なディレクトリは次のとおり。

| ディレクトリ | 役割の概略 |
|---|---|
| `Development/` | 数論・保型形式・代数幾何などを組み合わせる研究上の構成と証明 |
| `CompanionTheory/` | 保型表現、Bessel模型、スペクトル幾何などの補助理論 |
| `Formalism/` | 証明で使う形式的な定義・一般補題・解析的評価 |
| `GroundTheory/` | 数体、局所体、p進Hodge理論、コホモロジーなどの基礎理論 |
| `Lemmata/` | 他の分野でも使える技術的な補題群 |
| `PositivityTheory/` | 保型形式や表現論に関する正値性・既知結果の整理 |
| `ReciprocityTheory/` | 類体論、Chebotarev、Galois理論、局所・大域体の相互関係 |
| `Supplements/` | 複数の結果をまとめ、最終定理として利用する入口 |
| `BuildAid/` | Leanのライブラリ提案機能などに対するビルド補助設定 |

ここで注意したいのは、これらが単純な「上から順に実行される手順」ではないことだ。Leanでは各ファイルが別のファイルをimportし、定義や補題の依存関係によって全体がつながっている。

### 3.1 Development：主な数学的開発

`Development/` の直下には、少なくとも次の大きな領域がある。

- `AbelianVarietyTheory/`：アーベル多様体、周期、格子、Hecke作用素、p進的な構造など。
- `AutomorphicArithmetic/`：保型形式、数体、Galois表現、モジュラリティ、テータ対応、Selmer的な構成など。
- `AutomorphicSpectrum/`：保型スペクトルや表現の分解・分類に関係する部分。
- `DiscreteGroups/`：離散群の構造。
- `EtaleCohomology/`：エタールコホモロジー。
- `ResolutionOfSingularities/`：特異点解消に関係する理論。
- `WeilBound/`：Weil型評価や表現論的な基盤。

この構成から分かるのは、最終的なL関数の零点評価だけを単独で証明しているのではなく、その前段に膨大な代数・幾何・表現論の道具を用意しているということだ。

### 3.2 CompanionTheory：保型表現の補助理論

`CompanionTheory/` には、例えば次の分野が見える。

- `AutomorphicTheory/BesselOrbitBounds`
- `AutomorphicTheory/BesselWaveGrids`
- `AutomorphicTheory/CompactTopologicalForms`
- `AutomorphicTheory/HarishChandraMultiplicity`
- `AutomorphicTheory/LocalBesselUniqueness`
- `AutomorphicTheory/TemperedLocalSpectra`
- `EightfoldTheory/`
- `HarishChandraModules/`
- `RealGroups/`
- `SpectralGeometry/`
- `ThickeningEstimates/`

Bessel模型は、保型表現の関数や線形汎関数を特定の部分群に沿って調べる道具である。Bessel積分やその一意性・評価は、表現の識別やスペクトル的な評価と結び付く。

このリポジトリでは、Bessel写像の一意性、Bessel波のグリッド、積やノルムの評価などが、個別のLeanファイルとして細分化されている。これは、最終的な定理の証明だけでなく、その背後の表現論的な道具まで形式化しようとする構成である。

### 3.3 GroundTheory：基礎となる数論・幾何

`GroundTheory/` には、次の領域が置かれている。

- 算術幾何
- 保型形式
- Brauer理論
- 関数体
- 大域体・局所体
- 高さとテータ関数
- イデールの根
- p進Hodge理論
- 冪部分群
- プロ有限群のコホモロジー
- Tateコホモロジー

これらは、保型形式の構成やGalois表現、数体上の局所・大域的な比較を行う際の基盤になる。

### 3.4 Formalism・Lemmata・ReciprocityTheory

`Formalism/` はさらに細かく、ガンマ因子の非零性、Landau型の零点排除、L関数の評価、Galoisコホモロジー、格子、テータ関数、素数の存在などを扱う。

`ReciprocityTheory/` は、類体論、Chebotarevの定理、Galois群、局所体、幾何数論、群コホモロジーなどをまとめている。

`Lemmata/` は、行列式、格子、分母の除去、固有ベクトル、積分、評価不等式など、証明中で繰り返し使う技術的結果の集合である。

このように、元アーカイブは「RHを証明する数本のファイル」ではなく、最終結果の背後にある広い数学的環境を含む巨大な形式化プロジェクトとして構成されている。

---

## 4. 最終定理の入口を実際のLeanコードから読む

このリポジトリでは、最終定理への入口が `src/Main.lean` に置かれている。

その内容は非常に短い。

```lean
import Statements
import Supplements.Kernels.MainTheoremsAll

theorem riemannHypothesis : RiemannHypothesis := rhOfAll

theorem riemannZeta_eq_zero_re : RiemannZetaZerosOnLine := rhOfAll

theorem LFunction_ne_zero_of_half_lt_re : DirichletLNonvanishingRightOfHalf := allChi

theorem LFunction_eq_zero_re : DirichletLZerosOnLine := claimAll.2.1

theorem LFunction_eq_zero_re_of_isPrimitive : PrimitiveDirichletLZerosOnLine := critAll
```

つまり、ここで新たな計算を大量に行っているわけではない。すでに別のファイルで構成された定理を、最終的な名前に結び付けている。

実際に数学的な内容を理解するには、`Supplements/Kernels/MainTheoremsAll.lean` から依存関係を逆にたどる必要がある。

### 4.1 Statements.lean：何を主張するのか

`src/Statements.lean` は、4つの命題を定義している。

1. ゼータ関数の非自明な零点の実部が \(1/2\) であること。
2. ディリクレL関数が \(\operatorname{Re}(s)>1/2\) で消えないこと。ただし主指標の \(s=1\) は例外。
3. \(0<\operatorname{Re}(s)<1\) のL関数の零点の実部が \(1/2\) であること。
4. 原始ディリクレ指標に限定した同様の零点条件。

ここで2番目の「右半平面での非零性」が、証明全体の中心的な中間結果になっている。

---

## 5. 最終定理に至る実際のファイル構造

公開ソースから確認できる主要なimport関係を、簡略化して示す。

```text
src/Main.lean
└─ Supplements/Kernels/MainTheoremsAll.lean
   ├─ Supplements/Kernels/MainTheoremsCritical.lean
   │  ├─ Supplements/Kernels/MainTheorems.lean
   │  │  ├─ Formalism/GammaFactorNonvanishing/CritLine.lean
   │  │  ├─ Development/AutomorphicArithmetic/CharacterBoxes/ClaimStrip.lean
   │  │  └─ Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean
   │  ├─ SmallClassNumbers/ClassNumberThree.lean
   │  ├─ SmallClassNumbers/LenEqZeroIff.lean
   │  └─ SmallClassNumbers/OnePoint.lean
   └─ SmallClassNumbers/CorGKOf.lean
```

これは理解のための抜粋であり、実際のimport関係をすべて列挙したものではない。各ファイルの内部には、さらに多数の依存先がある。

### 5.1 MainTheorems.lean：半平面の非零性から最終定理へ

`Supplements/Kernels/MainTheorems.lean` では、次の定理を構成している。

- `allChi`：すべての法・すべてのディリクレ指標に対し、実部が \(1/2\) より大きい領域でL関数が消えない。
- `rhOfAll`：上記の結果からリーマン予想を導く。
- `critAll`：原始指標のL関数について、臨界帯の零点が実部 \(1/2\) にあることを導く。
- `claimAll`：半平面形、臨界帯形、ゼータ関数の命題をまとめたもの。

したがって、中心となる課題は `allChi`、つまりL関数の右半平面における非零性を作る部分である。

### 5.2 MainTheoremsCritical.lean：臨界線と算術的な補助結果

[`MainTheoremsCritical.lean`](https://github.com/Tomodovodoo/Riemann/blob/main/src/Supplements/Kernels/MainTheoremsCritical.lean) は、最終定理ファイルに加えて、次の小さなクラス数に関するファイルを読み込む。

- [`ClassNumberThree.lean`](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/ClassNumberThree.lean)
- [`LenEqZeroIff.lean`](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/LenEqZeroIff.lean)
- [`OnePoint.lean`](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/OnePoint.lean)

これらは、単なる関数等式の計算ではなく、数体のクラス数、p進的な係数環、コホモロジー群、変形・持ち上げの存在などを扱う算術的な構成に関係している。

### 5.3 MainTheoremsAll.lean：残りの算術的な条件を結合する

`MainTheoremsAll.lean` は、`MainTheoremsCritical` に加えて `CorGKOf.lean` を読み込む。

この追加ファイルは、ある種のGalois・コホモロジー・保型性に関する入力を組み立て、`U3.CorGK` という結果を導き、さらに `Bound` という評価へつなげている。

このため、元アーカイブの証明は、解析的な零点の議論だけで完結しているのではない。数体・Galois表現・保型性・コホモロジー・局所的な持ち上げなどの補助定理が、最終的なL関数の結論の土台になっている。

---

## 6. L関数の零点をどう臨界線へ押し込むか

この部分は、元アーカイブのコードが比較的直接的に読める。

### 6.1 右半平面での非零性

`UpperTheory.EveryCharacter` は、

\[
\operatorname{Re}(s)>\frac12
\quad\Longrightarrow\quad
L(s,\chi)\ne0
\]

をすべての法・すべてのディリクレ指標について述べる命題である。主指標の \(s=1\) は例外としている。

この命題が証明の中心的な入力になる。

### 6.2 非原始指標から原始指標へ

`ClaimStrip.lean` は、非原始指標に対応するL関数の零点を、その原始指標に対応するL関数の零点に移す補題を持つ。

ディリクレL関数の法を引き上げると、元のL関数に有限個のEuler因子が掛け合わされる。そこで、実部が正なら各Euler因子

\[
1-\chi(p)p^{-s}
\]

がゼロにならないことを示す。

実際、\(|\chi(p)|\le1\) であり、\(p>1\)、\(\operatorname{Re}(s)>0\) なら

\[
|p^{-s}|=p^{-\operatorname{Re}(s)}<1.
\]

したがって \(|\chi(p)p^{-s}|<1\) であり、これが1に等しくなることはない。よってEuler因子は非零である。

この事実によって、非原始指標の零点を原始指標側へ移すことができる。

### 6.3 関数等式によって零点を反射する

原始指標については、完成L関数の関数等式を使う。

概略的には、\(L(s,\chi)\) に零点があるとき、ガンマ因子がその場所でゼロでないことを確かめたうえで、完成L関数にも零点があるとする。関数等式により、逆指標 \(\chi^{-1}\) の \(1-s\) にも零点が移る。

\[
s \longleftrightarrow 1-s
\]

ここで \(0<\operatorname{Re}(s)<1\) とする。

- \(\operatorname{Re}(s)>1/2\) なら、右半平面での非零性に反する。
- \(\operatorname{Re}(s)<1/2\) なら、反射した \(1-s\) の実部は \(1/2\) より大きくなり、やはり非零性に反する。

残るのは

\[
\operatorname{Re}(s)=\frac12
\]

だけである。

この議論は `Claim.prim_reflect` と `Claim.strip` に記述されている。

### 6.4 ゼータ関数への適用

ゼータ関数は法1のディリクレ指標に対応するL関数として扱える。コードでは、L関数の半平面非零性を利用し、さらに完成ゼータ関数の対称性とガンマ因子の極を確認して、ゼータ関数の零点の位置へ結論を移している。

**対応するファイル：**

- [ClaimStrip.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/CharacterBoxes/ClaimStrip.lean)
- [CritLine.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Formalism/GammaFactorNonvanishing/CritLine.lean)
- [RhOfRight.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Formalism/GammaFactorNonvanishing/RhOfRight.lean)

---

## 7. 右半平面の非零性を作る大域的な構成

最終結果を支える大きな部分は、`CharacterBoxes/MainConclusion.lean` と、その背後の保型・Galois理論の構成である。

### 7.1 最終的な入力はGalois表現に関係する条件

`MainConclusion.lean` では、ある種の行列表示・Galois表現に関する条件

`UpperTheory.GalStar.Row0b fun h rc => UpperTheory.Zero.LLC.IsRecT h rc`

から、すべてのディリクレ指標に対する非零性 `UpperTheory.EveryCharacter` を導いている。

この条件をここでは「最終段階に必要なGalois表現上の局所・大域的な入力」と理解すればよい。具体的な定義や仮定は、元コードの該当する型・定理を読む必要がある。

### 7.2 保型的な窓（automorphic window）

[`VwinOfRow.lean`](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean) では、同じGalois表現上の条件から `UpperTheory.Top.VWin` を導いている。

その内部では、次のような要素が結び付けられる。

- 開像条件（Open Image Condition）
- 基底変換（Base Change）
- 保型表現に対する局所・大域入力
- 特定の族に対する保型性の成立範囲

この `VWin` を使い、`MainConclusion.lean` の `every_character_of_literature_of_vWin` が全指標の非零性へつなげている。

### 7.3 既知の数学文献との接続

[`TopMainZj.lean`](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TopMainZj.lean) は、開像条件から「文献に由来する入力」を組み立てる役割を持つ。

ソース上では、例えば次の理論・結果の名前が現れる。

**局所表現論・保型表現**

- Bernstein–Zelevinsky理論に関する有限性・既約性
- Jacquet–Shalikaの結果
- Langlandsの多重列・分類に関する構成
- Gelfand–Kazhdan双対性
- Clozelの純粋性やコホモロジーに関する結果
- 局所的な逆定理や局所Langlands対応に関係する入力

**Galois表現・数論**

- 大域的Artin相互法則
- ray class fieldに関する結果
- Heckeのl進表現
- de Rham性・potentially semistable性
- Galoisコホモロジーに関係する入力

**CM・アーベル多様体・周期**

- Grothendieckの変形理論
- アーベル多様体のde Rham性
- Gauss–Manin接続・周期比較
- Serre–Tateの良い還元
- CMに関する楕円曲線の結果
- Hilbert類体
- Siegel–Klingen–Deligne–Ribetに関係する結果
- 部分ゼータ関数やHecke–Tateの関数等式

これらは単なる参考文献一覧ではない。Leanコードの中では、それぞれの数学的結果が型として整理され、必要な入力の束として最終的な構成へ渡される。

ただし、個々の文献結果がどのように形式化され、何を仮定しているかは、その宣言と証明を個別に確認する必要がある。ここで名前を挙げたことだけで、すべての引用元との対応や適用条件が検証済みだと意味するわけではない。

---

## 8. 小さなクラス数・p進コホモロジーに関係する補助経路

元アーカイブの特徴的な部分として、`SmallClassNumbers/` 以下の4ファイルがある。

### 8.1 ClassNumberThree.lean

このファイルは、

\[
\operatorname{classNumber}(K^\ast_3)=1
\]

という形の結果を証明している。ここで \(K^\ast_3\) はコード中で定義された特定の二次体である。

さらに、p進的な係数環 \(O\)、素数 \(l\)、指数 \(e\) に対し、`len` という量を定義する。

コード上では、`len` はある `ShaU` 型の部分構造の \(O\)-加群としての長さ（module length）である。

そして `Bound` という命題で、一定の条件を満たす素数の有限集合について、

- その長さが無限大にならないこと
- 対数で重み付けした長さの合計が、\(e\) の多項式程度で抑えられること

を要求する。

最後に、`bound_of` は `U3.CorGK` からこの `Bound` を導く。

### 8.2 LenEqZeroIff.lean

このファイルは、

\[
\operatorname{len}=0
\quad\Longleftrightarrow\quad
\operatorname{Vanish}
\]

という対応を形式化する。

ここで `Vanish` は、Galois群上の連続なコサイクルが、指定された局所条件のもとでコバウンダリとして表せる、という形の消滅条件である。

つまり、加群の長さがゼロであることと、コホモロジー的な障害が消えることを対応させている。

さらに `Bound` から、ある大きな素数について `Vanish` が成立する条件を与える `Large` を導く。

直感的には、**代数的な長さの評価を、Galoisコホモロジーの消滅条件へ翻訳する**役割を担う。

### 8.3 OnePoint.lean

`OnePoint` は、ある種の局所的なデータとGalois表現の条件から、印付きの点・局所環・表現などの組を構成する存在命題である。

`onePoint` の仮定には、概ね次の種類の入力が現れる。

- CohInp：コホモロジー的入力
- LemmaM、LemmaM'、LemmaP：補助的な局所・変形理論上の補題
- Kato関連の条件
- RigI、RigII：剛性・変形の条件
- AdmI：許容性の条件
- Automorphy：保型性に関する条件

この定理は、単なる数値不等式ではなく、局所的な変形・持ち上げの対象を実際に構成する部分である。

### 8.4 CorGKOf.lean

`CorGKOf.lean` は、これらの補助条件をまとめて `U3.CorGK` を導く。

さらに、

`litN`

という命題で、文献由来の局所表現論・保型性・Galoisコホモロジー・CMアーベル幾何の入力をまとめる。

その後、

`published_hypotheses_from_patching_alt`

を通じて必要な仮定を組み立て、`corGK` と `bound` へつなげている。

ここで重要なのは、既存文献の結果をどのような型として受け入れ、どのように組み合わせているかを明示している点である。人間による検証では、これらの「文献由来の入力」の正確な仮定・結論・出典対応を一つずつ確認する必要がある。

---

## 9. 元アーカイブ版と lsernau/grh-lean の違い

両者を混ぜて扱わないことが重要である。

| 比較項目 | Tomodovodoo/Riemann | lsernau/grh-lean |
|---|---|---|
| 位置づけ | 元の主張・証明アーカイブのミラー | Alpögeの証明を土台にした短い書き直し |
| Lean | 4.33.1 | 4.35.0 |
| 数学ライブラリ | Mathlibの指定コミット `0df444a...` | Mathlibの指定コミット `56a00585...` |
| 規模 | README記載で17,374,215行 | 読みやすい版約30万行、コンパクト版約7.6万行 |
| 構成 | 多数の基礎理論・研究モジュールを含む | 背景理論と証明の流れを再構成 |
| ビルド・検査 | READMEに結果なし | READMEにビルド・カーネル検査・独立検査の結果あり |
| 読みやすさ | 元アーカイブの全体像・依存関係の把握に向く | 証明の主要な流れを追いやすい |

この表から分かるように、元アーカイブの方がファイル数や行数ははるかに大きい。しかし、**大規模な元アーカイブのミラーであることと、短い書き直し版で機械検査の結果が報告されていることは別の情報**である。

特に、Tomodovodoo/RiemannのREADMEは検査結果を含めていないため、lsernau/grh-leanで報告された検査結果を、そのままTomodovodoo/Riemannにも適用してはいけない。

---

## 10. 人間が読むべき順序

元アーカイブは非常に大きいため、全ファイルを最初から読むのは現実的ではない。まずは最終定理の入口と、その直前の論理を確認するのがよい。

| 順番 | ファイル | 目的 |
|---:|---|---|
| 1 | [src/Statements.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Statements.lean) | 最終的な数学的命題を確認 |
| 2 | [src/Main.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Main.lean) | 5つの定理の入口を確認 |
| 3 | [MainTheoremsAll.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Supplements/Kernels/MainTheoremsAll.lean) | 最終定理が依存するまとまりを見る |
| 4 | [MainTheorems.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Supplements/Kernels/MainTheorems.lean) | 全指標の非零性とRHの関係を見る |
| 5 | [MainConclusion.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean) | 全指標の非零性がどの入力から導かれるかを見る |
| 6 | [VwinOfRow.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean) | Galois表現の入力から保型的な窓を作る |
| 7 | [TopMainZj.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TopMainZj.lean) | 文献由来の局所・保型・CM入力を確認 |
| 8 | [ClaimStrip.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/CharacterBoxes/ClaimStrip.lean) | 非零性から臨界帯の零点を排除する論理 |
| 9 | [CritLine.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Formalism/GammaFactorNonvanishing/CritLine.lean) | 原始指標の関数等式・ガンマ因子を使う |
| 10 | [CorGKOf.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/CorGKOf.lean) | 文献入力や小クラス数の補助結果がどう統合されるかを見る |

これは人間の理解を優先した読解順であり、Leanの正確なコンパイル順・import順そのものではない。

---

## 11. このリポジトリを検証するなら

このミラーを独立に検証したい場合、少なくとも次の作業が必要である。

1. README記載のLean 4.33.1を用意する。
2. Mathlibを指定コミットに固定する。
3. `lakefile.toml` に列挙されたdefault targetsをビルドする。
4. `src/Main.lean` の5つの定理が最終的に型検査されるか確認する。
5. 最終定理の公理依存関係を調べる。
6. importされる文献由来の定理・補助理論・各定義の仮定を個別に確認する。
7. 必要に応じて、独立検査器や別環境で再検査する。

現時点では、このリポジトリのREADMEにビルド・カーネル検査結果が含まれていないため、検査ログが別途得られない限り、これらは未確認項目として扱うべきである。

なお、巨大なソースを取得・展開できたことや、`lakefile.toml` にビルド対象が列挙されていることだけでは、ビルド成功の証明にはならない。

---

## 12. まとめ：このアーカイブから新たに分かったこと

今回のリポジトリを調べたことで、先に見た短縮版だけでは見えにくかった点が明確になった。

1. **元アーカイブは極めて大規模である。** README記載では、17,374,215行、175,187個のLeanソースファイルからなる。
2. **最終定理は短い入口から呼び出される。** `src/Main.lean` は `Supplements/Kernels/MainTheoremsAll` の結果を最終名に結び付ける。
3. **中心は全ディリクレ指標の右半平面非零性である。** そこから関数等式・ガンマ因子・反射対称性を使って臨界線の主張へ進む。
4. **大規模な保型・Galois・算術幾何の構成が必要になる。** 文献由来の局所表現論、保型性、CM・アーベル幾何、p進コホモロジーなどが組み合わされている。
5. **小クラス数・コホモロジーの補助経路も含まれる。** `ClassNumberThree`、`LenEqZeroIff`、`OnePoint`、`CorGKOf` がその一例である。
6. **このミラーの機械検査状況は未確認である。** README自身がビルド・カーネル検査結果を含めていないと明記している。

したがって、このアーカイブは、元の形式化の広がりや依存関係を研究するための重要な資料として扱うのが適切である。一方、検証状況については、別の短縮版 `lsernau/grh-lean` の公開報告と混同せず、このミラー自身の再現・検査結果を確認する必要がある。

---

## 参考資料

### 元アーカイブ

- [Tomodovodoo/Riemann — README](https://github.com/Tomodovodoo/Riemann)
- [src/Main.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Main.lean)
- [src/Statements.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Statements.lean)
- [lakefile.toml](https://github.com/Tomodovodoo/Riemann/blob/main/lakefile.toml)
- [MainTheoremsAll.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Supplements/Kernels/MainTheoremsAll.lean)
- [MainTheorems.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Supplements/Kernels/MainTheorems.lean)
- [MainTheoremsCritical.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Supplements/Kernels/MainTheoremsCritical.lean)
- [TopMainZj.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/TopMainZj.lean)
- [VwinOfRow.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean)
- [ClassNumberThree.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/ClassNumberThree.lean)
- [LenEqZeroIff.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/LenEqZeroIff.lean)
- [OnePoint.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/OnePoint.lean)
- [MainConclusion.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean)
- [ClaimStrip.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/CharacterBoxes/ClaimStrip.lean)
- [CorGKOf.lean](https://github.com/Tomodovodoo/Riemann/blob/main/src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/CorGKOf.lean)

### 短縮版・比較対象

- [lsernau/grh-lean](https://github.com/lsernau/grh-lean)
- [lsernau/grh-lean — 読みやすい版のREADME](https://github.com/lsernau/grh-lean/blob/main/grh/README.md)
- [lsernau/grh-lean — GUIDE](https://github.com/lsernau/grh-lean/blob/main/grh/GUIDE.md)
- [Levent Alpögeによる元の証明資料](https://alpo.ge/remark.pdf)

---

*本稿は公開されたソースコードとREADMEをもとにした二次的な構造解説である。元の証明の完全な翻訳、独立した数学的証明、査読済み論文、あるいはこのミラーのビルド成功報告ではない。*


---

## 13. Leanソースを直接照合した証明経路の詳細

ここではREADMEやディレクトリ名から推測するのではなく、元アーカイブの次の実ファイルを取得し、宣言と証明項を照合した。

- `src/Statements.lean`
- `src/Main.lean`
- `src/Supplements/Kernels/MainTheoremsAll.lean`
- `src/Supplements/Kernels/MainTheorems.lean`
- `src/Development/AutomorphicArithmetic/CharacterBoxes/MainConclusion.lean`
- `src/Development/AutomorphicArithmetic/CharacterBoxes/ClaimStrip.lean`
- `src/Formalism/GammaFactorNonvanishing/CritLine.lean`
- `src/Development/AutomorphicArithmetic/AutomorphicVarieties/ModularityArgument/ThresholdArguments/DenseThresholdCases/VwinOfRow.lean`
- `src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/CorGKOf.lean`
- `src/Development/AutomorphicArithmetic/AutomorphicVarieties/SmallClassNumbers/ClassNumberThree.lean`

以下は取得できたソースに基づく説明である。import先の全依存ファイルを再ビルドしたという意味ではなく、また数学的な独立検証が完了したという意味でもない。

### 13.1 最終命題をコードの型として読む

`Statements.lean` では、最終的な主張を4つの命題として定義している。

| Lean上の命題 | 型が述べている内容 |
|---|---|
| `RiemannZetaZerosOnLine` | ゼータ関数の零点について、負の偶数に対応する自明な零点を除き、実部が (1/2) であること。コード上では (s=1) も例外条件として明記される |
| `DirichletLNonvanishingRightOfHalf` | 任意の正の法 (N)、ディリクレ指標 (chi)、複素数 (s) について、(operatorname{Re}(s)>1/2) かつ「(chi) が主指標でない、または (s
e1)」なら (L(s,chi)
e0) |
| `DirichletLZerosOnLine` | (0<operatorname{Re}(s)<1) にあるディリクレL関数の零点は、実部が (1/2) であること |
| `PrimitiveDirichletLZerosOnLine` | 上記の零点の結論を、原始指標に限定して述べたもの |

ここで大切なのは、2番目の「右半平面での非零性」が、単なる補助的な性質ではなく、臨界線上への零点の位置決定に使われる中核命題だという点である。

また、`RiemannZetaZerosOnLine` はソース上で独自に定義された命題であり、`RiemannHypothesis` はMathlib側の定義をimportしている。両者がどのように同値になるかは、最終定理の型とMathlibの定義を合わせて確認する必要がある。

### 13.2 最終ファイルは証明を再掲せず、既存の定理を束ねる

`src/Main.lean` の実際の内容は、次の構造である。

```lean
import Statements
import Supplements.Kernels.MainTheoremsAll

theorem riemannHypothesis : RiemannHypothesis := rhOfAll
theorem riemannZeta_eq_zero_re : RiemannZetaZerosOnLine := rhOfAll
theorem LFunction_ne_zero_of_half_lt_re :
    DirichletLNonvanishingRightOfHalf := allChi
theorem LFunction_eq_zero_re :
    DirichletLZerosOnLine := claimAll.2.1
theorem LFunction_eq_zero_re_of_isPrimitive :
    PrimitiveDirichletLZerosOnLine := critAll
```

このファイルは、巨大な証明を直接展開していない。すでに別ファイルで構成された `rhOfAll`、`allChi`、`claimAll`、`critAll` を、外部から参照しやすい最終定理名に割り当てている。

そのため、`Main.lean` だけを読んでも証明の核心は分からない。数学的な依存関係を追うには、これらの定理の定義元へ戻る必要がある。

### 13.3 最終定理までのimport・定理の接続

取得したファイルから直接確認できる接続は、次のように整理できる。

```text
src/Main.lean
└─ Supplements/Kernels/MainTheoremsAll.lean
   ├─ Supplements/Kernels/MainTheoremsCritical.lean
   │  └─ Supplements/Kernels/MainTheorems.lean
   │     ├─ Formalism/GammaFactorNonvanishing/CritLine.lean
   │     ├─ CharacterBoxes/ClaimStrip.lean
   │     └─ CharacterBoxes/MainConclusion.lean
   └─ SmallClassNumbers/CorGKOf.lean
```

これは主要な接続だけを抜き出した図であり、全import・全依存関係を表したものではない。特に、ファイルがimportされていることと、そのファイル内の特定の定理が最終定理の証明項から実際に参照されていることは同じではない。後者を確定するには、Leanの依存関係・定理参照をさらに追跡する必要がある。

`MainTheorems.lean` では、次の定義が明示されている。

- `allChi` は `UpperTheory.FinalTheorems.everyCharacter` を参照する。
- `rhOfAll` は `Formalism.VW.rh_of_every allChi` である。
- `critAll` は `Formalism.VW.critLine allChi ...` を適用する。
- `claimAll` は `allChi`、`Claim.strip allChi`、`Claim.zeta allChi` の3つを組にしている。

この構成から、証明の大きな分岐は「全指標の右半平面非零性を作る部分」と「それを零点の位置へ変換する部分」に分けて読める。

### 13.4 全指標の非零性を構成する入口

`MainConclusion.lean` には、次の2段階が記述されている。

1. `everyCharacter_of_row` は、Galois表現に関する `UpperTheory.GalStar.Row0b ...` という条件から、`UpperTheory.EveryCharacter` を導く。
2. `everyCharacter` は、その条件として `UpperTheory.Gal.Int.galoisLocalGlobalStrong_recParameter` を与え、最終的に全指標の非零性を得る。

ソースの骨格は次のとおりである。

```lean
theorem UpperTheory.FinalTheorems.everyCharacter_of_row
    (h : UpperTheory.GalStar.Row0b ...) :
    UpperTheory.EveryCharacter :=
  UpperTheory.LiteratureTheorems.every_character_of_literature_of_vWin
    ⟨h, UpperTheory.Zero.LLC.recTExists, h⟩
    (UpperTheory.One.vwin_of_row h)

theorem UpperTheory.FinalTheorems.everyCharacter :
    UpperTheory.EveryCharacter :=
  UpperTheory.FinalTheorems.everyCharacter_of_row
    UpperTheory.Gal.Int.galoisLocalGlobalStrong_recParameter
```

ここで `EveryCharacter` は、すべての法・ディリクレ指標に対する右半平面非零性を表す。したがって、この箇所は、解析的な零点排除に必要な結論を、Galois表現・局所Langlands的な条件と文献由来の保型的入力から組み立てる接続点である。

ただし、`galoisLocalGlobalStrong_recParameter` や `every_character_of_literature_of_vWin` の内部で使われる全仮定・全補題は、このファイルだけでは読み切れない。専門家による検証では、これらの型の定義元と証明依存先を追い、各仮定が意図した数学的定理を正確に表しているか確認する必要がある。

### 13.5 VWin（保型的な窓）の構成

`Vwin_of_row` の実際の証明は、Galois表現に関する条件 `h` から、次の呼び出しによって `UpperTheory.Top.VWin` を構成している。

```lean
UpperTheory.One.Join.automorphic_window_of_inputs
  (UpperTheory.LiteratureTheorems.OpenImageCondition.mk h)
  UpperTheory.BaseChangeIdentities.baseChangeN
  h
```

ここから直接言えるのは、少なくともこの定理の証明が、

- `OpenImageCondition.mk h` による開像条件のパッケージ化
- `baseChangeN` という基底変換に関する入力
- 元の条件 `h`

を使って保型的な窓 `VWin` を得る、ということである。

「窓」という名前だけから、その数学的な内容を一般的な意味で推測してはいけない。正確な定義・量化範囲・例外条件は `UpperTheory.Top.VWin` の定義と `automorphic_window_of_inputs` の型を確認して判断する必要がある。

### 13.6 零点を臨界線へ移す議論：有限Euler因子

`ClaimStrip.lean` の `factor_ne_zero` は、素数 (p) とディリクレ指標 (psi) に対して

[
1-psi(p)p^{-s}
e0
quad	ext{if}quad operatorname{Re}(s)>0
]

を証明する。

証明の要点は、ディリクレ指標の値について (lVertpsi(p)Vertle1) が成り立ち、さらに (p>1) かつ (operatorname{Re}(s)>0) なら

[
lVert p^{-s}Vert=p^{-operatorname{Re}(s)}<1
]

となることである。したがって積のノルムも1未満であり、(psi(p)p^{-s}=1) は起こらない。

続く `prim_zero` は、指標 (chi) のL関数がゼロなら、その原始指標 (chi.mathrm{primitiveCharacter}) のL関数もゼロになることを示す。ここでは `LFunction_changeLevel` による法の変更公式を使い、有限個のEuler因子の積がゼロになった可能性を調べる。各因子が `factor_ne_zero` で非零と分かるため、零点は原始指標側へ移る。

この処理が必要なのは、関数等式を使う次の反射段階が、原始指標について適用される形で記述されているためである。

### 13.7 零点を臨界線へ移す議論：完成L関数と関数等式

`ClaimStrip.lean` の `gamma_ne_zero` は、実部が正の領域でディリクレL関数のガンマ因子が非零であることを示す。指標の偶奇でガンマ因子の定義を分け、実部が正のガンマ関数の非零性を使っている。

次に `prim_reflect` は、原始指標 (psi) のL関数が (s) でゼロなら、逆指標 (psi^{-1}) のL関数が (1-s) でゼロになることを示す。論理は次の順である。

1. (0<operatorname{Re}(s)<1) から (s
e0) と (1-s
e0) を得る。
2. ガンマ因子が非零であることを使い、L関数の零点を完成L関数の零点へ移す。
3. 原始指標の完成L関数に対する関数等式を適用する。
4. 逆指標側のガンマ因子も非零であることを使い、完成L関数の零点を通常のL関数の零点へ戻す。

つまり、零点の反射は「関数等式を一行適用すれば終わり」ではない。完成L関数と通常のL関数の間にあるガンマ因子が、対象領域でゼロにならないことを別に確認している。

### 13.8 臨界帯の零点が実部 (1/2) に限られる理由

`Claim.strip` は、右半平面非零性 `HalfPlane` から、臨界帯の零点に関する `Strip` を導く。

(0<operatorname{Re}(s)<1) にある零点について、実部を次の3ケースに分ける。

- **(operatorname{Re}(s)>1/2)：** 右半平面非零性 `HalfPlane` に直接反する。
- **(operatorname{Re}(s)<1/2)：** まず `prim_zero` で原始指標へ移し、`prim_reflect` で (1-s) の零点を得る。すると (operatorname{Re}(1-s)>1/2) となり、右半平面非零性に反する。
- **(operatorname{Re}(s)=1/2)：** 求める結論である。

したがって、臨界帯の零点は実部 (1/2) に限られる。この議論は「右側を排除し、関数等式で左側を右側へ反射して排除する」という構造を持つ。

### 13.9 ゼータ関数の場合の追加処理

同じ `ClaimStrip.lean` の `zeta` は、ディリクレL関数の結論をゼータ関数へ移すだけでなく、実部が0以下の領域も別に処理している。

- (0<operatorname{Re}(s)<1) では、法1の指標に対応するL関数との関係を使って `strip` を適用する。
- (operatorname{Re}(s)ge1) では、ゼータ関数の既知の非零性を使う。
- (operatorname{Re}(s)le0) では、完成ゼータ関数の関数等式で (s) を (1-s) 側へ移す。ガンマ関数の零点が負の偶数に対応することを確認し、命題で除外している自明な零点を切り分ける。

このため、ゼータ関数の命題を確認するときは、単にL関数の臨界帯の議論だけでなく、負の実部の領域と自明な零点の扱いも確認対象になる。

### 13.10 CritLine.leanとの関係

`CritLine.lean` には、原始指標のL関数について、全指標の右半平面非零性から臨界線上の零点条件を得る `Formalism.VW.critLine` が定義されている。

その証明も、完成L関数への移行、関数等式による (smapsto1-s) の反射、右半平面非零性との矛盾を使う。実部が (1/2) より大きい場合は直接矛盾し、小さい場合は逆指標へ反射して矛盾する。

`MainTheorems.critAll` はこの `critLine` を呼び出している。一方、すべての指標を扱う `Claim.strip` は、非原始指標から原始指標への移行も含む。両方の実装が存在するため、検証ではそれぞれの対象範囲と例外条件が一致しているかを比較する価値がある。

### 13.11 小クラス数・コホモロジー側の補助結果をより正確に読む

`ClassNumberThree.lean` で実際に定義される `len` は、特定の二次体のクラス数だけを表すものではない。係数環 (O) 上の `ShaU` という加群に対する `Module.length` を、指標の捻りとパラメータ (e) を使って定義した量である。

同ファイルの `Bound` は、一定の条件を満たす素数の有限集合について、

1. 各 `len` が無限大ではないこと。
2. (log l) で重み付けした長さの和が、(e+1) のある固定次数の多項式で抑えられること。

を要求する。

また、`classNumber_three` はコード中の特定の体 `Kstar 3` の類数が1であることを証明する。`bound_of` は `U3.CorGK` を仮定して `Bound` を導く。したがって、このファイルには類数の計算、局所条件の補助、加群長の評価が同居している。

`CorGKOf.lean` の `litN` は、開像条件から局所入力・保型入力・Galoisコホモロジー入力・CMアーベル幾何入力を組み立て、`published_hypotheses_from_patching_alt` を通じて `corGK` を得る。その後、`bound` は `bound_of corGK` として上記の `Bound` へ進む。

ここで注意すべきことは、これらの名前だけで数学的内容が完全に分かったことにはならない点である。特に、`litN` に束ねられた文献由来の各入力について、元の定理の仮定・結論とLean側の型が一致しているかを照合する必要がある。また、`MainTheoremsAll.lean` が `CorGKOf` をimportしていることだけから、`bound` が最終定理の証明項に不可欠な依存であると断定することもできない。実際の依存性は定理参照グラフで確認する必要がある。

### 13.12 ソース照合から得られる検証上の優先順位

実際のコードを踏まえると、専門家による検証では次の順に確認すると論点が明確になる。

1. **命題の正確性：** `Statements.lean` の4命題とMathlibの `RiemannHypothesis` の定義を照合する。
2. **右半平面非零性の核：** `everyCharacter` が依存する `galoisLocalGlobalStrong_recParameter`、`VWin`、文献由来の保型入力を追跡する。
3. **保型的入力の適用条件：** `TopMainZj` とその下位定理について、局所・大域条件、基底変換、開像条件、適用対象の範囲を照合する。
4. **指標の変更：** `prim_zero` の法変更公式と有限Euler因子の非零性を確認する。
5. **関数等式：** 完成L関数・ガンマ因子・逆指標・(1-s) の対応を確認する。
6. **ゼータ関数の例外：** 負の偶数、(s=0)、(s=1)、実部が1以上の領域の処理を確認する。
7. **補助的な算術経路：** `CorGKOf`、`ClassNumberThree`、`LenEqZeroIff`、`OnePoint` の各型と文献上の仮定を確認する。
8. **再現性：** このミラー固有のLean 4.33.1・Mathlib固定コミットでビルドし、最終定理の公理依存とカーネル検査結果を保存する。

この優先順位は、証明が正しいと先に仮定するものではない。最終結論に直結する論理の接続と、数学的に重い入力を分離して監査するための読み方である。
