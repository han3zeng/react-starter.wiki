## .babelrc
* "presets": ["@babel/preset-env", "@babel/preset-react"]
   * for jest testing
     * @babel/preset-env: for 
     * @babel/preset-react: for 

* "plugins": ["babel-plugin-styled-components"],
   * Is not necessary for webpack to work properly, but it offer several benefits
      * Hash: ssr
      * better debugging: specify file, class name with hash
      * minificatio
   * [ref](https://www.npmjs.com/package/babel-plugin-styled-components)


* "import/no-extraneous-dependencies": ["error", {"devDependencies": true}]
    * devedpendencies error in server.js

## webpack.config
* With build-in [Asset Modules](https://webpack.js.org/guides/asset-modules/) you don't have to specify loader.
```js
{
        test: /\.(png|svg|jpg|jpeg|gif)$/i,
        type: 'asset/resource',
      },
```

* output.clean
   * clean dist folder in each rebuild


* optimization
  * runtimeChunk: 'single'
    * Extract runtime from main bundle so that you can cache it


```js
optimization: {
    runtimeChunk: 'single',
    splitChunks: {
      cacheGroups: {
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: 'vendors',
          chunks: 'all',
        },
      },
    },
  },

```

## Tree Shaking
* dev mode: 
  * webpack.config -> usedExports: true
    * It just mark those unused export files in bundle but webpack do not prune the code

* production mode:
   * mode: production
      * prune unused export code
   * package.json -> sideEffects: false
      * indicates some files have sideEffects (ex: css file)
   * optimization.innerGraph: true
      * /*#__PURE__*/: prune the unused invoked functions