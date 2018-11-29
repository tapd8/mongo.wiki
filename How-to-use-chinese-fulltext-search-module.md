## Introduction to tapdb's fulltext search
tapdb's chinese fulltext search module is based on Jieba Algorithm.
And thanks to https://github.com/yanyiwu/cppjieba, this project(licensed under MIT) implements the core algorithm.

## How to use it
Please read the official mongodb's fulltext search document, which can be found here:
https://docs.mongodb.com/manual/text-search/。 The official fts operators and aggregate-pipelines are
all supported.

The jieba tokenize algorithm is dictionary based. So it is necessary to provide the dictionary files.
in mongod.conf, you can configure it like this:
```
fts:
    dictDir: {path}
```
{path} is suggested a absolute path, because mongod always runs in the root dir.
then, put the dictionary files into {path}. You can find these files in {ROOT}/src/mongo/db/fts/jieba/dict/

## How to create a chinese fts index
follow these steps
```
use test;
db.abc.createIndex({a:"chinese"}, {default_language:"chinese"});
```
now, insert severial setences
```
test:PRIMARY> db.abc.insert({a: '你好 我好'})
WriteResult({ "nInserted" : 1 })
test:PRIMARY> db.abc.insert({a: '你好 我好'})
WriteResult({ "nInserted" : 1 })
test:PRIMARY> db.abc.insert({a: '你好 他好'})
WriteResult({ "nInserted" : 1 })
```
```
test:PRIMARY> db.abc.find({$text:{$search: '你好'}})
{ "_id" : ObjectId("5be6ca89807b07d020dd8890"), "a" : "你好 他好" }
{ "_id" : ObjectId("5be6ca5d807b07d020dd888f"), "a" : "你好 我好" }
{ "_id" : ObjectId("5be6ca5b807b07d020dd888e"), "a" : "你好 我好" }
test:PRIMARY> db.abc.find({$text:{$search: '我好'}})
{ "_id" : ObjectId("5be6ca5d807b07d020dd888f"), "a" : "你好 我好" }
{ "_id" : ObjectId("5be6ca5b807b07d020dd888e"), "a" : "你好 我好" }
test:PRIMARY> db.abc.find({$text:{$search: '你好 -我好'}})
{ "_id" : ObjectId("5be6ca89807b07d020dd8890"), "a" : "你好 他好" }

```
Mongodb's operators on fts should be fully supported.