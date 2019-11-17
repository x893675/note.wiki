## find

```shell
# 找出修改日期比makefile的修改日期更近的全部c文件
find . -name '*.c' -newer Makefile -print

# 上周哪些c文件没有改动过
find . -ame '*.c' -mtime+7 -print
```
