```javascript
var vd = new Vueid({  
  database: 'database_name',  
  version: 1,  
  schemas: { //schema of database  
    'name_schema': 'fields.. exaple ++id, name, lastname' // view dexie doc  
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
  database: 'app',
  version: 1,
  schemas: { 
    'users': '++id, username, email'
  }
})

export default vd

// src/main.js

import vd from './vd'

new Vue({
  el: '#app',
  vd,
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