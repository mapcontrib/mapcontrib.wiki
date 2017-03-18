After some time, the layers of a MapContrib instance can occupate quite some space on the disk.

There is some automatic procedure to clean the obsolete files but if you want to do it manually, go into the MapContrib installation folder and launch:

```
$ npm run clean-obsolete-layer-files
```

Or if you run MapContrib with Docker Compose:

```
$ docker-compose run --rm node npm run clean-obsolete-layer-files
```
