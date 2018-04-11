```javascript
// file src/vueid_db.js

import Vueid from 'vueid'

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
var vd = new Vueid({
  database: 'app',
  version: 1,
  schemas: { 
    'users': '++id, username, email'
  }
})

// get all users
this.$vd.users.toArray(then() => {})
// consult querys on dexie.js doc
```