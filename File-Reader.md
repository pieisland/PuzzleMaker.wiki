# File Reader
## File Reader
웹 애플리케이션이 비동기적으로 데이터를 읽기 위해    
읽을 파일을 가리키는 File 혹은 Blob 객체를 이용해 파일의 내용을 읽고    
사용자의 컴퓨터에 저장하는 것을 가능하게 해준다.

## FileReader.onload
load 이벤트가 끝났을 때 실행되는 event handler를 가지고 있다.     
콘텐츠는 readAsArrayBuffer, readAsBinaryString, readAsDataURL, readAsText 등으로 읽힌다.

```
// Callback from a <input type="file" onchange="onChange(event)">
function onChange(event) {
  var file = event.target.files[0];
  var reader = new FileReader();
  reader.onload = function(e) {
    // The file's text will be printed here
    console.log(e.target.result)
  };

  reader.readAsText(file);
}
```

### readAsDataURL
Blob이나 File의 콘텐츠를 읽을 때 사용한다.   
읽기 작업이 끝나면 readyState가 Done이 되고 loadend가 트리거된다.   
results 애트리뷰트는 base 64로 인코딩 된 스트링인 파일데이터인 data: URL 데이터를 포함한다.