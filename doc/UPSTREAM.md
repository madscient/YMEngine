# UPSTREAM

AI 向けの記録。上流の ymfm（https://github.com/aaronsgiles/ymfm）に我々が挙げた issue の
内容と根拠、それぞれに対する YMEngine の側の対応、`extern/ymfm` を更新する手順。
YMEngine の開発経緯は `CHANGELOG.md`。

`extern/ymfm` は我々のフォーク ymfm-fix（https://github.com/madscient/ymfm-fix）の `main`。
直しの中身、上流への PR、上流の反応は ymfm-fix の `doc/fork/plan.md` が持つ（§0 が現在地、
§5 が YMEngine との突き合わせ）。ここには写さない。反対に、issue の内容と根拠の正本は
この文書で、ymfm-fix の側がここを参照している。

## 追い方

- 上流の反応は ymfm-fix の側で追っている。聞かれたら ymfm-fix の `doc/fork/plan.md` §0 を見る。
  自分で見るなら `gh issue view <番号> -R aaronsgiles/ymfm --json state,closedAt,comments`
- 上流への返事や PR は ymfm-fix の規則（ymfm-fix の `CLAUDE.md` §3）に従う。文面を利用者に
  見せ、了承を得てから出す
- 新しく issue を挙げたら、ここに節を足す

## extern/ymfm を更新するとき

1. 今の固定からの変更を読む。ymfm-fix の `doc/fork/plan.md` §5 も読む
   ```sh
   git -C extern/ymfm fetch origin
   git -C extern/ymfm log --oneline HEAD..origin/main -- src
   ```
2. `main` のコミットに固定する：`git -C extern/ymfm checkout --detach origin/main`
3. `CLAUDE.md` の回帰テストを全部走らせる。DLL を組み直して `c_api_test` も走らせる
4. 呼び出し側から見える挙動が変わったら、`README.md` の「チップ固有のレジスタの扱い」と
   `CHANGELOG.md` に書く
5. FMEngineTest の `dev/hwtest/opzref/` は、隣に置いた YMEngine の `extern/ymfm` を組み込む。
   OPZ が変わったら FMEngineTest の側に知らせる

`adpcm_b_rom_ram()` は上流への PR #95 の反応で名前や形が変わりうる。変わったら
`MemoryYmfmInterface::bindAdpcmBRomRam()` だけを直す。

## 最後に見た状態

2026-12-14（上流の HEAD は `7c14828`、`extern/ymfm` は ymfm-fix `e994e1e`）。直しはすべて
`e994e1e` に入っている。

| issue | 状態 | 上流への PR |
|---|---|---|
| #76 | オープン、コメントなし | #95（オープン） |
| #77 | クローズ（2026-12-07） | #85（取り込み済み） |
| #78 | クローズ（2026-12-10） | #83、#84、#87（取り込み済み） |
| #80 | オープン、コメントなし | 1 と 2 は #93、3 は #91（どちらもオープン） |
| #81 | オープン、コメントは我々の訂正だけ | #90（オープン） |
| #20（別の人） | オープン | #94（オープン） |

## YMEngine から挙げた issue

#76〜#78 は 2026-10-11 に、#80 と #81 は 2026-11-29 に、ymfm `81aec25` を対象に挙げた。
根拠の引用と測定値は issue の本文にある。「ymfm は」と書いた挙動は、どれも `81aec25` のもの。

### #76 ADPCM-B の ROM/RAM 選択と、Y8950 の 64K ビット

https://github.com/aaronsgiles/ymfm/issues/76

1. YM2608 と Y8950 の ROM/RAM 選択ビットが、`ymfm_external_read()` /
   `ymfm_external_write()` から見えない。ymfm はこのビットをアドレスの刻みにしか
   使わず、アクセスは `ACCESS_ADPCM_B` と番地だけで出てくる
2. Y8950 のレジスタ `$08` の bit1 は、資料では DRAM の種類（64K / 256K）の指定で、
   Y8950 に 8bit DRAM モードは無い。ymfm は `dram_8bit()` として扱い、刻みを
   32 バイトにする

YMEngine の側：

- 1 について。`MemoryYmfmInterface::bindAdpcmBRomRam()` がチップの `adpcm_b_rom_ram()` を
  見て、`ADPCM_B` / `ADPCM_B_ROMMODE` に振り分ける
- 2 について。コードの変更は要らない。64Kbit のときの番地の詰め方は `README.md` の
  「チップ固有のレジスタの扱い」に書いた

### #77 Y8950 の ADPCM-DATA（`$0F`）の読み出し

https://github.com/aaronsgiles/ymfm/issues/77

`y8950::read_data()` が `$0F` ではなく `$09` と `$1A` を ADPCM-B に回していて、
レジスタ経由の読み出しが外部メモリに届かない。

YMEngine の側：変更は要らない。YMEngine の API にはチップのレジスタを読む関数が無く、
この経路は呼ばれない。

### #78 YM2413 の EG

https://github.com/aaronsgiles/ymfm/issues/78

1. EG のレンジと分解能が 10 ビット・96dB で、実チップ（7 ビット・0.375dB 刻み・
   48dB）と違う
2. アタックが OPL と同じ曲線で、実チップの粗い階段状と違う
3. DP と、固定のリリースレート（RR=7、RS=5）に KSR が掛からない
4. モジュレータがキーオフでリリースに入る（#68 と同じ内容で、参照だけした）

YMEngine の側：コードの変更は要らない。OPLL 系（YM2413、YMF281、YM2423、VRC7）の出力は
変わる。`keyoff_retrigger_test` の OPLL の判定はそのままで通る（**確認済み**：`e994e1e` で
走らせた。KEY OFF の谷は 0.0010 から 0.0000 に深くなる）。

### OPZ：#20 への返事と #80

根拠は、実チップの YM2414 の実測（3 回。同じ試験環境の YM2151 を対照にした）と、
nukeykt/YM2414-LLE（`8f41d04`。ダイショットから起こしたゲート単位の模型）の読解と描画。
文面に試験の機材の製品名は書いていない（利用者）。

- #20（2021 年に別の人が挙げた）への返事：
  https://github.com/aaronsgiles/ymfm/issues/20#issuecomment-7253172053
  作者は「TX81Z の書き方と両立する強い根拠が出るまで変えない」としていた。キーオンは 08h
  （OPM と同じ。実測と読解）、20h〜27h の bit6 ではキーオンしない（実測）、bit6 は
  チャンネルごとの EG の割り込みの許可で #54 の観察と一致する（読解）、と返した。最後の
  1 文「TX81Z の並びはキーオフと割り込みの許可と読める」は読解からの推測（そう書いてある。
  利用者がそのままでよいとした）
- #80 https://github.com/aaronsgiles/ymfm/issues/80
  1. 出力の選び方：20h の bit7 で片側を選び、両側に出るのは 0Ah の bit2 と 30h の bit0 が
     両方 1 のときだけ（実測と読解）。ymfm は L = 30h の bit0、R = 20h の bit7 か 30h の bit0
  2. 0Ah の bit2 が 0 のとき、30h の bit1-0 が KC に足される（読解と実測）
  3. キーオンで EG を 2560/4095 に置いてからアタックする（読解。打ち直しの落ち込みは実測で
     約 40dB、ymfm は約 1dB）

YMEngine の側：

- `FmChipImpl::keyBitMask()` は OPZ のキーオンを 08h で見る。`keyoff_retrigger_test` の OPZ の
  場合がこれを見ている
- ymfm の出力 0・1 をそのまま L・R に出す。`part_gain_test` の OPZ の場合は、ch0 を出力 1、
  ch1 を出力 0 に出して、2 つを別の音にしている
- EG の割り込みは使わない（`ymfm_update_irq()` は空）

### #81 OPZ の FINE

https://github.com/aaronsgiles/ymfm/issues/81

ymfm は FINE を倍率（`MUL << 4`、0 なら 0x08）と固定周波数（`FXF << 4`、0 なら 8）に `|=` で
足すので、MUL = 0 や FXF = 0 で FINE が 8 以上だと bit3 が重なって足りなくなる。実チップ（3 回）と
YM2414-LLE はどちらも FINE/16 を足す（MUL = 0・FINE = 8 で実チップ 439.95Hz、ymfm 219.97Hz）。
ほかの倍率の設定は 3 者が 0.1% 以内で同じ（実測と描画）。

固定周波数のモードは、ymfm では頼んだ周波数の約 1/1024 で鳴る。issue の表の ymfm の値は
コードが意図した値で、鳴る値ではなかったので、コメントで訂正した：
https://github.com/aaronsgiles/ymfm/issues/81#issuecomment-7286682563

YMEngine の側：変更は要らない（OPZ の周波数を見ている試験は無い）。

## 関連する上流の issue と PR

- #54（オープン、返事なし。2023 年）：TX81Z の割り込み処理を追い、08h の書き込みの後に
  チップが IRQ を上げて状態レジスタにチャンネルを返す、と推測している。YM2414-LLE の
  20h の bit6（EG の割り込み）と一致する。#20 への返事で参照した
- PR #21（2022-07 に作者が閉じた）：#20 の直し（20h の書き込みでキーオンを見るときに
  08h を見ない）。作者は「TX81Z の再生が壊れる」として閉じた
- PR #40（取り込み済み、`e57300f`）：ADPCM-B の改修（EOS / PLAYING フラグ、ダミーリード、
  終端の扱い）。ADPCM-B の再生が変わる

## 根拠にした資料

- Y8950 Application Manual の 3-1-7（レジスタ `$08`）、3-1-11（`$0F`）、3-7、4-2 と
  Fig. 4-3。#76 と #77 の本文に引用がある
- "ADSR behavior of OPLL series"
  https://sites.google.com/site/undocumentedsoundchips/undocumented-tips/adsr-behavior-of-opll-series
- 参照実装：emu2413 `a1d5120`（v1.6.4）、Nuked-OPLL `1269cf5`
- OPZ：nukeykt/YM2414-LLE `8f41d04`（https://github.com/nukeykt/YM2414-LLE 、GPL-2.0）、
  Nuked-OPM `f209e6e`、sr4 の「FM音源 OPZのレジスタ解析」（ymfm の `ymfm_opz.cpp` が
  参照しているページ）、TX81Z の回路図（利用者の資料。SH1/SH2 の交差と、YM3012 から
  出力端子まで）

## 測り直すとき

issue の数値は、YMEngine を通さずに ymfm のチップを直接動かして測った。測定用の
プログラムはリポジトリに入れていない。ymfm-fix の `doc/fork/tests/` に、参照実装と比べる
道具がある。直接測るなら：

- ADPCM-B：`ymfm::ymfm_interface` を派生し、`ymfm_external_read()` に来たアクセス種別と番地を
  記録する。start=0x0010、end=0x0012 で再生し、読まれた番地の範囲を比べる。Y8950 で `$08` の
  bit1 を立てると、`81aec25` は 0x200〜0x25F、`e994e1e` は 0x020〜0x02B を読む。立てなければ
  どちらも 0x040〜0x04B（**確認済み**：2026-12-14 に両方で走らせた）
- Y8950 の読み出し：`$07`=0x20 にしてから `$0F` を6回読み、外部メモリの読み出しが
  起きるかを見る
- YM2413 の EG：`ymfm::ym2413` を派生して `m_fm.debug_operator(n)` を取り、
  `debug_eg_attenuation()` と `debug_eg_state()` を1サンプルごとに読む（チャンネル 0
  はオペレータ 0 がモジュレータ、1 がキャリア）。`generate()` は1サンプルずつ呼ぶ
- OPZ：#20 と #80 の数値は実チップの試験と、ymfm・YM2414-LLE の描画で測った。道具と
  手順は FMEngineTest の `dev/hwtest/`（手順は `README.md`、ymfm と YM2414-LLE の描画は
  `opzref/`、未決事項と 2026-11-30 からの記録は `plan.md`）。2026-11-29 の測定の記録は、
  兄弟の非公開のリポジトリに残っている。`opzref/` の手順どおりに組むと、ymfm の描画は
  `extern/ymfm`（ymfm-fix）の描画になる。issue に書いた ymfm の値を出すには、上流の
  `81aec25` の `src` を組み込む。ymfm の側だけを確かめるなら、`ymfm::ym2414` に書き込んで
  `generate()` の `data[0]`・`data[1]` を見る：08h = 78h | ch だけでキーオンするか、
  20h の bit7 で片側に出るか、AR = 12・RR = 4 でリリースの途中に打ち直したときに減衰量が
  一度上がるか
