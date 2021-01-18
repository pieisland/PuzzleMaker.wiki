한 장의 이미지에서 일부가 조각으로 보여야 하기 때문에 어디서부터 보여줄 것인지를 설정해주어야 했다.   
사실 진짜로 이미지 자체를 잘라서 하면 더 좋겠지만, 방법을 찾지 못했다. 가능한 건지도 모르겠고.   
그래서 이미지에서 부분이미지를 보이게 하는 방법을 검색했고 background-position 값을 조율하면 된다는 것을 알게 됐다.    
하지만 background-position은 내가 생각한 대로 움직여주지 않았는데...   

## 네 조각일 때 (0, 0) (50%, 50%) (0, 50%) (50%, 50%) 이 아니다?
일단 확인 용도로 임시 퍼즐을 네 조각으로 나누어보기로 했다.   
당연히 네 조각이니까.. width height 범위 생각해서 (0, 0) (50%, 50%) (0, 50%) (50%, 50%) 하면 딱 딱 맞게 보이겠지?   
라고 생각했는데 이상한 그림이 나왔다.. ^0^..? 뭐야 내가 원한 결과가 아닌데?   
사진의 중앙에서 잘리는 게 아니라 거의 1/3 지점에서 잘렸다. 50%가 제대로 안 먹는 건가?   
이래저래 확인해보니 50이 아니라 100으로 해야되더라.   
`(0, 0) (100%, 100%) (0, 100%) (100%, 100%)` 이게 정답이었다.   
이유는 알 수 없지만, 그렇게 동작하고 있었다...

## 그러면 인덱스와는 어떻게 해야할까?
네 조각이면 가로 세로 2개로 나누게 되고 인덱스가 0, 1 두 가지가 되는데   
width, height와 생각할 때    
```
(width/(2-1) * 0, height/(2-1)*0) (width/(2-1)*1, height/(2-1)*0)    
(width/(2-1) * 0, height/(2-1)*1) (width/(2-1)*1, height/(2-1)*1)
```
이렇게 네 개로 되는 거였다. 개수인 2에서 index에서 세는 것 마냥 1을 빼줘야 했다.   
처음 생각하고 이상하게 나왔던 결과는 2 그대로 사용하는 거였고.   
정말 왜 그런지는 모르겠지만. 이게 정답이었고 적용했다.

## 적용
```
const PuzzleDiv = styled.div`
  width: ${(props) => `${props.width}px` || "100px"};
  height: ${(props) => `${props.height}px` || "100px"};
  background-image: ${(props) => `url(${props.src})` || `url(${doll})`};
  background-size: ${(props) =>
    `${props.bwidth}px ${props.bheight}px` || `200px`};
  background-position-x: ${(props) => `${props.bpx}%` || "0"};
  background-position-y: ${(props) => `${props.bpy}%` || "0"};
`;
```
props로 position-x, position-y값을 받아왔고 각 퍼즐마다 적용해줬다. 

```
<PuzzleDiv
    key={`puzzle${cindex * frameValues.row + rindex}`}
    draggable="true"
    onDragStart={dragStart}
    onDragEnd={dragEnd}
    width={imgInfo.width / frameValues.column}
    height={imgInfo.height / frameValues.row}
    src={imgInfo.src}
    bwidth={imgInfo.width}
    bheight={imgInfo.height}
    bpx={
    (randomIdx[
        rindex * frameValues.column + cindex
    ][0] /
        (frameValues.column - 1)) *
    100
    }
    bpy={
    (randomIdx[
        rindex * frameValues.column + cindex
    ][1] /
        (frameValues.row - 1)) *
    100
    }
></PuzzleDiv>
```
bpx, bpy 부분이 아까 위에서 적었던 식을 적용한 부분이다.
