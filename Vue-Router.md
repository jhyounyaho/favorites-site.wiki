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

## 페이지 이동 
```this.$router.go(-1)```
```this.$router.push(`/b/${id}`)```


```this.bid = this.$route.params.bid```