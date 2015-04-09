Welcome to the practice wiki!

![画像の説明](https://github.com/watarukashii/practice/wiki/image/download_800_1200.jpeg)
![画像の説明](https://github.com/watarukashii/practice/wiki/image/download_800_1200.jpeg)


# CSR 2015/04/09（木）現在

* 概要
	* プッシュ通知は、送り元のサーバからApnsサーバにデータをやりとりするため、プッシュ通知用の証明書が必要です。
	* 証明書の有効期限があるので、更新するための手順を記載します。
	* プッシュ通知用の証明書（２種類） 。「__Certificates__」から一覧が確認できます
		1. APNs Production iOS	  **本番**　有効期限1年
		2. APNs Development iOS  **sandbox**　有効期限4ヶ月
	* 
* 必要なもの・ツール
	* 作業するMac（証明書を発行するのにキーチェーンアクセスの証明書アシスタントを使います）
	* Safariブラウザ（管理画面の操作するのに推奨されています）
* 作業手順
	1. Apple developerからdeveloper ID でSign in
		1. ブラウザから「[https://developer.apple.com](https://developer.apple.com)」にアクセス。メニューの**Member Center または メンバーセンター** どちらか選択
		2. ログイン画面からdeveloper ID でSign in

	2. CSRの一覧を確認する
		1. Developer Program Resources -> Dev Centers -> **iOS** 選択
		2. iOS Developer Program -> **Certificates, Identifiers & Profiles** 選択 
		3. iOS Appsの「Certificates」**選択**
	3. 証明書を作成
		1. developer id を使って、ローカルでMacの「キーチェーンアクセス」起動
		2. （左メニュにキーチェーンと分類とあります。証明書を作ったことがある場合は、キーチェーン -> ログイン **選択**、分類 -> 証明書 に既に登録がされていると思います。）
	

***

## API仕様等
### 再注文フロー

https://github.com/itmnejp/piily/issues/40
* 履歴は消さない
* 履歴では再購入可能かどうかは表示しない
* 詳細APIから再購入期限を表示する文言を取得し、クライアント側は表示する
* 再注文ボタンのenable/disableは詳細APIからフラグを取得してハンドリングする
* 詳細画面 F-01b.jp で購入出来ない様にする。

デフォルトの購入履歴で期限がないものは、「再注文可能です」テーマに再注文があるものは「このテーマはYYYY年02月28日まで再注文可能です」と表示する。

### 詳細画面
カード情報は表示できない(たぶん)。

詳細(一覧)の画像は購入時に専用のthumbnailを生成する。

### 画像サムネイル
一覧のサムネイルの大きさ(200px x 200px)
詳細のサムネイルの大きさ(650px x 650px)
必要であれば別途作成する。

### メンテナンス
https://github.com/itmnejp/piily/issues/38
メンテナンス用のAPIを作成
運用としてメンテナンスまえにお知らせをだして置くこと。


### パスワードの強度
https://github.com/itmnejp/piily/issues/34
半角英数字の6桁以上。数字まじり(英字、数字のみはNG)、英字は小(大)文字のみでもOKをベースにつめる
でOKです。

### ユーザ情報登録の
https://github.com/itmnejp/piily/issues/33

### 素材置き場
https://github.com/itmnejp/piily/issues/32
s3配置にしたいので
```
/mnt/material
```
予定