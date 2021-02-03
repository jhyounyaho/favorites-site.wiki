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




![routing_b1](https://user-images.githubusercontent.com/42309919/106820491-c2072680-66be-11eb-896b-0223761af067.PNG)
![routing_b2](https://user-images.githubusercontent.com/42309919/106820492-c29fbd00-66be-11eb-8a7f-3ab2914400ae.PNG)
![routing_b2c3](https://user-images.githubusercontent.com/42309919/106820493-c3385380-66be-11eb-8dc5-c6314ec510c4.PNG)
![routing_b2c1](https://user-images.githubusercontent.com/42309919/106820495-c3385380-66be-11eb-956d-f82e7df919bc.PNG)
![routing_b2c5](https://user-images.githubusercontent.com/42309919/106820497-c3d0ea00-66be-11eb-91c8-a86e6fe29d47.PNG)
