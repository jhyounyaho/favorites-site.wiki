# HOC(하이 오더 컴포넌트) vs Mixin
컴포넌트 재활용 하기 

### HOC 컴포넌트 구조 
Mixin에 비해 'listView' HOC 컴포넌트가 하나 더 있다.                 
단점 : 컴포넌트 깊이가 깊어져 파악하기 힘들어 질 수 있다.                   
![vuejs_hoc1](https://user-images.githubusercontent.com/42309919/104141191-d7a76a00-53f8-11eb-8f7c-b4200b02f5e8.PNG)

### Mixin 컴포넌트 구조 
HOC에 비해 컴포넌트가 심플                  
![vuejs_mixin1](https://user-images.githubusercontent.com/42309919/104141126-7c757780-53f8-11eb-992a-7df304581971.PNG)

### HOC vs mixin 소스 비교 
#### 로직 비교                  
![vuejs_hoc_mixin1](https://user-images.githubusercontent.com/42309919/104140853-e9880d80-53f6-11eb-85f9-cb614fb2161a.PNG)

#### 컴포넌트에서 사용 방법 비교                 
HOC : ListView 에서 공통적으로 사용하고 개별 view 컴포넌트는 삭제                  
Mixin : 사용하고자하는 개별 view 컴포넌트에서 mixins: [ListMixin] 을 가져와서 바로 사용                  
![vuejs_hoc_mixin2](https://user-images.githubusercontent.com/42309919/104140854-e9880d80-53f6-11eb-9b12-a0cccbb2be69.PNG)

#### 라우터에서 사용 방법 비교 
HOC : createListView 공통 view 컴포넌트에서 구분값을 인자값으로 받아 처리                 
Mixin : 개별 컴포넌트에서 처리                  
![vuejs_hoc_mixin3](https://user-images.githubusercontent.com/42309919/104140856-ea20a400-53f6-11eb-8e63-f3d5d2a86b1c.PNG)
