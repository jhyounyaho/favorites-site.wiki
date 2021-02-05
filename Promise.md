## Promise 
프로미스는 자바스크립트 비동기 처리에 사용되는 객체입니다. 여기서 자바스크립트의 비동기 처리란 ‘특정 코드의 실행이 완료될 때까지 기다리지 않고 다음 코드를 먼저 수행하는 자바스크립트의 특성’을 의미합니다.           
프로미스가 생성될 때 꼭 알 수 있지는 않은 값을 위한 대리자로, 비동기 연산이 종료된 이후의 결과값이나 실패 이유를 처리하기 위한 처리기를 연결할 수 있도록 합니다. 다만 최종 결과를 반환하지는 않고, 대신 프로미스를 반환해서 미래의 어떤 시점에 결과를 제공합니다.       
             

## Promise 상태
- 대기(pending): 이행하거나 거부되지 않은 초기 상태.
- 이행(fulfilled): 연산이 성공적으로 완료됨.
- 거부(rejected): 연산이 실패함.

## javascript 비동기 처리
- 콜백함수
- promise(ES6)
- Asnyc / Await(ES7)

## fetch / axios 

*** 
## 예제로 알아보자!
##### src/api/index.js 
```
import axios from "axios";

const config = {
    baseUrl : 'https://pokeapi.co/api/v2/pokemon',
}

// 포켓몬 정보 API
function fetchPokeInfo(id) {
    return axios.get(`${config.baseUrl}/${id}`)
}

export {
    fetchPokeInfo,
}
```
##### src/store/actions.js
```
import {
    fetchPokeInfo,
} from '../api/index.js'

export default {
    // 포켓몬 정보
    FETCH_POKE_INFO({ commit }, id) {
        fetchPokeInfo(id)
            .then(({ data }) => {
                commit('GET_POKE_INFO', data)
                return data;
            })
            .catch(err => console.log(err))
    },
}
```

***
## 참고
### [번역] async/await 를 사용하기 전에 promise를 이해하기
https://velog.io/@change/JavaScript-asyncawait%EC%97%90-%EB%8C%80%ED%95%B4%EC%84%9C
### 자바스크립트 Promise 쉽게 이해하기
https://joshua1988.github.io/web-development/javascript/promise-for-beginners/
### Returning data from Axios API
https://stackoverflow.com/questions/48980380/returning-data-from-axios-api