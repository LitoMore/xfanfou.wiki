# Home

## 已安装的环境

- nginx
- httpd
- PHP 7
- nodejs

## 工具

服务器已安装好 proxychains + shadowsocks

使用 `screen -r shadowsocks` 命令查看 shadowsocks 启动情况

如果服务处于停止状态则输入 `sslocal -c ~/ss-config.json` 重新开启

已将 `pcs` 设置为 `proxychains4` 的别名，使用方法如下

```bash
$ pcs npm install gulp-cli -g
```

以及

```bash
$ pcs git clone https://github.com/LitoMore/gitmad.git
```