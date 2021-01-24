# Raspberry Piのセットアップ
ここではRaspberry Pi初心者を対象として、このリポジトリ内のコードを使用するためにするためにやることを書きます。
その2では残るセットアップをすべて行います。また、この作業のためには[[はじめに]]と[[Raspberry Piのセットアップ(その1)]]の作業が終了している必要があります。

## 2.接続
この作業ではWi-Fi環境が必須です。

1.3でイメージファイルをやいたmicroSDカードを写真のようにRaspberry Piに差し込みます。
![ファイル_005](https://user-images.githubusercontent.com/68469263/105629571-1ae8ea80-5e87-11eb-908d-483703b596c0.jpeg)

その後、電源コネクタ以外のすべてのケーブルを挿します。
必要なものは以下の通りです。

 - キーボード(有線のものが推奨)
 - マウス(有線のものが推奨)
 - ディスプレイ接続用ケーブル(microHDMI)
 - LANケーブル(無線LANを使用の場合は不要)

Raspberyy PiのUSBコネクタはUSB2.0とUSB3.0の2種類がありますが、特に気にせず挿してください。
Raspberry Piの映像出力はmicroHDMIなので、多くの場合、変換器が必要となります。

また、この後[[プログラムのセットアップ]]に書かれている作業する場合はこのときにカメラを接続しておくと便利です。

![ファイル_011](https://user-images.githubusercontent.com/68469263/105629614-600d1c80-5e87-11eb-9088-7c966a3c143e.jpeg)

最後に電源ケーブル(5V3A USB type-C)を接続します。接続するとすぐに起動します。
このとき、ディスプレイと接続していない場合は後で挿しても認識しません。一度 **Raspberyy Piの電源をぶち抜いて落とすという危険な行為** をする必要があります。

![ファイル_012](https://user-images.githubusercontent.com/68469263/105629758-399bb100-5e88-11eb-9f60-c81001b538f6.jpeg)

## 3. 初期設定
初めてRaspberry Piに電源を入れると以下の画面が出てきます。

![image](https://user-images.githubusercontent.com/68469263/105629824-a6af4680-5e88-11eb-89e3-2ed038f0f0f5.png)

そこでNextを押します。

すると、国と言語を聞かれるので、CountryのUnited KingdomからJapanに変更します。
変更すると自動的にLanguageやTimezoneも設定されます。

できたらNextを押します。

![image](https://user-images.githubusercontent.com/68469263/105629853-ce061380-5e88-11eb-9c6e-d13bf8e044d7.png)

すると以下のような画面が出てきます。

パスワードの設定ですが、何もせずにNextを押すと初期パスワードの"raspberry"になります。もし、それ以外にしたい場合はここで変更します。この設定は後からでも変更できます。

![image](https://user-images.githubusercontent.com/68469263/105629912-2b9a6000-5e89-11eb-8597-9039c0c7ee4b.png)

するとこの画面が出てきますが、気にせずNextで大丈夫です。

![image](https://user-images.githubusercontent.com/68469263/105629960-643a3980-5e89-11eb-96d4-be145bb3c41e.png)

次にWi-Fiの設定になります。
少し待った後、接続可能なものが出てきます。選択した後、Nextを押します。

![image](https://user-images.githubusercontent.com/68469263/105629972-7f0cae00-5e89-11eb-9f7d-047f6195c9c0.png)

その後、パスワードを求められるので、LANのパスワードを入力します。

![タイトルなし](https://user-images.githubusercontent.com/68469263/105630225-4e2d7880-5e8b-11eb-86f5-4d108a6be920.png)

その後、Update Softwareが出てくるので、Nextを押してください。
完了するまでに長い時間がかかります。その後System is up to dateと出るので、OKを押します。

![image](https://user-images.githubusercontent.com/68469263/105630064-0823e500-5e8a-11eb-8927-0176892a6e39.png)

そして、Restartを押します。この後、再起動されます。

![image](https://user-images.githubusercontent.com/68469263/105630125-87b1b400-5e8a-11eb-9edd-8bb6e9f334ee.png)

再起動して、この画面が出てきたらOKです。

![image](https://user-images.githubusercontent.com/68469263/105630158-bd569d00-5e8a-11eb-8f67-e2f7b141acab.png)

## 4. そのほか設定
ここから先は必須ではありませんが、設定しておくと便利です。

①②③の順にクリックしていきます。するとRaspberry Piの設定画面が出てきます。

![image](https://user-images.githubusercontent.com/68469263/105630630-9ea5d580-5e8d-11eb-9395-9043eb6861c6.png)

その後、インターフェースのタブをクリックし、以下のようにポチをクリックします。
この写真の通りにする必要は全くありませんが、VNCやSSHを有効にすると、Wi-Fi環境がある前提とはなりますが、Raspberyy Piにディスプレイやマウス等を接続しなくても操作が可能になります。

![image](https://user-images.githubusercontent.com/68469263/105630669-d3b22800-5e8d-11eb-8148-67ccc9f25607.png)
