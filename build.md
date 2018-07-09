# esp-hpのビルド手順

***
## 事前準備

### Dockerインストール

- Windowsなら[Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/)をインストール

  - 試してませんが、Windows以外でも手順はほぼ変わらないと思います。

- `Docker Quickstart Terminal`を立ち上げる

### ソースの準備

- [Git Hub](https://github.com/esp-nishikawa/esp-hp)から`Clone or download`→`Download ZIP`を選択して
ソースをダウンロードし、適当な場所に`esp-hp`を展開

- `Docker Quickstart Terminal`で、準備した`esp-hp`に移動しておく
```
cd "C:\Users\Public\Downloads\esp-hp"
```

***
## ソースのビルド

### イメージ作成

- イメージ`esp-hp-build-image`を作成
```
docker build -t esp-hp-build-image .
```
  - ベースとなるイメージは、[Docker Hub](https://hub.docker.com/r/espnishikawa/esp-hp-build/)からダウンロードされる
  - 接続に失敗する場合は、仮想マシンの再起動と設定のリフレッシュをしてみる
```
docker-machine restart default
eval $(docker-machine env default)
```

### コンテナ起動

- コンテナ`esp-hp-build-container`を作成して起動
```
docker run -id --name esp-hp-build-container -p 8080:8080 esp-hp-build-image
```
  - ブラウザで`http://192.168.99.100:8080`にアクセスすると動作確認できる
  - `192.168.99.100`の部分は仮想マシンのIPアドレスなので以下で調べる
```
docker-machine ip
```

### コンテナからビルドしたファイルを取得

- コンテナ`esp-hp-build-container`の`/opt/esp-hp/dist`配下のファイル一式を、ローカルの`esp-hp/dist`に転送
```
docker cp esp-hp-build:/opt/esp-hp/dist/. ./dist
```
- `esp-hp/dist`配下のファイル一式をそのまま本番環境の`htdocs`にアップロード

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
## 以下はメモ

### ソースの修正・動作確認を繰り返す場合の個別手順

- ベースとなるイメージから直接コンテナ`esp-hp-build-container`を作成
```
docker create -it --name esp-hp-build-container -p 8080:8080 espnishikawa/esp-hp-build:latest /bin/bash
```

- ローカルの`esp-hp/src`配下のファイル一式を、コンテナ`esp-hp-build-container`の`/opt/esp-hp/src`に転送
```
docker cp src/. esp-hp-build-container:/opt/esp-hp/src
```

- コンテナ`esp-hp-build-container`を起動して接続
```
docker start -a esp-hp-build-container
```

- コンテナ上で確認用にビルドしてサーバを立ち上げる
```
cd /opt/esp-hp
npm run dev
```

- コンテナ上で本番用にビルドして`dist`を出力
```
cd /opt/esp-hp
npm run build
```

### ビルド環境構築時のメモ

- コンテナの作成・起動
```
docker run -it --name esp-hp-build -p 8080:8080 node /bin/bash
```

- vue-cliインストール
```
npm install -g vue-cli
```

- プロジェクト作成
```
cd /opt
vue init vuetifyjs/webpack esp-hp
? Project name esp-hp
? Project description A Vue.js project
? Author eSoftPowers
? Vue build standalone
? Install vue-router? Yes
? Use ESLint to lint your code? No
? Set up unit tests No
? Setup e2e tests with Nightwatch? No
? Use a-la-carte components? No
? Use custom theme? No
? Should we run `npm install` for you after the project has been created? (recommended) npm
```

- localhostの書き換え
```
sed -i -e "s/localhost/0.0.0.0/g" /opt/esp-hp/config/index.js
```

- モジュールのインストール
```
cd /opt/esp-hp
npm install
npm install babel-polyfill --save
npm install gsap --save
exit
```

- Dockerイメージの作成
```
docker commit esp-hp-build espnishikawa/esp-hp-build:latest
```

- Docker Hubにアップロード
```
docker login
docker push espnishikawa/esp-hp-build:latest
```
