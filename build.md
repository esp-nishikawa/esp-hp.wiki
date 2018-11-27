# esp-hpのビルド手順

***
## 事前準備

### Dockerインストール

- Windowsなら[Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/)をインストール

    - 試してませんが、Windows以外でも手順はほぼ変わらないと思います。

- `Docker Quickstart Terminal`を立ち上げる

    - CPUの仮想化機能が有効になっていない場合はエラーになるので、BIOSの設定で有効にしてください。

### ソースの準備

- [Git Hub](https://github.com/esp-nishikawa/esp-hp)から`Clone or download`→`Download ZIP`を選択して
ソースをダウンロードし、適当な場所に`esp-hp`フォルダを作成して展開

- `Docker Quickstart Terminal`で、準備した`esp-hp`に移動しておく
```
cd "C:\Users\Public\Downloads\esp-hp"
```

***
## ソースのビルド

### イメージ作成

- イメージ`esp-hp-build-image`を作成
```
docker build --pull -t esp-hp-build-image .
```

- 上記実行すると、ベースとなるビルド環境のイメージが[Docker Hub](https://hub.docker.com/r/espnishikawa/esp-hp-build/)からダウンロードされる
<br>※接続に失敗する場合は、以下で仮想マシンの再起動と設定のリフレッシュをしてみる
```
docker-machine restart default
eval $(docker-machine env default)
```

### コンテナ作成・起動

- コンテナ`esp-hp-build-container`を作成して起動
```
docker run -id --name esp-hp-build-container -p 8080:8080 esp-hp-build-image
```
- 起動後、ブラウザで`http://192.168.99.100:8080`にアクセスすると動作確認できる
<br>※`192.168.99.100`の部分は仮想マシンのIPアドレスなので以下で調べられる
```
docker-machine ip
```

### コンテナからビルドしたファイルを取得

- コンテナ`esp-hp-build-container`の`/opt/esp-hp/dist`配下のファイル一式を、ローカルの`esp-hp/dist`に転送
```
docker cp esp-hp-build-container:/opt/esp-hp/dist/. ./dist
```
- `esp-hp/dist`配下のファイル一式をそのまま本番環境の`htdocs`にアップロード

### 気になる場合はコードを修正
- TOPページの画像がずれる
<br>dist/js/chunk-vendors.xxx.js：`(this.windowBottom-this.elOffsetTop)`⇒`(this.windowBottom-this.$el.offsetTop)`

- サイズ変更でスクロールバーが消える
<br>dist/js/chunk-vendors.xxx.js：`fullscreen:function(t){t?this.hideScroll():this.showScroll()}`⇒削除

### 後始末

- コンテナの停止
```
docker stop esp-hp-build-container
```

- コンテナの削除
```
docker rm esp-hp-build-container
```

- イメージの削除
```
docker rmi esp-hp-build-image
```

***
## （参考）ソースの修正・動作確認を繰り返す場合の個別手順

### コンテナ作成
- ベースとなるイメージから直接コンテナ`esp-hp-build-container`を作成
```
docker create -it --name esp-hp-build-container -p 8080:8080 espnishikawa/esp-hp-build:latest /bin/bash
```

### ソースをコンテナに転送
- ローカルの`esp-hp/src`配下のファイル一式を、コンテナ`esp-hp-build-container`の`/opt/esp-hp/src`に転送
```
docker cp src/. esp-hp-build-container:/opt/esp-hp/src
```

### コンテナ起動・接続
- コンテナ`esp-hp-build-container`を起動して接続
```
docker start esp-hp-build-container
docker attach esp-hp-build-container
[Enter]
```

### 確認用ビルド
- コンテナ上で確認用にビルドしてサーバを立ち上げる
```
cd /opt/esp-hp
npm run serve
```

### 本番用ビルド
- コンテナ上で本番用にビルドして`dist`を出力
```
cd /opt/esp-hp
npm run build
```
