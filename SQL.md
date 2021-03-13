# SQL 사용법

---

## 목차

[SELECT](#select)

[INSERT](#insert)

[UPDATE](#update)

[DELETE](#delete)

[Transaction](#transaction)

[Dump Query](#dump-query)

---

## SELECT

### Select First Row

조회된 목록의 첫번째 행만 가져옵니다.

#### 조건문이 없는 경우

```php
<?php

$sql = 'SELECT 1 FROM;';
$result = DB::first($sql);
var_dump($result);

//result
array(1) {
  [1]=>
  string(1) "1"
}
```

#### 조건문이 있는 경우

```php
<?php

$sql = 'SELECT name, age FROM person WHERE name=:name; AND age=:age';
$result = DB::first($sql, ['name' => 'dave', 'age' => 31]);
var_dump($result);

//result
array(2) {
  ['name']=>
  string(4) "dave",
  ['age']=>
  int(2) "31"
}
```

### Select Rows

조회된 행들을 가져옵니다.

```php
<?php

$sql = 'SELECT name, age FROM person WHERE age=:age';
$rs  = DB::get($sql, ['age' => 1]);
var_dump($rs);

//result
array(3) {
    [0]=>
        array(2) {
        ['name']=>
        string(4) "harry",
        ['age']=>
        int(2) "31"
    }
    [1]=>
        array(2) {
        ['name']=>
        string(4) "dave",
        ['age']=>
        int(2) "26"
    }
    [3]=>
        array(2) {
        ['name']=>
        string(4) "shine",
        ['age']=>
        int(2) "30"
    }
}
```

## INSERT

### 단일 INSERT

```php
<?php

$sql = 'INSERT INTO person SET name=:name, age=:age, created_at=:created_at';

$bindParams = [];
$bindParams['name']         = 'dave';
$bindParams['age']          = 31;
$bindParams['created_at']   = strtotime('now');

DB::insert($sql, $bindParams);

$lastInsertId = DB::lastInsertId();
```

### 다중 INSERT

```php
<?php

$insertList = [];

for ($i = 30; $i < 40; $i++) {
    $insertList[] = [
        'name'       => 'noName,
        'age'        => $i,
        'created_at' => strtotime('now'),
    ];
}

$tableName = 'person';
DB::multiInsert($tableName, $insertList);
```

### Last Insert Id

마지막으로 INSERT된 row의 PK를 가져옵니다.

```php
<?php

$lastInsertId = DB::lastInsertId();
```

## UPDATE

### UPDATE Query

```php
<?php

$updateSql   = 'UPDATE person SET age=:age WHERE name=:name';
$updateParam = ['age' => 19, 'name' => 'dave'];

$rs = DB::update($updateSql, $updateParam);

if ( ! $rs || DB::resultCount() != 1) {
    // 업데이트 실패!
}
```

### Updated Count

업데이트문의 영향을 받은 row 수를 구합니다.

```php
<?php

$cnt = DB::resultCount();
```

## DELETE

```php
<?php

$updateSql   = 'DELETE FROM person WHERE name=:name';
$updateParam = ['name' => 'dave'];

$rs = DB::delete($updateSql, $updateParam);

if ($rs) {
    // 삭제성공!
}
```

## Transaction

```php
<?php

try {
    DB::beginTransaction();

    // ...query

    DB::commit();
} catch (Exception $e) {
    DB::rollback();
}

```

## Dump Query

```php
<?php

// ... excute query

// 쿼리 실행 후 아래 코드를 실행하면 결과가 text로 출력됨
DB::debugQuery();


```