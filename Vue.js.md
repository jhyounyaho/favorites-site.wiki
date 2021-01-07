## Vue는 무엇인가?

MVVM 패턴의 뷰모델(ViewModel) 레이어에 해당하는 화면(View)단 라이브러리  
![vuejs_mvvm](https://user-images.githubusercontent.com/42309919/103294353-13bfef80-4a35-11eb-9fec-3b69c99c8af8.PNG)

### 같은 컴포넌트 레벨 간의 통신 방법

![vuejs_samelevel](https://user-images.githubusercontent.com/42309919/103330948-14916980-4aa7-11eb-9a71-568b1c85df78.PNG)

### 컴포넌트 통신

단방향  
props: 부모 -> 자식  
event $emit: 자식 -> 부모


### 템플릿 문법 - vue 디렉티브 ( v-XXX )

https://kr.vuejs.org/v2/guide/index.html

#### v-model

양식에 대한 입력과 앱 상태(data 안에 있는 value)를 '양방향'으로 바인딩  
ex) v-model='message'

#### v-bind

엘리먼트 속성 바인딩 (data 안에 있는 value)  
ex) v-bind:title='message', :title='message // 약어

#### v-on

Vue 인스턴스에서 메소드를(methods 안에 있는 함수) 호출하는 이벤트 리스너 추가  
사용자가 앱과 상호 작용할 수 있게 하기 위해 사용  
ex) v-on:click='reserveMessage', @click='reverseMessage // 약어
v-on:submit.prevent Vanilla.js 에서 e.preventDefault(); 와 같은 역할

#### v-if, v-else

Vue 엘리먼트가 Vue에 삽입/업데이트/제거될 때 자동으로 트렌지션 효과 적용 (data 안에 있는 value)  
조건 미충종식 dom에서 제거

#### v-show

조건 미충족시 display:none (data 안에 있는 value)

#### v-for

배열의 데이터를 바인딩 (data 안에 있는 value - array)  
ex) v-for='todo in todos'

### computed와 watch

https://kr.vuejs.org/v2/guide/computed.html  
직관성과 유지보수를 위해 템플릿 내에는 최대한 심플하게 표현할 것  
복잡한 로직이라면 반드시 computed or watch 사용

#### 공통점

- data를 변경 할 수 있다.

#### 차이점

computed

- 종속 대상을 따라 저장(캐싱)된다. 종속된 대상이 '변경'될 때만 함수를 실행한다.
- 대부분의 경우 computed 속성이 더 적합

methods

- 렌더링을 다시 할 때마다 '항상' 함수를 실행한다.
- 비동기식 또는 시간이 많이 소요되는 조작을 수행하려는 경우에 가장 유용

### vue-cli 설치

https://cli.vuejs.org/

[Vue CLI 2.X]
vue init '프로젝트 템플릿 유형' '프로젝트 폴더 위치'
vue init webpack-simple '프로젝트 폴더 위치'
ex)
vue.cmd init webpack-simple vue-news       

[Vue CLI 3.X]
vue create '프로젝트 폴더 위치'

npm install -g @vue/cli
=> @vue/cli@4.5.9 설치

vue.cmd create vue-cli
or
vue create vue-cli
=> version 4 이상일 경우 create 로 설치
Vue CLI v4.5.9
? Please pick a preset: Default ([Vue 2] babel, eslint)
? Pick the package manager to use when installing dependencies: NPM         

ex) vue.cmd create vue-cli3       
npm i -g @vue/cli                           

### CLI 2.x vs CLI 3.x
- 명령어           
2.x: vue init '프로젝트 템플릿 이름' '파일위치'           
3.x: vue create or vue.cmd create '프로젝트 이름'           
           
- 웹팩 설정 파일 (webpack.config.js)            
2.x: 노출 O           
3.x: 노출 x           
           
- 프로젝트 구성           
2.x: 깃헙의 템플릿 다운로드                
npm install 로 node_modules 다운 받아야한다.                 
3.x: 플러그인 기반으로 기능 추가                        
           
- ES6 이해도           
2.x: 필요 x           
3.x: 필요 o            
                      
## Vue.js 알아두면 좋은 기능들 
### Modal 
https://vuejs.org/v2/examples/modal.html
![vuejs_modal](https://user-images.githubusercontent.com/42309919/103492753-59831a80-4e70-11eb-8049-c725ea976da3.PNG)

### Transition 
https://vuejs.org/v2/guide/transitions.html#Transition-Classes
![vuejs_transition](https://user-images.githubusercontent.com/42309919/103492752-5851ed80-4e70-11eb-8e3a-0fe1dc729cf5.PNG)

### HTTP 통신 라이브러리 (axios)
axios  
.http method(url, data)  
.then((res) => { 성공시 로직 })  
.catch((err) => { 실패시 로직 })

## VueX 
무수히 많은 컴포넌트의 데이터를 관리하기 위한 상태 관리 패턴이자 라이브러리           
React의 Flux 패턴에서 기인함.     

### Vuex로 해결할 수 있는 문제        
1. MVC 패턴에서 발생하는 구조적 오류         
2. 컴포넌트 간 데이터 전달 명시              
3. 여러 개의 컴포넌트에서 같은 데이터를 업데이트 할 때 동기화 문제         

### Vuex 기술 요소 
state: 여러 컴포넌트에 공유되는 데이터 data          
getters: 연산된 state 값을 접근하는 속성 computed         
mutations: state 값을 변경하는 이벤트 로직 / 메서드 methods           
actions: 비동기 처리 로직을 선언하는 메서드 async methods               

### Vuex flux 
![vuejs_flux](https://user-images.githubusercontent.com/42309919/103531260-5158c880-4ecc-11eb-8ba4-a2b69e0e4107.PNG)
![vuejs_MVC_Flux](https://user-images.githubusercontent.com/42309919/103531263-53228c00-4ecc-11eb-9cd9-58d4815b9bdd.PNG)
![vuejs_MVC_weakness](https://user-images.githubusercontent.com/42309919/103531264-53228c00-4ecc-11eb-89e8-71bdb55b2654.PNG)
![vuejs_flux_oneway](https://user-images.githubusercontent.com/42309919/103531266-53bb2280-4ecc-11eb-818b-00a0195ae596.PNG)
![vuwjs_Vuex](https://user-images.githubusercontent.com/42309919/103531267-53bb2280-4ecc-11eb-86b9-b6753b6183c1.PNG)
![vuwjs_Vuex2](https://user-images.githubusercontent.com/42309919/103531269-5453b900-4ecc-11eb-8ef5-f22d4780aba1.PNG)
               
### Vuex - state data 와 같은 역할 
![vuejs_state](https://user-images.githubusercontent.com/42309919/103719971-9f291a00-500d-11eb-8774-02c84509b27b.PNG)
                
### Vuex - getters computed 와 같은 역할 
![vuejs_getters](https://user-images.githubusercontent.com/42309919/103719974-9fc1b080-500d-11eb-8e86-ba885a862cab.PNG)
                
### Vuex - mutations methods 와 같은 역할
![vuwjs_mutations](https://user-images.githubusercontent.com/42309919/103719978-a2240a80-500d-11eb-95dc-ee17ea228127.PNG)
![vuwjs_mutations_commit](https://user-images.githubusercontent.com/42309919/103719980-a2240a80-500d-11eb-83aa-4b6897b14adc.PNG)
![vuwjs_mutations2](https://user-images.githubusercontent.com/42309919/103719986-a3edce00-500d-11eb-94a0-6e02bf2bc1c5.PNG)
                    
### Vuex - actions 비동기 코드는 여기에! 
![vuejs_vuex_actions1](https://user-images.githubusercontent.com/42309919/103719982-a3553780-500d-11eb-8f70-8ddc741d39e7.PNG)
![vuejs_vuex_actions2](https://user-images.githubusercontent.com/42309919/103719981-a2bca100-500d-11eb-9e1d-aef3d42c629b.PNG)
![vuejs_vuex_actions3](https://user-images.githubusercontent.com/42309919/103719984-a3edce00-500d-11eb-995e-c0d80db2a3d9.PNG)

## Helper
각 속성들을 더 쉽게 사용하는 방법              
Store에 있는 아래 4가지 속성들을 간편하게 코딩하는 방법             
state -> mapState              
getters -> mapGetters               
mutations -> mapMutations              
actions -> mapActions

#### helper              
![vuejs_helper](https://user-images.githubusercontent.com/42309919/103765513-a299c100-5060-11eb-9167-e09e1e27a846.PNG)

#### helper - mapState
![vuejs_helper_mapState](https://user-images.githubusercontent.com/42309919/103765505-9f063a00-5060-11eb-9e6a-b52b3a2a035c.PNG)

#### helper - mapGetters
![vuejs_helper_mapGetters](https://user-images.githubusercontent.com/42309919/103765508-a0cffd80-5060-11eb-9d56-fe144245b5b7.PNG)

#### helper - mapMutations  
![vuejs_helper_mapMutations](https://user-images.githubusercontent.com/42309919/103765510-a1689400-5060-11eb-9e06-4e0237053a5d.PNG)

#### helper - mapActions   
![vuejs_helper_mapActions](https://user-images.githubusercontent.com/42309919/103765512-a2012a80-5060-11eb-89b9-fc4658171c4b.PNG)

#### helper - module 
![vuejs_module1](https://user-images.githubusercontent.com/42309919/103765514-a3325780-5060-11eb-94b2-67eb944d2b80.PNG)
![vuejs_module2](https://user-images.githubusercontent.com/42309919/103765517-a3325780-5060-11eb-9265-5db1837c7833.PNG)
![vuejs_module3](https://user-images.githubusercontent.com/42309919/103765519-a3caee00-5060-11eb-8642-00554cd9ece3.PNG)

