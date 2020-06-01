## Version 6 using a new structure to support Yarn V2 with PNP enabled. 

The project will be supported moving forward with the assumption that users have PNP enabled. While version 6 may very well work without PNP enabled, it will not be thoroughly tested without PNP. 

## Dependencies

Yarn PNP has strict requirements for mapping of modules to their use. While technically a `loose` mode is available, it kind of defeats the purpose of PNP and is not being used here.

#### React 
While some react dependencies are used within this library, any that you are calling directly in your project must now be added to your package.json.

[See the template](https://github.com/lipemat/js-boilerplate/blob/master/templates/package.json) for minimal required `devDependencies`.


#### ESLint
At the time of writing, ESLint does not support plugins required by dependencies without requiring them to be added to the project's root `package.json`. In the meantime, to solve this we add all the Eslint plugins used by `@wordpress/eslint-plugin` to the project's `package.json`.

The original `.eslintrc` is no longer valid because we can't use direct paths to `node_modules` any longer. Instead, replace your `.eslintrc` with the new one found within [template/.eslintrc.js](https://github.com/lipemat/js-boilerplate/blob/master/templates/.eslintrc.js) which uses node to resolve the configuration.


