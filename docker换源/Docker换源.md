# Docker 换源

```
sudo vi /etc/docker/daemon.json
```

```json
{
  "insecure-registries": ["www.jadehh.top:5000"],
  "default-runtime": "nvidia",
  "runtimes": {
        "nvidia": {
            "path": "nvidia-container-runtime",
            "runtimeArgs": []
        }
    },
  "registry-mirrors": ["https://hub-mirror.c.163.com","https://docker.mirrors.ustc.edu.cn"],
  "log-driver":"json-file",
  "log-opts": {"max-size":"1m", "max-file":"90"}
}
```

原地址

```json
{ "insecure-registries"["192.168.35.120:5000","www.jadehh.top:5000"],
  "registry-mirrors": ["https://1nj0zren.mirror.aliyuncs.com","https://docker.mirrors.ustc.edu.cn","http://f1361db2.m.daocloud.io","https://registry.docker-cn.com"],
  "log-driver":"json-file",
  "log-opts": {"max-size":"2m", "max-file":"90"}
}

```


需要重启docker
```
sudo systemctl daemon-reload
sudo systemctl restart docker
```
或者

```bash
sudo service docker restart
```
> [阿里云地址](https://cr.console.aliyun.com/cn-hangzhou/instances/mirrors)

