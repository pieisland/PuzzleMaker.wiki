# file loader
## png 파일 import로 불러오기
grid.png 파일을 public 폴더에 넣고 불러와 사용하려 했다.   
`import grid from "../../public/grid.png"`
해서 불러왔는데 안 불러와졌다.    
에러 메시지를 보니 적절한 loader가 없다는 것이었다.

그래서 구글링을 해보고, webpack.config.js에 file-loader를 추가해보았다.
```
module: {
    rules: [
      {
        test: /\.png|jpg$/,
        use: ["file-loader"],
      },
    ],
  },
```

내가 제대로 설정이 한 적이 없으니, 이런 게 있어야 가져올 수 있다는 것도 몰랐다.

이렇게 설정 후에 `npm install --save-dev file-loader`로 설치했다.

중지했다가 다시 하니 문제없이 파일을 가져왔다.