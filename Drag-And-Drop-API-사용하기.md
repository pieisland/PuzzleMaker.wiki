유튜브(https://www.youtube.com/watch?v=C22hQKE_32c) 랑    
https://chill-bi.com/posts/react-drag-and-drop-list-2 이 사이트를 참고했다.

# 놓을 아이템에는..
## draggable
값을 true로 해준다.

## onDragStart
drag가 시작될 때 호출되는 함수이다.    
e.target에 해당 오브젝트가 들어있다.   
드래그를 할 때 원래 있던 오브젝트가 안 보이게 하기 위해 hidden class를 추가했다다.
```
  const dragStart = (e) => {
    //this.className += ' hold';
    console.log(e.target);
    setDraggingPuzzle(e.target);

    setTimeout(() => e.target.classList.add("hidden"), 0);
  };
```

## onDragEnd
drag가 끝났을 때 호출되는 함수이다.   
e.target에 hidden class를 줬던 것을 제거하자.
```
  const dragEnd = (e) => {
    e.target.classList.remove("hidden");
  };
```

# 놓을 위치가 되는 곳에는..
## onDragOver
draggable object가 들어왔을 때 호출되는 함수이다.   
e.preventDefault()를 해준다. 이유는..?   
hover가 됐다는 것을 보이도록 backgroundColor를 변경해봤다.
```
  const dragOver = (e) => {
    e.preventDefault();
    e.target.style.backgroundColor = "blue";
  };
```

## onDragLeave
draggable object가 나갔을 때 호출되는 함수이다.   
마찬가지로 preventDefault를 한다.
색상을 원래대로 돌려놓는다.
```
  const dragLeave = (e) => {
    e.preventDefault();
    e.target.style.backgroundColor = "beige";
  };
```

## onDrop
draggable object가 해당 위치에 drop됐을 때 호출되는 함수이다.   
append로 draggable object를 붙여준다.
```
  const drop = (e) => {
    e.target.style.backgroundColor = "beige";
    e.target.append(draggingPuzzle);
  };
```