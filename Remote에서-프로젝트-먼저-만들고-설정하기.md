나는 항상. 시작할 때 시간이 많이 걸린다.   
또 까먹었기 때문에 다시 정리해둔다.      
repo를 만들기도 전에 먼저 local에서 프로젝트를 시작해버렸을 때!

이전에 프로젝트 할 때는 클론 해와서 했기 때문에 이렇게 정리를 했었다.

```
git clone https://github.com/pieisland/javascript-w1-airbnb.git -b J064 --single-branch
git remote add -t J064 upstream https://github.com/boostcamp-2020/javascript-w1-airbnb.git
git remote -v
git fetch upstream J064
를 하면 upstream/J064 가 만들어진다.
git rebase upstream/J064
하면 나의 local에 있는 J064가 업데이트가 된다.
git push origin J064
를 하면 업데이트 된다! (git add 같은거 할 거 없음..)
```

하지만 지금은 그냥 내 프로젝트를 하고 있기 때문에 이것만 해주면 된다.
```
git init
git remote add origin 경로
```
음. 아마 `git clone 경로` 했으면 init이니 remote니 안해줘도 되지 않을까 싶다.   