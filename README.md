# docker-minecraft
Docker Minecraft Server

Allow router/proxy if using router.yaml/itzg/mc-router:latest
```bash
sed -i 's;proxy-protocol: false;proxy-protocol: true;g' /opt/docker/mc-world-1/config/paper-global.yml
```


```bash
tar -zcvf mc-cloud_$(date +%Y-%m-%dT%H%M).tar.gz appdata/mc-cloud/

```