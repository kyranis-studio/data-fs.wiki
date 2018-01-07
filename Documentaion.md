## install
`npm i data-fs -S`
## initiate the calss
new DataFs(file_path)

    const {DataFs} = require("./index")
    var file = new DataFs("database.db")
## insert record

file.insert(id,value)

**id** : alphanumerical unique value

**value** : number ,string ,array ,json ,object

   `file.insert(1,"hello world")`
   `file.insert(2,"hello world!!!")`
