# Deploy to Heroku

This application can be deployed on Heroku with/without Docker.

## without Docker (`Heroku-*` stack) 

The advantage of this method is that it can be deployed fast.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/mugifly/angular-nest)


## with Docker (`Container` stack)

The advantage of this method is that you can install various dependent packages and native modules, using the apt command and other methods.

`app.json`:
```app.json
{
  "name": "angular-nest",
  "repository": "https://github.com/mugifly/angular-nest",
  "env": {},
  "addons": [],
  "stack": "container"
}
```

`heroku.yml`:
```heroku.yml
build:
  docker:
    web: Dockerfile
```