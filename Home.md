Welcome to the geotabuladb wiki!

GeoTabulaDB is a library to get geojson files from queries to different geodatabases. Currently, geotabuladb supports mysql. A postgres connection is being developed. The resulting geojson can have only the geometry, all properties or a subset of properties from the database. 

**Usage**  
To use it, please clone the github repository and install dependencies.  
[mysql](https://www.npmjs.com/package/mysql)  
[pg](https://www.npmjs.com/package/pg)  
[terraformer-wkt-parser](https://www.npmjs.com/package/terraformer-wkt-parser)  
```
$ npm install mysql
$ npm install pg
$ npm install terraformer-wkt-parser
```

**Example**
```
var geo = require('geotabuladb');
geo.setCredentials({
    type: 'mysql',
    host: 'localhost',
    user: 'USER',
    password: 'PASSWORD',
    database: 'DATABASE_NAME'
});
geo.connectToDb();
geo.geoQuery({
	geometry : 'COLUMN_WITH_GEOMETRY',
	tableName : 'TABLE_NAME',
	properties : 'all'
        }, function(json) {
	     console.log(json);
        });
});
geo.endConnection();
```




