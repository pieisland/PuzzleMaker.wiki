https://webdesign.tutsplus.com/articles/outside-in-ordering-css-properties-by-importance--cms-21685

팀 프로젝트 할 때 팀원 분이 알려주셨는데, 잊어서 다시 정리한다.

## 정렬 순서
### layout properties
position, float, clear, display

### box model properties
width, height, margin, padding

### visual properties
color, background, border, box-shadow

### typography properties
font-size, font-family, text-aiign, text-transform

### misc properties
cursor, overflow, z-index


## 예시
```
.button {
  display:inline-block;
  margin:1em 0;
  padding:3px;

  color:white;
  background:black;
  border:1px solid gray;
  box-shadow:2px 3px 5px;

  font-size:12px;
  font-family:Arial;
  text-align:center;
  text-transform:uppercase;
  text-decoration:none;
}
```
이렇게 정렬하며 줄바꿈으로 구분도 지어준다.