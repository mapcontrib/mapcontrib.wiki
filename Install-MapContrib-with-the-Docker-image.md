
To install MapContrib from the official Docker image, run those commands:

```
$ docker pull mapcontrib/mapcontrib
```


## OpenStreetMap tokens

Configure OSM.org OAuth with
* Callback URL: http://[you-server]/auth/callback
* Request the following permissions from the user:
  * [x] read their user preferences
  * [x] modify the map
  * [x] modify notes


The user authentification is based on the OSM OAuth service. So you have to register a new app on [osm.org](https://openstreetmap.org). When done, you will have two tokens to put in a new `config/local.yml` file.

Your `config/local.yml` file have to look like that:

``` yaml
client:
    oauthConsumerKey: OAUTH_KEY_FROM_OSM
    oauthSecret: OAUTH_SECRET_FROM_OSM
```


## Launch the server

```
$ docker run -d -p "8080:8080" -v `pwd`/config/local.yml:/mapcontrib/config/local.yml mapcontrib/mapcontrib
```

## Sample docker-compose.yml

``` yaml
version: '2'
services:
    mongo:
        image: mongo:2.6.11
        expose:
            - "27017"
        volumes:
            - ./volumes/mongo:/data/db

    mapcontrib:
        image: mapcontrib/mapcontrib:latest
        restart: always
        environment:
            - NODE_CONFIG={"mongodb":{"host":"mongo"}}
        volumes:
            - ./volumes/config/local.yml:/mapcontrib/config/local.yml
            - ./volumes/files:/mapcontrib/public/files
            - ./volumes/mongo:/var/lib/mongodb
        ports:
            - 8080:8080
```