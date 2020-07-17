- [环境说明](#环境说明)
- [gogs安装](#gogs安装)
- [drone安装](#drone安装)
  - [drone server](#drone-server)
  - [drone docker runner](#drone-docker-runner)
- [常用drone pipeline](#常用drone-pipeline)
  - [使用docker插件构建](#使用docker插件构建)
  - [使用buildx构建多架构镜像(需要docker服务端安装buildx环境)](#使用buildx构建多架构镜像需要docker服务端安装buildx环境)


## 环境说明

* 服务器ip: `192.168.2.84`
* docker版本: `19.03`

## gogs安装

`docker run -d --name=gogs -p 10022:22 -p 10080:3000 -v /opt/gogs:/data gogs/gogs:latest`

访问ui进行服务初始化，为了简单，使用sqlte3数据库

## drone安装

### drone server

```shell
docker run \
  --volume=/usr/share/zoneinfo:/usr/share/zoneinfo:ro \
  --volume=/etc/localtime:/etc/localtime:ro \
  --volume=/opt/drone:/data \
  --env=DRONE_AGENTS_ENABLED=true \
  --env=DRONE_GOGS_SERVER=http://192.168.2.84:10080 \
  --env=DRONE_GOGS_SKIP_VERIFY=true \
  --env=DRONE_RPC_SECRET=secret123456 \
  --env=DRONE_SERVER_HOST=192.168.2.84:8080 \
  --env=DRONE_SERVER_PROTO=http \
  --env=DRONE_LOGS_TRACE=true \
  --env=DRONE_USER_CREATE=username:Admin,admin:true，token:55f24eb3d61ef6ac5e83d550178638dc \
  --publish=8080:80 \
  --publish=20443:443 \
  --restart=always \
  --detach=true \
  --name=drone \
  drone/drone:1
```

### drone docker runner

```shell
docker run -d \
  --volume=/usr/share/zoneinfo:/usr/share/zoneinfo:ro \
  --volume=/etc/localtime:/etc/localtime:ro \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -e DRONE_RPC_PROTO=http \
  -e DRONE_RPC_HOST=192.168.2.84:8080 \
  -e DRONE_RPC_SECRET=secret123456 \
  -e DRONE_RUNNER_CAPACITY=2 \
  -e DRONE_LOGS_TRACE=true \
  -e DRONE_RUNNER_NAME=runner \
  -p 3000:3000 \
  --restart always \
  --name runner \
  drone/drone-runner-docker:1
```

可以使用`192.168.2.84:8080`访问drone的ui，使用gogs的账号登录，drone的admin账号无法登录界面，使用token进行命令行操作

## 常用drone pipeline

### 使用docker插件构建

```yaml
kind: pipeline
type: docker
name: push-build

clone:
  depth: 10

steps:
  - name: build-apiserver
    image: plugins/docker
    pull: if-not-exists
    settings:
      repo: caas4/dev-platform-apiserver
      username:
        from_secret: DOCKER_USERNAME
      password:
        from_secret: DOCKER_PASSWORD
      dockerfile: Dockerfile
      auto_tag: true
      build_args:
        - REPO_URL=${DRONE_REPO}
        - BRANCH=${DRONE_BRANCH}
        - COMMIT_REF=${DRONE_COMMIT_SHA}
        - VERSION=${DRONE_COMMIT_SHA:0:8}-${DRONE_BUILD_CREATED}
        - HTTP_PROXY=http://172.20.139.209:8118

  - name: email-notify
    image: drillster/drone-email
    pull: if-not-exists
    settings:
      host: xxx.xxx.xxx.com
      port: 465
      username:
        from_secret: EMAIL_USER
      password:
        from_secret: EMAIL_PASSWORD
      from:
        from_secret: EMAIL_USER
      recipients: [xxx@xxx.net]
      recipients_only: true
      skip_verify: true
    when:
      status: [ success, failure ]
trigger:
  event:
    - push

---
kind: pipeline
type: docker
name: nightly-update-dev

clone:
  depth: 10

steps:
  - name: update-deploy
    image: bitnami/kubectl:latest
    pull: if-not-exists
    user: root
    environment:
      KUBE_CONFIG:
        from_secret: devenv-kubeconfig #将kubeconf文件base64编码，注意换行，需要使用base64 -w0 禁用换行
      NAMESPACE: devel
    commands:
      - mkdir /.kube && echo -n $KUBE_CONFIG | base64 -d > /.kube/config
      - kubectl set env deployment/middle-platform-auth-deployment DRONE_REVISION=${DRONE_BUILD_NUMBER} -n $NAMESPACE
      - kubectl set env deployment/middle-platform-account-deployment DRONE_REVISION=${DRONE_BUILD_NUMBER} -n $NAMESPACE
      - kubectl set env deployment/middle-platform-gw-deployment DRONE_REVISION=${DRONE_BUILD_NUMBER} -n $NAMESPACE
    when:
      branch:
        - master
  - name: email-notify
    image: drillster/drone-email
    pull: if-not-exists
    settings:
      host: xxx.xxx.xxx.com
      port: 465
      username:
        from_secret: EMAIL_USER
      password:
        from_secret: EMAIL_PASSWORD
      from:
        from_secret: EMAIL_USER
      recipients: [xxx@xxx.xxx]
      recipients_only: true
      skip_verify: true
    when:
      status: [ success, failure ]
trigger:
  event:
    - cron
    - promote
    - rollback
  cron:
    - devel-daily-update #用命令行或ui上为改仓库创建的cron的名字
```

### 使用buildx构建多架构镜像(需要docker服务端安装buildx环境)

```yaml
kind: pipeline
type: docker
name: push-build

clone:
  depth: 10

steps:
  - name: build-image
    image: hanamichi/docker:19.03-buildx
    pull: if-not-exists
    environment:
      DOCKER_USER:
        from_secret: DOCKER_USERNAME
      DOCKER_PASS:
        from_secret: DOCKER_PASSWORD
      GOPROXY: https://goproxy.cn,direct
      DOCKER_ORG: hanamichi
      DOCKER_TAG: latest
    volumes:
      - name: sock
        path: /var/run/docker.sock
    commands:
      - docker buildx create --use --name mybuilder
      - docker buildx inspect mybuilder --bootstrap
      - echo -n $DOCKER_PASS | docker login --username $DOCKER_USER --password-stdin
      - >-
        docker buildx build -f build/account/Dockerfile --build-arg BRANCH=${DRONE_BRANCH}
        --build-arg REPO_URL=${DRONE_REPO} --build-arg COMMIT_REF=${DRONE_COMMIT_SHA}
        --build-arg VERSION=${DRONE_COMMIT_SHA:0:8}-${DRONE_BUILD_CREATED} --build-arg GOPROXY=$GOPROXY
        -t $DOCKER_ORG/middle-platform-account:$DOCKER_TAG --platform=linux/arm64,linux/amd64 . --push
      - docker logout
      - docker buildx stop mybuilder && docker buildx rm mybuilder

volumes:
  - name: sock
    host:
      path: /var/run/docker.sock

trigger:
  event:
    - push
```



