## Install
`composer require howyi/conv --dev`

## Pages
* [[Configuration|Config]]
* [[Schema details|Schema]]

#### Create schema file (YAML or JSON)
convdb/tbl_user.yml
```yaml
comment: 'User management table'
column:
  user_id:
    type: int(11)
    comment: 'User ID'
  age:
    type: tinyint(3)
    comment: 'User age'
    attribute: [nullable, unsigned]
primary_key:
  - user_id
index:
  id_age:
    is_unique: true
    column: [user_id, age]
```

#### Generate migration from Schema

```php
$dbname = 'convdb';
$pdo = new \PDO("mysql:host=localhost;dbname=$dbname;charset=utf8;", 'root', '');

$expectedStructure = Conv\DatabaseStructureFactory::fromDir('convdb');
$actualStructure = Conv\DatabaseStructureFactory::fromPDO($pdo, 'convdb');

$alter = Conv\MigrationGenerator::generate(
    $actualStructure,
    $expectStructure,
    $operator
);
```
#### Direct migrate
```php
foreach ($alter->getMigrationList() as $migration) {
    $pdo->exec($migration->getUp());
}
```