生成器也是一种迭代器，但每一次调用时只迭代一次，因为迭代器并没有将所有的值都放到内存中，而是在运行时生成值。通过遍历来使用它们，可以使用for循环，或者传递给任意可以迭代的函数或结构。
大多数时候迭代器是以函数的形式实现的，生成器并不会返回一个值，二是使用yield（生出）一个值，如下面的例子：
```
def generator_function():
    for i in range(10):
        yield i
for item in generator_function():
    print(item)
# output:    
0
1
2
3
4
5
6
7
8
9

```