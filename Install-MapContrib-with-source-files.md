
To install MapContrib from the source files, run those commands:

```
$ git clone https://github.com/MapContrib/MapContrib.git
$ cd MapContrib
$ yarn install
$ yarn run build
$ yarn test
```


## OpenStreetMap tokens

The user authentification is based on the OSM OAuth service. So you have to register a new app on [osm.org](https://openstreetmap.org). When done, you will have two tokens to put in a new `config/local.yml` file (which override the `config/default.yml` file).

Your `config/local.yml` file have to look like that:

``` yaml
client:
    oauthConsumerKey: OAUTH_KEY_FROM_OSM
    oauthSecret: OAUTH_SECRET_FROM_OSM
```


## Launch the server

MapContrib uses Docker Compose to launch its server so it has to be installed before going further.

Create a `docker-compose.override.yml` file at the root of the MapContrib folder and put that content in it:

``` yaml
version: '2'
services:
    node:
        ports:
            - "8080:8080"
```

Then launch the server with that command:

```
$ docker-compose up
```
