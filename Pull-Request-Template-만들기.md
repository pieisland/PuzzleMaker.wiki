issue template는 웹에서 바로 만들 수 있어서 그걸 사용했는데 pr template는 안보여서 인터넷에서 방법을 찾아봤다.   
뭔가 토큰을 발급받아서 하는 방법도 있는 것 같지만, 간단히 바로 적용할 수 있는 방법이 있어 적어본다. 

1. 프로젝트의 root에서 .github 폴더를 생성한다.   
```mkdir .github```

2. pull_request_template.md 파일을 만들어 원하는 템플릿을 설정한다.
```vim pull_request_template.md```

3. pr을 보내면 해당 template가 뜬다!