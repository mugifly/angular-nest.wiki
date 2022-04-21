
## Installation

### Commitizen

Commitizen is a CLI utility that helps you write commit messages.
Let use it to write commit messages based on Conventional Commits.

```
$ npm install --save-dev commitizen
$ npx commitizen init cz-conventional-changelog --save-dev --save-exact
```

### Commitlint

Commitlint is a Linter for commit messages.

Let use it to check that you are following Conventional Commits,
even if you write a commit comment without using Commitizen.

```
$ npm install --save-dev @commitlint/{config-conventional,cli}
```

By executing the above command, `package.json` should modified like this now:
```
  ...
  "config": {
    "commitizen": {
      "path": "./node_modules/cz-conventional-changelog"
    }
  }
}
```

### Husky

Husky is a hook tool for Git.
We use it to execute commitlint when you write a commit message in the repository.

```
$ npm install --save-dev husky
$ npm set-script prepare "husky install"
$ npm run prepare

$ npx husky add .husky/commit-msg 'npx --no-install commitlint --edit "$1"'
```

By executing the above command, `.husky/commit-msg` should modified like this now:
```
#!/bin/sh
. "$(dirname "$0")/_/husky.sh"

npx --no-install commitlint --edit "$1"
```