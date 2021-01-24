# 概要
Rcloneを使うことにより、Raspberyy PiがWi-Fi環境にあるときに、指定したクラウドストレージにアップロードなどをすることができます。

<注意> ここから先はバージョンによって異なることがあります。
[このページ](https://irukanobox.blogspot.com/2019/07/raspberry-pigoogle.html)を参考にしています。
## 1. 初期設定
まずは、ターミナルを立ち上げ(Ctrl + Alt + T)、以下のコマンドを入力します。
```
rclone config
```
すると以下のように出てきます。
```
No remotes found - make a new one
n) New remote
s) Set configuration password
q) Quit config
n/s/q> 
```
今回は新しいものを作りたいのでnを入力します。
すると、
```
name>
```
と出てくるので好きな名前を入力します。これが、リモート名前となり、今後使用することになります。
自分はGoogleドライブを使う予定なので"gdrive"とつけました。

すると、使用するクラウドストレージを聞かれるので、使用したいものを探して、その番号を入力します。
Googleドライブの場合
```
13 / Goole Drive
   \ "drive"
```
とこのバージョンの場合はなっていたので、13と入力します。
次以降は以下のように入力します。
”>”の後が空白の場合は何も入力せずにEnterキーを押します。
```
client_id>
client_secret>
scope> 1
root_folder_id>
service_account_file>
Edit advanced config? (y/n)
y/n> n
Remote config
Use auto config?
y/n> n
```
すると、以下のような画面が出てきます。
長いhttps://から始まるURLにマウスポインタを当て、Open URLを選択します。すると、ブラウザが開きます。

![image](https://user-images.githubusercontent.com/68469263/105631178-82576800-5e90-11eb-96fe-5f546606e2a5.png)

ここで、接続したいアカウントでログインします。基本的にこれを変更するのは面倒くさいので、慎重に考えてください。

![image](https://user-images.githubusercontent.com/68469263/105631211-b16dd980-5e90-11eb-8ff1-cefee54e6296.png)

その後、rcloneを許可してください。

![タイトルなし2](https://user-images.githubusercontent.com/68469263/105631266-03166400-5e91-11eb-92fa-b5180b988f42.png)

その後、英数字の羅列が表示されるのでそれをコピーし、先ほどのところにCtrl + Shift + Vでペーストします。

![image](https://user-images.githubusercontent.com/68469263/105631290-26411380-5e91-11eb-8c75-b9b29f0fa913.png)

```
Enter verification code> ←ここにペーストする
```
その後、以下のように入力します。
```
Configure this as a team drive?
y/n> n

y) Yes this is OK
e) Edit this remote
d) Delete this remote
y/e/d> y

e/n/d/r/c/s/q> q
```
これで設定が完了です。

## 2. 使用(シングル)
--工事中--

## 3. 使用(〇分ごと）
--工事中--