# 설치
### NPM
```npm install vue-router```

*** 
# 예제로 보는 routing 
### src/main.js
```
import Vue from 'vue'
import App from './App.vue'
import router from './router'

new Vue({
  el: '#app',
  router,
  render: h => h(App)
})
```

### src/router/index.js
```
import Vue from 'vue'
import VueRouter from 'vue-router'
import Home from '../components/Home'
import Login from '../components/Login'
import Board from '../components/Board'
import Card from '../components/Card'
import NotFound from '../components/NotFound'
import store from '../store'

Vue.use(VueRouter)

// 로그인같은 인증이 확인되고 해당 페이지에 넘어가야 할 경우 beforeEnter에 인증 로직을 넣어준다. 
const requireAuth = () => (from, to, next) => {
  !!store.state.accessToken ? 
    next() :
    next(`/login?returnPath=${encodeURIComponent(from.path)}`)
}

export default new VueRouter({
  routes: [{
    path: '/', 
    component: Home, 
    beforeEnter: requireAuth() 
  }, { 
    path: '/login', 
    component: Login 
  }, { 
    path: '/board/:id', 
    component: Board, 
    beforeEnter: requireAuth(),
    // 중첩 라우팅은 children을 사용한다. 
    children: [
      { 
        // /board/:id/card/:cid 와 일치 할 때 
        // Card은 Board의 <router-view> 내에 렌더링 된다. 
        path: 'card/:cid', 
        component: Card 
      }
    ]  
  }, { 
    path: '*', 
    component: NotFound 
  }]
})
```
### src/App.vue
```
<template>
  <div id="app">
    <router-view class="container" />
  </div>
</template>
```
             
### src/components/Home.vue
```
<template>
  <div>
    <div class="home-title">Personal Boards</div>
    <div class="board-list">
      <div class="board-item" v-for="(board, i) in boardList" :key="i" :data-bgcolor="board.bgColor">
        <router-link :to="`/board/${board.id}`">
          <div class="board-item-title">{{board.title}}</div>
        </router-link>
      </div>
    </div>
  </div>
</template>
```

### src/components/Board.vue
```
<template>
  <div class="board-wrapper>
    <router-view :boardId="board.id"></router-view>
  </div>
</template>
```

### src/components/CardItem.vue
```
<template>
  <div class="card-item" :data-card-id="card.id" :data-card-pos="card.pos">
    <router-link :to="`/board/${boardId}/card/${card.id}`">
      <div>{{card.title}}</div>
      <div class="card-item-meta" v-if="card.description">&equiv;</div>
    </router-link>
    <a class="delete-card-btn" href="" @click.prevent="onClickDelete">&times;</a>
  </div>
</template>
```

### 매칭 우선순위
동일한 url이 여러 라우트와 일치하는 경우, 경로가 **더 먼저 정의** 될수록 우선 순위가 높아진다. 

## 다른 url로 이동     
#### <router-link>
```
<router-link :to="`/board/${board.id}`">
  <div class="board-item-title">{{board.title}}</div>
</router-link>
```        
#### router.push()
```
// string
this.$router.push(`/b/${id}`)
// object
this.$router.push({path: 'home'})
```              
#### router.go()                         
```
// 한 단계 앞으로 간다. history.foward() 와 같다.
this.$router.go(1)
// 한 단계 뒤로 간다. history.back() 와 같다.
this.$router.go(-1)
```                                           

```$router.query```          
```this.$route.query.returnPath```             
```$router.hash```           
```this.bid = this.$route.params.bid```                  

