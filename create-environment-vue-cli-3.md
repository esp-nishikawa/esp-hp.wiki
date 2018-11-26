# ビルド環境構築時のメモ（Vue CLI 3）

- コンテナの作成・起動
```
docker container run -it --name esp-hp-build -p 8080:8080 node /bin/bash
```

- vue-cliインストール
```
npm install @vue/cli -g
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
npm install gsap --save
npm install axios --save
```

- 既存のソースを削除
```
rm -rf public/*
rm -rf src/*
exit
```

- 入れておきたいファイルをコピー
```
docker container cp vue.config.js esp-hp-build:/opt/esp-hp/vue.config.js
docker container cp public/. esp-hp-build:/opt/esp-hp/public
```

- Dockerイメージの作成
```
docker container commit esp-hp-build espnishikawa/esp-hp-build:latest
```

- Docker Hubにアップロード
```
docker login
docker image push espnishikawa/esp-hp-build:latest
```

- コンテナの停止・削除
```
docker container stop esp-hp-build
docker container rm esp-hp-build
```
