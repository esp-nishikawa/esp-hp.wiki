# ビルド環境構築時のメモ

- コンテナの作成・起動
```
docker container run -it --name esp-hp-build -p 8080:8080 node:lts-alpine /bin/sh
```

- vue-cliインストール
```
yarn global add @vue/cli
```

- プロジェクト作成
```
cd /opt
vue create esp-hp
? Please pick a preset: Default ([Vue 2] babel, eslint)
? Pick the package manager to use when installing dependencies: Yarn
```

- Vuetify追加
```
cd esp-hp
vue add vuetify
? Choose a preset: Vuetify 2 - Vue CLI (recommended)
```

- モジュールのインストール
```
yarn add vue-router@^3.0.0
yarn add axios
yarn add --dev jest
```

- 既存のソースを削除
```
rm -rf public/*
rm -rf src/*
exit
```

- ソースをコンテナに転送
```
docker container cp public/. esp-hp-build:/opt/esp-hp/public
docker container cp src/. esp-hp-build:/opt/esp-hp/src
docker container cp vue.config.js esp-hp-build:/opt/esp-hp/vue.config.js
docker container cp babel.config.js esp-hp-build:/opt/esp-hp/babel.config.js
```

- コンテナを起動して接続
```
docker container start esp-hp-build
docker container attach esp-hp-build
```

- コンテナ上で確認用にビルド
```
cd /opt/esp-hp
yarn serve
yarn build
exit
```

- コンテナからビルドしたファイルを取得
```
docker container cp esp-hp-build:/opt/esp-hp/dist/. ./dist
docker container cp esp-hp-build:/opt/esp-hp/package.json package.json
docker container cp esp-hp-build:/opt/esp-hp/yarn.lock yarn.lock
```

- イメージに保存しておく場合
> - イメージを作成
> ```
> docker container commit esp-hp-build espnishikawa/esp-hp-build:latest
> ```
>
> - イメージをDocker Hubにアップロード
> ```
> docker login
> docker image push espnishikawa/esp-hp-build:latest
> ```
>
> - 保存したイメージからコンテナを作成する
> ```
> docker container run -it --name esp-hp-build -p 8080:8080 espnishikawa/esp-hp-build:latest /bin/sh
> ```

- コンテナの停止・削除
```
docker container stop esp-hp-build
docker container rm esp-hp-build
```
