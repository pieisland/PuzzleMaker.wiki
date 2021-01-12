이전 팀 프로젝트를 할 때 깃 커밋 메시지 템플릿을 작성해 사용했는데     
템플릿이 있어 커밋 작성 시에 편했다.   
다시 혼자 하려고 하니 어떻게 했는지 잊어서 여기 정리해둔다.

이 페이지를 참고했다.   
https://junwoo45.github.io/2020-02-06-commit_template/

# Git Commit Message Template 설정
1. .gitmessage.txt 파일을 만든다. 앞에 . 을 붙이는 것을 주의.
2. 커스텀 템플릿을 넣어준다.
3. `git config --global commit.template .gitmessage.txt`로 설정해준다.
4. git commit을 하면 해당 template가 나온다.

