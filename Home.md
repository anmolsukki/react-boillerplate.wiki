## WebPack SetUp

```
npm run eject
```

after that remove <b>node_modules</b> then

got to file: <b>config/webpack.config.js</b>

and search <b>css-loader</b> and replace with

```
{
    loader: require.resolve('css-loader'),
    options:    {
        importLoaders: 1,
        modules: true,
        localIdentName: "[name]__[local]___[hash:base64:5]"  
    },
},
```
if not working

```
{
    loader: require.resolve('css-loader'),
    options: {
     importLoaders: 1,
     modules: {
      localIdentName: "[name]__[local]___[hash:base64:5]"
     }
   },
},
```

then

```
npm install

npm start
```