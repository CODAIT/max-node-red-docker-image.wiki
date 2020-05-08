## Build the Docker image

```
$ git clone https://github.com/CODAIT/max-node-red-docker-image.git
$ cd max-node-red-docker-image
$ docker build -t max-node-red-demo .
```

## Test the Docker image

Run the following command and open http://127.0.0.1:5555 in a web browser

```
$ docker run -p 5555:1880 codait/max-node-red-demo
```

## Publish the Docker image

To publish the Docker image on https://hub.docker.com/r/codait/max-node-red-demo

```
$ docker tag max-node-red-demo codait/max-node-red-demo
$ docker push codait/max-node-red-demo
```
