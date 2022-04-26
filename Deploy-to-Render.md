# Deploy to Render

This template application can be deployed to [Render](https://render.com/) (Render.com) with either of the following methods:

* [`node` environment](https://render.com/docs/native-environments#support-languages-and-runtimes) (without Docker):
    * Pros.
        * Easy to deploy in a short build time.
* [`docker` environment](https://render.com/docs/docker) (with Docker):
    * Pros.
        * You can install various dependent packages and native modules, using the `apt` command and other methods.

## `node` environment (without Docker)

To deploy using this method, you just [fork this repository](https://github.com/mugifly/angular-nest/fork).

Then, please navigate to `https://render.com/deploy?repo=https://github.com/YOUR_GITHUB_NAME/YOUR_REPOSITORY_NAME/tree/master`

## `docker` environment (with Docker)

#TODO


## References

* https://devcenter.heroku.com/articles/heroku-button
* https://devcenter.heroku.com/articles/stack - About "Heroku" stack and "Container" stack.