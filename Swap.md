```
// 模板函数
template <class T>
void swap(T &a, T &b)
{
    T temp = a;
    a = b;
    b = temp;
}
```
***
以下两种方式无需额外创建临时变量，节省内存空间。
***
```
// 加减法（存在溢出风险）
void swap(int &a, int &b)
{
    a = a + b;
    b = a - b;
    a = a - b;
}
```

```
// 异或法（理想解决方案）
void swap(int &a, int &b)
{
    a = a ^ b;
    b = a ^ b;
    a = a ^ b;
}
```