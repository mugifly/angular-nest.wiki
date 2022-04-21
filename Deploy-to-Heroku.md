# Deploy to Heroku

This application can be deployed on Heroku with/without Docker.

## without Docker (`Heroku-*` stack and [Node.js buildpack](https://elements.heroku.com/buildpacks/heroku/heroku-buildpack-nodejs)) 

The advantage of this method is that it can be easily deployed with less build time.

To deploy using this method, you just [fork this repository](https://github.com/mugifly/angular-nest/fork).

Then, please navigate to `https://heroku.com/deploy?template=https://github.com/YOUR_GITHUB_NAME/YOUR_REPOSITORY_NAME/tree/master`


## with Docker (`Container` stack)

The advantage of this method is that you can install various dependent packages and native modules, using the apt command and other methods.

To deploy using this method, first [fork this repository](https://github.com/mugifly/angular-nest/fork).

Then, please edit, commit and push the 2 files in your repository as follows:

[`app.json`](https://github.com/mugifly/angular-nest/blob/master/app.json):
```app.json
{
  "name": "angular-nest",
  "env": {},
  "addons": [],
  "stack": "container"
}
```

[`heroku.yml`](https://github.com/mugifly/angular-nest/blob/master/heroku.yml):
```heroku.yml
build:
  docker:
    web: Dockerfile
```

Then, navigate to `https://heroku.com/deploy?template=https://github.com/YOUR_GITHUB_NAME/YOUR_REPOSITORY_NAME/tree/master`


## References

* https://devcenter.heroku.com/articles/heroku-button
* https://devcenter.heroku.com/articles/stack - About "Heroku-*" stack and "Container" stack.