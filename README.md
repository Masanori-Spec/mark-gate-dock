# MarkGateDock — マークを通過するカーニングの境界を設計する

[配布ZIPをダウンロード](./MarkGateDock-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


GPOS PairPosのUseMarkFilteringSetは、集合に**含まれない**マークをスキップします。集合に含まれるマークは検索を遮るため、基底字形の間のマークによってカーニングの通過・遮断が切り替わります。MarkGateDockは指定した文脈を守り、許可した所属変更の中で複数lookupが共有するGDEF MarkGlyphSetsDefの生格納サイズを最小化します。pair XAdvance、字形、GID、GDEF分類は固定です。

English（配布ZIP内: `README.en.md`） · 実測照合票PDF（配布ZIP内: `examples/mark-card.pdf`） · 方法・比較（配布ZIP内: `METHODS.md`） · 検証（配布ZIP内: `VERIFICATION.md`） · [MIT](LICENSE)

## 試す

ZIPを展開。Python3.10以降（標準ライブラリのみ）。

    python3 markgatedock.py examples/shared-gates.json
    python3 markgatedock.py examples/gap-fill.json
    python3 markgatedock.py examples/gap-locked.json
    python3 markgatedock.py examples/conflict.json --output my-plan.json

- 主例：6役割の集合6→3、生MarkGlyphSetsDef 82→38B、指定9指摘→0、所属変更15。合成TTFでGDEF118→74B、全体2376→2332B。
- gap-fill：離れた4GID間の未指定・許可済みm2を加えると連続5GIDがCoverage format2になり20→18B。**m2を越すカーニングを新たに遮断**し、実測上、他の4サンプルrun（m2単体を含む）も挙動変更。既存挙動を守るにはmutableから外すか通過/遮断要求を明記。
- gap-locked：m2を固定し20Bを維持。conflict/plain-hold：要求矛盾・空runを遮断など不可能な条件でHOLD。gid-split：正のpair調整を含む必須遮断を満たすため12→24Bに増加。サイズ削減は保証しない。

## 実フォントへ反映

任意の既存フォントは自動書換えしません。実GID・現集合・許可変更を入力し、selected.members_by_roleを該当lookupのフォントソースへ手動反映してください。別lookup、markアンカー、実テキストを必ず再検証します。

同梱の `examples/fonts/shared-gates-after.fea` はオリジナル合成TTF用の実際のOpenType feature記述。GDEF分類・共有クラス・lookupflag UseMarkFilteringSetを例示し、FontToolsで再コンパイルしたshared-gates-fea.ttfがshared-gates-after.ttfとHarfBuzzで一致。空集合もコンパイル確認済み。実フォントのGDEFをこの合成例で丸ごと置換しないでください。

実Inkscape証跡は examples/native/gate-rows.svg と gate-before/after.png。同じfamily名のbefore/afterを同時にインストールしないでください。隔離フォント環境の試験です。

## 入力

- marks：1〜12個のidと実GID（1..128、昇順・重複なし）。GIDの連続性が生Coverage format1/2のサイズに影響。
- roles：1〜8独立pair lookup。id、非0符号付きdelta（-250..250）、old集合、mutable（所属変更を許可したマークのみ）。mutable外はoldの所属状態を固定。
- cases：1〜32件、id、run（0〜16個の既知マーク名、重複可）、apply真偽（true=pair通過、false=遮断）。集合員がrunに一つでもあれば遮断、空runは必ず通過。
- すべての指定を満たし、共有Coverageの生バイトとMarkGlyphSetsDefオフセット・ヘッダを最小化。次に所属変更数、次に入力役割順の整数ビットマスク（昇順GIDをLSBから）で同値解を選択。HOLDは診断JSON、既存出力パスは上書き拒否。

対象は静的TrueType、明示GDEF基底/マーク分類、横LTR、基底Left→マーク列→基底Rightの孤立したGPOS PairPos format1、LookupFlag=UseMarkFilteringSetのみ、マークにpair規則なし。GSUB、マーク添付、文脈lookup、IgnoreMarks併用、MarkAttachmentType、複雑スクリプト/RTL、可変フォント、他のGDEF/GPOS集合依存、全フォントサイズの大域最適化、未指定文脈の保持保証は対象外。全例架空・オリジナルPUA字形・オフライン。
