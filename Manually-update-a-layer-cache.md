If you want to update the OverPass cache of a specific layer, go into the MapContrib installation folder and run:
 
```
$ npm run update-overpass-cache -- LAYER_ID
```

Or if you run MapContrib with Docker Compose:

```
$ docker-compose run --rm node npm run update-overpass-cache -- LAYER_ID
```

Where `LAYER_ID` is the id found in the url when editing a layer.