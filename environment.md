# ビルド環境構築時のメモ

- コンテナの作成・起動
```
docker container run -it --name esp-hp-build -p 8080:8080 node:lts-alpine /bin/sh
```

- vue-cliインストール
```
npm install -g @vue/cli
```

- プロジェクト作成
```
cd /opt
vue create esp-hp
? Please pick a preset: default (babel, eslint)
? Pick the package manager to use when installing dependencies: NPM
```

- Vuetify追加
```
cd esp-hp
vue add vuetify
? Choose a preset: Default (recommended)
```

- モジュールのインストール
```
npm install vue-router --save
npm install axios --save
```

- 既存のソースを削除
```
rm -rf public/*
rm -rf src/*
exit
```

- ソースをコンテナに転送
```
docker container cp vue.config.js esp-hp-build:/opt/esp-hp/vue.config.js
docker container cp babel.config.js esp-hp-build:/opt/esp-hp/babel.config.js
docker container cp public/. esp-hp-build:/opt/esp-hp/public
docker container cp src/. esp-hp-build:/opt/esp-hp/src
```

- コンテナを起動して接続
```
docker container start esp-hp-build
docker container attach esp-hp-build
```

- コンテナ上で確認用にビルド
```
cd /opt/esp-hp
npm run serve
npm run build
exit
```

- コンテナからビルドしたファイルを取得
```
docker container cp esp-hp-build:/opt/esp-hp/dist/. ./dist
docker container cp esp-hp-build:/opt/esp-hp/package.json package.json
docker container cp esp-hp-build:/opt/esp-hp/package-lock.json package-lock.json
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
