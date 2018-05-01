## wetty for the pi

### build
```sh
docker build -t wetty -f Dockerfile.arm32v7 .
```

### run

```sh
docker run -d --name wetty --restart always -p 3000:3000 wetty
```
