可变变量并不是一定要写成`*args` 和`**kwargs`，只有变量名称前的`*`才是必须的，如果你喜欢，可以写成`*var`和`**vars`，而写成`*args` 和`**kwargs`只是一个通俗的命名约定。

### `*args`的用法
`*args`和`**kwargs`主要用于函数定义。 你可以将不定数量的参数传递给一个函数。
可以预先并不知道, 函数使用者会传递多少个参数给你, 所以在这个场景下使用这两个关键字。 `*args`是用来发送一个**非键值对**的可变数量的参数列表给一个函数，例如：
```
def test_var_args(f_arg, *argv):
    print("first normal arg:", f_arg)
    for arg in argv:
        print("another arg through *argv:", arg)

test_var_args('yasoob', 'python', 'eggs', 'test')
```
代码输出的结果为：
```
first normal arg: yasoob
another arg through *argv: python
another arg through *argv: eggs
another arg through *argv: test
```
`**kwargs`允许你将不定长度的**键值对**, 作为参数传递给一个函数。 如果你想要在一个函数里处理带名字的参数, 你应该使用**kwargs。例如：
```
def greet_me(**kwargs):
    for key, value in kwargs.items():
        print("{0} == {1}".format(key, value))
greet_me(name="liping")
```
代码输出结果为：
```
name == liping
```
现在你可以看出我们怎样在一个函数里, 处理了一个键值对参数了。