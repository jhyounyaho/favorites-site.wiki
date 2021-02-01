# Vuex
https://vuex.vuejs.org/kr/        
- Vuex는 Vue.js 애플리케이션에 대한 상태 관리 패턴 + 라이브러리     
- 어플리케이션 : 저장소 = 1 : 1     
- 무수히 많은 컴포넌트의 데이터를 관리하기 위한 상태 관리 패턴이자 라이브러리 React의 Flux 패턴에서 기인함.
![vuex](https://user-images.githubusercontent.com/42309919/106402866-09977380-646f-11eb-8f02-bdb718d5fa39.png)

## Vuex로 해결할 수 있는 문제
- MVC 패턴에서 발생하는 구조적 오류
- 컴포넌트 간 데이터 전달 명시
- 여러 개의 컴포넌트에서 같은 데이터를 업데이트 할 때 동기화 문제
          
## Vuex 기술 요소
- state: 여러 컴포넌트에 공유되는 데이터 data       
- getters: 연산된 state 값을 접근하는 속성 computed     
- mutations: state 값을 변경하는 이벤트 로직 / 메서드 methods        
- actions: 비동기 처리 로직을 선언하는 메서드 async methods         
                             
## Vuex 설치 
npm install vuex --save                       

## store/index.js 
store 모듈화 
```
import Vue from 'vue'
import Vuex from 'vuex'
import state from './state.js'
import getters from './getters.js'
import mutations from './mutations.js'
import actions from './actions.js'

Vue.use(Vuex)

const store = new Vuex.Store({
  state,
  getters,
  mutations,
  actions,     
})

const { token } = localStorage
store.commit('LOGIN', token)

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
- 여러 컴포넌트에 공유되는 데이터 data
#### store/state.js
```
const state = {
  token: null,
  isAddBoard: false,
  boards: [],
}

export default state;
```
#### 1. Vuex 상태를 Vue 컴포넌트에서 접근
```
  computed: {
    count () {
      return store.state.count
    }
  }
```
#### 2. mapState 헬퍼 접근     
store/state.js 에 저장된 state 사용
```
<script>
import {mapState} from 'vuex
export default {
  computed: {
    ...mapState({
      isAddBoard: 'isAddBoard',  
      boards: 'boards'
    })
  }
}
</script>
```

## Getters
- 연산된 state 값을 접근하는 속성 computed

#### store/getters.js
```
const getters = {
  isAuth(state) {
    return !!state.token
  },
}

export default getters
```
#### 속성 유형 접근 
```
this.$store.getters.isAuth
```
#### mapGetters 헬퍼 접근 
```
<script>
import {mapGetters} from 'vuex'
export default {
  computed: {
    ...mapGetters([
      'isAuth'
    ]),
  },
}
</script>
```

## 변이(Mutaion)
- state 값을 변경하는 이벤트 로직 / 메서드 methods
- 변이는 무조건 **동기적**이어야 한다.
- 실제로 상태를 변경하는 **유일한 방법**
- 첫번째 인자값 상태(state)
- 두번째 인자값 전달값 (2개 이상일 경우 {a: 'a', b: 'b'} 형태) 

#### store/mutations.js
```
import { setAuthInHeader } from '../api'

const mutations = {
  LOGIN (state, token) {
    if (!token) return 
    state.token = token
    localStorage.setItem('token', token)
    setAuthInHeader(token)
  },
  LOGOUT (state) {
    state.token = null
    delete localStorage.token
    setAuthInHeader(null)
  },
  SET_IS_ADD_BOARD (state, toggle) {
    state.isAddBoard = toggle
  },
  SET_BOARDS (state, boards) {
    state.boards = boards
  }
}

export default mutations
```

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
- 비동기 처리 로직을 선언하는 메서드 async methods
- 변이(Mutaion)와 유사하다. 
- **비동기적인 코드** 작성 할 수 있다. 
- ```store.dispatch```가 Promise를 반환한다.
 
#### store/actions.js
```
import * as api from '../api'

const actions = {
  LOGIN ({commit}, {email, password}) {
    return api.auth.login(email, password)
      .then(({accessToken}) => commit('LOGIN', accessToken))
  },
  ADD_BOARD (_, {title}) {
    return api.board.create(title)
  },
  FETCH_BOARDS ({commit}) {
    return api.board.fetch().then(data => {
      commit('SET_BOARDS', data.list)
    })
  }
}

export default actions;
```

#### 1. this.$store.dispatch 사용 
컴포넌트에서 액션을 디스패치 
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
컴포넌트 메소드를 store.dispatch 호출에 매핑 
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