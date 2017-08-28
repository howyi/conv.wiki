Schema parser using [howyi/evi](https://github.com/howyi/evi/wiki/Functions) with all options. (eval, $ref, $ext)

## table
schema filename = table name  
_ex) tbl_user.yml = tbl_user_

require keys
* comment
* column

optional keys
* primary_key
* index

## column
require keys
* type  
  MySQL types
* comment

optional keys
* default
* attribute  
  usable: `auto_increment, unsigned, nullable`

## index
require keys
* is_unique (bool)
* column  
  column string array  

## example
```yaml
comment: 'User management table'
column:
# columnはキーでカラム名を設定する
  user_id:
    type: int(11)
    comment: 'User ID'
  age:
    type: tinyint(3)
    comment: 'User age'
    attribute: [nullable, unsigned]
# attributeに指定できる属性は [auto_increment, unsigned, nullable] の三種類
primary_key:
  - user_id
# PKは配列になっており、複数指定することで複合PKとなる
index:
# indexはキーでindex名を設定する
  id_age:
    is_unique: true
    column: [user_id, age]
# columnを複数指定することで複合INDEXとなる
```
