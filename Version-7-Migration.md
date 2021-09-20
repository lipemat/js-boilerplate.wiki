## Migration From Version 6 to Version 7

The following are breaking changes which must be considered when updating.

### theme_path in package.json

The `theme_path` has been renamed to `themeUrlPath`. This must be updated in the `package.json` file.

Old
```json
{
"theme_path": "/wp-content/themes/core",
}
```
New
```json
{
"themeUrlPath": "/wp-content/themes/core",
}
```

### Classnames

The [classnames](https://www.npmjs.com/package/classnames) package is no longer included in the boilerplate. It was removed the boilerplate because it must be installed locally to support it's new TypeScript definitions. The [global @types/classnames](https://www.npmjs.com/package/@types/classnames) library is no longer maintained.

If you are using classnames, add it locally.

`yarn add classnames`

### Node

Due to a critical security release, this package now requires node 14.17.6. While this package was in no way affected by the security issues, we take security seriously and are now requiring our users to have a secure version of node.

### CSS Loader and Style Loader

The major versions of the [css-loader](https://www.npmjs.com/package/css-loader) and [style-loader](https://www.npmjs.com/package/style-loader) have been updated to the latest version. 
1. css-loader V6
2. style-loader V3

If you are using [configuration overrides](https://www.npmjs.com/package/style-loader) for the `css-loader` portion of the Webpack configurations, you'll want to:
1. Merge in changes from the boilerplate versions.
2. Update your configurations changes to support the new versions of the loaders.

