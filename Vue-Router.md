# 설치
### NPM
```npm install vue-router```

### src/main.js
```
import Vue from 'vue';
import App from './App.vue';
import { router } from './routes/index.js';

new Vue({
  render: h => h(App),
  router,
}).$mount('#app')
```

### 매칭 우선순위
동일한 url이 여러 라우트와 일치하는 경우, 경로가 **더 먼저 정의** 될수록 우선 순위가 높아진다. 

## 페이지 이동 
```this.$router.go(-1)```            
```this.$router.push(`/b/${id}`)```              

```$router.query```
```$router.hash```
```this.bid = this.$route.params.bid```      

