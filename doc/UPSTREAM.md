# UPSTREAM

AI 向けの記録。上流の ymfm（https://github.com/aaronsgiles/ymfm）に挙げた issue と、
その追い方。YMEngine の開発経緯は `CHANGELOG.md`。

## 追い方

- 状態を見る：
  `gh issue view <番号> -R aaronsgiles/ymfm --json state,closedAt,comments`
- 見たら、下の「最後に見た状態」を書き換える。作者から質問が付いていたら、
  返事の文面を作って利用者に見せる（投稿は利用者の了承を得てから）
- `extern/ymfm` を更新する前に、下の issue が閉じているか、関連するコミットが
  入っているかを見る。入っていたら、それぞれの「入ったら」を実施する
- 新しく issue を挙げたら、ここに節を足す

## 最後に見た状態

2026-11-12：#76、#77、#78 はオープンでコメントなし（更新日時は 10-11 のまま）。
関連の #68（更新 2025-11-21）と PR #40（作者の最後のコメントは 2026-07-27）も
オープンで、動きなし。上流の HEAD は `81aec25`（2026-07-27）で、`extern/ymfm` が
固定しているコミットと同じ。`gh search issues --author` で見た限り、YMEngine の
持ち主の名義で ymfm に挙がっている issue・PR はこの 3 件だけ。

2026-11-29：OPZ の件で、既存の #20 に返事を出し、#80 と #81 を挙げた（下の「OPZ」）。
挙げる前に OPZ・YM2414・TX81Z で上流の issue と PR を探し、#20・#54・PR #21 を見つけた。

## YMEngine から挙げた issue

どれも 2026-10-11 に、ymfm `81aec25` を対象に挙げた。根拠の引用と測定値は issue の
本文にある。

### #76 ADPCM-B の ROM/RAM 選択と、Y8950 の 64K ビット

https://github.com/aaronsgiles/ymfm/issues/76

1. YM2608 と Y8950 の ROM/RAM 選択ビットが、`ymfm_external_read()` /
   `ymfm_external_write()` から見えない。ymfm はこのビットをアドレスの刻みにしか
   使わず、アクセスは `ACCESS_ADPCM_B` と番地だけで出てくる
2. Y8950 のレジスタ `$08` の bit1 は、資料では DRAM の種類（64K / 256K）の指定で、
   Y8950 に 8bit DRAM モードは無い。ymfm は `dram_8bit()` として扱い、刻みを
   32 バイトにする

入ったら：

- 1 について。YMEngine は選択ビットを覗くために `detail::Y8950Mem` と
  `detail::Ym2608Split::adpcmBRegs()` を挟み、`MemoryYmfmInterface::bindAdpcmBRegs()`
  で `ADPCM_B` / `ADPCM_B_ROMMODE` に振り分けている。上流が用意した手段（別の
  アクセス種別、または公開のアクセサ）に置き換え、`memory_map_test` と
  `c_api_test` を走らせる
- 2 について。YMEngine は ymfm の動作をそのまま通しているので、コードの変更は
  要らない。`memory_map_test` の route は、bit1 を立てても `ADPCM_B` を読むことだけ
  を見ていて、刻みには依らない（**未検証**：テストのコードを読んだ見立てで、
  刻みを変えて走らせてはいない）

### #77 Y8950 の ADPCM-DATA（`$0F`）の読み出し

https://github.com/aaronsgiles/ymfm/issues/77

`y8950::read_data()` が `$0F` ではなく `$09` と `$1A` を ADPCM-B に回していて、
レジスタ経由の読み出しが外部メモリに届かない。

入ったら：YMEngine の変更は要らない。YMEngine の API にはチップのレジスタを読む
関数が無く、この経路は呼ばれない。

### #78 YM2413 の EG

https://github.com/aaronsgiles/ymfm/issues/78

1. EG のレンジと分解能が 10 ビット・96dB で、実チップ（7 ビット・0.375dB 刻み・
   48dB）と違う
2. アタックが OPL と同じ曲線で、実チップの粗い階段状と違う
3. DP と、固定のリリースレート（RR=7、RS=5）に KSR が掛からない
4. モジュレータがキーオフでリリースに入る（既存の #68 と同じ内容で、参照だけした）

入ったら：OPLL 系（YM2413、YMF281、YM2423、VRC7）の出力が変わる。CLAUDE.md の
とおり全テストを走らせる。`keyoff_retrigger_test` は OPLL も対象で、KEY OFF の谷が
出るかどうかがリリースの速さに依る（CLAUDE.md の同テストの説明）ので、判定が
変わっていないかを確かめる（**未検証**：EG が変わった ymfm で走らせたことはない）。

### OPZ：#20 への返事と #80

2026-11-29 に、ymfm `81aec25` を対象に出した。根拠は、実チップの YM2414 の実測（3 回。
同じ試験環境の YM2151 を対照にした）と、nukeykt/YM2414-LLE（`8f41d04`。ダイショットから
起こしたゲート単位の模型）の読解と描画。文面に試験の機材の製品名は書いていない（利用者）。

- #20（2021 年に別の人が挙げた。オープン）への返事：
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

入ったら：

- キーオンが 08h になったら：`FmChipImpl::keyBitMask()` は OPZ のキーオンを 08h で
  見ているので、そのままで合う（今は ymfm が 20h の bit6 でキーオンするので合っていない。
  `CHANGELOG.md` の「OPZ の ymfm の出力を 2 本とも使う」）。`part_gain_test` の OPZ の場合は
  ymfm の今の書き方（08h で CH を選んで 20h の bit6）でキーオンしているので、鳴らなくなって
  落ちる。08h でキーオンする書き方に直す。`keyoff_retrigger_test` に OPZ は入っていない
  ので、足すか決める
- 出力の選び方が変わったら：YMEngine は ymfm の出力 0・1 をそのまま L・R に出すので、
  コードの変更は要らない。`part_gain_test` の OPZ の場合は、ch0 を R だけ・ch1 を両方に
  して出力 0 と 1 を別の音にする前提（ymfm の今の割り当て）なので、対照の不一致が出なく
  なって落ちうる。新しい割り当てで出力 0 と 1 が別の音になる書き込みに直す
- どれが入っても、`part_gain_test` を走らせる

- #81 https://github.com/aaronsgiles/ymfm/issues/81 （2026-11-29）
  ymfm は FINE を倍率（`MUL << 4`、0 なら 0x08）と固定周波数（`FXF << 4`、0 なら 8）に `|=` で足すので、
  MUL = 0 や FXF = 0 で FINE が 8 以上だと bit3 が重なって足りなくなる。実チップ（3 回）と YM2414-LLE は
  どちらも FINE/16 を足す（MUL = 0・FINE = 8 で実チップ 439.95Hz、ymfm 219.97Hz）。ほかの 19 通りは 3 者が
  0.1% 以内で同じ（実測と描画）
  入ったら：YMEngine の変更は要らない（OPZ の周波数を見ている試験は無い）

## 関連する上流の issue と PR

YMEngine が挙げたものではないが、上と一緒に見る。

- #68（オープン）：OPLL のモジュレータがキーオフでリリースに入る。#78 の 4 と
  同じ内容
- PR #40（オープン、2022 年から）：ADPCM-B の改修（EOS / PLAYING フラグ、ダミー
  リード、終端の扱い）。作者が 2026-07-27 に取り込む意向を書いている。#76 と #77
  の箇所には触れていない（**確認済み**：2026-10-11 に差分を読み、
  `address_shift()` の分岐、アクセス種別、`y8950::read_data()` に変更が無いことを
  見た）。入ると ADPCM-B の再生が変わるので、`memory_map_test` を走らせる
- #54（オープン、返事なし。2023 年）：TX81Z の割り込み処理を追い、08h の書き込みの後に
  チップが IRQ を上げて状態レジスタにチャンネルを返す、と推測している。YM2414-LLE の
  20h の bit6（EG の割り込み）と一致する。#20 への返事で参照した
- PR #21（2022-07 に作者が閉じた）：#20 の直し（20h の書き込みでキーオンを見るときに
  08h を見ない）。作者は「TX81Z の再生が壊れる」として閉じた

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
プログラムはリポジトリに入れていない。直ったかどうかを確かめるには：

- ADPCM-B：`ymfm::ymfm_interface` を派生し、`ymfm_external_read()` /
  `ymfm_external_write()` に来たアクセス種別と番地を記録する。start=0x0010、
  end=0x0012 で再生し、ROM / bit1 / どちらも 0 の3通りで読まれた番地の範囲を比べる
- Y8950 の読み出し：`$07`=0x20 にしてから `$0F` を6回読み、外部メモリの読み出しが
  起きるかを見る
- YM2413 の EG：`ymfm::ym2413` を派生して `m_fm.debug_operator(n)` を取り、
  `debug_eg_attenuation()` と `debug_eg_state()` を1サンプルごとに読む（チャンネル 0
  はオペレータ 0 がモジュレータ、1 がキャリア）。`generate()` は1サンプルずつ呼ぶ
- OPZ：#20 と #80 の数値は実チップの試験と、ymfm・YM2414-LLE の描画で測った。道具と
  手順は FMEngineTest の `dev/hwtest/`（手順は `README.md`、ymfm と YM2414-LLE の描画は
  `opzref/`、未決事項と 2026-11-30 からの記録は `plan.md`）。2026-11-29 の測定の記録は、
  兄弟の非公開のリポジトリに残っている。`opzref/` の ymfm の描画は、隣に置いた YMEngine の
  `extern/ymfm` を組み込むので、`extern/ymfm` を更新すると描画も変わる。ymfm の側だけを
  確かめるなら、`ymfm::ym2414` に書き込んで `generate()` の `data[0]`・`data[1]` を見る：
  08h = 78h | ch だけでキーオンするか、0Ah = 04h・15h = 01h・30h の bit0 = 0・20h の
  bit7 = 0 で片側に出るか、AR = 12・RR = 4 でリリースの途中に打ち直したときに減衰量が
  一度上がるか
