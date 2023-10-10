# More Effective C++, Scott Meyers

## Basics

### Item 2: Prefer C++-style casts

For most purposes, replace `(type) expression` with static_cast<type>(expression)`
`double result = static_cast<double>(firstNumber) / secondNumber`

The other C++ casts are used for more restricted purposes.
`const_cast` is used to cast away the `cont` ness or `volatile` ness of an expression.

`dynamic_cast` is used to perform safe casts down or across an inheritance hierarchy. Failed casts are indicated by a null pointer or an exception when casting references.
`dynamic_Cast`s are restricted to helping you navigate inheritance hierarchies. They cannot be applied to types lacking virtual functions.

`reinterpret_cast` is used to perform type conversion whose result is nearly always implementation-defined. As a result, it is rarely portable. The most common use of `reinterpret_cast` is to cast between function pointer types.
```
typedef void(*FuncPtr)();
FuncPtr funcPtrArray[10];
int doSomething();
funcPtrArray[0] = &doSomething; // error, type mismatch
funcPtrArray[0] = reinterpret_cast<FuncPtr>(&doSomething);
```
Casting function pointers is not portable (C++ offers no guarantee that all function pointers are represented the same way). So you should avoid casting function pointers.

### Item 3: Never treat arrays polymorphically

```
class Base
{
public:
    Base()
    {}

    virtual void print() const // even though not mentionned in the book, virtual seems mandatory to get the crash
    {
        ...
    }

private:
    int a;
};

class Derived: public Base
{
public:
    Derived()
    {}

    void print() const override
    {
        ...
    }

private:
    int b;
    int c;
    int d;
};

void printArray(const Base array[], int numElements)
{
  for (int i = 0; i < numElements; ++i) {
    array[i].print();
  }
}

Derived derivedArray[10];
derivedArray[0] = Derived();
derivedArray[1] = Derived();

printArray(derivedArray, 10); // SIGSEGV
```

## Miscellany

### Item 33: Make non-leaf class abstract

Lizard and Chicken inherits from Animal

Let's focus an the assignment operators
```
class Animal {
public:
  Animal& operator=(const Animal& rhs);
  ...
};

class Lizard: public Animal {
public:
  Lizard& operator=(const Lizard& rhs);
  ...
};

class Chicken: public Animal {
public:
  Chicken& operator=(const Chicken& rhs);
  ...
};

Lizard liz1;
Lizard liz2;

Animal *pAnimal1 = &liz1;
Animal *pAnimal2 = &liz2;

...

*pAnimal1 = *pAnimal2; // use Animal assignment operator even though the objects involved are of type Lizard. Only the Animal part of liz1 will be modified.
```

One approach is to make the assignement operators virtual.

```
class Animal {
public:
  virtual Animal& operator=(const Animal& rhs);
  ...
};

class Lizard: public Animal {
public:
  virtual Lizard& operator=(const Animal& rhs); // return value can be customized
  ...
};

class Chicken: public Animal {
public:
  virtual Chicken& operator=(const Animal& rhs); // but have to declare identical parameter types for a virtual function
  ...
};

Lizard liz;
Chicken chick;

Animal *pAnimal1 = &liz;
Animal *pAnimal2 = &chick;

...

*pAnimal1 = *pAnimal2; // assign a chicken to a lizard!
```

```
Lizard& Lizard::operator=(const Animal& rhs)
{
  // make sure rhs is really a lizard
  const Lizard& rhs_liz = dynamic_cast<const Lizard&>(rhs);

  // proceed with a normal assignment of rhs_liz to *this;
}
```
`std::bad_cast` exception to manage, `dynamic_cast` is expensive.

```
class AbstractAnimal {
protected:
  AbstractAnimal& operator=(const AbstractAnimal& rhs);

public:
  virtual ~AbstractAnimal() = 0; // good candidate to make the class abstract if no other functions make sense to be declared pure virtual
  ...

};
class Animal: public AbstractAnimal {
public:
  Animal& operator=(const Animal& rhs);
  ...
};

class Lizard: public AbstractAnimal {
public:
  Lizard& operator=(const Lizard& rhs);
  ...
};

class Chicken: public AbstractAnimal {
public:
  Chicken& operator=(const Chicken& rhs);
  ...
};
```

Homogeneous assignments are allowed for lizards, chickens, and animals; partial assignements and heterogeneous assignments are prohibited; and derived class assignement operators may call the assignement operator in the base class.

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

## Item 10: Prefer scoped enums to unscoped enums

```
enum Color { black, white, red };
auto white = false; //error
```

These enumerator names leak into the scope containing their `enum` definition.

```
enum class Color {black, white, red };
auto white = false;
auto c = Color::white;
```

The reduction in namespace pollution offered by scoped `enum`s is a reason enough to prefer them over their unscoped siblings, but scoped `enum`s have a second compelling advantage: their enumerators are much more strongly typed.

```
enum Color { black, white, red };
Color c = red;
if (c < 14.5) // compare Color to double
```
Unscoped `enum`s implicit conversion can be useful in some cases:
```
using UserInfo =
    std::tuple<std::string,  // name
               std::string,  // email
               std::size_t>; // reputation
enum UserInfoFields { uiName, uiEmail, uiReputation };
UserInfo uInfo;
auto val = std::get<uiEmail>(uInfo);
```

Solutions for scoped `enmu`s:
```
auto val = std::get<static_cast<std::size_t>(UserInfoFields::uiEmail)> (uInfo);
```
```
template<typename E>
constexpr typename std::underlying_type<E>::type
  toUType(E enumerator) noexcept
{
  return
    static_cast<typename
                std::underlying_type<E>::type>(enumerator);
}
auto val = std::get<toUType(UserInfoFields::uiEmail)>(uInfo);
```
```
template<typename E>                               // C++14
constexpr std::underlying_type_t<E>
  toUType(E enumerator) noexcept
{
  return static_cast<std::underlying_type_t<E>>(enumerator);
}
auto val = std::get<toUType(UserInfoFields::uiEmail)>(uInfo);
```
```
template<typename E>                               // C++14
constexpr auto
  toUType(E enumerator) noexcept
{
  return static_cast<std::underlying_type_t<E>>(enumerator);
}
auto val = std::get<toUType(UserInfoFields::uiEmail)>(uInfo);
```
Scoped `enum`s may be forward-declared.
```
enum Color; // error
enum class Color;
```

Every `enum` has an integral underlying type that is determined by compilers. For an unscoped `enum` like `Color`
```
enum Color { black, white, red };
```
compilers might choose `char` as the underlying type.
```
enum Status {
    good = 0,
    incomplete = 100,
    indeterminate = 0xFFFFFFFF
};
```
Compilers will have to select an integral type larger than `char` for the representation of `Status` values.
Compilers need to know the size of an `enum` before it's used. The underlying type for a scoped `enum` is always known (`int` by default). C++11 allows to specify it.
```
enum Color: std::uint8_t; // c++11
enum class Color: std::uint8_t;
```

The inability to forward-declare `enum`s increase compilation dependencies.

# Containers

## Sequence containers

array (c++11): static contiguous array
vector: dynamic contiguous array
deque: double-ended queue
forward_list (c++11): singly-linked list

## Associative containers

set: collection of unique keys, sorted by keys
map: collection of key-value pairs, sorted by keys, keys are unique
multiset: collection of keys, sorted by keys
multimap: collection of key-value pairs, sorted by keys

## Unordered associative containers

unordered_set (c++11): collection of unique keys, hashed by keys
unordered_map (c++11): collection of key-value paris, hashed by keys, keys are unique
unordered_multiset (c++11): collection of keys, hashed by keys
unordered_multimap (c++11): collection of key-value pairs, hashed by keys

## Container adaptors

stack: adapts a container to provide stack (LIFO data structure)
queue: adapts a container to provide queue (FIFO data structure)
priority_queue: adapts a container to provide priority queue
flat_set (c++23): adapts a container to provice a collection of unique keys, sorted by keys
flat_map (c++23): adapts a container to provice a collection of key-value pairs, sorted by unique keys
flat_multiset (c++23): adapts a container to provice a collection of keys, sorted by keys
flat_multimap (c++23): adapts a container to provice a collection of key-value pairs, sorted by keys

## Views

span (c++20): a non owning view over a contiguous sequence of objects
mdspan (c++23): a multi-dimenstional non owning array view

# TODO
std::optional, std::any, std::expected (c++17)
::emplace_hint (c++11)
::try_emplace (c++17)
