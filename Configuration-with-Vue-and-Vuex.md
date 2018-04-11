```javascript
var vd = new Vueid({  
  database: 'database_name',  
  version: 1,  
  schemas: { //schema of database  
    'name_schema_1': 'fields.. exaple ++id, name, lastname', // view dexie doc  
    'name_schema_2': 'fields.. exaple ++id, name, lastname'
    ...........
  },
  states: {
    'name_schema_1': {
      'state_1': 'value_init',
      'state_2': 'value_init'
      ...........
    },
    'name_schema_2': {
      'state_1': 'value_init',
      'state_2': 'value_init'
      ...........
    }
    ...........
  },
  initStates: { // init states woth custom values or query to database
    'name_schema_1': {
      'state_1': (vd) => {
        // return promise or value
      },
      'state_2': (vd) => {
        // return promise or value
      }
    },
    'name_schema_2': {
      'state_1': (vd) => {
        // return promise or value
      }
      'state_2': (vd) => {
        // return promise or value
      }
      ...........
    }
    ...........
  },
  mutations: {
    'name_schema_1': {
       mutation_name_1 (state) => {
       },
       mutation_name_2 (state, payload) => {
       }
       ...........
    },
    'name_schema_2': {
       mutation_name_1 (state) => {
       },
       mutation_name_2 (state, payload) => {
       }
       ...........
    },
    ...........
  },
  getters: {
    'name_schema_1': {
       getter_name_1 (state) => {
       },
       getter_name_2 (state) => (parameter) => {
       }
       ...........
    },
    'name_schema_2': {
       getter_name_1 (state) => {
       },
       getter_name_2 (state) => (parameter) => {
       }
       ...........
    },
    ...........
  },
  actions: {
    'name_schema_1': {
       action_name_1 (context) => {
       },
       action_name_2 ({ commit }) => { // consult vuex doc
       }
       ...........
    },
    'name_schema_2': {
       action_name_1 (context) => {
       },
       action_name_2 ({commit}) => {
       }
       ...........
    },
    ...........
  }
})
```

## example

```javascript
// file src/vueid_db.js

import Vue from 'vue'
import Vueid from 'vueid'

Vue.use(Vueid)

var vd = new Vueid({
  database: 'users',
  version: 1,
  schemas: {
    users: '++id, name, &email',
  },
  states: {
    users: {
      colection: 'mko',
      carro: '',
      loading: true
    }
  },
  initStates: {
    users: {
      colection: (vd) => {
        return vd.users.toArray()
      },
      carro: () => {
        return 10
      }
    }
  },
  mutations: {
    users: {
      updateColection: (state, vd) => {
        state.loading = true
        vd.users.toArray().then((result) => {
          state.colection = result
          state.loading = false
        })
      }
    }
  },
  getters: {
    users: {
      getColectionUsers: (state) => {
        state.loading = false
        return state.colection
      },
      isLoading: (state) => {
        return state.loading
      }
    }
  }
})

export default vd

// store.js
import Vuex from 'vuex'
import Vue from 'vue'
import vd from './vueid_db'

Vue.use(Vuex)

let store = new Vuex.Store({
  modules: {
    carro: {
      state: true,
    },
    ...vd.modules
  }
})

export default store

// src/main.js
import vd from './vueid_db'
import store ...........

new Vue({
  el: '#app',
  vd,
  store,
  router,
  render: h => h(App)
})



// use manager into app
// prototype
this.$vd
// get all users
this.$vd.users.toArray(then() => {})
// consult querys on dexie.js doc
```