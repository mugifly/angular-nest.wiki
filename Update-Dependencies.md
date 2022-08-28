# Update Dependencies

## Angular
Here's how to update Angular in a project based on the [angular-nest](https://github.com/mugifly/angular-nest) project. 

Additionally, the official [Angular Update Guide](https://update.angular.io/) may also helpful.


### v13 -> v14

Run the following command, then commit the changed files to your repository.
```
$ npm run ng update @angular/core@14 @angular/cli@14

$ git add -u
$ git commit
```

Additionally, if you're also using Angular Material, run the following command as well:
```
$ npm run ng update @angular/material@14

$ git add -u
$ git commit
```