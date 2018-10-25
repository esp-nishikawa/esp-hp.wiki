# ビルド環境構築時のメモ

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
npm install axios --save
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

- パッケージの更新
```
docker run -it --name esp-hp-build -p 8080:8080 espnishikawa/esp-hp-build:latest /bin/bash
npm install -g npm
npm update -g
cd /opt/esp-hp
npm update
```