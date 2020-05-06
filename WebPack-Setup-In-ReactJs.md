### WebPack Configuration in ReactJs

```
npm run eject
```
1. remove <b>node_modules</b>
2. go to <b>config/webpack.config.js</b> file
3. find <b>css-loader</b> in webpack.config.js</b> file
4. replace <b>loader</b> object with:-
```jsx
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
5. ```npm install```
6. ```npm start```
