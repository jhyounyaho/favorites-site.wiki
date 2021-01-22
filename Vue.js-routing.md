## routing 
#### Vue.js Router 공식문서 
https://router.vuejs.org/kr/

### 라우팅과 중첩라우팅 방법  
```
import Vue from 'vue'
import VueRouter from 'vue-router'
import Home from '../components/Home.vue'
import Login from '../components/Login.vue'
import Board from '../components/Board.vue'
import Card from '../components/Card.vue'
import NotFound from '../components/NotFound.vue'

// Vue에서 VueRouter 사용한다고 선언 
Vue.use(VueRouter)

const router = new VueRouter({
  mode: 'history',
  routes: [
    { path: '/', component: Home }, // root 
    { path: '/login', component: Login },
    { path: '/b/:bid', component: Board, 
       // 중첩 라우팅
       children: [
          { path: 'c/:cid', component: Card },  
       ]
    },
    { path: '*', component: NotFound } // else 
  ]
})

export default router
```
#### 중첩된 라우트 
https://router.vuejs.org/kr/guide/essentials/nested-routes.html