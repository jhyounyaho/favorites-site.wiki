# Vuex
https://vuex.vuejs.org/kr/                  

## Vuex 설치 
npm install vuex --save                       

## Store/index.js 
```
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

const store = new Vuex.Store({
  state: {
    isAddBoard: false
  },
  mutations: {
    SET_IS_ADD_BOARD(state, toggle) {
      state.isAddBoard = toggle
    }
  } 
})

export default store
```

## 상태(State)

## 변이(Mutaion)
#### 1. Mutations 사용 
```
<template>
  <a class="new-board-btn" href="" @click.prevent="addBoard">use helper</a>
</template>
<script>
  methods: {
    addBoard() {
      this.$store.commit('이름', 값)
      this.$store.commit('이름', {a: 1, b: 2})
    }
</script>
``` 
#### 2. mapMutations 사용 
```
<template>
  <a class="new-board-btn" href="" @click.prevent="SET_IS_ADD_BOARD(true)">use helper</a>
</template>
<script>
  methods: {
    ...mapMutations([
      'SET_IS_ADD_BOARD',
    ]),
    addBoard() {
      this.SET_IS_ADD_BOARD(false)
      this.$emit('submit', this.input)
    }
  }
</script>
```

## 액션(Action)