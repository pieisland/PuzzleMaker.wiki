# position 공부
img와 grid의 위치를 맞춰야 하는 관계로 position 설정을 해줘야했다.   
예전부터 position에 약해서 이유로 모르고 이래저래 해보다가 되면 그냥 설정해줬는데 제대로 알아야겠다 싶었다.   
생활코딩 강의를 보고 다시 정리해본다.

## static
- position 설정을 하지 않았을 때 기본 값이다.
- left, right 등이 비활성화 된다.

## relative
- left, right로 변화할 수 있다.
- 원래 있던 위치에서의 변화이다. 원래 위치를 기억한다.
- 부모 태그의 위치를 기준으로 자신의 위치가 결정된다.

## absolute
- 자신의 크기를 가지게 된다.
- 부모가 static이 아닐 때만 left, right, top 등이 부모를 기준으로 움직인다.
   - top 0일 때 부모 위치 기준으로 0 값이 매겨진다. 

## fixed
- 부모와 상관 없이 최상위 태그 위치를 기준으로 위치를 정한다.
- 스크롤을 무시한다. 스크롤 움직여도 그 자리에 위치한다.

## 수정
감싸주는 부모인 photoWrapper를 relative로,   
그 안의 자식인 photoImg와 photoGrid를 absolute로 줬다.

이전에 잘 몰랐을 때 photoImg를 absolute로 주고 photoGrid를 relative로 주고 막 만들었는데도 일단 되긴 했는데   
역시 이상한 방법이었다.
