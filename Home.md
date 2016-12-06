# 部署

## 克隆项目

```none
$ git clone git@github.com:LitoMore/xfanfou.git
```

## 配置环境文件

```none
$ cd xfanfou
$ cp .env.example .env
```

## 修改环境文件

编辑 `.env` 文件，主要修改以下几个选项，其他可以暂时保持不变

```
CONSUMER_KEY=设置 Consumer key
CONSUMER_SECRET=设置 Consumer secret
AUTH_MODE=oauth 或 xauth
```

示例（注：以下 Key 与 Secret 已失效，以最新为准）

```
CONSUMER_KEY=bb518c25f531f21871276486d13fcde5
CONSUMER_SECRET=b18c21febcb266b0b49894608761a7ba
AUTH_MODE=oauth
```

## 安装依赖

```none
$ composer install
```

## 配置应用程序密钥

```none
$ php artisan key:generate
```

## 启动

### 通过 Laravel 的 artisan 启动

在项目中执行以下命令即可启动，默认为 `8000` 端口，访问地址 `http://localhost:8000`

```none
$ php artisan serve
```

如果需要指定端口，则使用 `--port`

```none
$ php artisan serve --port=80
```

### 通过 Apache 或 nginx

1. 请确保开启了伪静态
2. 请将网站根目录指向 `YOURPATH/xfanfou/public`，而不是 `YOURPATH/xfanfou`
