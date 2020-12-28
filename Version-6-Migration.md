# Migrate From Version 5 to Version 6

Version 6 was designed to support Yarn PNP using `loose` mode as well as Webpack 5 and node 14. 

The majority of migrations will only be required if you are using PNP because various configuration files a not available to extend via the typical `node_modules` folder. 

_**If you are not using Yarn PNP nor any [configuration overrides](https://github.com/lipemat/js-boilerplate#configuration-overrides), you may ignore this guide as it does not pertain to you **_

## Webpack 5

All configuration use and rely on Webpack 5 being available. If you are using any [configuration overrides](https://github.com/lipemat/js-boilerplate#configuration-overrides), be sure to check the [Webpack migration guide](https://webpack.js.org/migrate/5/) for any changes required for your configurations.

## Node 14

This library no longer supports version 13 of node. While it will probably work to use earlier or later versions of node, we are no longer testing against non LTS (14) versions so it's best to simply use your NVM to change to the latest LTS 14 version. 

If you are supporting multiple version of node on your server because of some project not being migrated and some being migrated, adding `nvm use` to your deploy scripts will switch to the correct version before running `dist`.

## Direct Dependencies

Some dependencies are now required in your local `package.json` for PHPStorm to TypeScript to function.

```JSON
{
"devDependencies": {
    "@types/jquery": "^3.5.5",
    "@types/lipemat-js-boilerplate": "https://github.com/lipemat/types-js-boilerplate.git#semver:^v1.0.0-beta-4",
    "eslint": "^6.8.0",
    "typescript": "^4.1.3",
  }
}
```

If using `@lipemat/postcss-boilerplate` you must also add dependencies there.
```JSON
{
 "devDependencies": {
    "stylelint": "^9.10.1"
  }
}
```

## New Script

Because Yarn PNP will flood the console with warnings, we have a custom script which adjusts the `.pnp.js` file to remove these warnings. This script must be added as a `postinstall` event to `package.json`.

```JSON
{
  "scripts": {
    "dist": "lipemat-js-boilerplate dist",
    "start": "lipemat-js-boilerplate start",
    "lint": "lipemat-js-boilerplate lint",
    "test": "lipemat-js-boilerplate test",
    "postinstall": "lipemat-js-boilerplate fix-pnp"
  },
}
```

If using `@lipemat/postcss-boilerplate` it must also be added there.

```JSON
{
   "scripts": {
    "postinstall": "bash ./bin/npm-post-install && lipemat-postcss-boilerplate fix-pnp",
    "dist": "lipemat-postcss-boilerplate dist",
    "start": "lipemat-postcss-boilerplate start",
    "lint": "lipemat-postcss-boilerplate lint"
  },
}
```


## Configuration Updates

Many of the configuration for various services must be updated to directly access the libraries instead of files within the `node_modules` directory. The majority may be found in the `/templates` directory.

#### .stylelintrc
```JSON
{
	"extends": "@lipemat/postcss-boilerplate/config/.stylelintrc"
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

## Deployment Changes



## PHPStorm Settings

#### TypeScript

Typescript must be pointed at the yarn link like so `yarn:wp-content\themes\core\js\package.json:typescript`

#### Stylelint

If using Yarn PNP with `@lipemat/postcss-boilerplate` must be pointed at the yarn link like so `yarn:dev\package.json:stylelint`




