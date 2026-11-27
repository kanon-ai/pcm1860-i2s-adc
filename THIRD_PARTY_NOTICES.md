# 出典・ライセンス範囲

Copyright © 2026 Kanon. オリジナルの回路接続、基板レイアウト、カスタムライブラリおよび公開文書は、同梱のCERN-OHL-P-2.0に基づいて提供します。第三者の権利を本ライセンスで再許諾するものではありません。

## KiCad

基板に埋め込まれた標準フットプリントはKiCadライブラリに由来します。KiCad Library TeamのライブラリはCC-BY-SA 4.0に設計成果物向け例外を加えた条件で公開されています。その例外により、ライブラリを使用して作成した電子設計そのものをCC-BY-SAで公開する義務は生じません。本リポジトリではKiCadの標準ライブラリ集や3Dモデルを再配布していません。

- [KiCad公式ライブラリライセンス](https://www.kicad.org/libraries/license/index.html)
- [公式フットプリントライブラリのライセンス本文](https://github.com/KiCad/kicad-footprints/blob/master/LICENSE.md)

`ADC.kicad_sym` および `ADC.pretty` は本設計用に作成したシンボルとランドパターンです。部品のピン配置・外形寸法を参照して作成したもので、メーカーの図面画像・データシートPDFは含めていません。

## 部品資料

- Texas Instruments PCM1860DBTR: [公式製品情報](https://www.ti.com/product/PCM1860)、[データシート](https://www.ti.com/lit/ds/symlink/pcm1860.pdf)。ピン機能、電源、固定モード設定、I2S仕様を参照。
- Same Sky（旧CUI Devices）RCJ-013 / RCJ-012: RCJ-01シリーズの寸法図をフットプリント作成時に参照。製造前にメーカーの最新図面と購入品を照合してください。
- JWT YF4012M28833T8188091: 発振器のピン配置と寸法図を参照。BOMのLCSC番号はC2831457です。

メーカーの資料、商標、ロゴ、製品写真は各権利者に帰属します。本リポジトリはメーカーまたは接続機器の開発者による公式・公認製品ではありません。

## 公開範囲の確認

2026-11-27時点で公開対象の設計ファイルとその由来を確認し、上記のKiCad設計例外を含め、この配布範囲に再配布を妨げる条件は見当たりませんでした。他者の基板設計・RTL、メーカーPDF・画像、注文情報・認証情報は配布対象から除外しています。この確認は包括的な特許調査、法的鑑定または第三者権利非侵害の保証ではありません。

## 本プロジェクトのライセンス

[CERN-OHL-P-2.0](LICENSE)の本文は変更せず収録しています。ライセンス文書自体の著作権表示はその本文の通りです。

- [CERN Open Hardware Licence公式案内](https://cern-ohl.web.cern.ch/)
- [SPDXのCERN-OHL-P-2.0本文](https://spdx.org/licenses/CERN-OHL-P-2.0.html)
