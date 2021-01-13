맨 처음에 프로젝트를 생성할 때, 찜찜하게.. 잘못된 게 남아있는 상태였다.   
index.html에 bundle을 명시를 해줘야 화면에 보이는 것.   
안쓰면 아예 안나와서 뭐가 문제지..? 하고 일단 개발에 들어갔었는데, 나중에 build할 때 문제가 생기더라.   
화면이 일단 뜨기는 하는데 기능이 동작 안한다.. 그리고 bundle 파일을 두 번 가져오더라.   

그래서 다시 보게 됐다. 웹팩.. 나를 힘들게 해.

이번에는 다른 사이트를 참고했고, 바로 여기다.    
https://medium.com/wasd/%EC%9B%B9%ED%8C%A9-webpack-%EA%B3%BC-%EB%B0%94%EB%B2%A8-babel-%EC%9D%84-%EC%9D%B4%EC%9A%A9%ED%95%9C-react-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%84%B1%ED%95%98%EA%B8%B0-fb87d0027766

여기를 보고 새로운 폴더를 파서 따라하니 일단 화면은 잘 나왔고, 토대로 원래 프로젝트를 고쳐보려고 했는데 또 안되더라..^0^..   

일단 뭔가 안했던 부분 중에 하나가, `html loader`였다. 새로 install 해주고 관련해서 webpack.config.js에 작성해줬다.   
그러니까 이제 index.html에서 bundle 파일을 가져오는 걸 문제로 인식해서 에러 발생.   
이제 뭔가 제대로 동작하고 있구나! 하면서 지우고 화면을 보는데.. 안나온다. 안나와!!   
source를 보니까 아무 파일도 안 가져오고 있더라. 뭐야.. 왜 bundle 안가져오는데!

그래서.. webpack.config.js를 수정하기로 했다. 부분부분 수정을 하다가.. 번거롭고 잘 안되어서   
잘 되던 내용을 복사해서 붙여넣고 필요한 file loader를 추가하고 나니.. 정상 동작.

도대체 뭐가 문제였을런지. 기존에 사용하던 건 바로 밑에 보이는 것이고, 새로 바꾼 것은 그 밑에 있는 것이다.

```
const path = require("path");
const webpack = require("webpack");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const { CleanWebpackPlugin } = require("clean-webpack-plugin");

module.exports = {
  // entry: 웹팩에게 어플리케이션이 어디서 시작하고 어디서부터 파일들을 묶을건지 시작점을 정해준다.
  entry: ["@babel/polyfill", "./src/index.js"],
  // 현재 개발 모드에서 작업 중임을 알려줌.
  mode: "development",
  // export한 JS 모듈이 어떻게 변환되는지 정의한다. 방법은 rules에 정의한 대로 이루어진다.
  module: {
    rules: [
      // 첫번째 룰: ES6, JSX 구문 변환에 대한 것.
      // {
      //   test: /\.js|jsx$/,
      //   exclude: /(node_modules|bower_components)/,
      //   loader: "babel-loader",
      //   options: { presets: ["@babel/env"] },
      // },
      {
        // 1
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
        },
      },
      // 두번째 룰: CSS 처리에 대한 것. css-loader가 작동하기 위해서는 style-loader가 필요.
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.png|jpg$/,
        use: ["file-loader"],
      },
      {
        test: /\.html$/,
        use: [
          {
            loader: "html-loader",
            options: {
              minimize: true,
            },
          },
        ],
      },
    ],
  },
  // resolve: 웹팩이 해석할 확장자를 지정.
  resolve: { extensions: ["*", ".js", ".jsx"] },
  // output: 번들링 된 결과물을 어디다 둘 것인지에 대한 설정이 가능.
  output: {
    //path: path.resolve(__dirname, "dist/"),
    // 번들이 생기는 경로를 지정. webpack-dev-server도 이를 참조
    //publicPath: "/dist/",
    filename: "bundle.[hash].js",
  },
  // webpack-dev-server의 옵션을 설정
  devServer: {
    // 정적 파일 경로 설정
    contentBase: path.join(__dirname, "public/"),
    port: 3000,
    // 번들된 코드가 실제로 어디 있는지 서버에게 알려주는 거임
    publicPath: "http://localhost:3000/dist/",
    // devserver 에서만 핫로딩 가능하게
    hotOnly: true,
  },
  plugins: [
    new webpack.HotModuleReplacementPlugin(),
    new HtmlWebpackPlugin({
      // 번들링된 JS를 주입하고 결과물을 옮길 대상이 되는 파일을 지정
      template: "public/index.html",
    }),
    new CleanWebpackPlugin(),
  ],
};
```

```
const port = process.env.PORT || 3000;
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development", // 1
  entry: "./src/index.js", // 2
  output: {
    // 3
    filename: "bundle.[hash].js", // 4
  },
  module: {
    rules: [
      {
        // 1
        test: /\.(js|jsx)$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
        },
      },
      {
        // 2
        test: /\.html$/,
        use: [
          {
            loader: "html-loader",
            options: {
              minimize: true,
            },
          },
        ],
      },
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"],
      },
      {
        test: /\.png|jpg$/,
        use: ["file-loader"],
      },
    ],
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: "public/index.html",
    }),
  ],
  devServer: {
    host: "localhost",
    port: port,
    open: true,
  },
};

```
훨씬 내용도 적고 한데 잘 동작한다.   
세부 내용은 다시 봐야할 것 같다.

`npm run build` 하고 라이브 서버로 켜보니 build 전보다 더 빨리 작동하는 것 같더라.   
webpack은 아직 더.. 공부를 해야할 것 같은 느낌이다. 이전 프로젝트 할 때 대충 넘어갔던 게 아직까지 괴로움을 주고 있네.