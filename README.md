# Wi-Fi Switch Probe

Volvo Sensus / IHU 3.2 向けの独立したWi-Fi診断アプリです。現在の配布版は **0.1.6-probe**。
**Wi-Fiの接続・切断は行いません。** DR2Viewerとは別のアプリです。

## 0.1.6の変更

診断結果を `\HDD3\homebrew\logs\WifiSwitch\probe-NNN.log` にも書くようにしました。
RemoteLoggerを開くと、RemoteLoggerに設定済みのログサーバーへ送られます。写真の撮影は不要です。
ログは10世代まで残し、各結果に長さとCRC32を付けて、受信側で欠けを検出できるようにしています。
診断内容と読み取り範囲は0.1.5と同じです。写真用QRは予備として残しています。

## Homebrewからネット経由で更新

1. 停車中、車をインターネットが利用できる車載Wi-Fiルーターに接続します。
2. 未登録の場合は Homebrew → Repositories → Add repository で次を登録します。

   `donaldchi/sensus-wifi-switch`

3. Appsで **Wi-Fi Switch Probe 0.1.6-probe** を選び、更新します。
   別アプリとのID衝突が出た場合は中止してください。
4. アプリを開き、画面の **0.1.6** を確認します。

## 結果の送信

1. アプリを大きい表示で開き、**API確認** を1回押して完了を待ちます。
2. **RemoteLogger** を開き、送信が終わるまで少し待ちます。

RemoteLoggerで送れない場合のみ、**写真用結果** の概要と分割QRを撮影してください。
診断を再実行すると、アプリ内の結果は上書きされ、ログは新しい番号で作られます。

## この版が調べるもの

- NDeviceLib.dllの既知の19個のexportの存在。
- 自プロセスにロードしたDLLの対象26件について、関数の先頭最大256バイト等を取得。
- Sensusの接続・切断・スキャン・初期化関数は呼びません。
- アプリ自身は外部サーバーへ接続しません。送信はRemoteLoggerがユーザーの設定したサーバーへ行います。

配布インデックス: [spappstore.json](spappstore.json)
第三者コードのライセンス・著作権表示は配布ZIPの licenses/ と [NOTICE.md](NOTICE.md) に含まれます。
公開配布ファイルに車両の診断ログは含めていません。
