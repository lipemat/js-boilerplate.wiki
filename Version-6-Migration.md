# Migrate From Version 5 to Version 6

Version 6 was designed to support Yarn PNP using `loose` mode as well as Webpack 5 and node 14. 

The majority of migrations will only be required if you are using PNP because various configuration files a not available to extend via the typical `node_modules` folder. 

**_If you are not using Yarn PNP nor any [configuration overrides](https://github.com/lipemat/js-boilerplate#configuration-overrides), this guide is optional as it does not necessarily pertain to you, but should be followed anyway._**

## Webpack 5

All configuration use and rely on Webpack 5 being available. If you are using any [configuration overrides](https://github.com/lipemat/js-boilerplate#configuration-overrides), be sure to check the [Webpack migration guide](https://webpack.js.org/migrate/5/) for any changes required for your configurations.

## Node 14

This library no longer supports version 13 of node. While it will probably work to use earlier or later versions of node, we are no longer testing against non LTS (14) versions so it's best to simply use your NVM to change to the latest LTS 14 version. 

If you are supporting multiple version of node on your server because of some project not being migrated and some being migrated, adding `nvm use` to your deploy scripts will switch to the correct version before running `dist`.

## Switching to Yarn PNP

The first step is to point your project to Yarn V2 like so

```bash
yarn set version berry
yarn set version latest
```

Add the following to the generated `.yarnrc.yml` to support our special structure.
```yml
nodeLinker: pnp
pnpMode: loose
pnpFallbackMode: all
enableScripts: false

logFilters:
  # Disable the warnings when peer dependencies are not provided due to boilerplate.
  - code: YN0002
    level: discard
  # Disable warning of third party build scripts we don't let run.
  - code: YN0004
    level: discard
```

Adjust your `.gitignore` (see below), then run `yarn install`.

## No Longer Available Dependencies

If you are using any dependency on this list, you must add it to your local package.json.
1. `react-router`
2. `react-router-dom`
3. `reactn`

## Direct Dependencies

Some dependencies are now required in your local `package.json` for PHPStorm and TypeScript to function.

```JSON
{
"devDependencies": {
    "@types/jquery": "^3",
    "@types/lipemat__js-boilerplate": "lipemat/types-js-boilerplate#semver:^1",
    "eslint": "^7",
    "jest": "^26",
    "typescript": "^4",
  }
}
```

## New Script

Because Yarn PNP will flood the console with warnings, we have a custom script which adjusts the `.pnp.js` file to remove these warnings. This script must be added as a `postinstall` event to `package.json`.

```JSON
{
  "scripts": {
    "dist": "lipemat-js-boilerplate dist",
    "lint": "lipemat-js-boilerplate lint",
    "postinstall": "lipemat-js-boilerplate fix-pnp",
    "start": "lipemat-js-boilerplate start",
    "test": "lipemat-js-boilerplate test"
  },
}
```

If using `@lipemat/postcss-boilerplate` it must also be added there.

```JSON
{
   "scripts": {
    "dist": "lipemat-postcss-boilerplate dist",
    "lint": "lipemat-postcss-boilerplate lint",
    "postinstall": "bash ./bin/npm-post-install && lipemat-postcss-boilerplate fix-pnp",
    "start": "lipemat-postcss-boilerplate start"
  },
}
```


## Configuration Updates

Many of the configuration for various services must be updated to directly access the libraries instead of files within the `node_modules` directory. The majority may be found in the `/templates` directory.

#### ts
This directory may be deleted entirely as we no longer need to manually add `jquery.d.ts` and `package.json` to a `/ts` directory. 

#### .nvmrc
```txt
14.15.3
```

#### .stylelintrc
```JSON
{
	"extends": "@lipemat/stylelint-config"
}
```

#### .eslintrc
```JSON
{
	"extends": [
		"@lipemat"
	]
}
```

#### tsconfig.json
```JSON
{
  "extends": "@lipemat/js-boilerplate/config/tsconfig.json",
  "include": [
    "src/**/*"
  ]
}

```

## Gitignore

Add the following to prevent `install-state.gz` and `node_modules` from appearing.

```
# Yarn berry files
install-state.gz
dev/node_modules
wp-content/themes/core/js/node_modules
```

Remove the following which will break the Yarn cache due to internal linking.

```
node_modules
```


## Deployment and Git Hook Changes

You NEVER want to run `yarn install` during a deployment script as packages will be include in Git. Simply remove all references of this within your `deploy.sh`.  

This is using a new version of node, so you'll likely need `nvm use` to be called within your `deploy.sh` before running `yarn dist` to assure you are on the correct version of node.

Git hooks must not run `yarn install` any longer. Remove the `yarn_install` function and any calls to it. No longer need to detect when `package.json` changes.

See Starting Point for latest versions of mentioned scripts.

Cleanup any dangling `node_modules` on the server(s).

```bash
yarn cache clean --all
rm -Rf node_modules
```

## PHPStorm Settings

#### TypeScript

Typescript must be pointed at the yarn link like so `yarn:wp-content\themes\core\js\package.json:typescript`

#### Jest

Jest (JS Test) must be pointed to yarn link like so `yarn:wp-content\themes\core\js\package.json:jest`

#### Stylelint

If using Yarn PNP with Stylelint cannot be enable in PHPStorm because of the following caveats:
1. PNP requires a `package.json` to live above the level of the file being linted.
2. PNP cannot exist at multiple levels in the same project. 
3. The `package.json` must include the `@lipemat/stylelint-config` package.

This creates multiple issues with clutter, as well as requiring duplicate packages. Technically, it may be made to work
by moving the `package.json` file to the theme root and overriding all directories with configurations, but this adds a 
large amount of clutter for something with relatively low value. 






