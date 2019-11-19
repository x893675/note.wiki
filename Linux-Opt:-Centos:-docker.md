## docker配置

在较新的docker版本中，有两种方式可以更改dockerd的配置:

* 创建`/etc/docker/daemon.json`，写入配置项
* 使用dockerd的flag(使用`dockerd --help`查看dockerd的flag), 在dockerd的启动文件中加入(dockerd使用systemd托管时，使用systemctl cat docker查看服务文件)

⚠️： 以上两种方式不兼容，同一个配置在两种方式中都有定义，dockerd会启动报错

daemon.json文件的样例:

```json
{
    "exec-opts": ["native.cgroupdriver=systemd"],
    "log-driver": "json-file",
    "log-opts": { "max-size": "100m" },
    "storage-driver": "overlay2",
    "storage-opts": [ "overlay2.override_kernel_check=true" ]
}
```

### 参考链接

* [Configure and trOubleshoot the docker daemon](https://docs.docker.com/config/daemon/)