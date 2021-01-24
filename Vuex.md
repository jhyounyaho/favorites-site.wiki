# Vuex
https://vuex.vuejs.org/kr/                  

## Vuex 설치 
npm install vuex --save                       

## store/index.js 
```
import Vue from 'vue'
import Vuex from 'vuex'
import * as api from '../api'

Vue.use(Vuex)

const store = new Vuex.Store({
  state: {
    isAddBoard: false,
    boards: [],
  },
  mutations: {
    SET_IS_ADD_BOARD (state, toggle) {
      state.isAddBoard = toggle
    },
    SET_BOARDS (state, boards) {
      state.boards = boards
    },
  },
  actions: {
    ADD_BOARD (_, {title}) {
      return api.board.create(title)
    },
    FETCH_BOARDS ({commit}) {
      return api.board.fetch().then(data => {
        commit('SET_BOARDS', data.list)
      })
    },
  }  
})

export default store
```

## api/index.js 
```
export const board = {
  fetch() {
    return request('get', '/boards')
  },
  create(title) {
    return request('post', '/boards', {title})
  }
}
```

## 상태(State)

## 변이(Mutaion)
- 변이는 무조건 동기적이어야 한다.
#### 1. this.$store.commit 사용 
```
<template>
  <a class="new-board-btn" href="" @click.prevent="addBoard">use helper</a>
</template>
<script>
export default {
  methods: {
    addBoard() {
      this.$store.commit('이름', 값)
      this.$store.commit('이름', {a: 1, b: 2})
    }
  }
}
</script>
``` 
#### 2. mapMutations 사용 
```
<template>
  <a class="new-board-btn" href="" @click.prevent="SET_IS_ADD_BOARD(true)">use helper</a>
</template>
<script>
export default {
  methods: {
    ...mapMutations([
      'SET_IS_ADD_BOARD',
    ]),
    addBoard() {
      this.SET_IS_ADD_BOARD(false)
      this.$emit('submit', this.input)
    }
  }
}
</script>
```

## 액션(Action)
- 변이(Mutaion)와 유사하다. 
- 비동기적인 코드 작성 할 수 있다. 
#### 1. this.$store.dispatch 사용 
```
<script>
export default {
  methods: {
    addBoard() {
      this.$emit('submit')
      this.$store.dispatch('ADD_BOARD', {title: this.input})
    }
  }
}
</script>
```
#### 2. mapActions 사용 
```
<script>
import {mapActions} from 'vuex
export default {
  methods: {
    ...mapActions([
      'ADD_BOARD',
    ]),
    addBoard() {
      this.ADD_BOARD({title: this.input})
    }
  }
}
</script>
```