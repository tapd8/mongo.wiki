## Introduction to tapdb's fulltext search
tapdb's chinese fulltext search module is based on MMseg Algorithm.
And thanks to https://github.com/jdeng/mmseg, this project(licensed under MIT) implements the core algorithm.

## How to use it
The mmseg tokenize algorithm is dictionary based. So it is necessary to provide the dictionary files.
in mongod.conf, you can configure it like this:
```
fts:
    dictDir: {path}
```
{path} is suggested a absolute path, because mongod always runs in the root dir.
then, put the dictionary files into {path}. You can find these files in tapdb's root dir.
They are named **words.dic** and **chars.dic**

## How to create a chinese fts index
follow these steps
```

```