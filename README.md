# Codec Panel

AndroidでBluetoothオーディオのコーデック情報や伝送設定を確認・変更できる無料アプリです。Android 12以降に対応します。開発・配布：月澄（つきと）。端末・機器メーカーの公式アプリではありません。

搭載する「Recable EQ」はRanoさんが開発しました。

## ダウンロード

- **安定版：[v1.0.7](https://github.com/tsuki-to-082/CodecPanel/releases/tag/v1.0.7)**
- **プレリリース：[v1.0.7-beta](https://github.com/tsuki-to-082/CodecPanel/releases/tag/v1.0.7-beta)**

各リリースのAssetsからAPKをダウンロードしてください。GitHubが自動表示するSource codeのZIPはインストール用ファイルではありません。

既存の公開版から更新する場合は、アンインストールせずAndroidの「更新」を選びます。アプリ内の更新案内は安定版を対象にします。ベータ版の導入・更新は、対応する導入手順を確認してください。

- [v1.0.7の導入手順](https://github.com/tsuki-to-082/CodecPanel/releases/download/v1.0.7/CodecPanel-1.0.7-setup-ja.md)
- [v1.0.7-betaの導入手順](https://github.com/tsuki-to-082/CodecPanel/releases/download/v1.0.7-beta/CodecPanel-1.0.7-beta-setup-ja.md)

## 主な機能

- コーデックと伝送設定の表示・対応範囲での変更
- 機器名と取得可能な残量、対応機器の左右・ケースの残量
- 曲名・アーティスト・ジャケット・再生位置と、対応アプリの再生操作
- Recable EQの6種類のプリセットとリミッター
- ホーム画面ウィジェット、テーマ・アイコン・再生位置デザインの設定
- 安定版の更新案内、パッチノート、不具合報告・お問い合わせ

表示値はAndroidと接続機器が報告する情報です。実測した伝送速度や元音源の品質を示すものではありません。コーデックの取得・変更には接続方式の設定が必要です。Shizuku方式のほか、機器登録方式も試験機能として用意しています。

## v1.0.7で追加・変更した内容

- 横画面のAudio Dashboardと、縦・横画面の周波数メーター
- 対応アプリのシャッフル・リピート
- 縦画面の英語見出しと、左メニューから開ける「Codecs」「Device」「Now Playing」「Recable EQ」などの画面
- 「Codecs」で利用可能なコーデックの選択、「Device」で機器の残量・対応コーデック・伝送設定の確認
- 「Settings → Appearance」のバッテリー設定と、「About」の開発者・共同開発者クレジット

Recable EQは初期状態でオフです。オンにすると、対応する端末の音声出力に選択したプリセットを適用します。画面を閉じても動作する場合があり、アプリ内の「Recable EQ」や停止用の通知からオフにできます。出力先や再生アプリによって効き方は異なります。

音声解析は任意で初期状態オフです。必要な許可を与えた場合だけ、表示中・画面点灯中・端末内での再生中に解析します。「マイク」の許可と表示される場合がありますが、マイクでの録音や音声の保存・送信は行いません。

メーターは端末出力全体の相対表示で、通知音などが混ざる場合があります。端末・アプリ・出力方式によって利用できないことがあります。

[変更内容の全文](https://github.com/tsuki-to-082/CodecPanel/releases/tag/v1.0.7)

## サポートと文書

左メニューの「Support」の「Bug Report」や「Contact」で、報告・問い合わせの文章を作成できます。内容を確認してコピーし、フォームへ貼り付けて送信します。フォームを開くだけでは送信しません。[報告・問い合わせフォーム](https://forms.gle/GGoeg9g6n83f7d4v5)

- [Discordコミュニティ](https://discord.gg/Sj5uehJyP)
- [利用条件](notices/terms-ja.txt)
- [プライバシーポリシー](notices/privacy-ja.txt)
- [第三者ライブラリ](notices/third-party-ja.txt)
- [v1.0.7の配布文書](https://github.com/tsuki-to-082/CodecPanel/releases/download/v1.0.7/CodecPanel-1.0.7-docs.zip)

このリポジトリは配布・案内用です。アプリ本体のソースコードは公開していません。

本アプリは、生成AIとの対話を通じて、設計・コード作成・修正を進める「バイブコーディング」で開発しています。

開発・配布：月澄（つきと）
Recable EQ開発：Rano（X: @Rano4423）
