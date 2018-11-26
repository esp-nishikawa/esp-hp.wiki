# ビルド環境構築時のメモ（Vue CLI 2）

- コンテナの作成・起動
```
docker container run -it --name esp-hp-build -p 8080:8080 node /bin/bash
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
npm install axios --save
```

- 既存のソースを削除
```
rm -rf src/*
exit
```

- 入れておきたいファイルをコピー
```
docker container cp index.html esp-hp-build:/opt/esp-hp/index.html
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