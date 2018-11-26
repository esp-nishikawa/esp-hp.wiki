# ビルド環境更新手順

- コンテナの作成・起動
```
docker container run -it --name esp-hp-build -p 8080:8080 espnishikawa/esp-hp-build:latest /bin/bash
```

- パッケージの更新など必要に応じて実施
```
npm update -g
cd /opt/esp-hp
npm update
exit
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