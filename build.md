# esp-hpのビルド手順

***
## 事前準備

### Dockerインストール

- Windowsなら[Docker Toolbox](https://docs.docker.com/toolbox/toolbox_install_windows/)をインストール

> 試してませんが、Windows以外でも手順はほぼ変わらないと思います。

- `Docker Quickstart Terminal`を立ち上げる

> CPUの仮想化機能が有効になっていない場合はエラーになるので、BIOSの設定で有効にしてください。

### ソースの準備

- [Git Hub](https://github.com/esp-nishikawa/esp-hp)から`Clone or download`を選択して
ソースをダウンロードし、適当な場所に`esp-hp`フォルダを作成して展開

> Windowsの場合は、`C:\Users`配下じゃないとボリュームのマウントがうまくいきません。

- `Docker Quickstart Terminal`で、準備した`esp-hp`に移動しておく
```
cd "C:\Users\Public\Downloads\esp-hp"
```

***
## ソースのビルド

### イメージ作成

- 以下のコマンドでイメージをビルド
```
docker-compose build
```

> 接続に失敗する場合は、以下で仮想マシンの再起動と設定のリフレッシュをしてみる
> ```
> docker-machine restart default
> eval $(docker-machine env default)
> ```

### 動作確認

- 以下のコマンドでコンテナを作成・起動
```
docker-compose up
```

- 起動後、ブラウザで`http://192.168.99.100:8080`にアクセスすると動作確認できる
> `192.168.99.100`の部分は仮想マシンのIPアドレスなので以下で調べられる
> ```
> docker-machine ip
> ```

- `Ctrl`+`C`で、サーバーを終了

- 以下のコマンドでコンテナを停止・削除
```
docker-compose down
```

> イメージも削除する場合は以下
> ```
> docker-compose down --rmi all
> ```

### 本番用にビルド

- 以下のコマンドでソースをビルド
```
docker-compose run --rm web yarn build
```

- `esp-hp/dist`配下に作成されたファイル一式をそのまま本番環境にアップロード



***
## （参考）その他手順のメモ

### コンテナを個別に削除

- コンテナ一覧を表示して`CONTAINER_ID`を確認
```
docker container ls -a
```

- `CONTAINER_ID`を指定して削除
```
docker container rm CONTAINER_ID
```

### イメージを個別に削除

- イメージ一覧を表示して`IMAGE_ID`を確認
```
docker image ls
```

- `IMAGE_ID`を指定して削除
```
docker image rm IMAGE_ID
```

### 不要なコンテナ、イメージを一括削除

- 停止コンテナ・未利用イメージ・未利用ボリュームを一括削除する
```
docker system prune
```

### パッケージの更新・追加など

- 以下のコマンドでコンテナに入る
```
docker-compose run --rm web sh
```

- アップデートやインストールなど必要に応じて実施
```
yarn upgrade-interactive --latest
exit
```

- 更新された`package.json`と`yarn.lock`でイメージをビルド
```
docker-compose build
```
