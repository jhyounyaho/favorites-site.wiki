# 디렉티브
```v-``` 접두가사 있는 특수 속성  

## 전달인자
클론으로 표시되는 디렉티브 

### v-bind
v-bind 디렉티브는 반응적으로 HTML 속성을 갱신
```
<!-- 전체 문법 -->
<a v-bind:href="url"> ... </a>

<!-- 약어 -->
<a :href="url"> ... </a>

<!-- shorthand with dynamic argument (2.6.0+) -->
<a :[key]="url"> ... </a>
```

### v-on
v-on 디렉티브는 DOM 이벤트를 수신
```
<!-- 전체 문법 -->
<a v-on:click="doSomething"> ... </a>

<!-- 약어 -->
<a @click="doSomething"> ... </a>

<!-- shorthand with dynamic argument (2.6.0+) -->
<a @[event]="doSomething"> ... </a>
```

## 동적 전달인자
**공부해야함** 

## 수식어  
점으로 표시되는 특수 접미사로, 디렉티브를 특별한 방법으로 바인딩 해야 함을 나타낸다.
```
<form v-on:submit.prevent="onSubmit"> ... </form>
```