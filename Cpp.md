# Effective Modern C++, Scott Meyers

## Item 7: Distinguish between () and {} when creating objects

```
Widget w1; //call default ctor
Widget w2 = w1; //call copy ctor
w1 = w2; //call copy operator=
```

To address the confusion of multiple initialization syntaxes, as well as the fact that they don't cover all initialization scenarios, C++11 introduces uniform initialization or braced initialization.

```
std::vector<int> v{1, 2, 3, 4};

class Widget {
    ...
private:
    int x{0};
};
```

Braced initialization prohibits implicit narrowing conversions among built-in types.
```
double x, y, z;
int sum1{x + y+ z}; //error
```

Be careful, a std::initializer_list overload doesn't just compete with other overloads, it overshadows them:
```
class Widget {
public:
    Widget(int i, bool b);
    Widget(std::initilizer_list<long double> il);
};

Widget w1(10, true); //calls first ctor
Widget w2{10, true}; //calls second ctor
Widget w3{}; //calls default ctor
Widget w4{{}}; //calls second ctor
```

It leads to:
```
std::vector<int> v1(10, 20); //10-element std::vector, all elements have value of 20
std::vector<int> v2{10, 20}; //2-element std::vector, element values are 10 and 20
```

## Item 8: Prefer nullptr to 0 and NULL

## Item 9: Prefer alias declarations to typedefs

Alias declarations may be templatized (in which case they're called alias templates), while `typedef`s cannot.

```
template<typename T>
using MyAllocList = std::list<T, MyAlloc<T>>;
MyAllocList<Widget> lw;

template<typename T>
class Widget {
private:
    MyAllocList<T> list;
};
```

```
template<typename T>
struct MyAllocList {
    typedef std::list<T, MyAlloc<T>> type;
};
MyAllocList<Widget>::type lw;

template<typename T>
class Widget {
private:
    typename MyAllocList<T>::type list;
};
```
The name of dependent types must be preceded by `typename`.
