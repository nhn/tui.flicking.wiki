### 컴포넌트 필요 파일들을 로드
```html
...
<script type="text/javascript" src="code-snippet.js"></script>
<script type="text/javascript" src="component-effect-slide.js"></script>
<script type="text/javascript" src="component-gesture-flick.js"></script>
<script type="text/javascript" src="component-m-flicking.js"></script>
...
```

플리킹 컴포넌트는 필요 파일들이 총 3가지가 있다.<br>
먼저 움직임 효과를 담당하는 이펙트 슬라이드 컴포넌트(component-effect-slide)와,<br>
사용자의 움직임 좌표를 받아 플리킹이 된건지 확인할 수 있는 제스처 플릭 컴퍼넌트(component-gesture-flick)가 있다.
모든 파일들을 순차적으로 로드 한 뒤, 플리킹 생성 코드를 작성한다.

### 서비스페이지에서 플리킹 컴포넌트 생성 코드를 작성

아래와 같은 옵션값이 적용 가능하다.

   * element : 루트 엘리먼트 
   * wrapper : 플리킹 패널들을 감싸서 실제로 움직이는 래퍼 앨리먼트
   * flow : 플리킹 방향
   * isMagnetic : 플리킹이 완료 되었으릿, 좌석효과 사용여부
   * isCircular : 순환 플리킹 여부
   * isFixedHTML : html이 픽스되어 있는지 여부
   * itemClass : 각 패널에 부여되는 class
   * data : isFixedHTML 이 아닐경우 초기에 들어가는 html데이터
   * flickRange : 플리킹으로 판단하는 영역의 너비
   * effect : 슬라이드 효과
   * duration : 슬라이드 효과 지속시간

```html
<div id="flick" class="flick">
    <div id="flick-wrap1" class="panelwrap">
    </div>
</div>
```

기본적으로 플리킹이 되기 위해선 html의 css효과를 사용해야한다.<br>
css는 최상위 부모요소에 overflow:hidden이 필수적으로 상용되며, 그 아래 요소인 wrapper에는 position:absolute가 기본적으로 사용된다.<br>
이는 슬라이딩 될때, 마스크효과를 나타내기 위해 필수적으로 부여되야 하는 css 속성들이다.

```javascript
// 생성
    var flick = new tui.component.m.Flicking({
        element: document.getElementById('flick'), // element(mask element)
        wrapper: document.getElementById('flick-wrap1'), // warpper
        flow: 'horizontal', // direction ('horizontal|vertical)
        isMagnetic: true, // use magnetic
        isCircular: true, // circular
        isFixedHTML: false, // fixed HTML
        itemClass: 'item', // item(panel) class
        data: '<strong style="color:white;display:block;text-align:center;margin-top:100px">item</strong>', // item innerHTML
        flickRange: 100, // flickRange(Criteria to cognize)
        effect: 'linear', // effect(default linear)
        duration: 300 // animation duration
    });

```

위와같은 선언으로 플리킹을 하나 만들어 낼 수 있다.

### 동적 사용

플리킹을 할때마다 데이터를 변경하여 사용할 수 있다.

```javascript
    var leftcount = 0,
        rightcount = 0;
    function getData(str) {
        var count = (str === 'left') ? leftcount++ : rightcount++;
        return '<strong style="color:white;display:block;text-align:center;margin-top:100px">item' + str + count + '</strong>';
    }
    flick.on('beforeMove', function() {
        var left = getData('left');
        var right = getData('right');
        flick.setPrev(left);
        flick.setNext(right);
        document.getElementById('move').innerHTML = 'beforeMove';
    });
    flick.on('afterFlick', function(data) {
        if (data.way === 'forward') {
            leftcount -= 1;
        } else if (data.way === 'back') {
            rightcount -= 1;
        }
        console.log(leftcount, rightcount)
        document.getElementById('move').innerHTML = 'after Flicking';
    });
    flick.on('returnFlick', function(data) {
        leftcount -= 1;
        rightcount -= 1;
    });
```

위와같이 사용하면, 플리킹을 할때마다 다른데이터를 볼 수 있으며, getData부분을 변경한 응용이 가능하다.

### 적용시 주의사항
* 플리킹 컴포넌트는 단독으로 사용되는 것이 아니며, 두개의 컴포넌트를 포함하고 있다.
