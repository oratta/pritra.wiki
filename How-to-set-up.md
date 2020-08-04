## install docker desktop

download from [here](https://hub.docker.com/editions/community/docker-ce-desktop-mac/)

初回起動時にコマンドラインツールがインストールされる(docker, docker-compose)

## up laradock

laradockをclone

```
$ git clone https://github.com/LaraDock/laradock.git
```

pritraのリポジトリをクローン
```
$ git clone https://github.com/oratta/pritra.git
```

```
$ cd $BASE_DIR
$ tree -L 1 .
.
├── laradock
└── pritra
```

laradockのコンテナ起動

```
$ docker-compose up -d nginx mysql
```

## edit /etc/hosts

```
127.0.0.1 local.pritra.com
```

