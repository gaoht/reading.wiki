# Webpack

## Concepts
1. entry 要处理的包入口目录或者文件 默认./src
2. output 输出目录和输出命名
3. loaders webpack只处理js，而其他类型的文件需要loaders为webpack赋能。loaders在webpack打包成bundle前，将所有类型的文件转为整个项目依赖的模块
    Loaders can transform files from a different language (like TypeScript) to  JavaScript, or inline images as data URLs. Loaders even allow you to do things like import CSS files directly from your JavaScript modules!
    * test 指定要转换的文件
    * use 使用哪个loader
4. plugins
5. mode production或者development
6. target 指定在哪个环境下运行 node/web

## Entry
1. 单个文件

    ```js
    const config = {
      entry: './path/to/my/entry/file.js'
    };
    
    module.exports = config;
    ```
    
    或者
    
    ```js
    const config = {
      entry: {
        main: './path/to/my/entry/file.js'
      }
    };
    ```
2. Separate App and Vendor Entries

    ```js
    const config = {
      entry: {
        app: './src/app.js',
        vendors: './src/vendors.js'
      }
    };
    ```
    
3. Multi Page Application

    ```js
    const config = {
      entry: {
        pageOne: './src/pageOne/index.js',
        pageTwo: './src/pageTwo/index.js',
        pageThree: './src/pageThree/index.js'
      }
    };
    ```

### Output
1. Usage
    
    ```javascript
    const config = {
      output: {
        filename: 'bundle.js',
        path: '/home/proj/public/assets'
      }
    };
    module.exports = config;
    ```
2. Multiple Entry Points
    
    ```js
    {
      entry: {
        app: './src/app.js',
        search: './src/search.js'
      },
      output: {
        filename: '[name].js',
        path: __dirname + '/dist'
      }
    }
    ```
    
3. Advanced(使用CDN)
    
    ```js
    output: {
      path: '/home/proj/cdn/assets/[hash]',
      publicPath: 'http://cdn.example.com/assets/[hash]/'
    }
    ```
    
## mode
1. development 设置process.env.NODE_ENV为development，开启NamedChunksPlugin和NamedModulesPlugin
    
    ```js
        // webpack.development.config.js
        module.exports = {
        + mode: 'development',
        - plugins: [
        -   new webpack.NamedModulesPlugin(),
        -   new webpack.DefinePlugin({ "process.env.NODE_ENV": JSON.stringify("development") }),
        - ]
        }
    ```
    
2. production 设置process.env.NODE_ENV为production，开启FlagDependencyUsagePlugin, FlagIncludedChunksPlugin, ModuleConcatenationPlugin, NoEmitOnErrorsPlugin, OccurrenceOrderPlugin, SideEffectsFlagPlugin和UglifyJsPlugin
   
    ```js
            // webpack.production.config.js
            module.exports = {
            +  mode: 'production',
            -  plugins: [
            -    new UglifyJsPlugin(/* ... */),
            -    new webpack.DefinePlugin({ "process.env.NODE_ENV": JSON.stringify("production") }),
            -    new webpack.optimize.ModuleConcatenationPlugin(),
            -    new webpack.NoEmitOnErrorsPlugin()
            -  ]
            }
   ```         
    
## loader
1. 例子

    ```js
    module.exports = {
      module: {
        rules: [
          { test: /\.css$/, use: 'css-loader' },
          { test: /\.ts$/, use: 'ts-loader' }
        ]
      }
    };
    ```
    
    
## Hot Module Replacement
1. The application asks the HMR runtime to check for updates.
2. The runtime asynchronously downloads the updates and notifies the application.
3. The application then asks the runtime to apply the updates.
4. The runtime synchronously applies the updates.
    

