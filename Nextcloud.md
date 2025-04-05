## Docker install
```
sudo docker run -d \
--sig-proxy=false \
--name nextcloud-aio-mastercontainer \
--restart always \
--publish 88:80 \
--publish 8888:8080 \
--publish 8443:8443 \
--volume nextcloud_aio_mastercontainer:/mnt/docker-aio-config \
--volume /var/run/docker.sock:/var/run/docker.sock:ro \
nextcloud/all-in-one:latest
```

### environment 
```
--env NEXTCLOUD_DATADIR="nextcloud_aio_nextcloud_datadir"
```

### other commands
```
docker volume create ^
--driver local ^
--name nextcloud_aio_nextcloud_datadir ^
-o device="/host_mnt/e/your/data/path" ^
-o type="none" ^
-o o="bind"
```

```
sudo docker run -d -p 8888:80 \
--name nextcloud \
nextcloud:production
```

[nextcloud.marxmanstudio.com](http://nextcloud.marxmanstudio.com)


[marxmanstudio.com](http://82.103.77.45)


trusted_domains
