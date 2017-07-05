# Limitations
Currently the app is not working with any activated encryption, nor is it working with files shared via external storage or federated sharing. This has to be considered. If one wants to process such a file, it must be copied to the local environment.


# Installation

The new OCR worker is a docker container that is self-contained (brings everythign it needs to process files). Therefore follow the following instructions:

- install [Docker](https://docs.docker.com/engine/installation/)
- install the app via apps.nextcloud.com (or alternatively download the github release package and place the unpacked folder in the apps folder of NC)
- build the docker image ([read more](#build-the-docker-image))
- run the docker containers ([read more](#run-and-configure-the-docker-containers))
- enable the app in your nextcloud


## Build the Docker image

In order to build the ocr-worker docker image you have to run the following command from within the **worker/** directory:
```sh
docker build --build-arg LANGUAGES="tesseract-ocr-deu" -t <your username>/ocr .
```

**Options**:
- _build-arg_: LANGUAGES="" - here you can specify each language package you want to have available in you docker container later (Consider using the right format: tesseract-ocr-fra for example). English gets always installed. If this argument is omitted eng, deu, spa, fra are installed by default.
- _t_: tag your image with a proper name (fill in your preferred name inside of the <> brackets)



# Configuration


## Run and configure the Docker containers


### Recommendation - Setup a custom docker network

In order to configure the docker containers more easily, you can create a custom docker network and run the containers later inside of it. More information regarding this can be read [here](https://docs.docker.com/engine/userguide/networking/). In short you can create it like that:

```sh
docker network create --driver bridge isolated_ocr
```


### Redis

In order to run redis inside of the custom network and still have it available for the nextcloud app run the [standard redis docker container](https://hub.docker.com/_/redis/) like that:

```sh
docker run --name redis --network=isolated_ocr -p 6379:6379 -d redis
```

**Hint**: The host port is 6379 by default which of course has to be configured in the administration page of Nextcloud OCR.


### OCR

First prepare this step by configuring a `tempdirectory` inside of the nextcloud _config.php_ file. This is not necessary if your webserver has permissions for the default temp directory `/tmp` but it can be safer to avoid permission problems (details [here](https://docs.nextcloud.com/server/12/admin_manual/configuration_server/config_sample_php_parameters.html)).

In order to run the docker container you have to use the docker run statement like below:
```sh
docker run --name ocr --network=isolated_ocr -e "NODE_ENV=production" -e "REDIS_HOST=redis" -e "REDIS_PORT=6379" -e "REDIS_DB=0" -v /path/to/data/directory/of/nextcloud:/home/node/data:ro -v /path/to/tmp:/home/node/output -d <your username>/ocr
```

Configuration options and settings:
- _network_: Link the redis container to the ocr container (make it visible/available inside the same network)
- _v_: give access to the nextcloud data directory AND to the output directory for the results of processing (the tempdirectory configured for Nextcloud)
- _e_: NODE_ENV="" - Configure the environment for the nodejs worker. Basically this will define things like the log level. Options: "development" and "production"
- _e_: REDIS_HOST="" - Configure the redis hostname here. If omitted the standard is "redis" and will work inside the standard setup described here.
- _e_: REDIS_PORT="" - Configure the redis port number here. If omitted the standard is 6379 and will work inside the standard setup described here.
- _e_: REDIS_DB="" - Configure the redis db for the ocr jobs here. If omitted the standard is 0 and will work inside the standard setup described here.
- _name_: name the container
- _d_: detached mode


## Configure the app

The app will not work until it was properly configured in the administration section for OCR in Nextcloud. Therefore you have to be an admin user. There are multiple settings:
- **languages**: A semicolon separated list of the languages that are installed/available in the ocr-worker docker container like (last entry without a semicolon): `eng;deu;spa;fra`
- **redis**: Here you have to fill in the: 
    - _hostname/ip_ of the redis docker container (in the standard setup described here it is `127.0.0.1` or `localhost`).
    - _port_ of the redis docker container (in the standard setup described here it is `6379` like stated above).
    - _db_ of the redis docker container for the jobs to queue (in the standard setup described here it is `0`).

![Administration](https://raw.githubusercontent.com/janis91/ocr/master/screenshots/sc4.png)


## Support more input formats

In order to process for example jpeg2000 images Nextcloud lags some mimetype definitions, therefore you can add them manually by creatting a file named "mimetypemapping.json" inside the config folder of nextcloud with the following content:
```json
{
   "jp2":[
      "image/jp2"
   ],
   "jpm":[
      "image/jpm"
   ],
   "jpx":[
      "image/jpx"
   ],
   "webp":[
      "image/webp"
   ]
}
```