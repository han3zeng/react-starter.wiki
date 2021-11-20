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

