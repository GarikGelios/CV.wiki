## [Basic Setup](https://webpack.js.org/guides/getting-started/#basic-setup)

1. If the project is not yet using NPM, then initialize it (`-y` for standard configuration): <br>
  `npm init -y`
2. Install webpack locally, and install the webpack-cli the tool used to run webpack on the command line: <br>
  `npm install webpack webpack-cli --save-dev`<br>
  If you haven't used NPM before, after installation, a _node_modules_ folder with modules will be created.
3. Create a config file _webpack.config.js_
```
module.exports = {
  entry: './dev-main.js',
  mode: 'development',
  module: {
    rules: [],
  },
};
```

## [sass-loader](https://webpack.js.org/loaders/sass-loader/#extracts-css-into-separate-files)
1. Install sass-loader <br>
  `npm install sass-loader sass webpack --save-dev`
2. Add into `rules:[]` in config _webpack.config.js_ file <be>
  ```
{
 test: /\.s[ac]ss$/i,
 use: [
   // Creates `style` nodes from JS strings
   "style-loader",
   // Translates CSS into CommonJS
   "css-loader",
   // Compiles Sass to CSS
   "sass-loader",
   ],
```