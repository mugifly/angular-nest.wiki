# Files

In this page, only the files specific to this project will be explained with comment.

Other files were just scaffolded by Angular CLI (@angular/cli) and Nest CLI (@nestjs/cli).

* .github/
    * workflows/ -- Workflows of GitHub Actions 
* .utils/
    * api-client-generator-launcher.js  -- Glue between ng-openapi-gen and NestJS
* client/ -  Source-code of frontend application (Angular)
    * .proxy.conf.json. -- Proxy for backend in development environment ([learn more](https://github.com/mugifly/angular-nest/commit/701dce4392e15bcc2da26a46a16469935848f829))
* server/  -  Source-code of backend application (NestJS)
* .dockerignore
* .editorconfig
* .gitignore
* .prettierrc
* app.json  -  Manifest file for [Heroku](Deploy-to-Heroku)
* Dockerfile
* heroku.yml  -  Manifest file for [Heroku](Deploy-to-Heroku)
* LICENSE
* package-lock.json
* package.json
* README.md
* render.yaml -  Manifest file for [Render](Deploy-to-Heroku)