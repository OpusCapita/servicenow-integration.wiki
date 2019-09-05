## Functions

<dl>
<dt><a href="#init">init(app, db, config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Initializes all routes for RESTful access.</p>
</dd>
<dt><a href="#groupBy">groupBy(list, keyGetter)</a> ⇒ <code>Map</code></dt>
<dd><p>Simple function to group listitems by the result of the keyGetter-method</p>
</dd>
<dt><a href="#up">up(data, config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Applies migrations for databse tables and data.
If all migrations were successul, this method will never be executed again.
To identify which migrations have successfully been processed, a migration&#39;s filename is used.</p>
</dd>
<dt><a href="#down">down(data, config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Reverts all migrations for databse tables and data.
If the migration process throws an error, this method is called in order to revert all changes made by the up() method.</p>
</dd>
<dt><a href="#up">up(data, config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Inserts test data into existing database structures.
If all migrations were successul, this method will never be executed again.
To identify which migrations have successfully been processed, a migration&#39;s filename is used.</p>
</dd>
<dt><a href="#down">down(data, config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Reverts all migrations for databse tables and data.
If the migration process throws an error, this method is called in order to revert all changes made by the up() method.</p>
</dd>
<dt><a href="#init">init(db, config)</a> ⇒ <code>Promise</code></dt>
<dd><p>Initializes all required database models using Sequelize.</p>
</dd>
</dl>

<a name="init"></a>

## init(app, db, config) ⇒ <code>Promise</code>
Initializes all routes for RESTful access.

**Kind**: global function  
**Returns**: <code>Promise</code> - [Promise](http://bluebirdjs.com/docs/api-reference.html)  
**See**: [Minimum setup](https://github.com/OpusCapitaBusinessNetwork/web-init#minimum-setup)  

| Param | Type | Description |
| --- | --- | --- |
| app | <code>object</code> | [Express](https://github.com/expressjs/express) instance. |
| db | <code>object</code> | If passed by the web server initialization, a [Sequelize](https://github.com/sequelize/sequelize) instance. |
| config | <code>object</code> | Everything from [config.routes](https://github.com/OpusCapitaBusinessNetwork/web-init) passed when running the web server initialization. |

<a name="groupBy"></a>

## groupBy(list, keyGetter) ⇒ <code>Map</code>
Simple function to group listitems by the result of the keyGetter-method

**Kind**: global function  

| Param |
| --- |
| list | 
| keyGetter | 

<a name="up"></a>

## up(data, config) ⇒ <code>Promise</code>
Applies migrations for databse tables and data.
If all migrations were successul, this method will never be executed again.
To identify which migrations have successfully been processed, a migration's filename is used.

**Kind**: global function  
**Returns**: <code>Promise</code> - [Promise](http://bluebirdjs.com/docs/api-reference.html)  
**See**: [Applying data migrations](https://github.com/OpusCapitaBusinessNetwork/db-init#applying-data-migrations)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | [Sequelize](https://github.com/sequelize/sequelize) instance. |
| config | <code>object</code> | A model property for database models and everything from [config.data](https://github.com/OpusCapitaBusinessNetwork/db-init) passed when running the db-initialization. |

<a name="down"></a>

## down(data, config) ⇒ <code>Promise</code>
Reverts all migrations for databse tables and data.
If the migration process throws an error, this method is called in order to revert all changes made by the up() method.

**Kind**: global function  
**Returns**: <code>Promise</code> - [Promise](http://bluebirdjs.com/docs/api-reference.html)  
**See**: [Applying data migrations](https://github.com/OpusCapitaBusinessNetwork/db-init#applying-data-migrations)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | [Sequelize](https://github.com/sequelize/sequelize) instance. |
| config | <code>object</code> | A model property for database models and everything from [config.data](https://github.com/OpusCapitaBusinessNetwork/db-init) passed when running the db-initialization. |

<a name="up"></a>

## up(data, config) ⇒ <code>Promise</code>
Inserts test data into existing database structures.
If all migrations were successul, this method will never be executed again.
To identify which migrations have successfully been processed, a migration's filename is used.

**Kind**: global function  
**Returns**: <code>Promise</code> - [Promise](http://bluebirdjs.com/docs/api-reference.html)  
**See**: [Applying data migrations](https://github.com/OpusCapitaBusinessNetwork/db-init#applying-data-migrations)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | [Sequelize](https://github.com/sequelize/sequelize) instance. |
| config | <code>object</code> | A model property for database models and everything from [config.data](https://github.com/OpusCapitaBusinessNetwork/db-init) passed when running the db-initialization. |

<a name="down"></a>

## down(data, config) ⇒ <code>Promise</code>
Reverts all migrations for databse tables and data.
If the migration process throws an error, this method is called in order to revert all changes made by the up() method.

**Kind**: global function  
**Returns**: <code>Promise</code> - [Promise](http://bluebirdjs.com/docs/api-reference.html)  
**See**: [Applying data migrations](https://github.com/OpusCapitaBusinessNetwork/db-init#applying-data-migrations)  

| Param | Type | Description |
| --- | --- | --- |
| data | <code>object</code> | [Sequelize](https://github.com/sequelize/sequelize) instance. |
| config | <code>object</code> | A model property for database models and everything from [config.data](https://github.com/OpusCapitaBusinessNetwork/db-init) passed when running the db-initialization. |

<a name="init"></a>

## init(db, config) ⇒ <code>Promise</code>
Initializes all required database models using Sequelize.

**Kind**: global function  
**Returns**: <code>Promise</code> - [Promise](http://bluebirdjs.com/docs/api-reference.html)  
**See**: [Creating database models](https://github.com/OpusCapitaBusinessNetwork/db-init#creating-database-models)  

| Param | Type | Description |
| --- | --- | --- |
| db | <code>object</code> | [Sequelize](https://github.com/sequelize/sequelize) instance. |
| config | <code>object</code> | Everything from [config.data](https://github.com/OpusCapitaBusinessNetwork/db-init) passed when running the db-initialization. |

