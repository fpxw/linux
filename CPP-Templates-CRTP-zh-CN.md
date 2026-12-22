# 写给 Java 程序员的 C++ 模板

从泛型与类型擦除到 CRTP、元编程与现代 C++

原书 *C++ Templates for the Java Programmer*　·　[原始仓库](https://github.com/fiveapplesonthetable/cpp-templates-crtp-book)

简体中文译本以仓库的 book.md 为底稿。正文按中文习惯重述，流程图改排为中文图解。代码、注释、命令、汇编和编译器输出沿用原文，便于复现与检索。

## 目录

- [本书读法](#ch01)
- [第 0 部　准备工具链，理解贯穿全书的选择](#ch02)
- [第 I 部　彻底理解 Java 泛型](#ch03)
- [第 II 部　Java 程序员需要的 C++ 基础](#ch04)
- [第 III 部　从零开始学模板](#ch05)
- [第 IV 部　从 C++11 到 C++20，特性因何而生](#ch06)
- [第 V 部　可变参数模板和参数包](#ch07)
- [第 VI 部　CRTP 与静态多态](#ch08)
- [第 VII 部　揭开元编程的面纱](#ch09)
- [第 VIII 部　编译器与链接器如何实现模板](#ch10)
- [第 IX 部　缺点、陷阱和设计取舍](#ch11)
- [第 X 部　读懂 trace_processor，完成综合练习](#ch12)
- [第 XI 部　C++ 模板简史，最初要解决什么问题](#ch13)
- [第 XII 部　深入模板实参推导与 CTAD](#ch14)
- [第 XIII 部　值类别、移动语义与完美转发](#ch15)
- [第 XIV 部　SFINAE 与检测惯用法，在编译期询问类型](#ch16)
- [第 XV 部　元函数、模板模板参数和索引序列](#ch17)
- [第 XVI 部　表达式模板，让 a+b+c 免去临时分配](#ch18)
- [第 XVII 部　基于策略的设计与混入类](#ch19)
- [第 XVIII 部　类型擦除，回到运行时多态](#ch20)
- [第 XIX 部　从 constexpr 到 consteval，把计算移到编译期](#ch21)
- [第 XX 部　C++20 模块，告别文本式头文件](#ch22)
- [附录 A　工具链速查](#ch23)
- [附录 B　练习总表](#ch24)
- [附录 C　读懂汇编，x86-64 与 ARM/aarch64 指令参考](#ch25)

<a id="ch01"></a>

# 本书读法

你已经会写 Java。即便对 Java 泛型还没把握，也可以从这里开始。理解 Java 泛型为什么采用今天的设计，是掌握 C++ 模板的捷径。

这是一本动手实践的书。几乎每个概念都配有一段短程序，请亲手输入并编译。许多练习还要求你反过来观察生成物，检查符号、汇编或 ELF 文件。模板能在编译期生成代码。亲眼看见自己只写了一个函数，二进制里却出现两个，才能真正体会这句话的分量。书中命令和输出取自 Linux 上的 `g++ 13`、`clang++ 18` 和 GNU binutils。工具链版本不同，实际输出也可能略有差异。

## 阅读路线

- **第 0 至 II 部**　准备工具链，借助 `javap` 看懂 Java 类型擦除，再补齐编译与链接、值与指针、RAII 和头文件等 C++ 基础。
- **第 III 至 V 部**　从最简单的模板入手，用反汇编验证单态化。沿着 C++11 至 C++20 的演进了解每个特性解决了什么问题，最后学习可变参数模板和参数包。
- **第 VI 至 X 部**　用汇编检查 CRTP 静态多态的成本，学习类型特征、常量求值和概念。再深入名称修饰、COMDAT、ELF 节与代码膨胀，分析设计取舍，最后读 Perfetto 的 `trace_processor`，独立完成一个小项目。

读完核心篇，你应该能读写日常的模板代码，并理解编译器如何处理它。进阶篇从实际难题出发，介绍那些让 C++ 既出名又令人头疼的技巧。

- **第 XI 至 XIII 部**　回顾宏、`void*` 和元编程的意外发现，学习模板实参推导和 C++17 的 CTAD。通过一个会打印复制、移动操作的类型，搞懂值类别、移动语义和完美转发。
- **第 XIV 至 XVI 部**　从 SFINAE 和检测惯用法走向 C++20 概念，用元函数、模板模板参数和索引序列实现微型元组，再看 Eigen 与 Blitz++ 怎样借助表达式模板避免为 `a + b + c` 分配中间数组。
- **第 XVII 至 XX 部**　用策略与混入类在编译期组合行为，再看 `std::function` 和 `std::any` 怎样借助类型擦除重新引入运行时分派。最后学习从 `constexpr` 到 `consteval` 的演进，亲手构建 C++20 模块，理解大型项目中 `#include` 的代价。

无需预先学过 C++。准备一个终端，愿意动手敲代码，再对编译错误多一点耐心。书中也会教你读错误信息。

<a id="ch02"></a>

# 第 0 部　准备工具链，理解贯穿全书的选择

## 准备工具链

Debian 或 Ubuntu 可运行 `sudo apt install g++ binutils`。Java 练习还需 `sudo apt install default-jdk`。下面这些工具会贯穿全书。

|工具|用途|
|---|---|
|`g++`、`clang++`|编译 C++。`-O0` 关闭优化，`-O2` 打开优化，`-S` 输出汇编，`-c` 只生成目标文件。|
|`nm`|列出目标文件或二进制中的函数、变量等符号。|
|`c++filt`|将修饰过的 C++ 符号还原成可读的签名。|
|`objdump -dC`|反汇编，并还原符号名。`-d` 反汇编，`-C` 解码名称。|
|`readelf`|检查 ELF 文件头、节和符号。|
|`size`|查看 `.text`、`.data`、`.rodata` 等节的大小。|
|`javac`、`javap`|编译 Java、反汇编 Java 字节码。|

学模板有一半工夫要花在观察编译器的输出上。

## 一个问题，两种选择

**Java 泛型在编译时检查类型，随后擦除类型参数，多种用法共享一个类。C++ 模板像一台代码生成器，为需要的各组具体实参生成类型明确的实例。**

两者都希望用一份源码处理多种类型。Java 为了向后兼容选择了类型擦除（type erasure）。C++ 为了执行效率和零开销抽象选择了单态化（monomorphization）。后面许多差异都可以追溯到这个决定。读完第 III 部，你就能在反汇编结果中看到两者的区别。

**图 01　一次编写，适配多种类型**

- Java 类型擦除 → 类型检查后擦除 → 共用一份类文件 → 体积小，需转型，泛型不能直接用基本类型或 new T[]
- C++ 单态化 → 按具体类型实例化 → 各自生成机器码 → 保留完整类型，便于优化，体积可能增大

<a id="ch03"></a>

# 第 I 部　彻底理解 Java 泛型

先把 Java 讲清楚，再来看 C++，许多细节就会自然显现。

## 泛型解决了什么问题

泛型允许同一个容器或算法适用于多种引用类型，由编译器检查类型。Java 1.4 及更早版本的列表存放 `Object`，取出元素时需要强制转换，类型错了就会在运行时出问题。

```java
List list = new ArrayList();     // pre-generics
list.add("hello");
String s = (String) list.get(0); // manual cast; a wrong cast crashes at RUNTIME
```

有了泛型，编译器可以在编译阶段进行检查。

```java
List<String> list = new ArrayList<>();
list.add("hello");
String s = list.get(0);          // no cast; wrong types are a COMPILE error
```

写法和 C++ 模板很像。区别藏在编译器如何处理 `<String>` 里。

## 用字节码验证类型擦除

Java 编译器利用类型参数完成检查，再把使用类型变量的位置替换为擦除后的类型，通常是 `Object` 或指定的上界。运行时，`List<String>` 和其他参数化列表共享 `List`，编译器在调用处补上必要的强制转换。

**练习 1.1　用 javap 观察擦除。** 将下面的代码写到 `Box.java`。

```java
class Box<T> {
  private T value;
  Box(T v){ value = v; }
  T get(){ return value; }
}
class Demo {
  public static void main(String[] a){
    Box<String> bs = new Box<>("hi");
    Box<Integer> bi = new Box<>(42);
    System.out.println(bs.get() + " " + bi.get());
  }
}
```

编译后反汇编 `Box` 类。

```
$ javac Box.java
$ javap -c -p Box
```

实际输出如下。

```
class Box<T> {
  private T value;

  Box(T);
    Code:
       0: aload_0
       1: invokespecial #1        // Method java/lang/Object."<init>":()V
       4: aload_0
       5: aload_1
       6: putfield      #7        // Field value:Ljava/lang/Object;
       9: return

  T get();
    Code:
       0: aload_0
       1: getfield      #7        // Field value:Ljava/lang/Object;
       4: areturn
}
```

重点看两行带注释的字节码。字段 `value` 的描述符为 `Ljava/lang/Object;`。`get()` 用 `areturn` 返回引用，返回类型擦除成了 `Object`。二进制里只有一个存取 `Object` 的 `Box` 类。

类型安全体现在哪里？看调用者。执行 `javap -c Demo`，能看到编译器在 `bs.get()` 后插入了将结果转为 `String` 的 `checkcast`。编译器用泛型检查源代码，再把这些转换写进字节码。

**图 02　Java 泛型的编译过程**

- Box&lt;String&gt; 和 Box&lt;Integer&gt; → 编译器检查类型 → 擦除为统一的 Box（Object），调用处插入转型 → 运行时一份 .class

## 擦除带来的限制及其原因

运行期缺少具体的类型实参，因此需要这类信息的操作会受限制。

- **不能直接写 `new T[]`。** 运行时不知道组件类型。常见的 `(T[]) new Object[n]` 会产生未经检查的转换警告。
- **不能直接用 `T.class` 或 `new T()`。** 运行时缺少相应的类型令牌。
- **基本类型不能直接用作类型实参。** `List<int>` 不合法，需要使用 `Integer` 并承担装箱开销。擦除以引用类型为基础，而 `int` 是基本类型。
- **通常无法用 `instanceof List<String>` 检查元素类型。** 运行时只能辨认列表本身。
- **不同实参共享实现。** 同一个泛型类的字符串实例与整数实例共享方法，`getClass()` 得到同一个类对象。
- **桥接方法。** 为使擦除后的方法重写仍支持多态，编译器会合成桥接方法，用 `javap` 可以观察到。

记住这些限制。C++ 实例化模板时已知具体的 `T`，所以可以按具体类型生成构造、存储和运算代码。

## Java 为什么选择擦除

2004 年 Java 5 引入泛型时，JVM、字节码和大量旧程序早已存在。擦除使新旧代码可以互操作，运行时仍把 `List<String>` 当作旧代码熟悉的 `List`，无需为每个实参引入新的字节码类型。代价是基本类型和运行时类型信息受到限制。C++ 模板的设计背景不同，当时没有这样一套必须兼容的虚拟机。

<a id="ch04"></a>

# 第 II 部　Java 程序员需要的 C++ 基础

这里集中介绍影响模板理解的几项差异。

## 编译与链接

Java 把 `.java` 编译成 `.class` 字节码，由 JVM 在运行时加载并即时编译。典型 C++ 工具链提前生成本机代码，分为两步。

1. **编译。** 每个 `.cpp` 连同它包含的内容构成独立翻译单元。编译器把它变成包含机器码的 `.o` 文件，其他地方定义的对象暂时以未解析的符号表示。
2. **链接。** 链接器合并目标文件和库，解析这些符号，生成可执行文件。

**图 03　从源文件到可执行文件**

- a.cpp 和 b.cpp → 分别编译为 a.o 和 b.o → 链接器合并目标文件与 .a 或 .so 库 → 可执行文件

在这种模型里，编译器需要在编译时看到其他文件中函数或类的**声明**，以进行类型检查并生成调用。定义可以稍后链接进来。`#include "foo.h"` 会在预处理时引入头文件内容。若要在当前文件中隐式实例化 `max<int>`，编译器通常还需要看到模板函数体，这正是模板定义常放在头文件中的原因。

**练习 2.1　编译并检查目标文件。** 输入 `hello.cpp`。

```cpp
#include <cstdio>
int add(int a, int b){ return a + b; }
int main(){ std::printf("%d\n", add(2, 3)); }
```

```
$ g++ -O0 -c hello.cpp -o hello.o     # compile only, no link
$ nm hello.o                          # list this object's symbols
```

`nm` 会列出类似 `T add(int, int)` 的已定义代码符号，其名称经过修饰，详见第 VIII 部。`U printf` 代表未定义的外部引用，实际函数由 C 库提供。继续执行下列命令。

```
$ g++ hello.o -o hello && ./hello      # link and run -> prints 5
$ readelf -h hello | head              # the ELF header of the executable
```

刚才你见到了两个阶段。`hello.o` 中还留有对 `printf` 的外部引用，链接阶段为它找到相应的库。

## 值、引用、指针和 RAII

Java 中，基本类型变量存放值，对象变量存放引用，垃圾回收器负责回收对象。C++ 更明确地表达对象的存放方式和生命周期。

- **值**就是对象本身。局部变量 `int x = 5;`、`Box b;` 直接存放对象，复制时复制对象的值。
- **引用 `T&`** 是现有对象的另一个名字。绑定不复制对象，引用必须指向有效对象，绑定后不能改指别处。
- **指针 `T*`** 保存地址，可以为空、重新赋值，也可以指向数组元素。用 `p->field` 访问所指对象的成员。
- **RAII（资源获取即初始化）** 把资源生命周期交给对象管理。离开作用域时析构函数负责清理。`std::unique_ptr<T>` 独占堆对象并自动释放。例如 `std::unique_ptr<uint8_t, base::FreeDeleter>` 管理 `malloc` 分配的缓冲区，析构时调用 `free`。

模板可以按值存放对象，所以需要知道真实类型和大小，也可以要求类型提供 `<` 等运算。

## 头文件、声明和单一定义规则

声明说明某个实体存在并给出签名，定义提供具体实现。单一定义规则（ODR）允许重复声明，普通的非内联外部函数在程序中通常只能有一个定义。所以声明多放在 `.h`，定义放在一个 `.cpp`。模板的定义可在满足 ODR 条件时随头文件进入多个翻译单元，第 III、VIII 部会解释原理。记住五个术语：翻译单元、声明、定义、单一定义规则和链接属性。

<a id="ch05"></a>

# 第 III 部　从零开始学模板

模板是一种可供编译器按实参实例化的模式。用到新的实参组合时，编译器可据此生成相应的代码。

## 函数模板

```cpp
template <typename T>
T mymax(T a, T b){ return a < b ? b : a; }
```

`template <typename T>` 引入类型参数。调用 `mymax(3, 7)` 时编译器推导出 `T = int`，实例化并编译 `mymax<int>`，如同你亲手写出了它。`mymax(2.5, 1.5)` 则生成第二个函数，`T = double`。这里的 `typename` 表示 T 是类型，写成 `class T` 含义相同。

**练习 3.1　亲眼验证单态化。** 输入 `maxdemo.cpp`。

```cpp
template <typename T> T mymax(T a, T b){ return a < b ? b : a; }
int main(){
  volatile int i = mymax(3, 7);
  volatile double d = mymax(2.5, 1.5);
  return int(i + d);
}
```

这里使用 `volatile` 是为了让计算结果得到实际使用。编译后检查符号。

```
$ g++ -O0 -g maxdemo.cpp -o maxdemo
$ nm maxdemo | grep -i mymax
```

实际输出如下。

```
00000000000011a7 W _Z5mymaxIdET_S0_S0_
0000000000001187 W _Z5mymaxIiET_S0_S0_
```

两个符号位于两个地址。一份模板在二进制中产生了两个函数。把名称还原出来。

```
$ nm maxdemo | grep -i mymax | awk '{print $3}' | c++filt
double mymax<double>(double, double)
int mymax<int>(int, int)
```

现在可以直接看到两个类型明确、彼此独立的函数 `mymax<int>` 和 `mymax<double>`。这就是单态化。回忆 `javap` 展示的 `Box<T>`，那里只有一个被擦除的类。符号前的 `W` 表示弱符号，第 VIII 部会结合 COMDAT 解释为何多个文件中的重复实例不会相互冲突。

**图 04　同一份 mymax<T> 模板，两种实例化**

- 推导 T = int → mymax&lt;int&gt; → \_Z5mymaxIiET\_S0\_S0\_
- 推导 T = double → mymax&lt;double&gt; → \_Z5mymaxIdET\_S0\_S0\_

同一模板会按目标处理器生成不同的本机指令。Android 开发常以 ARM 为目标。把整数实例包装在 `int mi(int a, int b){ return mymax(a, b); }` 中，分别输出两种架构的汇编。

```
$ g++ -O2 -S mx.cpp                          # x86-64 (your laptop)
$ clang++ --target=aarch64-linux-gnu -O2 -S mx.cpp   # aarch64 (your phone)
```

x86-64 将 `mymax<int>` 编译成无需跳转的条件移动。

```
cmp    %esi, %edi        # compare a and b
mov    %esi, %eax        # eax = b
cmovge %edi, %eax        # if a >= b, eax = a   -> eax holds max(a,b)
ret
```

在 AArch64 上，同一模板编译成 ARM 的无分支条件选择指令。

```
cmp    w0, w1            # compare a and b
csel   w0, w0, w1, gt    # w0 = (a > b) ? a : b   -> the max
ret
```

源码和单态化过程相同，指令集不同。Intel 上用 `cmovge`，ARM 上用 `csel`，都不需要分支就能选出较大的数。附录 C 会分析这些指令的语义、成本和避免跳转的原因。现在只需记住模板能生成本机代码，在你的手机上通常就是 ARM 指令。Java 擦除后的 `Box` 只有一份字节码方法，交给 ART 进一步编译。

**模板实参推导**让你可以直接写 `mymax(3, 7)`。若无法推导或需要指定类型，可写 `mymax<double>(3, 4)`。直接调用 `mymax(3, 4.0)` 会失败，因为同一个 T 无法同时推导成 `int` 和 `double`。

## 类模板

类也可以参数化，成员共享类的模板参数。

```cpp
#include <string>
template <typename T>
class Box {
 public:
  explicit Box(T value) : value_(value) {}
  const T& get() const { return value_; }
 private:
  T value_;            // a real T, stored by value — needs the real type and size
};
Box<int> bi(42);
Box<std::string> bs("hi");
```

`Box<int>` 和 `Box<std::string>` 是两个不同类型，成员 `T value_` 占据各自实际需要的空间。这里的 `Box<int>` 直接存放一个 4 字节整数，省去了装箱引用。由此可见 C++ 泛型为什么可以使用基本类型。

**练习 3.2**　编译同时使用这两个类的程序，再用 `nm -C` 找出 `Box<int>::get` 和 `Box<std::string>::get` 等两组独立的成员函数。

## 非类型模板参数

模板还可以接收编译期已知的值。

```cpp
template <int N>
struct FixedBuffer { char data[N]; };   // a struct literally containing char[N]
FixedBuffer<64> b;                       // sizeof(b) == 64
```

`N` 已经固化到实例里。在第 X 部还会遇到类似的编译期信息，例如 SQL 函数用 `static constexpr int kArgCount = 1;` 声明实参数量，供其他模板读取。

## 精确理解编译模型

**第一，模板分两个阶段检查。** 编译器首次读到定义就检查与 T 无关的部分。依赖 T 的部分要等到具体实例化时才能完整检查。因此错误可能出现在距定义很远的调用点，甚至一直藏在从未实例化的模板中。

**第二，模板定义通常放在头文件。** 要在 `a.cpp` 中实例化 `mymax<int>`，编译器需要看到函数体。仅在 `b.cpp` 中提供定义，另一个翻译单元就看不到。这也解释了 trace_processor 为什么把许多模板设施写在头文件中。

**第三，不同实例独立生成，重复实例可以合并。** 两个源文件若各自实例化 `mymax<int>`，看上去像是违反 ODR。常见工具链用弱符号和 COMDAT 处理这种情况，链接器只保留一份。这正是练习 3.1 里看到 `W` 的地方。

**练习 3.3　两阶段查找的陷阱。** 下面的 `frobnicate` 并不存在，但相关表达式依赖 T，且从未实例化，所以仍能编译。

```cpp
template <typename T> void unused(T x){ frobnicate(x); }  // never called -> never checked
int main(){ return 0; }
```

在 `main` 中加入 `unused(5);` 再编译。直到此时错误才会在实例化点出现。模板报错常指向调用处，原因就在这里。

## 特化

可以针对特定实参提供另一套实现。全特化指定所有参数，偏特化只固定其中一部分或限定其形式。

```cpp
template <typename T> struct Traits { static constexpr bool kIsPointer = false; };
template <typename T> struct Traits<T*> { static constexpr bool kIsPointer = true; }; // partial
```

`Traits<int>::kIsPointer` 为假，`Traits<int*>::kIsPointer` 为真。第 VII 部的类型特征正是这样借助特化，把有关类型的事实编码为编译期常量。

<a id="ch06"></a>

# 第 IV 部　从 C++11 到 C++20，特性因何而生

C++98/03 已经有模板。后来的每一版标准都解决了当时写代码的一些难题。了解这些来历，就能读懂今天的写法。

## C++98/03 的起点与难题

当时主要有函数模板、类模板和特化。实际使用中有几道障碍。

- **参数个数受限。** 需要一批固定参数个数的重载，或者手工递归构造类型列表，Loki 库就是一例。
- **嵌套尖括号。** 必须写 `vector<vector<int> >`，否则 `>>` 会被解释为右移。C++11 解决了这个问题。
- **SFINAE 的妙用源于实践。** “替换失败并非错误”让某些替换失败的候选悄悄退出重载决议。人们发现可以据此按类型选择分支，但用 `enable_if` 表达起来相当晦涩。
- **缺乏现代的 `auto` 和 `decltype`。** 所有类型都得写全，模板表达式的返回类型尤其难写。

## C++11 的大跨步

现代 C++ 从这里起步。与模板直接相关的特性包括以下几种。

- 可变参数模板 `typename... Ts`，详见第 V 部。
- 用 `auto` 推导类型，用 `decltype` 查询表达式的类型。
- 别名模板，例如 `template <class T> using Vec = std::vector<T>;`。
- 用 `static_assert` 在编译期检查条件，并给出易读的错误信息。
- 用右值引用 `T&&` 和 `std::forward` 转发参数，避免多余复制。
- 第一版 `constexpr` 支持编译期计算。
- `<type_traits>` 提供 `std::is_integral`、`std::is_same`、`std::enable_if` 等现成工具。

**练习 4.1　尖括号与自动推导。** 比较两种标准对 `>>` 的处理，注意 `auto` 会推导出迭代器类型。

```cpp
#include <vector>
int main(){
  std::vector<std::vector<int>> v;   // C++11: fine; C++98: needs "> >"
  auto it = v.begin();               // C++11: type deduced
  return it == v.end();
}
```

用 `g++ -std=c++98` 编译时，相邻的两个右尖括号会报错。换成 `-std=c++11` 即可通过。

## C++14 的改进

- 变量模板，例如 `template <class T> constexpr T pi = T(3.14159);`。
- 泛型 lambda，如 `[](auto x){ ... }`，其调用运算符是模板。
- 放宽 `constexpr` 限制，允许局部变量和循环，编译期代码更接近日常写法。

## C++17 简化了哪些工作

- **折叠表达式**用一个运算符把整个参数包归约成一个表达式。第 V 部会和递归版对照。
- **`if constexpr`** 在实例化时丢弃未选中的分支，大量 SFINAE 和 `enable_if` 用法可以换成普通的条件语句。
- 还有 `template <auto N>`、类模板实参推导（CTAD）和内联变量。现在写 `std::pair p{1, 2.0}` 即可推导出类型。

**练习 4.2　用 if constexpr 取代 SFINAE。** 一个函数按类型表现出两种行为，无需额外重载。

```cpp
#include <type_traits>
#include <cstdio>
template <typename T>
void describe(T x){
  if constexpr (std::is_integral_v<T>) {
    std::printf("integer %lld\n", (long long)x);
  } else {
    std::printf("not an integer\n");
  }
}
int main(){ describe(42); describe(3.14); }
```

用 `-std=c++17` 编译。对 `describe(3.14)` 而言，整数版的 `printf` 所在分支不会实例化。C++11 通常需要两个带 `enable_if` 约束的重载。

## C++20 让约束更易读

概念（concept）给模板参数的要求起了名字。读者能看到类型必须支持什么，编译错误也能指出哪一项要求没有满足。另有简写函数模板 `void f(auto x)`、要求编译期求值的 `consteval` 和范围库。

**练习 4.3　定义概念。** 把模板限定在支持 `<` 的类型上。

```cpp
#include <concepts>
template <typename T>
concept LessThanComparable = requires(T a, T b){ { a < b } -> std::convertible_to<bool>; };

template <LessThanComparable T>
T mymax(T a, T b){ return a < b ? b : a; }

int main(){ return mymax(3, 7); }
```

用 `-std=c++20` 编译，再传入缺少 `<` 的类型。诊断会指出它不满足 `LessThanComparable`，省去了在长串实例化信息中寻找根因的工夫。条件允许时，优先使用概念。

**图 05　模板语言特性的演进**

- C++98 → 模板与 SFINAE，无可变参数模板，嵌套的 &gt; &gt; 要分开写
- C++11 → 可变参数模板、auto、别名模板、constexpr、type\_traits、转发
- C++14 → 变量模板、泛型 lambda、放宽 constexpr 限制
- C++17 → 折叠表达式、if constexpr、类模板实参推导
- C++20 → 概念、auto 形参、consteval、范围库

回顾这些变化，过去的技巧逐渐成了语言特性。递归类型列表变成参数包，许多 `enable_if` 写法被 `if constexpr` 和概念取代，难写的类型交给 `auto`。读旧代码时先想想当时的标准缺少什么。

<a id="ch07"></a>

# 第 V 部　可变参数模板和参数包

**参数包**允许模板接收任意多个类型或值。C++11 从语言层面解决了参数列表长度不定的问题，现代 C++ 中随处可见，后面要读的 trace_processor 插件基类也用到了它。

```cpp
template <typename... Ts>   // Ts is a pack: zero or more types
struct TypeList {};
TypeList<> a;                       // zero
TypeList<int, double, char> b;      // three
```

记住两种操作。

- `sizeof...(Ts)` 返回编译期已知的元素个数，类型为 `size_t`。
- **包展开 `pattern...`** 对每个元素重复一次模式。`Ts...` 展开为 `T0, T1, ...`，`f(ts)...` 展开为 `f(t0), f(t1), ...`。

## 处理参数包，从递归到折叠

C++17 以前通常每次取出一个元素，对剩余部分递归处理，直到命中终止条件。

**练习 5.1　C++11 递归求和。** 输入 `sum11.cpp`。

```cpp
int sum(){ return 0; }                                  // base case
template <class T, class... R>
T sum(T x, R... r){ return x + sum(r...); }              // peel x, recurse on r...
#include <cstdio>
int main(){ std::printf("%d\n", sum(1,2,3,4,5)); }
```

```
$ g++ -std=c++11 sum11.cpp -o sum11 && ./sum11
15
```

C++17 用一行折叠表达式就能让运算符作用于整个包，省去了递归和单独的终止分支。

**练习 5.2　C++17 折叠表达式。** 输入 `sum17.cpp`。

```cpp
template <class... T> auto sum(T... x){ return (x + ... + 0); }  // fold over +
#include <cstdio>
int main(){ std::printf("%d\n", sum(1,2,3,4,5)); }
```

```
$ g++ -std=c++17 sum17.cpp -o sum17 && ./sum17
15
```

结果相同。`(x + ... + 0)` 用 `+` 折叠参数包 x，以 0 为初值。原来五行的递归缩成一个表达式，正是第 IV 部所讲的演进。

## 初始化列表中的展开，读懂 trace_processor

读 Perfetto 要认出一种常见形态，即把包展开到初始化列表里，构建大小在编译时确定的数组。下面的结构会出现在插件基类里。

```cpp
template <typename T> struct Tag { static const char kTag; static const void* Id(); };
// ...
template <typename Self, typename... Deps>
struct Plugin {
  static constexpr std::array<const void*, sizeof...(Deps)> kDepIds = {
      Tag<Deps>::Id()...};      // one Id() per dependency type
};
```

把 `Tag<Deps>::Id()...` 读作“对 Deps 中每个类型 D 生成一项 `Tag<D>::Id()`”。若依赖是 A、B，初始化列表就是 `{Tag<A>::Id(), Tag<B>::Id()}`，而 `sizeof...(Deps) == 2` 决定数组长度。第 VIII 部会用 `nm` 说明为什么这两个 ID 不同。

**图 06　展开插件依赖列表**

- Plugin&lt;Self, A, B&gt; → { Tag&lt;A&gt;::Id(), Tag&lt;B&gt;::Id() } → array&lt;const void*, 2&gt;，这里 sizeof...(Deps) = 2

## 旁话　C、Rust 和 Go 如何解决同一个问题

写一份代码，服务多种类型，各门语言的选择分布在第 0 部提到的两个端点之间。

- **C** 的 `qsort(base, n, size, cmp)` 接收 `void*`、元素数、元素大小和比较函数指针。类型退化为原始内存，调用者负责正确转换。编译快，但具体类型缺少保障，每次比较通常还需间接调用。
- **Java** 擦除到 `Object` 或上界，保留边界上的类型检查。
- **C++** 对 `std::sort` 的具体元素类型和比较器生成专门代码，比较操作有机会内联。即使算法类似，省去频繁的间接调用也可能使它比 `qsort` 更快。
- **Rust** 对 `Vec<T>` 和受 `T: Ord` 约束的泛型函数也做单态化。trait 从一开始就提供编译期约束，诊断通常比早期 C++ 的 SFINAE 更友好。
- **Go** 从 1.18 开始支持泛型。其 GC shape stenciling 按形状共享代码，粗略说可理解为按内存布局分组。指针类型常常共用一份实现，不同值布局分别生成代码。这样能减少膨胀，代价是少量间接访问。
- **C#** 的 CLR 在运行时保留泛型信息，JIT 为值类型生成专门代码，引用类型通常共享实现。

**图 07　从类型擦除到逐类型生成代码**

- C 的 void* → Java 擦除并在边界检查 → Go 按形状共享代码 → C# 保留类型，JIT 特化 → C++ 和 Rust 按类型实例化

第 VIII 部测量代码体积时，请想想不同语言各自承担的成本。Go 增加了编译器复杂度，Java 付出了类型转换和装箱的代价。一个 Android 应用里，Kotlin 或 Java 通过 ART 执行紧凑的字节码，NDK 或平台层的 C++ 则可能生成更多针对具体类型优化的机器码。开发者会同时面对两种取舍。

<a id="ch08"></a>

# 第 VI 部　CRTP 与静态多态

## 用不到的灵活性也有成本

面向对象程序常通过继承和虚函数共享行为。在 C++ 中，下面的写法体现了运行时多态。

```cpp
struct Shape { virtual double area() const = 0; };
struct Circle : Shape {
  double r;
  double area() const override { return 3.14159 * r * r; }
};
double total(const Shape& s){ return s.area(); }
```

调用 `s.area()` 时，如果编译器无法确定 s 是 `Circle` 还是 `Square`，程序就要在运行时选择实现。典型的多态对象带有指向虚函数表（vtable）的指针。先读表指针，再读函数地址，最后间接调用。除了两次加载和间接调用，潜在代价还有编译器难以内联未知的目标。

把下面的代码保存为 `poly.cpp`，在两种架构上检查实际开销。

```cpp
struct VBase { virtual int f() const = 0; };
struct VImpl : VBase { int f() const override { return 41; } };
int use_virtual(const VBase& b){ return b.f() + 1; }

template <typename D> struct CBase {
  int g() const { return static_cast<const D*>(this)->impl() + 1; }
};
struct CImpl : CBase<CImpl> { int impl() const { return 41; } };
int use_crtp(const CImpl& c){ return c.g(); }
```

在手机常见的 ARM/AArch64 上，以 `clang++ --target=aarch64-linux-gnu -O2 -S` 编译，`use_virtual` 的结果如下。

```
ldr  x8, [x0]        // load the vtable pointer from the object
ldr  x8, [x8]        // load f's address from the vtable
blr  x8              // branch-with-link (indirect call) to f
add  w0, w0, #1      // + 1
```

仅仅为了进入 f，就有两条 `ldr` 和一条间接调用 `blr`。看看同一文件、同一优化等级下的 CRTP 版本。

```
_Z8use_crtpRK5CImpl:
    mov  w0, #42     // the whole thing folded to the constant 42
    ret
```

调用消失了。编译器知道具体类型，内联 `impl()`，把 `41 + 1` 算成常量 42。x86-64 也类似。`use_virtual` 需要两次 `mov` 读出虚表和函数地址，`use_crtp` 只剩下把 `0x2a` 放入 `eax` 后返回。这组例子在两种架构上都消除了分派成本。手机的高频路径还要考虑功耗和缓存，少一次间接调用可能打开更多优化机会。

## CRTP 究竟怎样工作

CRTP（Curiously Recurring Template Pattern，奇异递归模板模式）的基类把派生类本身作为模板实参。看起来像递归，是因为 `Thing` 继承了 `Base<Thing>`。

```cpp
template <typename Derived>
struct Base {
  void interface() {
    static_cast<Derived*>(this)->implementation();  // compile-time downcast, no vtable
  }
};
struct Thing : Base<Thing> {
  void implementation() { /* ... */ }
};
```

基类拿到 Derived，`static_cast<Derived*>(this)` 的目标类型便已确定为 `Thing*`。`interface()` 可以直接调用甚至内联 `Thing::implementation()`。基类约定接口形态，派生类补齐实现。派生类把自身传给基类，编译器因此能在编译期确定具体调用目标。

**图 08　CRTP 中的继承和调用**

- Thing 定义 implementation() → 继承 Base&lt;Thing&gt;
- Base&lt;Thing&gt;::interface() → static\_cast&lt;Thing*&gt;(this) → 直接调用 implementation()，可内联

## 标准库和 Android 中的 CRTP

- **`std::enable_shared_from_this<T>`。** 写出 `class Widget : public std::enable_shared_from_this<Widget>`，基类就能提供返回 `shared_ptr<Widget>` 的 `shared_from_this()`。它需要知道派生类型才能返回正确的指针。
- **迭代器和视图的通用接口。** Boost 的 `iterator_facade` 与 C++20 的 `view_interface<Derived>` 可根据少数基本操作补齐一整套接口，让迭代热循环免去虚调用。
- **Android 与 AOSP。** Perfetto 的 trace_processor 用到了 `sqlite::Function<Impl>` 和 `Plugin<Self, Deps...>`。处理数百万条事件时，值得尽量减少逐行发生的分派开销。

相关的历史技巧包括 1994 年提出的 Barton–Nackman 技巧。程序员往往先在实践中发现模板的能力，语言标准再逐步完善相应支持。

## 框架怎样使用静态接口

当通用辅助函数开始使用 CRTP 基类约定的接口，优势就显现了。下面是保留关键部分的 Perfetto 基类。

```cpp
template <typename Impl>
class Function {
 public:
  using UserData = void;                 // a default the derived may override

  // Declared but NOT defined here — the derived class must provide it.
  static void Step(sqlite3_context*, int argc, sqlite3_value** argv);

  static auto GetUserData(sqlite3_context* ctx) {
    return static_cast<typename Impl::UserData*>(sqlite3_user_data(ctx));
  }
};
```

有两个容易忽略的细节。

1. 基类只声明 `Step`，没有提供函数体。派生类应定义自己的 `static void Step(...)`。若漏写且代码引用了该函数，就会在链接时找不到定义。第 IX 部会重现这一错误。这是一份由编译和链接保障的接口约定。
2. `typename Impl::UserData` 读取派生类声明的类型。第 VII 部会解释此处使用 `typename` 的原因。

负责注册的通用辅助函数可以读取任意函数类型提供的静态接口。

```cpp
template <typename F>
FunctionRegistration MakeFunctionRegistration(typename F::UserData* ctx, ...) {
  FunctionRegistration r;
  r.name = F::kName;       // the derived's static member
  r.argc = F::kArgCount;   // the derived's static member
  r.step = F::Step;        // pointer to the derived's static function
  r.ctx  = ctx;
  return r;
}
```

`MakeFunctionRegistration<Zstd>(nullptr)` 直接取出 `Zstd::kName`、`Zstd::kArgCount` 和 `&Zstd::Step`。读取这些信息时无需虚分派。遇到 trace_processor 里的类似代码，先找到 CRTP 基类，再找读取 `T::kName`、`T::Step`、`T::UserData` 的辅助模板。

## 插件系统把 CRTP 和依赖参数包结合起来

插件基类同时运用了第 V 部的参数包。

```cpp
template <typename Self, typename... Deps>
class Plugin : public PluginBase {
 public:
  static constexpr const void* kPluginId = PluginTag<Self>::Id();
  static constexpr std::array<const void*, sizeof...(Deps)> kDepIds = {
      PluginTag<Deps>::Id()...};

  template <typename T>
  T* dependency() {
    return static_cast<T*>(
        resolved_deps_[core::TypeSet<Deps...>::template GetTypeIndex<T>()]);
  }
};
```

`Self` 是 CRTP 参数，`Deps...` 是依赖的插件类型。把依赖写成模板实参，可以在三个阶段检查依赖图。编译时必须让依赖的声明可见，链接时漏编依赖的 `.cc` 可能产生未定义符号，运行时则根据 ID 做拓扑排序。接下来分析 `PluginTag<...>::Id()` 和 `TypeSet<...>::GetTypeIndex<T>()`。

<a id="ch09"></a>

# 第 VII 部　揭开元编程的面纱

模板元编程就是以类型和编译期常量为输入做计算。对多数读者，能读懂这些代码更迫切。下面逐项来看 trace_processor 使用的机制。

## 类型特征，在编译期向类型提问

类型特征回答“这是整数吗”“两个类型相同吗”等问题。标准库里有 `std::is_integral`、`std::is_same`、`std::is_pointer`。它们常借助第 III 部的特化实现，主模板回答“否”，匹配的特化回答“是”。

**练习 7.1　实现自己的 is_pointer。** 输入 `traits.cpp`。

```cpp
#include <cstdio>
template <typename T> struct is_pointer      { static constexpr bool value = false; };
template <typename T> struct is_pointer<T*>  { static constexpr bool value = true;  };
int main(){
  std::printf("%d %d\n", is_pointer<int>::value, is_pointer<int*>::value);  // 0 1
}
```

`is_pointer<int>` 匹配主模板，`value = false`。`is_pointer<int*>` 匹配 `T*` 偏特化，`value = true`。这就是实现 `std::is_pointer` 的基本思路。程序运行时，`is_pointer<int*>::value` 已是常量 1，类型系统在编译时就完成了判断，无需运行时反射。

## 消除歧义的 typename 和 template

回忆第 III 部的两阶段查找。初次解析模板时，编译器尚不知道 Impl 是什么，无法确认 `Impl::UserData` 究竟是类型、值还是函数。这会直接影响语法分析，需要你提示。

```cpp
typename Impl::UserData* p;                        // "UserData names a TYPE"
core::TypeSet<Deps...>::template GetTypeIndex<T>()  // "GetTypeIndex is a TEMPLATE"
```

在这段代码中省略 `typename`，`Impl::UserData* p` 可能被解析成两者相乘。`GetTypeIndex` 前若漏写 `template`，左尖括号可能被当成小于号。读到它们时，分别在心里补上一句“后面是类型”或“后面是模板”。

## constexpr 让编译器做算术

`constexpr` 声明的值或函数能用于常量表达式。trace_processor 借此在编译期构建 ID 和表。

**练习 7.2　验证编译期求值。** 输入 `ce.cpp`。

```cpp
constexpr int fib(int n){ return n < 2 ? n : fib(n-1) + fib(n-2); }
int get(){ return fib(20); }
```

```
$ g++ -O2 -c ce.cpp -o ce.o
$ objdump -dC ce.o | sed -n '/<get/,/ret/p'
```

`get` 的实际输出如下。

```
mov    $0x1a6d,%eax     # 0x1a6d = 6765 = fib(20)
ret
```

二进制里已看不到递归。编译器算出了 `fib(20) = 6765`，只需把字面量写入指令。可以把常量求值器想成编译器里的一台小解释器。现代 C++ 还能预先建立数据表、解析器和查找结构，使程序加载时所需数据已存放在只读数据节 `.rodata`，省去启动时的构造。

## PluginTag 的巧思，每个类型都有自己的身份

下面几行代码让不同插件类型得到独一无二的标识，不用登记表，也无需手工编号。

```cpp
template <typename T>
struct PluginTag {
  static constexpr char kTag = 0;
  static constexpr const void* Id(){ return &kTag; }
};
```

`PluginTag<A>` 和 `PluginTag<B>` 各有一个静态变量 `kTag`，分别占据不同地址。`Id()` 返回该地址，所以两者的 ID 不同。这里用每个类型专属的静态对象地址充当身份标识。

**练习 7.3　查看各类型的符号。** 输入 `tag.cpp`。

```cpp
template <typename T> struct Tag { static const char kTag; static const void* Id(){ return &kTag; } };
template <typename T> const char Tag<T>::kTag = 0;
struct A; struct B;
const void* ia(){ return Tag<A>::Id(); }
const void* ib(){ return Tag<B>::Id(); }
```

```
$ g++ -O2 -c tag.cpp -o tag.o
$ nm -C tag.o | grep 'Tag<'
0000000000000000 u Tag<A>::kTag
0000000000000000 u Tag<B>::kTag
```

`Tag<A>::kTag` 和 `Tag<B>::kTag` 是两个符号，每个类型的静态变量在链接时各有地址。小写 `u` 表示 GNU 唯一全局符号。再看 `kPluginId = PluginTag<Self>::Id()`，就能读成“我的 ID 是我自己的标签地址”。

## 类型列表和编译期索引

`dependency<T>()` 要在已解析的指针数组中取出 T 对应的项，先要知道 T 在 Deps 中排第几。`TypeSet<Deps...>::GetTypeIndex<T>()` 在编译期返回这个整数。数据框代码也用它生成 `switch` 标签。

```cpp
switch (storage_type_index) {
  case StorageType::GetTypeIndex<Id>():      /* ... */ break;
  case StorageType::GetTypeIndex<Int64>():   /* ... */ break;
  case StorageType::GetTypeIndex<Double>():  /* ... */ break;
}
```

每个 `case` 都是由类型推导出的编译期整数。列的实际类型在运行时才确定，但类型与编号的对应关系只需在类型列表中定义一次。`std::variant` 的 `index()` 和 `std::visit` 也采用类似思路，按当前持有的类型选择预先生成的处理路径。

## C++20 概念让元编程更易读

在专门语法出现以前，人们用类型特征、`enable_if` 和 `if constexpr` 约束类型或按类型分支。C++20 提供了概念。

```cpp
#include <concepts>
#include <cstddef>
template <typename T>
concept Compressible = requires(const T& t){
  { t.data() } -> std::convertible_to<const void*>;
  { t.size() } -> std::convertible_to<std::size_t>;
};
```

`concept` 是给编译期类型判断起的名字。用它约束模板时，若实参不合适，诊断会指出未满足的具体要求。能使用 C++20 时，这是改善模板可读性和错误信息的好办法。

<a id="ch10"></a>

# 第 VIII 部　编译器与链接器如何实现模板

理解底层机制，才能解释这些特性的成本和一些看似奇怪的行为。

## 名称修饰，一个名字如何成为多个符号

C++ 可以重载 `f(int)`、`f(double)`，也能实例化 `mymax<int>`、`mymax<double>`。链接器看到的是一串符号名。编译器通过名称修饰把命名空间、参数类型、模板实参等编码进字符串。Linux、Android 和 macOS 上常用的 GCC 或 Clang 工具链遵循 Itanium C++ ABI 的相关规则。

试着手工解码练习 3.1 的整数实例。

```
_Z 5 mymax I i E T_ S0_ S0_
```

- `_Z` 是这种 ABI 下常见的 C++ 修饰名称前缀。
- `5mymax` 表示长度为 5 的名字 mymax。
- `I ... E` 包围模板实参，`i` 代表 int，组合起来是 `mymax<int>`。
- `T_` 表示返回类型是第一个模板参数。
- `S0_ S0_` 两次引用先前出现的类型，压缩重复内容。本例的两个形参最终都是 int。

所以 `_Z5mymaxIiET_S0_S0_` 对应 `int mymax<int>(int, int)`，与 `c++filt` 给出的结果一致。遇到 `undefined reference to _ZN3...` 一类链接错误，可以直接把符号传给 `c++filt`。

**图 09　符号名的修饰与还原**

- int mymax&lt;int&gt;(int,int) → 名称修饰 → \_Z5mymaxIiET\_S0\_S0\_
- \_Z5mymaxIiET\_S0\_S0\_ → c++filt 解码 → int mymax&lt;int&gt;(int,int)

## COMDAT 如何消除重复实例

回想 `nm` 列出的 `W`。如果 `a.cpp` 与 `b.cpp` 都使用 `mymax<int>`，两个目标文件中就可能各有一份定义。普通强符号通常会引发重复定义错误。模板实例常借助弱符号或 COMDAT，让链接器对相同的实例保留一份、丢弃重复项。这样多个翻译单元可以各自包含定义并生成代码。Java 一开始就只有一份擦除后的类，因此不需要对这些类型实例做相同处理。

## 实测代码膨胀

每个实参组合可能产生独立代码。准备 `bloat.cpp`，让它生成 200 个不同的非类型实参实例，并标注 `noinline`，方便观察独立函数。

```cpp
template<int N> __attribute__((noinline)) int f(int x){ return x*N + N; }
int main(){ int s=0; s += f<1>(s); s += f<2>(s); /* ... up to f<200>(s) ... */ return s; }
```

分别构建 200 个实例和只有一个实例的版本，再比较结果。

```
$ nm -C bloat_many | grep -c 'int f<'
200
$ nm bloat_many | grep '_Z1fILi100EEii'      # non-type param 100, mangled
0000000000001e80 W int f<100>(int)
$ size bloat_one; size bloat_many             # .text bytes
   text ...   ->  one:  1260
   text ...   ->  200: 11838
```

二进制里确有 200 个函数，`.text` 从 1260 字节增至 11838 字节，接近原来的十倍。Java 的擦除和 Go 的按形状共享避免了部分开销。在 Android 上，模板密集的原生代码可能增大 `.so`。因此要关注 `-Os`、剥离符号以及链接器的相同代码折叠（ICF，合并机器码相同的函数）。

## 用显式实例化控制成本

可以在一个 `.cpp` 中显式生成模板实例，在其他文件中只声明该实例，避免每个使用者都重复编译。

```cpp
// in a .cpp:  template class Box<int>;            // explicit instantiation definition
// in a .h:    extern template class Box<int>;     // explicit instantiation declaration
```

这样会牺牲一些纯头文件方案的灵活性，换来对编译时间和代码体积的控制。大型项目常把它用于频繁实例化的模板。

## 在 ELF 中找到它们

可用 `readelf -S` 和 `size` 逐项检查。

- **`.text`** 存放机器码，包括保留下来的 `mymax<int>` 和各个 `f<N>`。
- **`.rodata`** 存放只读数据，例如常量表和类型标签。含重定位的常量也可能进入其他节。
- **`.data` 与 `.bss`** 通常分别存放有初值的可写数据和零初始化数据。
- **符号表**记录名称和对应位置，`nm` 从中提取信息。虚函数表也有相应的符号，例如 `vtable for VImpl`。单靠 CRTP 无需引入该表。

**练习 8.1**　用 `readelf -S binary | grep -E 'text|rodata'` 检查节的大小。再将 poly 链接成程序，执行 `nm -C binary | grep -i vtable`，找出虚函数版本使用的表。

<a id="ch11"></a>

# 第 IX 部　缺点、陷阱和设计取舍

## 如何读懂模板报错

实例化深处的一个小错误可能引出整屏陌生类型。两阶段查找和单态化使问题常在具体实例化时显现。可以按下列顺序排查。

- 从头读起。第一条错误往往是根因，后续许多信息只是连锁反应。
- 找 `required from here` 或 `in instantiation of`，弄清实际传入的类型。
- 看到 `not a type` 或 `not a template`，检查是否漏了 `typename` 或 `template`。
- 尽早用 C++20 概念或带解释的 `static_assert` 报出清晰的原因。

## 只有声明却缺少定义的链接错误

前面提到，基类只声明了 `Function::Step`，如果派生类忘了定义，链接时可能出现下面的错误。

```
undefined reference to `sqlite::Function<Zstd>::Step(...)`
```

先检查 Zstd 是否提供了 Step，签名是否完全匹配。静态接口可以免去虚表分派，但有时要等到链接阶段才能发现遗漏，提示也不如纯虚函数直观。

## 编译时间和二进制体积

每个实例都可能单独编译、单独生成代码。对 Android 或 Perfetto 这样的大型工程，两项成本都要控制。实践中可以把不依赖模板参数的逻辑提取到普通基类，为常用类型显式实例化，精简头文件，让链接器合并相同代码。

## 为什么 Android 同时采用两种方案

- **擦除。** Java 共享实现，节省代码空间且运行时灵活。代价是基本类型需要装箱，无法直接创建 `new T[]`，边界上还有类型转换。
- **单态化。** C++ 和 Rust 可以为具体类型生成专门、可内联的实现，直接支持基本类型，代价是编译时间和二进制体积。

同一个 Android 应用就可能两者兼有。Kotlin 和 Java 在 ART 上采用擦除后的泛型，DEX 紧凑，支持即时和提前编译，但 `List<Integer>` 要装箱。NDK 和平台层 C++ 的动态库可能更大，却有机会在事件处理和图形热点中消除逐元素间接调用。不同约束下，选择自然不同。

**图 10　同一个 Android 应用中的两种泛型**

- ART 上的 Kotlin / Java → 泛型擦除 → DEX 紧凑，有装箱成本，运行时较灵活
- NDK 或平台 C++ → 模板单态化 → 共享库体积可能更大，容易内联，运行开销低

<a id="ch12"></a>

# 第 X 部　读懂 trace_processor，完成综合练习

## 读代码时反复做这几步

在 trace_processor 或现代 C++ 项目中打开模板文件，可按下图阅读。

**图 11　遇到 template<...> 时的阅读顺序**

- 派生类继承 Base&lt;Derived&gt;？ → 若是 CRTP，查看 kName、Step 和类型别名 → 追踪使用方 MakeFunctionRegistration&lt;T&gt;
- 否则有 typename... Ts 吗？ → 若有参数包，找出 ... → 按类型逐个展开
- 两者都没有 → 代入具体类型 → 按普通代码阅读

先识别 CRTP，列出 `kName`、`kArgCount`、`Step`、`UserData` 等静态接口，再找使用它们的辅助函数，把带省略号的参数包手工展开。这个方法适用于这里许多常见结构。

## 综合练习　亲手写一个微型函数注册表

把前面所学合在一起。下面的程序简化了 Perfetto 的函数注册机制，由 CRTP 基类提供静态接口，再由辅助模板读取。它能独立编译运行，文件名为 `capstone.cpp`。

```cpp
#include <cstdio>
#include <vector>

// The "SQLite-like" registration record and a tiny registry.
struct Registration { const char* name; int argc; int (*fn)(int); };
std::vector<Registration> g_registry;

// CRTP base exposing a static interface (name/argc/Run), like sqlite::Function.
template <typename Impl>
struct Function {
  // consumed generically below; Impl must provide kName, kArgCount, Run.
  static Registration Make() { return Registration{ Impl::kName, Impl::kArgCount, &Impl::Run }; }
};

// A concrete function, filling in the static interface.
struct Doubler : Function<Doubler> {
  static constexpr const char* kName = "double";
  static constexpr int kArgCount = 1;
  static int Run(int x){ return x * 2; }
};
struct Square : Function<Square> {
  static constexpr const char* kName = "square";
  static constexpr int kArgCount = 1;
  static int Run(int x){ return x * x; }
};

template <typename F> void Register(){ g_registry.push_back(F::Make()); }

int main(){
  Register<Doubler>();
  Register<Square>();
  for (const auto& r : g_registry)
    std::printf("%-7s argc=%d  f(5)=%d\n", r.name, r.argc, r.fn(5));
}
```

```
$ g++ -std=c++17 -O2 capstone.cpp -o capstone && ./capstone
double  argc=1  f(5)=10
square  argc=1  f(5)=25
```

对照真实代码来看。`Function<Impl>` 是 CRTP 基类，`Doubler` 和 `Square` 分别补齐 `kName`、`kArgCount`、`Run`。`Register<F>()` 通过 `F::Make()` 读取这些信息和函数地址，作用类似 `MakeFunctionRegistration<Zstd>`。注册信息由具体类型确定，遍历注册表时再通过保存的函数指针调用。理解这一结构，就有了阅读函数、聚合、表和插件机制的基础。

**练习 10.1　反汇编综合练习。** 运行 `nm -C capstone | grep -E 'Run|Make'`。检查 `Doubler::Run`、`Square::Run` 两个独立符号，以及未被优化掉时的两份 `Function<...>::Make` 实例。

## 一页回顾

- `javap` 让我们看到 Java 将 T 擦除为 Object，`nm` 与 `c++filt` 则展示了 `mymax<int>` 和 `mymax<double>` 两份实现。
- C 用裸内存，Java 在边界检查，Go 按形状共享，C# 保留类型信息并即时编译，C++ 与 Rust 按类型实例化。
- 模板按需生成代码，定义常在头文件中，分两阶段检查，相同实例可由 COMDAT 去重。
- 递归类型列表演化成参数包，`enable_if` 的部分用途被 `if constexpr` 和概念取代，难写的类型交给 `auto`。
- CRTP 让基类约定形式、派生类补齐实现。示例中 x86 的 `mov $0x2a`、ARM 的 `mov w0, #42` 对应虚函数版本的加载和间接调用。标准库、迭代器和 trace_processor 都有应用。
- 元编程用类型参与计算。特化实现特征，`fib(20)` 化作常量 6765，类型标签利用唯一地址，类型列表提供编译期索引。
- 了解名称修饰、COMDAT、ELF 和虚表后，就能解释 200 个实例为何让代码节从 1260 增至 11838 字节。
- 擦除有利于共享代码，单态化有利于针对具体类型优化。Android 的 ART 与 NDK 让你同时看到两套取舍。

## 下一步

你已经掌握读现代 C++ 模板的核心工具。接下来看看人们如何组合它们。数学库为什么能避免为 `a + b + c` 生成一连串临时对象？`std::function` 为什么能存放没有公共基类的 lambda、函数指针和函数对象？人们又是怎样发现模板能在编译期执行程序的？

先回到模板诞生以前，看看当时最迫切的需求。

<a id="ch13"></a>

# 第 XI 部　C++ 模板简史，最初要解决什么问题

前面讲了单态化、各类模板参数、参数包、CRTP 和编译期计算。现在要问的是，这整套机制为什么会出现？

模板经过几十年才成长为今天的形态。最初的设计针对 C 和早期 C++ 中两种令人头疼的做法。本章从这些做法的缺陷讲起，经过 Bjarne Stroustrup 的设计和后来的意外发现，一直讲到 C++20 的概念。每一步都对应一个具体问题。

## 模板出现之前（一）　预处理器宏

C 语言最早用预处理器宏实现一份代码适用多种类型。预处理器在真正的编译前执行文本替换，它不了解类型、变量和函数。`#define` 给一条替换规则命名。

下面是经典的二者取大宏。

```cpp
#include <cstdio>
#define MAX(a, b) ((a) > (b) ? (a) : (b))

int next_value() {
    static int n = 0;
    n = n + 1;
    printf("  next_value() called, returning %d\n", n);
    return n;
}

int main() {
    int x = 3, y = 7;
    printf("MAX(x, y) = %d\n", MAX(x, y));

    printf("--- now MAX(next_value(), 0) ---\n");
    int m = MAX(next_value(), 0);
    printf("m = %d\n", m);
    return 0;
}
```

靠文本替换，`MAX(a, b)` 可以处理 int、double、char 和任何支持 `>` 的类型。只要预处理器能粘贴文本，就用不着按类型另写版本。C 程序员常这样做。先看输出。

```
MAX(x, y) = 7
--- now MAX(next_value(), 0) ---
  next_value() called, returning 1
  next_value() called, returning 2
m = 2
```

`next_value()` 调用了两次，m 最终等于 2。宏第一个著名的陷阱叫作**重复求值**。在 `((a) > (b) ? (a) : (b))` 中，a 分别出现在比较位置和返回位置。预处理器把两处都换成函数调用。第一次得到 1，`1 > 0` 成立，于是选中的表达式又调用一次，得到 2。

普通函数调用中每个实参只求值一次。宏若重复使用实参，就可能重复递增计数器、推进迭代器或从队列弹出元素。代码外观和函数调用几乎一样，所以这类错误很难找。

第二个陷阱是宏自身没有类型检查。预处理器只管展开，展开后的代码可能完全偏离你的意图。

```cpp
#include <cstdio>
#define MAX(a, b) ((a) > (b) ? (a) : (b))

int main() {
    int    a = -1;
    unsigned b = 1;
    printf("MAX(-1, 1u) = %u\n", MAX(a, b));
    return 0;
}
```

```
MAX(-1, 1u) = 4294967295
```

求 −1 和 1 中的较大值，结果竟接近 43 亿。比较涉及有符号 int 和无符号 int。按 C 的通常算术转换规则，−1 先变成了最大的无符号整数。若函数要求两个形参属于同一类型，转换会更明确，或者在模板推导时直接报错。

第三个陷阱是**名字隔离**。卫生宏保证内部引入的名字不与外部名字冲突。C 预处理器没有这样的保证。以需要临时变量的交换宏为例。

```cpp
#include <cstdio>
#define SWAP(a, b) do { int tmp = (a); (a) = (b); (b) = tmp; } while (0)

int main() {
    int tmp = 5, other = 9;
    SWAP(tmp, other);   // expands to: int tmp = (tmp); ...  the inner tmp shadows ours
    printf("after SWAP(tmp, other): tmp=%d other=%d\n", tmp, other);
    return 0;
}
```

```
after SWAP(tmp, other): tmp=5 other=9
```

这一次交换看起来什么也没做。外部变量恰好也叫 tmp，与宏的局部变量重名。严格说，展开后的 `int tmp = (tmp);` 用新变量自己的不确定值初始化自身，可能触发未定义行为，不能依赖这个输出。函数有自己的作用域，可以隔离内部名字。

宏实现了通用性，也留下了重复求值、类型检查不足和名字冲突三个问题。模板的设计正要弥补这些缺陷。

## 模板出现之前（二）　void* 与 qsort

宏为每次使用粘贴一段代码。另一条路只写一份实现，把数据当作原始内存处理。代表就是 C 的 `qsort`。

`void*` 表示一段没有指明具体对象类型的地址。排序函数不知道元素有多大，也不知道如何比较，所以调用者还要提供元素大小和比较函数指针。函数指针存放函数地址，可据此间接调用。

```cpp
#include <cstdio>
#include <cstdlib>   // qsort

// A comparator for qsort must have this exact shape: it receives two
// const void* and must cast them back to the real type by hand.
int cmp_int(const void* a, const void* b) {
    int x = *(const int*)a;   // if you cast to the wrong type, it compiles anyway
    int y = *(const int*)b;
    return (x > y) - (x < y); // -1, 0, or +1 without overflow
}

int main() {
    int v[] = {5, 2, 9, 1, 7};
    int n = sizeof(v) / sizeof(v[0]);
    qsort(v, n, sizeof(v[0]), cmp_int);
    for (int i = 0; i < n; i++) printf("%d ", v[i]);
    printf("\n");
    return 0;
}
```

```
1 2 5 7 9
```

C 库的一份 `qsort` 确实能给很多类型排序，但成本也很具体。

1. **类型安全。** `cmp_int` 手工把 `const void*` 转为 `const int*`。没有人检查数组里是否真是 int。即使转换错了也可能编译成功，运行时却产生错误结果或崩溃。
2. **比较开销。** 每次比较通常都经过函数指针，编译器难以内联。`std::sort` 可以为比较器生成专门实现并内联，这可能使它在相同数据上更快。
3. **接口脆弱。** 数组元素类型、元素大小和指针转换三者全靠人来保持一致。

|技术|如何适用多种类型|代价|
|---|---|---|
|预处理宏|每次使用都替换文本|重复求值、缺乏类型约束和名字隔离|
|`void*` 与函数指针|把类型擦除成原始字节|手工转换、间接调用、类型风险|

理想的办法是只写一份源码，让编译器为用到的类型生成受检查、可以内联的版本。模板正是为此而生。

## 约 1988 至 1990 年，Stroustrup 引入参数化类型

C++ 的创造者 Bjarne Stroustrup 在 20 世纪 80 年代末探索“参数化类型”。模板约在 1990 年进入 C++，并见于当年的《带注释的 C++ 参考手册》。目标是让泛型容器和算法既类型安全，又具备手写代码的效率。

函数模板生成真正的函数。每个实参只求值一次，具体实例像普通函数一样接受类型检查，内部名字受作用域保护。保留具体类型也让比较器有机会内联，免去不安全的手工指针转换。

```cpp
#include <cstdio>

template <typename T>
T mymax(T a, T b) {
    return a > b ? a : b;
}

int main() {
    printf("%d\n", mymax(3, 7));        // T deduced as int
    printf("%.2f\n", mymax(2.5, 1.5));  // T deduced as double
    return 0;
}
```

```
7
2.50
```

`mymax(3, 7)` 的实参各求值一次，编译器生成经过检查的整数版本，优化器甚至可以把它内联并化简为一条指令。回头对比开头的 MAX 宏，就能逐项看到区别。

## 1994 年，Stepanov 和 STL 让泛型编程成为方法论

模板给了语言一种机制。Alexander Stepanov 用多年时间，先后在 Ada、Scheme 和 C++ 中探索一种思考方法，称为**泛型编程**。写算法时，只规定真正需要的抽象能力，满足要求的类型都能使用它。

排序并不依赖整数。算法需要遍历序列，还要能判断元素的先后。Stepanov 把成组的要求称为“概念”。当时这还是设计和文档里的术语。例如迭代器概念描述怎样在序列中移动，可比较概念描述如何用 `<` 排序。

Stepanov 和 Meng Lee 把这一思想落实为标准模板库 STL，1994 年获标准委员会采纳。今天使用的 `vector`、`map`、`sort`、`find` 和迭代器都承袭了这个结构。容器保存元素，迭代器表示位置，算法面向迭代器编写。于是同一个 `sort` 可以用于 vector、原生数组以及任何提供合适随机访问迭代器的新容器。它保留具体类型，比较操作也有机会内联。

1994 年，概念仍靠文档和程序员自觉遵守。传入不满足要求的类型，编译器照样尝试实例化，最后在库内部报出一长串错误。从形成共识到语言真正支持约束，前后用了 26 年。

## 1994 年，Unruh 意外揭示了模板的计算能力

同年，德国程序员 Erwin Unruh 在委员会会议上展示了一段故意无法编译的程序。编译器为了处理模板，被迫算出一系列素数，并把它们写在错误信息中。

实例化一个模板可以触发另一个实例化，还可以根据条件选择后续路径。递归加上选择，意味着模板实例化能表达一般计算。这是模板元编程的起点，也解释了为什么说模板系统在理论上具有图灵完备性。

语言已发生变化，这里用老式递归模板计算阶乘，把结果放进 `static const` 成员，重现当年让编译器“打印”结果的思路。

```cpp
#include <cstdio>

// Template metaprogramming, 1990s style: recursion via template
// instantiation, the "answer" stored in a static const member.
template <unsigned N>
struct Factorial {
    static const unsigned long value = N * Factorial<N - 1>::value;
};

template <>                       // base case: an explicit specialization
struct Factorial<0> {
    static const unsigned long value = 1;
};

int main() {
    // Computed entirely by the compiler; at runtime this is just a constant.
    printf("5! = %lu\n", Factorial<5>::value);
    printf("10! = %lu\n", Factorial<10>::value);
    return 0;
}
```

```
5! = 120
10! = 3628800
```

运行时没有乘法循环。编译器从 `Factorial<5>` 逐级实例化到 `Factorial<0>`，`main` 看到的 `Factorial<5>::value` 已是常量 120。接下来把结果当作模板实参，要求实例化一个只有声明、没有定义的类型，让答案出现在诊断中。

```cpp
template <unsigned N>
struct Factorial {
    static const unsigned long value = N * Factorial<N - 1>::value;
};
template <> struct Factorial<0> { static const unsigned long value = 1; };

template <unsigned long N> struct PrintAsError;   // declared, never defined

// Force the compiler to instantiate PrintAsError<120>, which has no body,
// so 120 shows up inside the diagnostic text.
PrintAsError<Factorial<5>::value> x;
```

用 g++ 编译后得到下面的结果。

```
error: aggregate 'PrintAsError<120> x' has incomplete type and cannot be defined
```

120 就在错误信息里，计算和输出都由编译器完成。Unruh 当年用素数展示的也是这一点。原本为容器设计的模板机制中，竟藏着一门可以在编译时运行的语言。

## 约 1995 年，Veldhuizen 把元编程用于性能优化

科学计算程序员 Todd Veldhuizen 证明了编译期计算可以让程序更快。他把模板元编程整理成有名称、有方法的技术，还提出了对数值程序影响深远的表达式模板。

向量相加 `a + b + c` 时，直观的 `+` 实现会先为 `a + b` 构造临时向量，再把它与 c 相加。多次分配、遍历和丢弃中间结果。数组很大时，额外的内存访问会主导运行时间。手写 C 循环却能一次遍历完成，所以数值程序员常被迫放弃简洁的算式。

Veldhuizen 让 `+` 返回一个小对象，只记住“a 加 b”。继续相加就得到一棵描述表达式的树，还没有分配中间数组。读取结果的第 i 项才计算该位置的和。编译器知道整棵树的类型，因而能把计算内联到一个循环中。

```cpp
#include <cstdio>
#include <cstddef>

// A tiny expression-template vector. The key idea: a + b does NOT compute
// anything or allocate a temporary. It builds a small object that REMEMBERS
// "a plus b", and the loop that reads element [i] does the addition then.

struct Vec {
    static const size_t N = 4;
    double data[N];
    double operator[](size_t i) const { return data[i]; }
    size_t size() const { return N; }
};

// An expression node holding two operands by reference.
template <typename L, typename R>
struct Sum {
    const L& l;
    const R& r;
    double operator[](size_t i) const { return l[i] + r[i]; }
    size_t size() const { return l.size(); }
};

template <typename L, typename R>
Sum<L, R> operator+(const L& l, const R& r) { return Sum<L, R>{l, r}; }

int main() {
    Vec a{{1, 2, 3, 4}}, b{{10, 20, 30, 40}}, c{{100, 200, 300, 400}};

    // a + b + c builds Sum<Sum<Vec,Vec>,Vec>, no temporaries, no loops yet.
    auto expr = a + b + c;

    // The single loop below is the only place additions happen.
    for (size_t i = 0; i < expr.size(); ++i)
        printf("%.0f ", expr[i]);
    printf("\n");
    return 0;
}
```

```
111 222 333 444
```

`expr` 的类型 `Sum<Sum<Vec, Vec>, Vec>` 就是 `a + b + c` 的编译期描述。整个过程无需生成中间向量。今天 Eigen、Blitz++ 等线性代数库仍使用这一思路。现代数值库和范围库的惰性求值、循环融合都能看到它的影子。

## 2001 年，Alexandrescu、Boost 与模板化设计

继 STL、编译期计算和表达式模板之后，模板开始用于软件架构。Andrei Alexandrescu 在《Modern C++ Design》中推广了**基于策略的设计**。

设想容器的边界检查、内存分配和线程安全各有几种选项。为每个组合单写一个类，数量会按各选项数的乘积增长。运行时多态可以通过虚函数替换行为，却可能产生间接调用并妨碍内联。

策略设计把每项行为表示为一个小类型，再把这些类型当作模板实参。编译器能把具体选择固化到生成的类中，内联后有的操作可以完全消失。

```cpp
#include <cstdio>

// Each "policy" is a small type plugged in as a template parameter.
struct LoudCheck { static void check(int i, int n) {
    if (i >= n) { printf("[LoudCheck] index %d out of range %d\n", i, n); }
}};
struct NoCheck   { static void check(int, int) {} };

template <typename BoundsPolicy>
struct Array {
    int data[4]; int n = 4;
    int get(int i) { BoundsPolicy::check(i, n); return data[i % n]; }
};

int main() {
    Array<LoudCheck> a{{10, 20, 30, 40}};
    printf("%d\n", a.get(1));
    a.get(9);                       // policy fires
    Array<NoCheck> b{{1, 2, 3, 4}};
    printf("%d\n", b.get(2));       // policy compiled away to nothing
    return 0;
}
```

```
20
[LoudCheck] index 9 out of range 4
3
```

`Array<LoudCheck>` 检查越界并报告，`Array<NoCheck>` 则能把检查完全消除。书中还普及了类型列表，让元程序遍历一串类型。今天看来，它正是可变参数包的手工前身。

1998 年成立的 Boost 汇集经过同行评审的 C++ 库，承担了许多试验工作。一个想法先在库里接受实际项目的检验，反复改进后才可能进入标准。智能指针、`bind`、`function`、类型特征以及概念相关机制都有这样的历史。

## 从 1994 到 2020，概念走过的漫长道路

人们很早就希望编译器检查 Stepanov 的概念。为什么直到 C++20 才实现？这段经历很能说明语言设计的难处。先看本章时间线。

**图 12　C++ 模板史上的里程碑**

- 1990 → Stroustrup 引入模板
- 1994 → Stepanov 的 STL 获标准委员会接纳，Unruh 用素数程序展示模板计算
- 1995 → Veldhuizen 提出表达式模板
- 2001 → Alexandrescu 系统介绍基于策略的设计
- 2009 → 概念从 C++0x 中撤下
- 2011 → C++11 发布，尚未包含概念
- 2020 → 概念正式进入 C++20

第一轮方案面向当时暂称 C++0x 的标准。大家原以为它会在 2009 年前后完成，后来推迟到 2011 年，成为 C++11。早期方案希望同时检查**调用者和模板函数体**。作者若用了约束没有保证的运算，编译器能够指出；调用者传错类型，也能在入口得到明确提示。为了让已有类型适配概念，方案还设计了概念映射等新语法。

2009 年 7 月，委员会决定从 C++0x 中撤下整个方案。设计庞大复杂，编译性能和标准发布时间都面临风险，参与者对强制检查的范围也没有达成一致。C++11 带来了可变参数模板和初版 `constexpr`，但距离 STL 获采纳已经 17 年，仍没有直接表达概念的语法。

难点有三项。第一，要检查模板函数体，编译器得仅凭抽象要求就验证尚未实例化的代码。第二，模板贯穿语言各处，方案必须兼容重载、特化、继承和大量依赖 SFINAE 的旧代码。第三，各方对检查应严格到何种程度意见不同，试图满足所有要求使方案日益庞大。

后来重启的 Concepts Lite 缩小了范围。它优先解决模板参数约束和可读的错误信息，保留普通的编译期布尔表达式作为基础，暂不完整验证函数体是否只用了约束保证的操作。方案先成为技术规范，经过实践，最终进入 C++20。下面让 `mymax` 只接受可以排序的类型。

```cpp
#include <cstdio>
#include <concepts>   // std::integral, std::convertible_to, etc.

// A concept is a named, compiler-checked predicate on types.
template <typename T>
concept Ordered = requires(T a, T b) {
    { a > b } -> std::convertible_to<bool>;   // "a > b must exist and be bool-ish"
};

template <Ordered T>          // only accept types that model Ordered
T mymax(T a, T b) { return a > b ? a : b; }

int main() {
    printf("%d\n", mymax(3, 7));
    return 0;
}
```

```
7
```

如今 `concept` 把当年的设计语言带进了编译器。给 `mymax` 传入没有 `>` 的 `NoCompare`，Clang 会这样报告。

```
note: candidate template ignored: constraints not satisfied [with T = NoCompare]
note: because 'NoCompare' does not satisfy 'Ordered'
```

一句 `does not satisfy Ordered` 就点明了未满足的要求。这就是 26 年努力带来的变化。过去许多 SFINAE 技巧都是为了模拟此类检查，现在语言本身可以表达它。

## 现代趋势，把更多工作移到编译期

Unruh 的素数、Veldhuizen 的循环融合、Alexandrescu 的策略内联和概念都有共同方向。早期要靠递归实例化和 `static const` 成员写计算，表达方式相当别扭。

现代代码可直接写普通函数，让 `constexpr` 求值器在编译时运行。对照前面的阶乘模板。

```cpp
#include <cstdio>

constexpr unsigned long factorial(unsigned n) {
    return n == 0 ? 1 : n * factorial(n - 1);
}

int main() {
    static_assert(factorial(5) == 120, "checked at compile time");
    printf("5! = %lu\n", factorial(5));
    return 0;
}
```

```
5! = 120
```

计算结果一样，写法却是初学者也能读懂的函数，`static_assert` 在编译期验证结果。C++14 放宽函数体限制，C++17 加入 `if constexpr`，C++20 允许有条件的编译期动态分配，并让更多标准库操作可参与常量求值。三十多年间，程序员从巧用模板间接计算，逐渐走向提前运行普通代码。

模板为解决宏和 `void*` 的痛点而生，意外发展出编译期编程能力，接着成为性能优化和软件设计工具，又经过四分之一个世纪才有了直接的概念检查。接下来回到每天都会用到的一项能力，让编译器替你推断类型。

<a id="ch14"></a>

# 第 XII 部　深入模板实参推导与 CTAD

写 `mymax(3, 7)` 时，编译器自己判断 T 是 int。省略尖括号里的参数，少写了很多重复信息，但也带来一类“这怎么编译不过”的问题。本章逐条验证推导规则，最后再解决 `std::pair<int, double>` 这样冗长的类名。

## 从函数实参推导

调用函数模板时没有指定类型参数，编译器就根据实参类型求出能与形参匹配的 T。两个整数对应两个 T，得到 T 为 int。

GCC 和 Clang 的内建字符串 `__PRETTY_FUNCTION__` 包含代入模板参数后的函数签名。打印它，就能看见编译器做出的选择。

```cpp
#include <cstdio>

template <typename T>
void show(T /*param*/) {
    // __PRETTY_FUNCTION__ is a gcc/clang built-in string naming the function,
    // with template parameters filled in, so we can SEE what T became.
    printf("%s\n", __PRETTY_FUNCTION__);
}

int main() {
    int i = 42;
    const int ci = 42;
    const int& ri = ci;

    show(i);    // T = int
    show(ci);   // T = int  (top-level const is stripped for by-value params)
    show(ri);   // T = int  (reference is stripped too)
    show(3);    // T = int
    return 0;
}
```

```
void show(T) [with T = int]
void show(T) [with T = int]
void show(T) [with T = int]
void show(T) [with T = int]
```

四次调用都打印 `T = int`。这揭示了按值推导中最重要的规则。

## 退化，去掉引用和顶层 const

普通 int、const int、const int& 传给 `show`，T 都是普通 int。形如 `T param` 的按值形参接收副本，推导时忽略引用和顶层的 const、volatile。C++ 的 volatile 涉及可观察的内存访问，不提供 Java volatile 的线程可见性保证。

道理很直接。原对象能不能改、是否通过引用访问，描述的都是原对象。函数得到独立副本后，可以修改自己的那一份。

**顶层**二字很重要。`const int*` 表示指向只读整数的指针，指针本身可以改指别处。复制指针不应使所指内容变得可写，所以 T 仍是 `const int*`。被丢掉的只是作用于副本本身的限定。

## 数组退化为指针，函数退化为函数指针

这条规则继承自 C。传给按值形参的数组会退化成首元素指针，长度随之丢失。函数则退化为函数指针。借助前面的打印方法观察 T。

```cpp
#include <cstdio>

template <typename T>
void by_value(T param) { printf("by_value:  %s\n", __PRETTY_FUNCTION__); }

template <typename T>
void by_ref(T& param)  { printf("by_ref:    %s\n", __PRETTY_FUNCTION__); }

int main() {
    int arr[5] = {1, 2, 3, 4, 5};
    by_value(arr);   // T = int*   (array-to-pointer decay; the size 5 is lost)
    by_ref(arr);     // T = int[5] (a reference to an array keeps the size)
    return 0;
}
```

```
by_value:  void by_value(T) [with T = int*]
by_ref:    void by_ref(T&) [with T = int [5]]
```

按值接收数组，T 是 `int*`。这就是为什么在此类函数内部用 `sizeof` 算不出原始数组长度。改用 `T&` 后，引用直接绑定到数组，T 保留为 `int[5]`。库若想在编译期获取数组大小，就可以这样避免退化。

下面把按值参数的推导过程画出来。

**图 13　按值传参时，如何得到 T**

- 实参类型 → 去掉引用 → 去掉顶层 const 和 volatile → 数组和函数按相应规则退化为指针 → 得到 T

## 非推导语境，编译器什么时候拒绝反推

推导像在解一道方程，寻找能让形参类型与实参匹配的 T。有时需要倒着执行一次类型计算，标准明确规定这些位置不参与推导，称为**非推导语境**。

典型形参是 `typename std::vector<T>::iterator`。已知 T 很容易得到迭代器类型，但拿到某个迭代器类型却未必能唯一确定 T。不同特化可能共用迭代器类型。因此这种限定名中，位于 `::` 左侧的嵌套名称说明符不参与推导。

```cpp
#include <vector>

// The compiler cannot run std::vector<T>::iterator "backwards": given some
// iterator type, there is no way in general to recover T. So T here is a
// NON-DEDUCED CONTEXT, and the call below fails.
template <typename T>
void takes_iter(typename std::vector<T>::iterator it) { (void)it; }

int main() {
    std::vector<int> v = {1, 2, 3};
    takes_iter(v.begin());   // ERROR: cannot deduce T
    return 0;
}
```

```
error: no matching function for call to 'takes_iter(std::vector<int>::iterator)'
```

编译器知道 `v.begin()` 返回什么，只是按规则不会由它反推出 T。解决办法是明确告诉编译器 T 是什么。

```cpp
#include <vector>
#include <cstdio>
template <typename T>
void takes_iter(typename std::vector<T>::iterator it) { printf("%d\n", *it); }
int main() {
    std::vector<int> v = {1, 2, 3};
    takes_iter<int>(v.begin());   // supply T = int ourselves
    return 0;
}
```

```
1
```

## 何时必须或值得显式指定模板实参

第一种情况就是刚才的非推导语境。写 `takes_iter<int>(...)` 可以直接解决。

第二种情况是**推导冲突**。`mymax` 的两个形参共享一个 T，传入 int 和 double 会给出相互矛盾的答案。

```cpp
template <typename T> T mymax(T a, T b) { return a > b ? a : b; }
int main() { return (int)mymax(3, 7.5); }
```

```
error: no matching function for call to 'mymax(int, double)'
```

显式指定类型，也就确定了实参向什么类型转换。

```cpp
#include <cstdio>
template <typename T>
T mymax(T a, T b) { return a > b ? a : b; }
int main() {
    printf("%.1f\n", mymax<double>(3, 7.5));  // tell the compiler T = double
    return 0;
}
```

```
7.5
```

`mymax<double>` 固定了 T，整数字面量 3 随后可以转为 3.0。推导失败时可以这样补足信息，推导可行但你需要另一类型时也能主动指定。

## C++17 的类模板实参推导

函数模板早就能从调用实参推导类型。过去的类模板即使从构造参数就能看出类型，也得在尖括号里再写一遍。

```cpp
std::pair<int, double> p1{1, 2.0};   // pre-C++17: types written out by hand
```

既写了 1 和 2.0，又得重复输入 int 和 double。C++17 引入类模板实参推导（Class Template Argument Deduction，CTAD），允许只写类模板名，让编译器从初始化实参推导类型。

```cpp
#include <utility>
#include <cstdio>
#include <typeinfo>

int main() {
    // Before C++17 you had to spell out the types:
    std::pair<int, double> p1{1, 2.0};
    // C++17 CTAD: the class template arguments are deduced from the initializer.
    std::pair p2{1, 2.0};              // deduced as std::pair<int, double>
    printf("%d %.1f\n", p2.first, p2.second);
    printf("same type as p1: %s\n",
           typeid(p1) == typeid(p2) ? "yes" : "no");
    return 0;
}
```

```
1 2.0
same type as p1: yes
```

比较 `typeid` 可以验证 `std::pair p2{1, 2.0}` 与手写的 p1 类型完全相同。编译器根据构造函数形成一组假想的函数模板，称为推导指引，再对它们使用普通函数模板的推导规则。很多时候隐式生成的指引就够用了。

## 编写自己的推导指引

如果自动推导得不到期望类型，可以加一条像函数签名一样的指引，箭头指向希望得到的类型。例如从 C 字符串构造包装器时，希望它拥有 `std::string`，避免只保存 `const char*`。

```cpp
#include <cstdio>
#include <string>

template <typename T>
struct Box {
    T value;
    Box(T v) : value(v) {}
};

// Without a guide, Box b{"hello"} would deduce T = const char* (the array
// decays to a pointer). This guide overrides that: build from a C-string,
// store a std::string instead.
Box(const char*) -> Box<std::string>;

int main() {
    Box b1{42};        // implicit guide: T = int
    Box b2{"hello"};   // our guide: T = std::string
    printf("%d, length of b2.value = %zu\n", b1.value, b2.value.size());
    return 0;
}
```

```
42, length of b2.value = 5
```

`Box(const char*) -> Box<std::string>` 的意思是，若用 `const char*` 构造 Box，就推导为 `Box<std::string>`。这样 `b2.value` 真正拥有字符串，调用 `.size()` 得到 5。删除指引，数组就会退化成指针，指针没有这个成员。

```cpp
#include <string>
template <typename T> struct Box { T value; Box(T v):value(v){} };
int main() { Box b{"hello"}; return b.value.size(); }  // ERROR
```

```
error: request for member 'size' in 'b.Box<const char*>::value',
which is of non-class type 'const char*'
```

错误中甚至印出了 `Box<const char*>`，可以直接看到 CTAD 原本选了什么。标准库也提供推导指引，例如从一对迭代器构造 `std::vector` 时，指引帮助确定元素类型。

## 陷阱与取舍

CTAD 碰上花括号初始化，有时会产生意料之外的结果。

```cpp
#include <vector>
#include <cstdio>
#include <typeinfo>

int main() {
    std::vector v1{1, 2, 3};        // std::vector<int>, three elements
    std::vector v2{v1};             // SURPRISE: copy of v1 -> vector<int>, NOT vector<vector<int>>
    std::vector v3{v1, v1};         // now it IS vector<vector<int>>, two elements

    printf("v2 is vector<int>?          %s (size %zu)\n",
           typeid(v2) == typeid(std::vector<int>) ? "yes" : "no", v2.size());
    printf("v3 is vector<vector<int>>?  %s (size %zu)\n",
           typeid(v3) == typeid(std::vector<std::vector<int>>) ? "yes" : "no", v3.size());
    return 0;
}
```

```
v2 is vector<int>?          yes (size 3)
v3 is vector<vector<int>>?  yes (size 2)
```

看 `std::vector v2{v1}`。花括号里有一个 `vector<int>`，你也许期待得到只含一个向量的嵌套容器。实际采用了复制推导，v2 是 v1 的副本，类型仍为 `vector<int>`，有三个整数。改成 `v3{v1, v1}` 后，两个参数无法对应单参数复制构造，于是得到含两个元素的 `vector<vector<int>>`。从一项改为两项，连容器类型也变了。

推导减少了重复书写，类型变化时也更容易维护，却可能隐藏这种上下文差异。常见且明确的情形可以放心使用推导。若结果类型很重要又难以一眼确定，例如 `mymax<double>` 或可能混淆复制与嵌套的花括号初始化，就显式写出来。

至此，从按值退化、非推导语境到 CTAD 的指引，编译器如何推断你省略的模板实参已经清楚了。

<a id="ch15"></a>

# 第 XIII 部　值类别、移动语义与完美转发

前面讲的模板、推导和参数包在这一章汇合。我们的目标是完美转发，让泛型函数把实参继续交给下一层，避免额外复制。先从复制到底复制了什么说起。

## Java 开发者为什么很少考虑这个问题

Java 中非基本类型的变量持有对象引用。`String b = a;` 复制引用，a 和 b 指向同一对象。向方法传递对象时同样复制引用。没有引用可达的对象最终由垃圾回收器回收。

C++ 中，`std::vector<int>` 变量本身就是向量对象。它直接保存指向堆缓冲区的指针、大小和容量等管理信息，并拥有缓冲区。离开作用域时，析构函数释放缓冲区。这样资源的归属和释放时机很明确。

这种选择带来一个容易被 Java 程序员忽略的后果。按值复制 vector 会复制每个元素，得到独立存储。下面实际验证。

## 让对象自己报告复制和移动

本章反复使用小类 `Tracked`。它拥有一个 `std::vector<int>`，每当自身被复制或移动时，都会打印一条消息。

```cpp
#include <cstdio>
#include <vector>

// A tracked heap-owning type: prints every copy and move.
struct Tracked {
    int id;
    std::vector<int> buffer;               // owns a heap allocation

    Tracked(int i, std::size_t n) : id(i), buffer(n, 0) {
        std::printf("Tracked %d: constructed with %zu ints\n", id, n);
    }
    Tracked(const Tracked& other) : id(other.id), buffer(other.buffer) {
        std::printf("Tracked %d: COPIED (duplicated %zu ints)\n",
                    id, buffer.size());
    }
    ~Tracked() { }
};

// Takes its argument BY VALUE, so the caller's object is copied in.
void use(Tracked t) {
    std::printf("  inside use(): got object %d with %zu ints\n",
                t.id, t.buffer.size());
}

int main() {
    Tracked a(1, 1000);
    std::printf("passing 'a' by value:\n");
    use(a);                                 // copies a's 1000-int buffer
    return 0;
}
```

先界定几个术语。

- **构造函数**负责创建对象。`Tracked(int, std::size_t)` 是例子里的普通构造函数。
- **复制构造函数**从已有对象构造副本，常见签名是 `Tracked(const Tracked&)`。本例复制 `other.buffer`，向量为新缓冲区分配内存，再复制全部元素。
- **按值传参**让形参成为独立对象。`void use(Tracked t)` 接收值，调用 `use(a)` 时会把 a 复制到 t。
- **`std::size_t`** 是常用于大小和索引的无符号整数类型。相应的 `printf` 格式为 `%zu`。

使用 `g++ -std=c++17` 编译运行，结果如下。

```
Tracked 1: constructed with 1000 ints
passing 'a' by value:
Tracked 1: COPIED (duplicated 1000 ints)
  inside use(): got object 1 with 1000 ints
```

一句 `use(a)` 悄悄复制了一千个整数。调用点看不出多少代价。习惯 Java 的读者可能以为只传了一个引用，在这里却复制了整个堆缓冲区。对象越大、循环越多，代价越明显。本章的目标是在安全的情况下消除这类重复工作，让每个调用点都能自然受益。

## 1　复制带来的问题

有时确实需要两个互相独立的对象，此时复制很合理。问题出在无需两个副本的时候，尤其是临时对象。

假设函数按值返回 Tracked，调用者接收其内容后，短命的临时对象随即销毁。若先完整复制缓冲区，转眼又释放原件，所有复制都白做了。何不直接把缓冲区交给目标，让临时对象放下所有权？目标接管指针，元素一个也不用复制。

**移动语义**就来自这项观察。对象即将结束使用时，可以转交其资源。要让泛型程序安全表达这一点，先得有精确的办法分辨表达式何时可以作为移动来源。

## 2　理解值类别

每个 C++ 表达式除了类型，还有**值类别**。类型告诉我们它是 int 还是 vector，值类别则涉及它是否标识特定对象、资源是否可以被复用。

先掌握两大类。**左值**通常标识一个有身份、可继续使用的对象，例如变量名。“左”来自传统的赋值语句左侧，但只读变量同样是左值。**右值**常是计算结果或按值返回的临时值。对本例的普通表达式，可以试试内建取地址运算符 `&`。这是帮助理解的简便办法，遇到位域或重载运算符等情况要回到正式规则。

```cpp
#include <cstdio>

int square(int x) { return x * x; }

int main() {
    int a = 5;      // 'a' is an lvalue: it names a storage location
    int b = 3;      // 'b' is an lvalue too

    int c = a + b;  // 'a + b' is an rvalue: a temporary with no name
    c = square(a);  // 'square(a)' returns by value -> an rvalue temporary

    // You can take the address of an lvalue:
    int* p = &a;    // fine, 'a' has an address
    std::printf("a=%d c=%d, &a=%p\n", a, c, (void*)p);

    // int* q = &(a + b);   // ERROR: cannot take address of an rvalue
    // int* r = &square(a); // ERROR: cannot take address of an rvalue
    return 0;
}
```

输出如下。

```
a=5 c=25, &a=0x7fff88239fb4
```

注释掉的两行故意无法编译。a 是左值，`&a` 合法。`a + b` 和 `square(a)` 产生无名的右值，编译器拒绝直接写 `&(a + b)`。

**图 14　初步判断值类别的经验方法**

- 通常能用内建 & 取址 → 有稳定身份的对象表达式 → 通常是左值
- 即将销毁的临时结果 → 通常是右值 → 可考虑转移其资源

图中的“可以接管资源”把我们带到下一节。普通左值可能还会用到，函数不能擅自拿走它的内容。临时对象的资源却常能放心转交。

还有一个细节。对具名对象调用 `std::move` 也会得到右值，准确地说是将亡值（xvalue）。原对象仍然存在，也有地址。右值因此应理解为允许选择移动操作的一种表达式类别。

## 3　移动语义，转交资源

用右值构造新对象时，希望目标接管源对象的缓冲区。C++11 为此引入了右值引用和移动构造函数。

### 右值引用

`T&` 给已有对象起别名。对于已经确定的普通对象类型 T，`T&&` 是只能绑定到右值的右值引用。函数可以借此表明它愿意接收可被移动的对象。

### 移动构造函数

`Tracked(Tracked&&)` 是移动构造函数。当从右值初始化且该重载最合适时，编译器会选择它。例子中通过 `std::move(other.buffer)` 让成员向量的移动构造接管缓冲区，避免逐元素复制。

留意 `noexcept`。它承诺移动时不会抛异常。标准容器重新分配内存时，为了维护异常安全，若移动可能抛出且类型可复制，就可能优先复制。能够履行这一承诺时应标注它。

```cpp
#include <cstdio>
#include <vector>
#include <utility>   // std::move

struct Tracked {
    int id;
    std::vector<int> buffer;

    Tracked(int i, std::size_t n) : id(i), buffer(n, 0) {
        std::printf("Tracked %d: constructed with %zu ints\n", id, n);
    }
    // Copy: duplicate the buffer.
    Tracked(const Tracked& other) : id(other.id), buffer(other.buffer) {
        std::printf("Tracked %d: COPIED (%zu ints duplicated)\n",
                    id, buffer.size());
    }
    // Move: steal the buffer. 'noexcept' matters (containers rely on it).
    Tracked(Tracked&& other) noexcept
        : id(other.id), buffer(std::move(other.buffer)) {
        std::printf("Tracked %d: MOVED (buffer stolen, no duplication)\n", id);
    }
    ~Tracked() { }
};

Tracked makeOne() {
    return Tracked(2, 500);   // returns by value -> an rvalue
}

int main() {
    Tracked a(1, 1000);

    std::printf("\n[1] copy-construct from an lvalue:\n");
    Tracked b = a;            // 'a' is an lvalue -> COPY

    std::printf("\n[2] construct from a function-return rvalue:\n");
    Tracked c = makeOne();    // rvalue -> MOVE (or elided)

    std::printf("\n[3] std::move(a): cast lvalue to rvalue -> MOVE:\n");
    Tracked d = std::move(a); // now 'a' is moved-from (valid but unspecified)

    std::printf("\nafter move, a.buffer.size() = %zu\n", a.buffer.size());
    return 0;
}
```

### std::move 本身只是转换

`std::move` 把表达式转换为指向同一对象的右值引用，使重载决议有机会选择移动构造函数。真正接管资源的是随后执行的构造函数。把它记成 `rvalue_cast`，就不容易误解它的职责。

第 [3] 行的 a 是左值，直接传递通常会复制。`std::move(a)` 改变表达式的值类别，继而由移动构造函数接管缓冲区。编译运行。

```
Tracked 1: constructed with 1000 ints

[1] copy-construct from an lvalue:
Tracked 1: COPIED (1000 ints duplicated)

[2] construct from a function-return rvalue:
Tracked 2: constructed with 500 ints

[3] std::move(a): cast lvalue to rvalue -> MOVE:
Tracked 1: MOVED (buffer stolen, no duplication)

after move, a.buffer.size() = 0
```

**[1]** 从 a 构造 b。a 仍是可继续使用的有名左值，复制构造函数复制了一千个整数。

**[2]** 用 `makeOne()` 构造 c。你可能在等 MOVED，实际却只看见 constructed。这是**复制消除**。此处直接返回纯右值 `Tracked(2, 500)`，C++17 要求结果直接构造在 c 的存储位置，连移动都省去。`-fno-elide-constructors` 也无法关闭这种保证。若要观察返回时的移动，可以改为 `Tracked r(2, 500); return r;`。这种具名返回值优化称为 NRVO，可用上述选项关闭。

**[3]** 源对象与目标类型都和 [1] 相同，唯一区别在于加入 `std::move`。这次零复制，输出还显示 a 的缓冲区大小变为 0。

### 被移动之后的状态

除非另有规定，标准库对象被移动后处于**有效但状态未指定**的状态。它能安全析构，也能重新赋值，但不能假设它一定为空或保留某个值。实用原则是转移资源以后，先给源对象重新赋值，再依赖它的具体内容。后面的反例会故意违反这一原则。

## 4　泛型中间层带来的难题

真实程序会通过工厂、包装器、容器的 `emplace` 或 `std::make_unique` 来构造对象。这些辅助函数先接收参数，再把它们传给构造函数。

设想一个创建 Widget 的工厂。希望它和调用者直接构造 Widget 一样。传进左值时，应允许调用者保留原对象；传进右值时，要能移动临时对象。工厂必须保留每个参数原来的**值类别**。在有转发引用以前，精确覆盖每一种情况需要大量重载。

```cpp
#include <cstdio>
#include <string>
#include <utility>

struct Widget {
    std::string a, b;
    Widget(std::string x, std::string y) : a(std::move(x)), b(std::move(y)) {}
};

// To preserve lvalue-vs-rvalue for TWO parameters without forwarding refs,
// you need one overload per combination: 2^2 = 4 overloads.
Widget make(const std::string&  x, const std::string&  y) { return Widget(x, y); }
Widget make(const std::string&  x,       std::string&& y) { return Widget(x, std::move(y)); }
Widget make(      std::string&& x, const std::string&  y) { return Widget(std::move(x), y); }
Widget make(      std::string&& x,       std::string&& y) { return Widget(std::move(x), std::move(y)); }

int main() {
    std::string name = "lvalue-name";
    Widget w = make(name, std::string("temp"));  // picks (const&, &&)
    std::printf("w.a=%s w.b=%s\n", w.a.c_str(), w.b.c_str());
    return 0;
}
```

输出如下。

```
w.a=lvalue-name w.b=temp
```

左值 name 被复制，临时字符串被移动。每个参数都可能需要 `const T&` 或 `T&&`，两个参数就有 4 种组合，三个有 8 种，N 个有 `2^N` 种。这就是重载数量的指数增长。

`std::make_unique` 能接收任意多个、任意类型的实参。连 N 都不知道，怎么写出所有重载？解决它的语言机制是转发引用。

**图 15　逐一重载为何不可行**

- N 个参数各有左值和右值两种情况 → 共需 2 的 N 次方个重载
- 2 个参数需 4 个 → 3 个需 8 个 → 5 个需 32 个 → 可变参数无法穷举

## 5　转发引用与引用折叠

普通位置的 `T&&` 表示右值引用。但当无额外 cv 限定的 T 正在该形参位置做模板推导时，`T&&` 是**转发引用**。Scott Meyers 也称之为万能引用。它既能绑定左值又能绑定右值，还会记录当初绑定的是哪一种。两条规则共同实现了这一点。

### 规则一　如何为 T&& 推导 T

对于 `template<class T> void f(T&& x)`，有一项特殊推导规则。

- 传入类型为 U 的左值，T 推导为 `U&`。
- 传入类型为 U 的右值，T 推导为 `U`。

两者的差异把调用者的值类别编码进了 T。只要观察 T 是否为左值引用，就能恢复原来的信息。

### 规则二　引用折叠

把推导出的 T 代入 `T&&`，可能间接形成多重引用。虽然不能直接这样书写，模板替换却会产生这种组合。只要其中有一个左值引用，结果就是左值引用。只有两个都是右值引用时才保留右值引用。

|替换形成的组合|折叠结果|
|---|---|
|`U& &`|`U&`|
|`U& &&`|`U&`|
|`U&& &`|`U&`|
|`U&& &&`|`U&&`|

把两条规则合在一起。传入 int 左值，T 是 `int&`，`int& &&` 折叠为 `int&`。传入 int 右值，T 是 int，形参成为 `int&&`。只写一个形参就能准确接收两种实参。下面用程序打印推导结果。

```cpp
#include <cstdio>
#include <type_traits>

// A forwarding reference: T&& where T is DEDUCED from the argument.
// Reference collapsing then decides what the parameter type becomes:
//   pass an lvalue  -> T deduces to 'int&', and int& && collapses to int&
//   pass an rvalue  -> T deduces to 'int',  and the parameter stays int&&
template <class T>
void probe(T&& x) {
    (void)x;
    if (std::is_lvalue_reference<T>::value)
        std::printf("  deduced T = int&   -> parameter is int&  (bound an lvalue)\n");
    else
        std::printf("  deduced T = int    -> parameter is int&& (bound an rvalue)\n");
}

int main() {
    int a = 42;
    std::printf("probe(a)  [lvalue]:\n");  probe(a);
    std::printf("probe(99) [rvalue]:\n");  probe(99);
    return 0;
}
```

输出如下。

```
probe(a)  [lvalue]:
  deduced T = int&   -> parameter is int&  (bound an lvalue)
probe(99) [rvalue]:
  deduced T = int    -> parameter is int&& (bound an rvalue)
```

`<type_traits>` 里的 `std::is_lvalue_reference<T>` 在编译时检查 T 是否为左值引用。传变量 a 得到 `int&`，判断为真。传字面量 99 得到 int，判断为假。保存在 T 中的差别正是下一节 `std::forward` 的依据。

**图 16　转发引用 T&& 如何记住值类别**

- 传入 U 型左值 → T 推导为 U& → 形参折叠为 U&
- 传入 U 型右值 → T 推导为 U → 形参为 U&&

## 6　std::forward 和完美转发

包装器内的形参有名字，单独使用名字 `arg` 时，表达式就是左值。即使它声明为右值引用，直接传下去仍可能触发复制。原来的值类别保存在 T 中，但只写 arg 体现不出这个区别。

`std::forward<T>(arg)` 是根据 T 作出的条件转换。

- 若 T 是左值引用，结果是左值，下一层可以复制。
- 若 T 是普通对象类型，原实参为右值，结果仍是右值，下一层可以移动。

`std::move` 总是进行右值转换。用它表示“我用完这个对象了，可以接管资源”。`std::forward<T>` 则表示“请按它传进来时的样子继续传递”。

现在可以写自己的 `make_unique`。用可变参数包接收转发引用，再把每一项传给 T 的构造函数。

```cpp
#include <cstdio>
#include <vector>
#include <utility>
#include <memory>

struct Tracked {
    int id;
    std::vector<int> buffer;
    Tracked(int i, std::size_t n) : id(i), buffer(n, 0) {
        std::printf("Tracked %d: constructed with %zu ints\n", id, n);
    }
    Tracked(const Tracked& o) : id(o.id), buffer(o.buffer) {
        std::printf("Tracked %d: COPIED (%zu ints)\n", id, buffer.size());
    }
    Tracked(Tracked&& o) noexcept : id(o.id), buffer(std::move(o.buffer)) {
        std::printf("Tracked %d: MOVED\n", id);
    }
};

// A factory like std::make_unique: it must construct a T from whatever
// arguments it is handed, preserving each argument's value category.
template <class T, class... Args>
std::unique_ptr<T> my_make_unique(Args&&... args) {
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
}

struct Holder {
    Tracked t;
    explicit Holder(Tracked x) : t(std::move(x)) {}
};

int main() {
    Tracked lv(1, 100);

    std::printf("\n[A] forward an lvalue -> should COPY:\n");
    auto h1 = my_make_unique<Holder>(lv);

    std::printf("\n[B] forward an rvalue -> should MOVE:\n");
    auto h2 = my_make_unique<Holder>(Tracked(2, 100));

    std::printf("\n[C] forward std::move(lv) -> should MOVE:\n");
    auto h3 = my_make_unique<Holder>(std::move(lv));

    std::printf("\ndone (%p %p %p)\n", (void*)h1.get(), (void*)h2.get(), (void*)h3.get());
    return 0;
}
```

慢慢读 `std::forward<Args>(args)...`。展开时，每个实参都配上它自己的推导类型，独立恢复值类别。这三行就覆盖了第 4 节中 `2^N` 个重载的组合。

```
Tracked 1: constructed with 100 ints

[A] forward an lvalue -> should COPY:
Tracked 1: COPIED (100 ints)
Tracked 1: MOVED

[B] forward an rvalue -> should MOVE:
Tracked 2: constructed with 100 ints
Tracked 2: MOVED
Tracked 2: MOVED

[C] forward std::move(lv) -> should MOVE:
Tracked 1: MOVED
Tracked 1: MOVED
```

**[A]** 传入左值 lv。工厂将其作为左值转发，初始化 Holder 的按值形参 x 时产生一次 COPIED。随后 `t(std::move(x))` 将 x 移入成员，打印 MOVED。调用者保留 lv，因此这一次复制有必要。

**[B]** 传入临时对象 `Tracked(2, 100)`。初始化 x 时移动一次，从 x 到成员 t 又移动一次。没有复制，缓冲区经形参一路转给了成员。

**[C]** 调用前 `std::move(lv)` 已把表达式转换成右值，所以结果与 [B] 相同。之后 lv 已被移动，程序不再依赖其内容。

“完美”的含义是目标构造函数收到的值类别和调用者提供的一致，中间层没有额外引入复制。

**图 17　完美转发路径**

- 传入左值或临时对象 → Args&& 通过 Args 记录类别 → std::forward&lt;Args&gt; 恢复类别 → 构造函数可复制左值、移动右值

## 7　四个常见陷阱

### 陷阱一　只有在当前位置推导 T，T&& 才可能是转发引用

若类型已固定，或 T 包在另一个类型中，通常得到的仍是普通右值引用。

```cpp
#include <string>
#include <vector>

// NOT a forwarding reference: std::string is a concrete type, nothing is
// deduced. This is a plain rvalue reference and binds ONLY to rvalues.
void takesRvalue(std::string&&) {}

// ALSO not a forwarding reference: T is deduced, but the parameter is
// std::vector<T>&&, not plain T&&. Reference collapsing never kicks in,
// so this too binds only to rvalue vectors.
template <class T>
void takesRvalueVec(std::vector<T>&&) {}

int main() {
    std::string s = "hi";
    std::vector<int> v;

    takesRvalue(std::string("temp"));  // OK: rvalue
    takesRvalue(s);                    // ERROR: cannot bind lvalue to string&&

    takesRvalueVec(std::vector<int>{}); // OK: rvalue
    takesRvalueVec(v);                  // ERROR: cannot bind lvalue vector
    return 0;
}
```

这段程序故意编译失败。两条错误验证了上面的规则。

```
error: cannot bind rvalue reference of type 'std::string&&' to lvalue of type 'std::string'
error: cannot bind rvalue reference of type 'std::vector<int>&&' to lvalue of type 'std::vector<int>'
```

`std::string&&` 已经固定类型，拒绝左值 s。`std::vector<T>&&` 虽然能推导元素类型 T，形参整体却不符合直接的 `T&&` 形式，因此也拒绝左值 v。

### 陷阱二　漏写 std::forward，移动悄悄变成复制

包装器内的具名形参是左值。直接向下传递，即使原来是右值，也可能产生复制。程序照常运行，编译器通常不会警告。

```cpp
#include <cstdio>
#include <vector>
#include <utility>

struct Tracked {
    int id;
    std::vector<int> buffer;
    Tracked(int i, std::size_t n) : id(i), buffer(n, 0) {}
    Tracked(const Tracked& o) : id(o.id), buffer(o.buffer) {
        std::printf("Tracked %d: COPIED\n", id);
    }
    Tracked(Tracked&& o) noexcept : id(o.id), buffer(std::move(o.buffer)) {
        std::printf("Tracked %d: MOVED\n", id);
    }
};

void sink(Tracked t) { std::printf("  sink got %d\n", t.id); }

// BUG: forgot std::forward. Inside the function, 'arg' is a NAMED variable,
// therefore an lvalue, even though it may bind to an rvalue. So this copies.
template <class T>
void wrapper_bad(T&& arg) { sink(arg); }

// FIXED: std::forward restores the original value category.
template <class T>
void wrapper_good(T&& arg) { sink(std::forward<T>(arg)); }

int main() {
    std::printf("wrapper_bad(rvalue):\n");
    wrapper_bad(Tracked(1, 10));     // COPY, even though we passed a temporary
    std::printf("wrapper_good(rvalue):\n");
    wrapper_good(Tracked(2, 10));    // MOVE, as intended
    return 0;
}
```

输出如下。

```
wrapper_bad(rvalue):
Tracked 1: COPIED
  sink got 1
wrapper_good(rvalue):
Tracked 2: MOVED
  sink got 2
```

两次传入相同形式的右值，`wrapper_bad` 仅因漏写 `std::forward` 就由移动退化成复制。热路径中的这种隐性成本尤其值得留意。

### 陷阱三　同一变量转发两次，可能使用已被移动的对象

如果第一个接收者已移动资源，第二次转发时，面对的就是已被移动的源对象。

```cpp
#include <cstdio>
#include <vector>
#include <utility>

struct Tracked {
    int id;
    std::vector<int> buffer;
    Tracked(int i, std::size_t n) : id(i), buffer(n, 0) {}
    Tracked(const Tracked& o) : id(o.id), buffer(o.buffer) {
        std::printf("Tracked %d: COPIED\n", id);
    }
    Tracked(Tracked&& o) noexcept : id(o.id), buffer(std::move(o.buffer)) {
        std::printf("Tracked %d: MOVED (size now %zu)\n", id, o.buffer.size());
    }
};

void a(Tracked) {}
void b(Tracked) {}

// BUG: forwards the SAME argument twice. The first forward moves out of it,
// leaving it empty; the second forward then moves an already-gutted object.
template <class T>
void broken(T&& x) {
    a(std::forward<T>(x));   // moves x's guts into a()
    b(std::forward<T>(x));   // x is moved-from here: b() gets an empty object
}

int main() {
    Tracked t(1, 5);
    std::printf("size before broken(): %zu\n", t.buffer.size());
    broken(std::move(t));
    std::printf("size after  broken(): %zu (guts gone)\n", t.buffer.size());
    return 0;
}
```

输出如下。

```
size before broken(): 5
Tracked 1: MOVED (size now 0)
Tracked 1: MOVED (size now 0)
size after  broken(): 0 (guts gone)
```

第一次移动把 x 的大小降为 0。第二次没有可转移的数据，b 得到空对象。代码编译通过，运行结果却不符合预期。对于可能被消费的参数，通常只在最后一次使用时转发一次。

### 陷阱四　转发引用构造函数可能抢走复制构造

只有一个 `T&&` 形参的构造函数几乎能匹配任何单实参调用，甚至可能比编译器生成的复制构造函数更匹配。

```cpp
#include <cstdio>
#include <string>
#include <utility>

struct Person {
    std::string name;

    // A greedy forwarding-reference constructor: binds to ALMOST anything.
    template <class T>
    explicit Person(T&& n) : name(std::forward<T>(n)) {
        std::printf("templated ctor ran\n");
    }
};

int main() {
    Person p("Ada");        // fine: builds name from a string literal
    std::printf("p.name=%s\n", p.name.c_str());

    // The trap: direct-copying a Person. The template is a BETTER match than
    // the compiler-generated copy constructor (which takes const Person&),
    // because 'p' is a non-const lvalue and T&& binds it exactly as Person&.
    // So this line tries to build a std::string FROM a Person -> compile error.
    // Uncomment to see it fail:
    //   Person q(p);
    // (Copy-init "Person q = p;" is spared only because the template here is
    //  'explicit'; direct-init still selects it. Drop 'explicit' and even
    //  "Person q = p;" gets hijacked.)
    return 0;
}
```

按当前写法编译运行，输出如下。

```
templated ctor ran
p.name=Ada
```

取消 `Person q(p);` 的注释后编译失败。p 是非常量 Person 左值。复制构造要求 `const Person&`，需要加上 const。模板却能推导出 `T = Person&`，精确匹配。重载决议选中了模板，接下来它试图用 Person 构造 `std::string`。

```
error: no matching function for call to 'std::string::basic_string(Person&)'
```

实际工程应约束构造函数，排除 Person 本身或其派生类型。C++20 用 `requires`，较早标准可以用 `std::enable_if`。遇到单参数转发引用构造函数，要格外留意它参与哪些重载。

## 8　何时值得使用完美转发

完美转发允许一个小函数转交数量和类型都不确定的实参，保持调用者原来的复制或移动意图。`std::make_unique`、`std::make_shared`、`emplace_back` 和大量泛型工厂都依赖它。采用时也要考虑三个成本。

- **可读性。** 读懂 `template<class... Args> void f(Args&&... args)` 和 `g(std::forward<Args>(args)...)` 需要本章的背景。两个普通重载的意图往往一目了然。
- **诊断。** 参数不合适时，错误可能从转发链深处的库代码冒出来。概念能改善提示，但固定签名更容易在入口拒绝错误调用。
- **重载交互。** 正如第四个陷阱所示，转发引用可能抢走复制构造或其他重载的调用。

若只有一两个已知类型的参数，提供 `const T&` 和 `T&&` 重载通常更清晰。参数数量或类型确实开放，或者库的职责就是无额外开销地转交参数时，再使用完美转发。

请记住意图。`std::move` 是“我允许你接管”，`std::forward` 是“保持原样往下传”。

<a id="ch16"></a>

# 第 XIV 部　SFINAE 与检测惯用法，在编译期询问类型

## 如何按类型支持的操作选择代码

模板为具体类型生成代码。若生成什么代码取决于类型能做什么，该如何表达？

例如 `report(x)` 遇到容器就打印 `x.size()`，遇到 int 就执行其他操作。在 Java 中可能会用 `instanceof Collection` 或反射，在运行时检查。C++ 希望在编译期完成选择，让 int 的实例根本不包含非法成员调用。

同类问题还有“能像函数那样调用吗”“有名为 `value_type` 的嵌套类型吗”“能和自己相加吗”。本章从用了多年的 SFINAE 开始，再看 C++20 概念怎样直接表达要求。

## 为什么直觉写法行不通

普通的 `if (has_size(x)) x.size();` 无法解决问题。两个分支都得能编译，对 int 调用 size 在编译时就会失败。

另一种设想是写两个重载，一个处理容器，另一个兜底。要让它工作，编译器必须在缺少 size 时悄悄跳过容器版本。这就是 SFINAE 提供的机制。

## 直观理解 SFINAE

SFINAE 是 Substitution Failure Is Not An Error 的缩写，意为**替换失败并非错误**。尝试函数模板候选时，将实参代入声明的直接语境。若替换产生非法类型或表达式，该候选退出，编译器继续考察其余重载。

关键在于失败的位置。例如返回类型或形参类型引用了 `T::value_type`，而 T 没有该成员，候选就会被移走。函数体内部的错误另当别论。

这条规则原本让编译器可以尝试多个候选，避免一次不匹配中断整个重载决议。后来人们发现，可以刻意设计只对某些类型有效的签名，从而在编译期选择路径。

下面有两个 `describe` 重载。优先版本在返回类型里提到了 `T::value_type`，兜底版本使用优先级很低的 C 风格省略号参数。

```cpp
#include <iostream>
#include <string>

// Preferred candidate: the extra `int` parameter makes it rank ABOVE the
// `...` version during overload resolution. Its return type mentions
// `typename T::value_type`. If T has no nested value_type, substituting T
// here is ill-formed -- but because the failure is in the signature (the
// "immediate context"), the candidate is silently discarded, not an error.
template <typename T>
auto describe(const T&, int) -> decltype(typename T::value_type{}, void()) {
    std::cout << "T has a value_type\n";
}

// Fallback candidate: `...` (a C-style ellipsis parameter) ranks LOWEST,
// so it only wins when the preferred candidate was removed by SFINAE.
template <typename T>
void describe(const T&, ...) {
    std::cout << "T has no value_type\n";
}

int main() {
    std::string s = "hi";   // std::string::value_type is char
    int n = 42;             // int has no nested value_type

    describe(s, 0);
    describe(n, 0);
}
```

用 `g++ -std=c++11 s1_sfinae.cpp` 编译运行。

```
T has a value_type
T has no value_type
```

`std::string::value_type` 是 char，优先版本有效，int 形参又比省略号更匹配，所以它胜出。对 int 而言，`int::value_type` 无效，只剩下兜底版本。两个调用的路径都在编译期确定。

注意 `decltype(a, b)`。这里操作数处于不求值语境。内建逗号运算符左侧的 a 只检查合法性，结果类型取右侧的 b。于是可以用一个表达式做检测，另一个表达式指定返回类型。

**图 18　SFINAE 与重载决议**

- 用 T 调用 describe → 将 T 代入各候选签名 → 检查优先候选是否有效
- 代入成功则保留，失败则移除 → 从剩余候选中选出最佳匹配 → 实例化并调用

## std::enable_if 让布尔条件决定候选是否存在

每次检测都写 int 和省略号两个版本很繁琐。C++11 标准库用 `std::enable_if` 表达“只有这个布尔条件成立才启用重载”。实现非常短。

```cpp
#include <iostream>
// The entire definition of enable_if. When Cond is true, ::type exists (= T).
// The primary template has NO ::type at all, so naming it is a failure.
template <bool Cond, typename T = void>
struct enable_if {};                 // no ::type here
template <typename T>
struct enable_if<true, T> { using type = T; };   // ::type only when Cond==true

template <typename T>
typename enable_if<sizeof(T) >= 4, const char*>::type
label(T) { return "4 bytes or more"; }

int main() { std::cout << label(0) << '\n'; }
```

用 `g++ -std=c++11 s12_enableif_impl.cpp` 编译，输出 `4 bytes or more`。关键在偏特化。只有 Cond 为真时，`enable_if<Cond, T>` 才有等于 T 的成员类型 `::type`。为假时落入主模板，签名中读取缺失的 type 导致替换失败，候选退出。

下面换用标准库的 `std::enable_if` 和类型特征，按实参类别挑选重载。

```cpp
#include <iostream>
#include <type_traits>

// enable_if<Cond, T> has a member ::type equal to T only when Cond is true.
// When Cond is false it has NO ::type, so any attempt to name
// `typename enable_if<false, T>::type` is a substitution failure.

// Overload for integer types only.
template <typename T>
typename std::enable_if<std::is_integral<T>::value, void>::type
print_kind(T v) {
    std::cout << v << " is an integer\n";
}

// Overload for floating-point types only.
template <typename T>
typename std::enable_if<std::is_floating_point<T>::value, void>::type
print_kind(T v) {
    std::cout << v << " is a floating-point number\n";
}

int main() {
    print_kind(7);      // int    -> integral overload
    print_kind(3.14);   // double -> floating-point overload
}
```

用 `g++ -std=c++11 s2_enable_if.cpp` 编译运行。

```
7 is an integer
3.14 is a floating-point number
```

传入 7 时，`std::is_integral<int>::value` 为真，第一个重载得到合法的 void 返回类型。浮点特征为假，第二个重载没有可用的 type，于是退出。每次调用恰好剩一个候选。第 XV 部会从头实现类似的特征。

## void_t 与检测惯用法

`enable_if` 接受布尔条件，而“能否调用 size”问的是一个表达式是否合法。C++17 的 `std::void_t` 可以把这个问题包装成可重复使用的真假特征，这就是**检测惯用法**。

这个别名模板把任何合法的类型列表都映射为 void。

```cpp
template <typename...> using void_t = void;
```

它提供了一个让替换可能失败的位置。传入 `decltype(某个表达式)` 时，若表达式有效就得到 void，否则依赖它的候选会因替换失败退出。下面构造通用的 `has_size<T>`。

```cpp
#include <iostream>
#include <string>
#include <vector>
#include <type_traits>

// void_t maps ANY well-formed list of types to void. Its only job is to be
// a place where a substitution can fail. (C++17 provides std::void_t; this
// is exactly how it is defined.)
template <typename...>
using void_t = void;

// Primary template: the "default" answer is false.
template <typename T, typename = void>
struct has_size : std::false_type {};

// Partial specialization: chosen ONLY when the expression inside
// decltype(...) is valid, i.e. when T has a .size() member we can call.
// If it is invalid, substitution fails, this specialization drops out,
// and we fall back to the primary template above.
template <typename T>
struct has_size<T, void_t<decltype(std::declval<T>().size())>>
    : std::true_type {};

int main() {
    std::cout << std::boolalpha;
    std::cout << "vector: " << has_size<std::vector<int>>::value << '\n';
    std::cout << "string: " << has_size<std::string>::value << '\n';
    std::cout << "int:    " << has_size<int>::value << '\n';
}
```

用 `g++ -std=c++17 s3_voidt.cpp` 编译运行。

```
vector: true
string: true
int:    false
```

这是阅读早期模板库时值得记住的形态。主模板第二个参数默认为 void，继承 `false_type`。偏特化则在该位置放入 `void_t<decltype(待检查表达式)>`。表达式合法时它化为 void，匹配实际请求的 `has_size<T, void>`，得到 `true_type`。表达式非法时偏特化无法形成，回到主模板。

`std::declval<T>()` 允许在不求值语境中构造一个假想表达式，用于探测成员调用，不必真正创建对象或调用构造函数。

**图 19　检测 has_size<T>**

- 尝试偏特化，size() 表达式有效 → void\_t 得到 void，匹配偏特化 → 继承 true\_type
- 表达式无效 → 偏特化代入失败，退回主模板 → 继承 false\_type

## 表达式 SFINAE

把探测表达式的 `decltype` 直接放在函数声明中，就是表达式 SFINAE。它让函数只在某个表达式能编译时参与选择。下面的函数能获取大小时就报告，否则让其他候选接手。

```cpp
#include <iostream>
#include <vector>

// Expression SFINAE: put a decltype of the very expression we care about
// into the return type. If the call `c.size()` would not compile, the
// return type is ill-formed and THIS overload is removed. The extra `int`
// parameter (vs `...` below) breaks the tie so the good overload ranks first.

template <typename C>
auto sized_report(const C& c, int) -> decltype(c.size(), void()) {
    // decltype's operand is unevaluated, so the comma operator's left side
    // `c.size()` is only checked for validity (never run); decltype yields the
    // type of the right side, void(), so the declared return type is void.
    std::cout << "size is " << c.size() << '\n';
}

template <typename C>
void sized_report(const C&, ...) {
    std::cout << "no size available\n";
}

int main() {
    std::vector<int> v{1, 2, 3};
    sized_report(v, 0);
    sized_report(42, 0);
}
```

用 `g++ -std=c++11 s4_exprsfinae.cpp` 编译运行。

```
size is 3
no size available
```

## 进一步演化为 C++20 概念

为表达“T 有 size”，刚才动用了主模板、偏特化、`void_t`、`declval` 和真假类型继承。长期以来这是模板库的常用办法，但意图容易被实现细节掩盖。C++20 的概念把编译期布尔判断命名，并允许直接附加到模板上。下面重写相同的检测与分派。

```cpp
#include <iostream>
#include <vector>
#include <concepts>

// A concept is a named, boolean, compile-time predicate over types.
// `requires (T c) { ... }` lists expressions that must be well-formed.
template <typename T>
concept HasSize = requires(const T& c) {
    c.size();   // must be a valid expression for T
};

// Constrain the function directly. Read it as: "for any T that HasSize".
template <HasSize T>
void sized_report(const T& c) {
    std::cout << "size is " << c.size() << '\n';
}

// A second overload for everything else. `!HasSize` is a valid constraint.
template <typename T>
    requires (!HasSize<T>)
void sized_report(const T&) {
    std::cout << "no size available\n";
}

int main() {
    std::vector<int> v{1, 2, 3};
    sized_report(v);
    sized_report(42);
}
```

用 `g++ -std=c++20 s5_concept.cpp` 编译，得到相同结果。

```
size is 3
no size available
```

`concept HasSize = requires(const T& c) { c.size(); };` 可以直接读成“给定常量引用 c，如果 `c.size()` 合法，T 就满足 HasSize”。`HasSize<T>` 与 `!HasSize<T>` 互斥，每次恰有一个约束成立。requires 块只检查所列表达式能否编译，不会执行它们。

更大的收益在于诊断。假如仅有一个受约束的 `need_size` 重载，而调用者传入了不合适的类型，先看旧式 SFINAE 的结果。

```
error: no matching function for call to 'need_size(int)'
   5 | int main() { need_size(42); }
      |              ~~~~~~~~~^~~~
note: candidate: 'template<class T> decltype ((c.size(), void())) need_size(const T&)'
note:   template argument deduction/substitution failed:
note: In substitution of '... need_size(const T&) [with T = int]':
error: request for member 'size' in 'c', which is of non-class type 'const int'
```

编译器先说没有匹配函数，要翻到替换提示的末尾才能看见原因。实际项目可能每个被排除的重载都有一大段说明。再看概念版本。

```
error: no matching function for call to 'need_size(int)'
note: candidate: 'template<class T>  requires  HasSize<T> void need_size(const T&)'
note:   constraints not satisfied
note:   required for the satisfaction of 'HasSize<T>' [with T = int]
note:   in requirements with 'const T& c' [with T = int]
note: the required expression 'c.size()' is invalid
```

它直接点名 `HasSize<T>`，并说明要求的 `c.size()` 表达式无效。候选仍然会退出重载决议，但错误是用作者定义的概念说出来的。

## 陷阱与取舍

**直接语境。** SFINAE 只处理替换时直接语境中的失败。函数体出错，或替换间接引发的深层实例化出错，常常会成为硬错误。应把要检测的 `decltype(x.size())` 放在适当的声明位置。仅仅在普通函数体中调用它，无法让该候选自动退出。

**重载歧义。** 两个同样可行且同样匹配的重载会产生歧义。常用 int 对省略号或标签层级建立优先级。概念的约束若构成可识别的包含关系，编译器可以优先选择约束更强的候选。

**难懂的错误。** `void_t` 检测器写错时，报错可能在标准库头文件深处。维护 C++11/14 工程要给这类诊断留出时间。

**选择。** C++20 中优先使用可读、可组合、容易诊断的概念。旧工具链、历史代码和标准库中仍有大量 `enable_if` 与 `void_t`。即使自己写概念，也要能读出旧代码在检测什么。

<a id="ch17"></a>

# 第 XV 部　元函数、模板模板参数和索引序列

## 元函数的约定，以类型参与计算

上一部频繁使用 `std::is_integral<T>::value` 和 `std::enable_if<C, T>::type`。它们遵循同一套约定。

- 输出类型的元函数用成员别名 `::type` 表示结果，写作 `typename SomeTrait<Args...>::type`。
- 输出编译期值的元函数用静态成员 `::value` 表示结果，写作 `SomeTrait<Args...>::value`。

类模板实例本身是一个类型，不能像普通函数那样直接返回结果。统一成员名可以使特征相互组合，也便于泛型代码以一致的方式读取结果，就像大家约定访问器都叫 getX 一样。

基础组件 `std::integral_constant` 把编译期值包装成类型。下面从头实现它，以及 `true_type`、`false_type` 和 `is_same`。

```cpp
#include <iostream>

// integral_constant wraps a compile-time value as a TYPE. Every specialization
// carries the value in ::value and can convert to it. This is the shared base
// the whole traits library is built on. (std::integral_constant is identical.)
template <typename T, T V>
struct integral_constant {
    static constexpr T value = V;
    using value_type = T;
    constexpr operator T() const noexcept { return V; }  // implicit -> V
};

using true_type  = integral_constant<bool, true>;
using false_type = integral_constant<bool, false>;

// is_same<A,B>::value is true only when A and B are the exact same type.
// Primary template: default answer is false.
template <typename A, typename B>
struct is_same : false_type {};
// Partial specialization: matches only when both arguments are identical.
template <typename A>
struct is_same<A, A> : true_type {};

int main() {
    std::cout << std::boolalpha;
    std::cout << "true_type::value = " << true_type::value << '\n';
    std::cout << "is_same<int,int>       = " << is_same<int, int>::value << '\n';
    std::cout << "is_same<int,long>      = " << is_same<int, long>::value << '\n';
    std::cout << "is_same<char,char>     = " << is_same<char, char>::value << '\n';
}
```

`g++ -std=c++11 s6_intconst.cpp` 的输出如下。

```
true_type::value = true
is_same<int,int>       = true
is_same<int,long>      = false
is_same<char,char>     = true
```

`true_type` 和 `false_type` 分别是 `integral_constant<bool, true>` 与 `integral_constant<bool, false>`。`is_same` 示范了值特征的典型写法。主模板给出默认答案，偏特化处理特殊情形。这里，只有两个实参确实为同一类型时，才能匹配 `is_same<A, A>`。前面手写的 `is_pointer`，以及 `is_integral`、`is_const` 等许多特征都可以沿用这个思路。理解一种特征的结构，就能读懂许多同类写法。

## std::conditional 在编译期选择类型

用 `constexpr` 布尔值就可以在编译期选择一个值。如果要选择类型呢？`std::conditional<Cond, A, B>::type` 相当于两个分支都是类型的 `if`。条件成立时结果是 `A`，否则为 `B`。自己实现时只需写出两种情况。

```cpp
#include <iostream>
#include <type_traits>
#include <typeinfo>

// std::conditional<Cond, A, B>::type is A when Cond is true, else B.
// It is a compile-time `if` that chooses a TYPE. Built like this:
template <bool Cond, typename A, typename B>
struct my_conditional { using type = A; };          // Cond == true
template <typename A, typename B>
struct my_conditional<false, A, B> { using type = B; }; // Cond == false

// Pick the smallest signed integer that can hold a given number of bytes.
template <int Bytes>
using int_for = typename my_conditional<(Bytes <= 4), int, long long>::type;

int main() {
    int_for<2> small = 5;   // -> int
    int_for<8> big  = 5;    // -> long long
    std::cout << "sizeof int_for<2> = " << sizeof(small) << '\n';
    std::cout << "sizeof int_for<8> = " << sizeof(big)   << '\n';
    std::cout << std::boolalpha
              << "int_for<2> is int: "
              << std::is_same<int_for<2>, int>::value << '\n';
}
```

`g++ -std=c++11 s7_conditional.cpp` 的输出如下。

```
sizeof int_for<2> = 4
sizeof int_for<8> = 8
int_for<2> is int: true
```

主模板定义 `::type = A`，针对 `false` 的特化将其改成 `B`。编译器按照布尔值匹配模板，我们再用 `::type` 读出结果。`int_for<N>` 就用它来选择足以容纳 N 个字节的整数类型。

## 标签分派，让重载选择实现

除了布尔值和类型选择，还有一种比 `enable_if` 和概念都早的编译期分支技术，叫作**标签分派**。把选项编码为空的标签类型，每个标签写一个重载，交给普通的重载决议处理。整个过程用不到 SFINAE 或偏特化。

标准库迭代器是经典例子。迭代器通过标签声明类别。`vector` 的随机访问迭代器带有 `std::random_access_iterator_tag`，能以 O(1) 的代价跳转。`std::forward_iterator_tag` 表示可逐步前进的迭代器。`list` 的双向迭代器也支持逐步前进。通用的 `advance` 应当能跳就跳，只能逐步走时再循环。

```cpp
#include <iostream>
#include <vector>
#include <list>
#include <iterator>

// Tag dispatch: instead of one function with a runtime `if`, we write several
// overloads, each taking a different empty "tag" type, and let overload
// resolution pick the right one at compile time.

// The standard library already tags every iterator with a category type,
// e.g. std::random_access_iterator_tag and std::forward_iterator_tag.

template <typename It>
void advance_impl(It& it, int n, std::random_access_iterator_tag) {
    std::cout << "random-access: jump in O(1)\n";
    it += n;                       // only valid for random-access iterators
}

template <typename It>
void advance_impl(It& it, int n, std::forward_iterator_tag) {
    std::cout << "forward: step " << n << " times in O(n)\n";
    while (n-- > 0) ++it;          // the only option for a list iterator
}

// Public entry point: read the iterator's category and pass a tag VALUE,
// which selects the matching overload above.
template <typename It>
void my_advance(It& it, int n) {
    typename std::iterator_traits<It>::iterator_category tag;
    advance_impl(it, n, tag);
}

int main() {
    std::vector<int> v{10, 20, 30, 40};
    auto vit = v.begin();
    my_advance(vit, 2);
    std::cout << "vector now at " << *vit << '\n';

    std::list<int> l{10, 20, 30, 40};
    auto lit = l.begin();
    my_advance(lit, 2);
    std::cout << "list now at " << *lit << '\n';
}
```

`g++ -std=c++11 s8_tagdispatch.cpp` 的输出如下。

```
random-access: jump in O(1)
vector now at 30
forward: step 2 times in O(n)
list now at 30
```

`my_advance` 通过 `std::iterator_traits` 查出类别，构造对应的标签对象并作为额外参数传入。重载决议按第三个参数选择 `advance_impl`。对 `list` 迭代器不合法的 `it += n` 只出现在不会为它实例化的重载里。目标和 SFINAE 一样，都要让无效操作离开最终生成的代码。标签可以继承更通用的标签，形成逐级回退的关系，报错也往往比 `enable_if` 易读。

## 模板模板参数，让调用者选择容器

到目前为止，参数或为类型（`typename T`），或为值（`int N`）。第三种参数接收模板本身。设想一个创建并填充容器的函数，调用者可选用 `std::vector` 或 `std::list`。元素类型是 `T`，尚未指定元素类型的 `std::vector` 仍是等待实参的模板。要把它作为参数传入，就要用**模板模板参数**。

`template <class...> class C` 看上去像一段模板声明，可以读作“参数 C 是一个接受一组类型实参的类模板”。

```cpp
#include <iostream>
#include <vector>
#include <list>

// A template-template parameter lets a template take another TEMPLATE (not a
// finished type) as an argument. Here C is "any class template taking type
// arguments", such as std::vector or std::list -- not std::vector<int>, but
// std::vector itself. The `class...` says C's own parameter list is a pack,
// which matters because std::vector actually has two parameters (T and an
// allocator) even though we usually write just one.

template <template <class...> class C, typename T>
C<T> make_filled(const T& value, int n) {
    C<T> out;
    for (int i = 0; i < n; ++i) out.push_back(value);
    return out;
}

template <typename Container>
void print(const Container& c) {
    for (const auto& x : c) std::cout << x << ' ';
    std::cout << '\n';
}

int main() {
    auto v = make_filled<std::vector>(7, 3);   // C = std::vector, T = int
    auto l = make_filled<std::list>('x', 4);   // C = std::list,   T = char
    print(v);
    print(l);
}
```

`g++ -std=c++17 s9_ttp.cpp` 的输出如下。

```
7 7 7 
x x x x 
```

`make_filled<std::vector>(7, 3)` 把模板 `std::vector` 传给 `C`，由 `7` 推导出 `T` 为 `int`，在内部构造 `C<T>`，即 `std::vector<int>`。`class...` 很重要。`vector` 还有一个分配器参数，旧规则下仅接受一个类型的 `template <class> class C` 无法匹配。类型参数包可以兼容不同数目的类型参数。

## 再看参数包，如何生成下标

`typename... Ts` 可以容纳任意数目的模板实参，`...` 可以展开它们。转发参数时这已足够。但要把元组各元素传给函数，就需要依次取出第 0、1、…、N−1 个元素。我们想得到一个可与数据同步展开的下标包。

这就是**索引序列技巧**。`std::index_sequence<Is...>` 是携带一组编译期整数的类型，本身不含数据，也不执行计算。`std::make_index_sequence<N>` 生成 `index_sequence<0, 1, ..., N-1>`。辅助函数接收这个包，再将其展开。

```cpp
#include <iostream>
#include <utility>
#include <cstddef>

// std::index_sequence<Is...> is just a type carrying a pack of compile-time
// numbers. std::make_index_sequence<N> builds index_sequence<0,1,...,N-1>.
// We receive that pack in a helper and expand it however we need.
template <std::size_t... Is>
void show(std::index_sequence<Is...>) {
    // Print each index, shown here as a C++17 fold expression `((expr), ...)`.
    // Pre-C++17 you would use the initializer-list trick instead.
    ((std::cout << Is << ' '), ...);
    std::cout << '\n';
}

int main() {
    show(std::make_index_sequence<5>{});   // prints 0 1 2 3 4
}
```

`g++ -std=c++17 s11_indices.cpp` 的输出如下。

```
0 1 2 3 4 
```

`make_index_sequence<5>{}` 生成类型为 `index_sequence<0,1,2,3,4>` 的对象。传给 `show` 时，编译器推导出 `Is... = 0,1,2,3,4`。现在这组数有了名字，既可与其他参数包一起展开，也可用来逐项取值。后者正是元组的关键。

**图 20　用索引序列展开元组**

- make\_index\_sequence&lt;N&gt; → index\_sequence&lt;0, …, N−1&gt; → 推导出 Is... → 展开 get&lt;Is&gt;(t)... → 以所有元素调用 f

## 综合实例，动手实现一个小型元组

下面把参数包和下标结合起来。`Tuple` 保存多个不同类型的值，`get<I>()` 访问指定元素，`tuple_apply` 则一次把所有元素传给函数。标准库的 `std::tuple` 与 `std::apply` 也用到了这些思想。

存储结构采用递归。`Head, Tail...` 对应一个 `Head` 和一个由 `Tail...` 组成的更小元组，直到空元组为止。`get<I>` 沿尾部前进 I 步。`tuple_apply` 生成 `make_index_sequence<N>`，再把 `get<Is>(t)...` 展开成完整实参列表。

```cpp
#include <iostream>
#include <string>
#include <utility>   // std::index_sequence, std::make_index_sequence
#include <cstddef>   // std::size_t

// ---- A recursive tuple: store one element (head) plus a smaller tuple ----
template <typename... Ts>
struct Tuple {};                       // empty case: no members

template <typename Head, typename... Tail>
struct Tuple<Head, Tail...> {
    Head head;
    Tuple<Tail...> tail;
    Tuple(Head h, Tail... t) : head(h), tail(t...) {}
};

// ---- get<I>: walk `I` steps down the tail, then return the head ----
template <std::size_t I>
struct Getter {
    template <typename Head, typename... Tail>
    static auto& get(Tuple<Head, Tail...>& t) {
        return Getter<I - 1>::get(t.tail);   // recurse into the tail
    }
};
template <>
struct Getter<0> {
    template <typename Head, typename... Tail>
    static Head& get(Tuple<Head, Tail...>& t) { return t.head; }
};
template <std::size_t I, typename... Ts>
auto& get(Tuple<Ts...>& t) { return Getter<I>::get(t); }

// ---- how many elements? a value-metafunction over the tuple type ----
template <typename T> struct tuple_size;
template <typename... Ts>
struct tuple_size<Tuple<Ts...>>
    : std::integral_constant<std::size_t, sizeof...(Ts)> {};

// ---- tuple_apply: call f with EVERY element as separate arguments ----
// The indices trick: make_index_sequence<N> hands us a pack 0,1,...,N-1.
// Expanding get<Is>(t)... turns that index pack into f(get<0>(t), get<1>(t)...).
// std::forward<F> relays the callable without adding a copy (see the
// perfect-forwarding chapter); it preserves whether f is an lvalue or rvalue.
template <typename F, typename... Ts, std::size_t... Is>
auto apply_impl(F&& f, Tuple<Ts...>& t, std::index_sequence<Is...>) {
    return f(get<Is>(t)...);
}
template <typename F, typename... Ts>
auto tuple_apply(F&& f, Tuple<Ts...>& t) {
    return apply_impl(std::forward<F>(f), t,
                      std::make_index_sequence<sizeof...(Ts)>{});
}

int main() {
    Tuple<int, double, std::string> t(42, 3.5, "hi");

    std::cout << "get<0> = " << get<0>(t) << '\n';
    std::cout << "get<2> = " << get<2>(t) << '\n';
    std::cout << "size   = " << tuple_size<decltype(t)>::value << '\n';

    // Mutate through the reference get returns.
    get<0>(t) = 100;

    auto sum = tuple_apply(
        [](int a, double b, const std::string& c) {
            std::cout << "callback got: " << a << ", " << b << ", " << c << '\n';
            return a + b;
        },
        t);
    std::cout << "sum = " << sum << '\n';
}
```

`g++ -std=c++17 s10_tuple.cpp` 的输出如下。

```
get<0> = 42
get<2> = hi
size   = 3
callback got: 100, 3.5, hi
sum = 103.5
```

跟踪 `tuple_apply`。元组有三个元素，`sizeof...(Ts)` 为 3，`make_index_sequence<3>{}` 生成类型为 `index_sequence<0,1,2>` 的对象。传入 `apply_impl`，形参 `std::index_sequence<Is...>` 推导出 `Is... = 0,1,2`。于是 `get<Is>(t)...` 展开为 `get<0>(t), get<1>(t), get<2>(t)`，恰好就是 lambda 所需的三个实参。这就是用编译期生成的下标驱动数据展开。`std::tuple`、`std::apply`、`std::make_from_tuple`、`std::visit` 等标准库工具中，都能见到参数包和索引序列的配合。

## 陷阱与取舍

**简写。** `typename Trait<T>::type` 写起来很长。C++14 增加了 `_t` 别名模板，如 `std::conditional_t<C, A, B>`。C++17 增加了 `_v` 变量模板，如 `std::is_same_v<A, B>`。本部用完整形式展示原理，新代码可优先写 `std::is_same_v<int, int>`。

**编译时间和递归深度。** 递归的 `Tuple` 和 `Getter` 容易理解，每深入一层都会实例化新类型。大型元组可能比标准库常用的扁平继承布局编译得慢。教学重视清晰，频繁包含的头文件则应实际测量。

**模板匹配。** 遇到模板模板参数无法绑定时，先检查是否漏了分配器等默认参数，可尝试用 `class...` 放宽类型参数数量。

**后续方向。** 在早期工具链和库内部，标签分派、`conditional` 与手写特征仍很实用。C++20 中很多选择可用第 XIV 部的概念和 `if constexpr` 表达，未选中的分支会被丢弃。两者仍需借助类型特征获取 `::value` 和 `::type`，因此前面的约定始终值得掌握。

<a id="ch18"></a>

# 第 XVI 部　表达式模板，让 `a+b+c` 免去临时分配

现在把第 III 部的单态化、第 VI 部的 CRTP 与静态多态，以及第 XIV、XV 部的 SFINAE、特征和概念放在一起，解决数值库普遍面对的难题。怎样让向量表达式 `d = a + b + c` 既保留数学写法，又能达到手写循环的速度，省去中间向量和多余的遍历？

## 每个运算符都产生一个临时对象

先看最自然的设计。`Vec` 拥有一个 `std::vector<double>`，重载 `operator+` 逐元素相加。Java 程序员也很容易想到这样的实现。输入 `naive_vec.cpp`。

```cpp
#include <cstddef>
#include <iostream>
#include <vector>

struct Vec {
  std::vector<double> d;
  explicit Vec(std::size_t n) : d(n) {}
  std::size_t size() const { return d.size(); }
  double  operator[](std::size_t i) const { return d[i]; }
  double& operator[](std::size_t i)       { return d[i]; }
};

int alloc_count = 0;

// Each operator+ builds a whole new Vec: one allocation, one loop.
Vec operator+(const Vec& a, const Vec& b) {
  Vec r(a.size());
  ++alloc_count;
  for (std::size_t i = 0; i < a.size(); ++i) r[i] = a[i] + b[i];
  return r;
}

int main() {
  const std::size_t n = 4;
  Vec a(n), b(n), c(n);
  for (std::size_t i = 0; i < n; ++i) { a[i] = i; b[i] = 10*i; c[i] = 100*i; }

  Vec d = a + b + c;   // (a + b) + c

  std::cout << "result:";
  for (std::size_t i = 0; i < n; ++i) std::cout << ' ' << d[i];
  std::cout << "\ntemporary Vecs allocated by the two + operators: "
            << alloc_count << '\n';
}
```

编译并运行。

```
$ g++ -std=c++17 -O2 naive_vec.cpp -o naive_vec && ./naive_vec
result: 0 111 222 333
temporary Vecs allocated by the two + operators: 2
```

答案正确，代码也很好读。再看看背后发生了什么。`a + b + c` 被解析为 `(a + b) + c`。内层加法新建一个 `Vec`，在堆上为 n 个 double 分配空间，循环填满后返回。外层加法接收临时向量和 `c`，又分配一个 `Vec`，再遍历一轮，最终结果才交给 `d`。计数器直接显示了这两次分配。两次加法各生成一个结果向量，完整遍历数据两遍。

只有四个元素时无关紧要。若向量或矩阵长达数百万个元素，求解器又要反复计算十亿次，内存访问就决定了性能。每个中间结果都占用缓存，又需要调用分配器，分步计算还得重新读取中间数据。看看手写循环。

```cpp
for (std::size_t i = 0; i < n; ++i) d[i] = a[i] + b[i] + c[i];
```

它只读一次 `a[i]`、`b[i]`、`c[i]`，在寄存器内完成加法，写回一次，无需额外分配。目标就是在保留 `d = a + b + c` 写法的同时得到这一条融合循环。

## 早期做法

早期 Fortran 和 C 数值代码常放弃运算符，改用 `axpy(d, a, b, c)` 一类函数，接收全部操作数，一趟算完。速度快，但数学含义没那么直观，每种新组合都要再写一个函数。1979 年出现的基础线性代数子程序库 BLAS 就提供了一组固定的计算内核，如计算双精度 `a*x + y` 的 `daxpy`。组合多个内核往往要落地中间结果。

另一个选择是照样重载运算符，接受 `naive_vec.cpp` 里临时向量的代价。

20 世纪 90 年代中期，人们意识到 `operator+` 只须记住“这里有一次加法”。等到赋给真正的 `Vec` 时，整个表达式已经可见，再用一趟循环完成运算。Todd Veldhuizen 在 1995 年的《C++ Report》文章中把这项技术称作**表达式模板**，并据此开发了 Blitz++。Android、TensorFlow 和 ROS 使用的 Eigen，以及 xtensor、Armadillo 和许多深度学习框架，也采用了类似思路。

## 实现一个使用表达式模板的向量

第一步，让 `operator+` 返回一个很小的节点对象，保存操作数的引用，并能按需计算单个元素。第二步，让 `Vec` 的赋值运算符接受这样的节点，在唯一的循环中逐次索取第 i 个元素。

把节点命名为 `Sum`。成员 `const L&` 和 `const R&` 引用左右操作数，`operator[](i)` 返回 `l[i] + r[i]`。`Vec` 和 `Sum` 都提供 `size()` 和 `operator[]`，所以 `Sum` 可以嵌套另一个 `Sum`。`a + b + c` 的类型就成了 `Sum<Sum<Vec,Vec>, Vec>`，对外仍只提供相同的两个操作。这就是编译期的鸭子类型，符合接口即可，无须共同基类。

输入 `et_vec.cpp`。

```cpp
#include <cstddef>
#include <iostream>
#include <vector>

// A Vec, and any "sum node", are all Expressions: they answer size() and [i].
struct Vec {
  std::vector<double> d;
  explicit Vec(std::size_t n) : d(n) {}
  std::size_t size() const { return d.size(); }
  double  operator[](std::size_t i) const { return d[i]; }
  double& operator[](std::size_t i)       { return d[i]; }

  // Assignment from ANY expression: evaluate lazily, in ONE loop.
  template <class E>
  Vec& operator=(const E& e) {
    for (std::size_t i = 0; i < size(); ++i) d[i] = e[i];
    return *this;
  }
};

// A lightweight node: holds REFERENCES to its two operands, computes nothing yet.
template <class L, class R>
struct Sum {
  const L& l;
  const R& r;
  std::size_t size() const { return l.size(); }
  double operator[](std::size_t i) const { return l[i] + r[i]; }  // evaluated on demand
};

template <class L, class R>
Sum<L, R> operator+(const L& l, const R& r) { return Sum<L, R>{l, r}; }

int main() {
  const std::size_t n = 4;
  Vec a(n), b(n), c(n), d(n);
  for (std::size_t i = 0; i < n; ++i) { a[i] = i; b[i] = 10*i; c[i] = 100*i; }

  d = a + b + c;   // builds Sum<Sum<Vec,Vec>,Vec>; NO vector allocated here

  std::cout << "result:";
  for (std::size_t i = 0; i < n; ++i) std::cout << ' ' << d[i];
  std::cout << '\n';
}
```

```
$ g++ -std=c++17 -O2 et_vec.cpp -o et_vec && ./et_vec
result: 0 111 222 333
```

答案相同。跟踪 `d = a + b + c`，第一次加法返回持有两份引用的 `Sum<Vec, Vec>`，没有创建向量或启动循环。加上 `c` 又生成 `Sum<Sum<Vec,Vec>, Vec>`。整棵表达式树只需要几个指针大小的栈空间。`d.operator=` 循环调用树的 `operator[](i)`，递归展开为 `(a[i] + b[i]) + c[i]`。每个元素读取三次、相加两次、写回一次，与手写循环一致。目标空间已备好时，求值无需在堆上分配。

**图 21　相同向量表达式的两种求值顺序**

- 立即求值 → a + b，分配第一个向量并遍历 → 再加 c，分配第二个向量并遍历 → 结果交给 d
- 惰性求值 → 用引用构造 Sum 树 → 赋给 d 时只遍历一轮 → 逐项求 a[i] + b[i] + c[i]

## 从汇编验证，只有一条循环

优化器真能把引用树和递归调用压缩成紧凑的循环吗？在 `et_asm.cpp` 中保留前面的 `Vec` 和 `Sum`，将赋值独立成函数，便于在 `main` 之外观察它。

```cpp
void fused(Vec& d, const Vec& a, const Vec& b, const Vec& c) {
  d = a + b + c;
}
```

让 g++ 在 `-O2` 下生成 x86-64 汇编。

```
$ g++ -std=c++17 -O2 -S -o - et_asm.cpp | sed -n '/_Z5fused/,/ret/p'
```

循环主体如下。

```
.L3:
    movsd   (%r9,%rax,8), %xmm0    ; load a[i]
    addsd   (%rsi,%rax,8), %xmm0   ; + b[i]
    addsd   (%rdx,%rax,8), %xmm0   ; + c[i]
    movsd   %xmm0, (%rdi,%rax,8)   ; store into d[i]
    addq    $1, %rax
    cmpq    %r8, %rax
    jb      .L3
```

每轮三次读取，两条标量双精度加法指令 `addsd`，一次写回。只剩下一条循环，看不到 `Sum`、分配或函数调用。源码里的临时对象在这份优化结果中没有运行时开销。和第 VI 部的 CRTP 一样，编译器掌握具体类型，内联各层操作，生成目标架构的原生代码。

**ARM/aarch64** 的典型结构也是如此。用 `ldr` 读各操作数，在 d 寄存器上执行两条 `fadd`，用 `str` 写回，以 `cmp` 和 `b.lo` 控制循环。

**原书说明。** 本部的 x86-64 清单由作者在本机用 `g++ -O2 -S` 实际生成。当时没有安装交叉编译所需的标准库，因此本部及后文以文字描述的 ARM/aarch64 代码依据附录 C 的指令形式推演，不能当作实测输出。

## 三个需要特别留意的陷阱

**临时对象导致悬空引用。** `Sum` 保存 `const L&` 和 `const R&`。只要操作数活得比求值过程久就安全。`d = a + b + c` 在同一完整表达式中构造并使用整棵树，三个向量都还活着。若有临时操作数在求值前就被销毁，问题便出现了。看 `et_dangle.cpp`，这里增加了一个按值返回的工厂函数。

```cpp
Vec make(std::size_t n, double v) { Vec x(n); for (auto& e : x.d) e = v; return x; }

int main() {
  // auto captures a Sum node whose references point at the TEMPORARIES
  // returned by make(), which die at the end of THIS full expression.
  auto expr = make(3, 1.0) + make(3, 2.0);   // both temporaries destroyed here
  Vec d(3);
  d = expr;                                  // reads through dangling references
  std::cout << d[0] << ' ' << d[1] << ' ' << d[2] << '\n';
}
```

两个 `make(...)` 临时对象都在 `auto expr = ...` 这一句末尾的分号处销毁。`expr` 中的引用已悬空，下一行却继续通过引用读取。编译可能毫无警告，运行却会得到无意义的值。这是未定义行为，不同机器乃至同一机器的不同运行都可能给出不同结果。

```
$ g++ -std=c++17 -O2 et_dangle.cpp -o et_dangle && ./et_dangle
1.20955e-313 1.30721e+185 1
```

AddressSanitizer 能够准确指出问题。

```
$ g++ -std=c++17 -O1 -fsanitize=address et_dangle.cpp -o et_dangle_asan && ./et_dangle_asan
==ERROR: AddressSanitizer: stack-use-after-scope ...
    #0 ... in main
  This frame has 6 object(s):
    [64, 80) 'expr' (line 28)
    [96, 120) '<unknown>' <== Memory access at offset 96 is inside this variable
```

这是表达式模板最典型的陷阱。另一个参与者是 `auto`。

**`auto` 保存的是节点。** 在 `auto x = a + b + c` 中，`x` 被推导为 `Sum<Sum<Vec,Vec>,Vec>`。语句结束之后，节点仍保留引用。即便 a、b、c 都活着，按本例写法，内部的临时 `Sum` 也可能已经销毁。就算所有引用都有效，每次读取惰性表达式仍会重新计算。不能照搬 Java 中 `var result = a + b + c;` 保存答案的直觉。Eigen 文档专门提醒了这一点。支持表达式构造的库可用 `Vec x = a + b + c;` 强制求值，本例则可以先创建目标向量再赋值。

**编译时间与诊断。** 每种表达式结构都会形成一种类型。再加入减法、乘法、标量广播和转置，短短一行算式就能生成几百个字符的类型名。Eigen 的错误消息中常见成屏的 `CwiseBinaryOp<scalar_sum_op<double>, Matrix<...>, CwiseBinaryOp<...>>`。第 XIV 部的概念可在接口处拒绝不合法的调用，让错误更易定位。每种表达式都要由优化器逐层内联，运行期节省的工作有一部分转移到了编译期。

## 取舍与语言的演进

表达式模板能保留自然记法并接近手写代码的速度，代价是实现复杂、生命周期容易出错、诊断冗长、编译变慢。高频数值运算值得库作者做这些投入，应用程序通常直接采用成熟的库就好。

C++11 的**移动语义**使按值返回 `Vec` 更便宜。朴素版本可以移动临时向量，避免深拷贝，但分配和多余的内存遍历仍在。C++20 的**范围库**把惰性求值带到日常代码里。用 `a | views::transform(...)` 组合操作，不必逐步保存中间结果，也不必手写节点类型，就能在序列操作中获得循环融合的好处。

<a id="ch19"></a>

# 第 XVII 部　基于策略的设计与混入类

第 XVI 部用模板消除了单次运算中的抽象开销。现在把问题扩大到整个类的设计。当类的行为可以沿若干相互独立的方向变化时，怎么办？

## 行为组合太多

以智能指针为例。单线程可用普通整数计数，跨线程共享时要用原子计数。解引用时可以为了速度省去检查，也可以为了安全在空指针时抛出异常。容器还有分配器、边界检查和扩容策略等选择。每种线程模型都能和每种检查方式配合，具体组合由调用者决定。

直接的面向对象做法是每种组合建一个子类，如 `CheckedSingleThreadedPtr`、`UncheckedMultiThreadedPtr`。若 k 个维度各有两个选项，就要写 `2^k` 个几乎一样的类。每添一个维度，类的数量翻倍。这就是组合爆炸。

## 早期方案，运行时策略模式

Java 和经典《设计模式》给出的答案是**策略模式**。把每个维度抽成接口，成员字段保存具体实现，在运行时委托给它处理。

```java
interface Checking { void check(Object p); }
interface Threading { void inc(Counter c); boolean dec(Counter c); }

class SharedPtr<T> {
  private final Checking checking;
  private final Threading threading;
  SharedPtr(T obj, Checking c, Threading t) { ... }
  T deref() { checking.check(ptr); return ptr; }   // virtual call every time
}
```

任意检查方式都能搭配任意线程模型，运行时也能选择，无须为各种组合建类。这在 Java 中很自然。不过 `checking.check(...)` 和 `threading.inc(...)` 都是接口调用，可能要经过方法表间接分派。即时编译器有时能去虚拟化，若预编译时无法确定目标，跨调用内联就会受阻。智能指针追求极小的开销，每次解引用都付出一次虚调用的代价就很可惜。

## C++ 的做法，把策略作为模板参数

Andrei Alexandrescu 在 2001 年的《Modern C++ Design》中系统介绍了这一方案，并提供 Loki 库。把每个维度表示为一个模板参数，即一个用静态函数或类型别名提供行为的小型**策略类**。宿主类在编译期组合这些策略。实例化时策略的具体类型已经确定，调用可以直接内联，无须额外的接口对象、字段或虚表。

输入 `policy.cpp`。

```cpp
#include <atomic>
#include <cstddef>
#include <iostream>
#include <stdexcept>

// ---- Checking policies: what to do on a null dereference ----------------
struct NoCheck {
  static void check(const void*) noexcept {}          // trust the caller
};
struct AssertCheck {
  static void check(const void* p) {
    if (!p) throw std::runtime_error("null dereference");
  }
};

// ---- Threading policies: how to count references ------------------------
struct SingleThreaded {
  using count_t = std::size_t;
  static void inc(count_t& c) noexcept { ++c; }
  static bool dec(count_t& c) noexcept { return --c == 0; }
};
struct MultiThreaded {
  using count_t = std::atomic<std::size_t>;
  static void inc(count_t& c) noexcept { c.fetch_add(1, std::memory_order_relaxed); }
  static bool dec(count_t& c) noexcept {
    return c.fetch_sub(1, std::memory_order_acq_rel) == 1;
  }
};

// ---- The host class assembles the behaviour from its policy params ------
template <class T, class Checking = AssertCheck, class Threading = SingleThreaded>
class SharedPtr {
  T* p_ = nullptr;
  typename Threading::count_t* count_ = nullptr;
public:
  explicit SharedPtr(T* p) : p_(p), count_(new typename Threading::count_t(1)) {}
  SharedPtr(const SharedPtr& o) : p_(o.p_), count_(o.count_) { Threading::inc(*count_); }
  ~SharedPtr() {
    if (count_ && Threading::dec(*count_)) { delete p_; delete count_; }
  }
  SharedPtr& operator=(const SharedPtr&) = delete;

  T& operator*() const { Checking::check(p_); return *p_; }
  std::size_t use_count() const { return count_ ? std::size_t(*count_) : 0; }
};

int main() {
  SharedPtr<int, AssertCheck, MultiThreaded> a(new int(42));
  {
    SharedPtr<int, AssertCheck, MultiThreaded> b = a;   // shares ownership
    std::cout << "*a = " << *a << ", use_count = " << a.use_count() << '\n';
  }
  std::cout << "after inner scope, use_count = " << a.use_count() << '\n';

  try {
    SharedPtr<int, AssertCheck, SingleThreaded> bad(nullptr);
    *bad;   // AssertCheck::check throws
  } catch (const std::exception& e) {
    std::cout << "checked deref caught: " << e.what() << '\n';
  }
}
```

```
$ g++ -std=c++17 -O2 policy.cpp -o policy && ./policy
*a = 42, use_count = 2
after inner scope, use_count = 1
checked deref caught: null dereference
```

留意两个细节。引用计数的类型也来自策略，`typename Threading::count_t` 在 `SingleThreaded` 下为 `std::size_t`，在 `MultiThreaded` 下为 `std::atomic<std::size_t>`。策略同时改变行为和存储布局，单线程版本无需承担原子操作的代价。之所以写 `typename`，是因为第 VII 部所讲的依赖名规则，必须说明 `Threading::count_t` 代表类型。常见的 `std::shared_ptr` 实现用原子操作维护共享计数，没有面向单线程调用者的策略开关。

## CRTP 混入类与空基类优化

**混入类（mixin）** 是为派生类添加行为的可复用小型基类。结合第 VI 部的 CRTP，它能从派生类提供的一两个操作推导出整组操作。比较运算就是经典例子。只要提供 `operator<` 和 `operator==`，混入类就能统一生成 `>`、`<=`、`>=` 和 `!=`。

输入 `mixin.cpp`。

```cpp
#include <iostream>

// A CRTP mixin: give it operator< and operator==, it synthesises the rest.
template <class D>
struct Ordered {
  friend bool operator> (const D& a, const D& b) { return b < a; }
  friend bool operator<=(const D& a, const D& b) { return !(b < a); }
  friend bool operator>=(const D& a, const D& b) { return !(a < b); }
  friend bool operator!=(const D& a, const D& b) { return !(a == b); }
};

struct Version : Ordered<Version> {
  int major, minor;
  Version(int mj, int mn) : major(mj), minor(mn) {}
  friend bool operator<(const Version& a, const Version& b) {
    return a.major != b.major ? a.major < b.major : a.minor < b.minor;
  }
  friend bool operator==(const Version& a, const Version& b) {
    return a.major == b.major && a.minor == b.minor;
  }
};

// Separately compiled so the optimiser cannot see the operands' values.
bool at_least(const Version& a, const Version& b) { return a >= b; }

int main() {
  Version v1{1, 4}, v2{1, 9};
  std::cout << std::boolalpha
            << "v1 <  v2 : " << (v1 <  v2) << '\n'   // provided directly
            << "v1 >  v2 : " << (v1 >  v2) << '\n'   // from the mixin
            << "v1 >= v2 : " << at_least(v1, v2) << '\n'
            << "v1 != v2 : " << (v1 != v2) << '\n';
}
```

```
$ g++ -std=c++17 -O2 mixin.cpp -o mixin && ./mixin
v1 <  v2 : true
v1 >  v2 : false
v1 >= v2 : false
v1 != v2 : true
```

有两点值得验证。先看存储。`Ordered<Version>` 没有数据成员。在本例的布局下，主流编译器按平台 ABI（二进制布局约定）进行**空基类优化**，这个基类不增加对象大小。

```
$ g++ -std=c++17 sz.cpp -o sz && ./sz
sizeof(Version)=8
```

`Version` 只有两个 `int`，继承后仍为 8 字节。再看合成运算符能否完全内联。`at_least` 使用 `a >= b`，混入类将它定义为 `!(a < b)`。把函数单独编译，避免优化器预先知道实参值。

```
$ g++ -std=c++17 -O2 -S -o - mixin.cpp | sed -n '/_Z8at_least/,/ret/p'
_Z8at_leastRK7VersionS1_:
    movl    (%rsi), %eax
    cmpl    %eax, (%rdi)
    jne     .L4
    movl    4(%rsi), %eax
    cmpl    %eax, 4(%rdi)
.L4:
    setl    %al
    xorl    $1, %eax
    ret
```

只剩下整数比较，没有调用 `Ordered` 成员、查虚表或间接跳转。`operator>=`、内部调用的 `operator<` 和取反一起化为几条指令。ARM/aarch64 上也可预期两组 `ldr`、`cmp`，再用 `cset` 或 `eor` 得到布尔值，无须 `bl` 调用辅助函数。

这一次，第 VI 部的静态多态用于组合接口。C++20 起，默认化的三路比较运算符 `operator<=>` 配合相等比较及重写规则便能提供常用的六种比较。CRTP 混入类仍可用来合成其他行为。

## 收获与代价

把两种设计放在一起看。

**图 22　运行时策略与编译期策略**

- Java 的一个类 → 以字段保存接口 → 每次操作动态调用 → 代码共享，报错较易读
- C++ 的一个模板 → 以类型参数传入策略 → 调用可以内联 → 可能增加体积，类型各异，诊断较复杂

基于策略的设计可以在不增加运行时分派成本的情况下组合行为。无需为每种组合写子类，调用可内联，存储也随策略变化。代价主要有三项。

- **代码膨胀。** 每种组合都是一次独立实例化，可能各有机器码。第 VIII 部测量过这种代价。Java 只需发布一个 `SharedPtr` 类的地方，C++ 也许要发布十几个版本。
- **类型激增。** `SharedPtr<int, NoCheck, MultiThreaded>` 和 `SharedPtr<int, AssertCheck, MultiThreaded>` 是互不相关的类型。没有共同基类，不能把两者直接放进同一种同质容器，或将一个传给需要另一个的函数。
- **冗长诊断。** 策略里的一个小错误可能引起一长串实例化报错，正如第 IX 部所见。

如果确实要让不同策略的指针以同一类型存进一个 `std::vector`，就需要有意识地引入受控的运行时分派。这就是下一部的类型擦除。

<a id="ch20"></a>

# 第 XVIII 部　类型擦除，回到运行时多态

前面一直在把工作提前到编译期，使类型越来越精确。当这种精确本身成了障碍，我们会主动回到第 VI 部的运行时多态。

第 I 部介绍过 Java 的类型擦除。两者都把具体类型隐藏在统一的运行时表示后面，差别在于由谁选择、在哪儿付出代价。Java 泛型默认采用擦除，C++ 程序员可以自己实现擦除，只在统一类型带来的灵活性值得这笔开销时使用。

## 用一个运行时类型容纳多种静态类型

现在要把圆形、正方形、文本标签装进同一个 `std::vector`，遍历并逐个调用 `draw()`。在 Java 中可让它们实现 `Drawable`，存进 `List<Drawable>`。C++ 模板却遇到第 III 部的问题。不同实例化产生不同类型。`Circle` 与 `Square` 不会因为都具有 `draw()` 就自动建立类型关系，而 `std::vector<T>` 只能有一种元素类型。单态化从具体类型中获得速度，这里却需要一个统一的表示。

可以定义 `struct Drawable { virtual void draw() = 0; };`，让所有图形都继承它。如果你拥有全部类型，这样做很方便。可你没法事后让 `std::string`、第三方的 `Circle` 或 lambda 继承自己的基类。Java 也有相似限制，类通常要在定义时声明 `implements Drawable`。

## 标准库里已有的线索

`std::function<int(int)>` 把满足调用要求的函数指针、lambda、仿函数都放在同一类型背后。`std::any` 则能保存各种可复制的值。两者都不要求存入的类型继承共同基类。看 `stdte.cpp`。

```cpp
#include <any>
#include <functional>
#include <iostream>
#include <string>
#include <vector>

int free_fn(int x) { return x + 1; }
struct Multiplier { int k; int operator()(int x) const { return x * k; } };

int main() {
  // std::function erases "anything callable as int(int)" behind ONE type.
  std::vector<std::function<int(int)>> ops;
  ops.push_back(free_fn);                       // a function pointer
  ops.push_back([](int x){ return x - 3; });    // a lambda (unique unnamed type)
  ops.push_back(Multiplier{10});                // a functor object
  for (auto& f : ops) std::cout << f(5) << ' ';
  std::cout << '\n';

  // std::any erases "any copyable value" behind ONE type; you name the
  // type again only to extract it.
  std::any a = 42;
  std::cout << std::any_cast<int>(a) << ' ';
  a = std::string("now a string");
  std::cout << std::any_cast<std::string>(a) << '\n';
}
```

```
$ g++ -std=c++17 -O2 stdte.cpp -o stdte && ./stdte
6 2 50
42 now a string
```

三种互不相关的可调用类型共存于 `std::vector<std::function<int(int)>>` 里。实现这一点的机制就是**类型擦除**，我们也可以自己动手实现。

## 实现 AnyDrawable，理解 Concept/Model 惯用法

这种模式也称为外部多态，通常由三部分组成。

- **Concept** 是抽象基类，用纯虚函数声明 `draw()` 等运行时接口。它是包装类的内部细节，被存储的类型既看不到它，也无需继承它。这里的名字与 C++20 概念无关。
- **`Model<T>`** 是继承 Concept 的类模板，持有一个 T，将每个虚函数转发给 T 自己的成员。如 `Model<Circle>` 把绘制转给 `Circle::draw()`。每种 T 对应一个 Model 实例化，但所有 Model 共享 Concept 基类。
- **包装类 `AnyDrawable`** 本身是普通类，持有 `unique_ptr<Concept>`。模板构造函数接受符合条件的 T，把它放入 `Model<T>`。构造一旦完成，调用者只看见 `AnyDrawable`。

输入 `typeerase.cpp`。

```cpp
#include <iostream>
#include <memory>
#include <string>
#include <vector>

// Three UNRELATED types. No common base class. They just each have draw().
struct Circle { double r;
  void draw() const { std::cout << "Circle r=" << r << '\n'; } };
struct Square { double s;
  void draw() const { std::cout << "Square s=" << s << '\n'; } };
struct Label  { std::string t;
  void draw() const { std::cout << "Label \"" << t << "\"\n"; } };

// ---- The type-erasing wrapper: external Concept / Model idiom ------------
class AnyDrawable {
  // Concept: the runtime interface. THIS is where a vtable appears.
  struct Concept {
    virtual ~Concept() = default;
    virtual void draw() const = 0;
    virtual std::unique_ptr<Concept> clone() const = 0;
  };
  // Model<T>: generated per stored type, forwards to the T's own draw().
  template <class T>
  struct Model final : Concept {
    T obj;
    explicit Model(T o) : obj(std::move(o)) {}
    void draw() const override { obj.draw(); }
    std::unique_ptr<Concept> clone() const override {
      return std::make_unique<Model>(obj);
    }
  };
  std::unique_ptr<Concept> self_;
public:
  // The templated constructor is the ONLY templated surface; after this,
  // the value lives behind a single non-template type: AnyDrawable.
  template <class T>
  AnyDrawable(T x) : self_(std::make_unique<Model<T>>(std::move(x))) {}
  AnyDrawable(const AnyDrawable& o) : self_(o.self_->clone()) {}
  AnyDrawable(AnyDrawable&&) noexcept = default;

  void draw() const { self_->draw(); }
};

int main() {
  // One vector holding three unrelated types behind one runtime type.
  std::vector<AnyDrawable> scene;
  scene.push_back(Circle{2.5});
  scene.push_back(Square{4.0});
  scene.push_back(Label{"hello"});

  for (const auto& d : scene) d.draw();
}
```

```
$ g++ -std=c++17 -O2 typeerase.cpp -o typeerase && ./typeerase
Circle r=2.5
Square s=4
Label "hello"
```

三种类型唯一的共同点是都有 `draw()`，现在却能放在一个 `std::vector<AnyDrawable>` 中。注意虚函数 `clone()`。由于 `unique_ptr` 无法复制，复制包装对象时必须让 Model 复制自身，只有它知道 T 的具体类型。这相当于虚拟复制构造函数，`std::any` 的复制也可以用同样思路实现。

**图 23　AnyDrawable 如何转发 draw()**

- 同一个包装类型 → unique\_ptr&lt;Concept&gt; → 带虚表的抽象基类 Concept
- Model&lt;Circle&gt; → Circle::draw()
- Model&lt;Square&gt; → Square::draw()
- Model&lt;Label&gt; → Label::draw()

## 从汇编验证，虚表又回来了

第 VI 部用 CRTP 在编译期确定调用目标，消除了虚表。这里则有意在接口边界重新引入虚表。编译一个接受 `AnyDrawable&` 并调用 `draw()` 的 `render` 函数，观察分派过程。

```
$ g++ -std=c++20 -O2 -S te_asm.cpp | sed -n '/_Z6render/,/ret/p'
_Z6renderRK11AnyDrawable:
    movq    (%rdi), %rdi        ; load self_ (the Concept*) from the wrapper
    movq    (%rdi), %rax        ; load the vtable pointer from the Concept object
    jmp     *16(%rax)           ; indirect call through the vtable slot for draw
```

先取出对象的虚表指针，再从虚表中读取 `draw` 的地址。本例中析构函数占据前面的槽位，`draw` 的偏移是 16。最后通过这个地址跳转。这与第 VI 部的 `use_virtual` 使用相同的机制，两次具有依赖关系的加载加一次间接分支。ARM/aarch64 上可见类似 `ldr x8, [x0]`、`ldr x8, [x8, #16]`、`br x8` 的序列。

回顾全书的主线。模板在编译期把不同源类型落实为各自的专用机器码，分派无须运行时类型信息。类型擦除则在选定的边界引入受控的虚表，把不同的静态类型重新统一为一个可动态分派的运行时类型。从第 III 部到第 XVII 部，我们一直在设法省去虚表。现在回到它，是因为问题确实需要一个统一类型。

## 其他语言和库中的类似做法

Concept/Model 的意义在于，一种类型无须预先声明自己实现了某个接口，也能通过包装满足它。

- **`std::function`** 可理解为一个带有 `invoke` 操作的 Concept，每种可调用对象 F 对应一个 `Model<F>`。实际实现还会使用小缓冲区优化或函数指针表。
- **`std::any`** 可用查询类型和克隆对象的操作来理解。保存的各种值无需共同基类。
- **Rust 的 `dyn Trait`** 将类似机制做进了语言。`Box<dyn Draw>` 可以看作包含数据指针和虚表指针的胖指针。
- **Go 的接口** 也有相似结构。非空接口值关联具体数据与保存方法指针的 itable。只要方法集符合要求，就能满足接口，无须显式声明 `implements`。

它们都把分派细节藏在统一的接口背后。

## 陷阱与取舍

**堆分配。** `make_unique<Model<T>>` 会分配内存。若要在紧密循环中构造数百万个包装对象，这项成本可能占主导。实际的 `std::function` 与 `std::any` 实现常采用**小缓冲区优化（SBO）**。对象内部预留固定空间，将大小、对齐和移动特性等符合条件的函数指针或小 lambda 就地保存，其余对象再在堆上分配。某些实现中 `sizeof(std::function<void()>)` 达 32 字节，部分空间就用于此目的。无捕获 lambda 常能就地保存，捕获大型结构体时则常要另外分配。

**间接调用。** 每次调用都可能经过刚才看到的动态分派，妨碍跨边界内联。这正是 CRTP 试图避免的成本。

**丢失具体类型。** 擦除后，只有包装器提供了相应接口，才可能显式检查并取回 T。例如 `any_cast` 在类型不符时会按重载形式抛出异常或返回空指针。

这与第 XVII 部形成对照。策略组合开销低，类型各异。类型擦除提供统一类型，需要额外开销。适合使用擦除的地方是系统边界，例如图形容器、控件保存的回调、宿主持有的插件。每纳秒都重要的内部循环则尽量保留具体模板类型。关键是找准二者的分界。

<a id="ch21"></a>

# 第 XIX 部　从 constexpr 到 consteval，把计算移到编译期

上一部主动把决策留到运行时。这一部反向思考。若输入在编译时就已确定，可以让编译器提前算好，把常量写进二进制，省掉运行时的工作。

## 反复计算已知的结果

CRC 查找表、哈希桶数组大小、解析过的格式串、用作比例系数的阶乘，这些值往往在程序启动前就能确定。运行时计算会消耗启动时间，生成表时还要写内存。若编译器无法确定循环上界，就难以按固定次数展开循环或折叠依赖该值的分支。

早期 C 程序用预处理器或手算常量，例如 `#define FACT5 120`，也会在构建时用 Perl 脚本生成一份写满表格常量的 `.c` 文件。这些做法绕开了语言本身的类型检查，抄错数字也不易发现。经过四个标准版本的演进，C++ 已能让编译器直接执行具有类型检查的计算。

## 按标准版本看演进

**C++11 引入 constexpr。** 当时的函数体限制很严，通常只能写一条 `return`，不能写循环或定义局部变量。阶乘可通过递归实现，证明了编译器能在编译期执行符合要求的函数，但写起来费力。

**C++14 放宽限制。** 可以使用循环、局部变量和多条语句。阶乘终于可以写成熟悉的循环。

```cpp
constexpr unsigned factorial(unsigned n) {
  unsigned r = 1;
  for (unsigned i = 2; i <= n; ++i) r *= i;
  return r;
}
```

理解 `constexpr` 的关键是“可以”。当实参是常量表达式且满足常量求值规则时，编译器可以提前计算；若上下文要求常量表达式，就必须在编译期得出结果。其余情况下，同一个函数也能在运行时执行。为了验证前一种情形，先把调用放进必须使用常量的 `static_assert`，再写一个传入常量的独立函数来检查汇编。输入 `ce_baked.cpp`。

```cpp
constexpr unsigned factorial(unsigned n) {
  unsigned r = 1;
  for (unsigned i = 2; i <= n; ++i) r *= i;
  return r;
}
static_assert(factorial(5) == 120, "computed at compile time");
unsigned answer() { return factorial(5); }
```

只要文件能通过编译，就证明编译器已经算出 `factorial(5)`。如果条件不是常量表达式，`static_assert` 本身就会报错。再看 `answer()` 的汇编，循环已经消失。

```
$ g++ -std=c++17 -O2 -S -o - ce_baked.cpp | sed -n '/_Z6answerv:/,/ret/p'
_Z6answerv:
    movl    $120, %eax
    ret
```

`movl $120, %eax`。阶乘在编译期间已算完，二进制中只剩字面量 120，无需算术运算。ARM/aarch64 上相应的函数体可写为 `mov w0, #120; ret`。第 VI 部的 CRTP 通过内联得到类似结果，这里依靠的是常量求值。

**C++17 增加了两项能力。** 第一项是 `if constexpr`。在模板实例化时，未选中的分支会被丢弃，其中依赖模板参数的代码不必对当前类型有效。很多过去需要第 XIV 部那种递归 SFINAE 重载的分支都可以这样重写。第二项是 `constexpr` lambda，它可以参与常量表达式。下面的程序用这两项功能在编译期生成一张完整的查找表。输入 `crc.cpp`。

```cpp
#include <array>
#include <cstdint>
#include <iostream>
#include <type_traits>

// Build the 256-entry CRC32 lookup table at COMPILE time.
constexpr std::array<std::uint32_t, 256> make_crc_table() {
  std::array<std::uint32_t, 256> t{};
  for (std::uint32_t i = 0; i < 256; ++i) {
    std::uint32_t c = i;
    for (int k = 0; k < 8; ++k)
      c = (c & 1) ? (0xEDB88320u ^ (c >> 1)) : (c >> 1);
    t[i] = c;
  }
  return t;
}
constexpr auto crc_table = make_crc_table();      // lives in read-only data
static_assert(crc_table[1] == 0x77073096u, "table entry fixed at compile time");

std::uint32_t crc32(const unsigned char* p, std::size_t n) {
  std::uint32_t c = 0xFFFFFFFFu;
  for (std::size_t i = 0; i < n; ++i)
    c = crc_table[(c ^ p[i]) & 0xFF] ^ (c >> 8);   // table already exists at runtime
  return c ^ 0xFFFFFFFFu;
}

// if constexpr: pick a branch at COMPILE time, discarding the other entirely.
template <class T>
std::string describe(T) {
  if constexpr (std::is_integral_v<T>) return "integral";
  else if constexpr (std::is_floating_point_v<T>) return "floating";
  else return "other";
}

int main() {
  const unsigned char msg[] = "123456789";
  std::cout << std::hex << "crc32 = 0x" << crc32(msg, 9) << std::dec << '\n';

  constexpr auto sq = [](int x) constexpr { return x * x; };
  static_assert(sq(9) == 81);
  std::cout << "sq(7) = " << sq(7) << '\n';

  std::cout << describe(3) << ' ' << describe(2.5) << ' ' << describe('x') << '\n';
}
```

```
$ g++ -std=c++17 -O2 crc.cpp -o crc && ./crc
crc32 = 0xcbf43926
sq(7) = 49
integral floating integral
```

编译器算出 256 个表项，将结果放入只读数据区。程序启动时表已就绪，无须运行初始化循环。字符串 `"123456789"` 的标准 CRC-32 自检值是 `0xcbf43926`，与结果一致。对 `crc_table[1]` 的 `static_assert` 还在编译期检查了一个表项。`describe` 用 `if constexpr` 按类型选择分支，其余分支被丢弃，运行时没有条件判断或虚分派。

**C++20 增加了 consteval 和 constinit。** `consteval` 声明立即函数。需要立即求值的调用必须产生常量，否则编译报错。`constexpr` 可以兼顾两个阶段，`consteval` 则不允许运行时调用。`constinit` 用于静态或线程存储期变量，要求进行静态初始化，同时允许变量之后被修改。这有助于避免跨源文件的动态初始化次序问题，例如某个全局对象初始化时，另一个对象还没完成初始化。输入 `consteval.cpp`，需要 **`-std=c++20`**。

```cpp
#include <iostream>

constexpr unsigned factorial(unsigned n) {
  unsigned r = 1;
  for (unsigned i = 2; i <= n; ++i) r *= i;
  return r;
}
consteval unsigned c_factorial(unsigned n) {
  unsigned r = 1;
  for (unsigned i = 2; i <= n; ++i) r *= i;
  return r;
}
constinit unsigned g_table5 = c_factorial(5);

int main(int argc, char**) {
  unsigned rt = factorial(argc + 4);   // argc is runtime: constexpr runs at runtime here
  std::cout << "constexpr at runtime: " << rt << '\n';
  std::cout << "consteval baked in : " << c_factorial(6) << '\n';
  std::cout << "constinit global   : " << g_table5 << '\n';
}
```

```
$ g++ -std=c++20 -O2 consteval.cpp -o consteval && ./consteval
constexpr at runtime: 120
consteval baked in : 720
constinit global   : 120
```

第一行说明 `constexpr` 具有两面性。`factorial(argc + 4)` 的实参到程序启动时才知道，同一个函数在运行时也算出了正确答案。`c_factorial(6)` 必须在编译时计算，`g_table5` 的静态初始化由 `constinit` 保证。尝试把运行时参数传给 `consteval` 函数，会直接编译失败。

```
$ g++ -std=c++20 -c bad.cpp
bad.cpp: In function 'int main(int, char**)':
bad.cpp:2:46: error: 'argc' is not a constant expression
    2 | int main(int argc,char**){ return c_factorial(argc); }
      |                                   ~~~~~~~~~~~^~~~~~
```

**图 24　常量求值能力的演进**

- C++11，单一 return → C++14，循环与局部变量 → C++17，if constexpr 与常量 lambda → C++20，consteval 与 constinit

## 陷阱与取舍

常量求值有严格限制，不能执行文件 I/O、读取实时时钟、调用普通的非 `constexpr` 函数或使用 `reinterpret_cast`。早期标准也不允许堆分配。C++20 允许在一次常量求值过程中用 `new` 分配并用 `delete` 释放，前提是求值结束前归还相关存储。这为 `std::vector` 和 `std::string` 参与常量计算创造了条件。

编译期代码更难调试。不能像调试运行时程序那样直接在常量求值中打断点。编译器可能只在使用处报告“不是常量表达式”，需要手动缩小问题范围。为防止失控的编译期循环拖住构建，编译器会限制求值深度和步数，例如 GCC 的 `-fconstexpr-ops-limit` 与 Clang 的 `-fconstexpr-steps`。

计算成本转移到了构建阶段。生成一张大表会让编译器在每次相关编译时重新工作。通常一次构建、多次运行，省下的启动时间和运行时间值得投入。但表特别大时，编译变慢也会很明显。

<a id="ch22"></a>

# 第 XX 部　C++20 模块，告别文本式头文件

书中几乎所有例子都从 `#include` 开始。最后一部讨论如何逐步替换它。模块改变了 C++ 程序组织和装配的方式。要理解它的来由，先看看头文件究竟做了什么。

## #include 执行的是文本复制

写下 `#include <vector>`，预处理器就会找到文件，把全部文本原样插入当前文件。`<vector>` 还会继续包含别的头文件。仅一行 `#include <iostream>` 就可能展开为数万行。项目规模一大，下面的问题会愈加明显。

**重复解析。** 如果 500 个源文件各自包含 `<vector>`，在传统独立编译模式下，编译器就要把它和间接包含的头文件重新分词、解析 500 次。各翻译单元独立编译，无法直接复用上一次的解析结果。这是大型 C++ 项目构建成本的重要来源。

**宏泄漏。** 宏按文本替换，不遵循 C++ 作用域规则。某个头文件若定义 `#define max(a,b) ...`，后面的代码和头文件都可能被无声改写。例如 Windows 的 `<windows.h>` 定义了 `min` 和 `max` 宏，容易与 `std::min`、`std::max` 冲突，常需提前定义 `NOMINMAX`。

**顺序依赖。** 头文件 A 可能只有在 B 已经被包含之后才能编译。调换两行顺序就会出错，孤立地看两个文件却很难发现原因。

**单一定义规则风险。** 第 II 部的 ODR 对同一实体的定义作了约束。允许在多个翻译单元出现的内联定义也必须满足一致性条件。两个头文件里的内联函数略有不同，或同一段代码在不同宏环境下展开成不同定义，都可能违反规则。链接器可能只选其中一个版本，标准也未必要求给出诊断。

头文件有其历史原因。1972 年，机器内存以 KB 计，编译器无法同时容纳整个程序。C 逐个文件编译，通过反复解析共享声明来了解其他文件中的实体。C++ 继承了这套模型，程序规模远超当年预期之后，局限才逐渐显露。

## 编译后的接口，一次解析，多处导入

**模块**用已编译的接口替换文本头文件。在模块接口单元中写 `export module foo;`，再用 `export` 标明要公开的声明。编译器处理接口并生成**二进制模块接口（BMI）**。GCC 常用 `.gcm`，Clang 常用 `.pcm`。导出的声明已被处理为结构化数据。别的源文件写 `import foo;` 时，编译器可以直接加载这些数据。

**图 25　三个源文件如何共享声明**

- 头文件 → 复制 vector 头文件文本 → 文件 1、2、3 各自重新解析
- 命名模块 → 接口解析一次，生成 BMI → 文件 1、2、3 分别导入

命名模块导出的是声明，内部宏不会随导入泄漏。导入也不会像粘贴文本那样因先后顺序而相互改写。导出实体拥有统一的接口定义，减少了因文本重复展开而违反 ODR 的机会。

## 用实际命令构建模块

下面用原书环境中的两套编译器构建一个模块和使用它的程序。先写接口单元 `math.cppm`。

```cpp
// A module interface unit: no header, no #include textual copy-paste.
export module mathmod;          // declare the module

int secret_seed = 7;            // NOT exported: invisible to importers

export int add(int a, int b) {  // exported: part of the module interface
  return a + b;
}
export int seeded(int x) {
  return x + secret_seed;       // uses the module's own private state
}
```

再写使用模块的 `main.cpp`。

```cpp
import mathmod;                  // import the compiled interface, not text
#include <iostream>             // headers still work alongside modules

int main() {
  std::cout << "add(2,40)  = " << add(2, 40) << '\n';
  std::cout << "seeded(35) = " << seeded(35) << '\n';
}
```

**GCC 13.3。** 该版本不会自动把 `.cppm` 当作 C++ 源文件，需用 `-x c++` 指明语言。先编译接口，生成使用方依赖的 BMI。

```
$ g++ -std=c++20 -fmodules-ts -x c++ -c math.cppm -o math.o
$ ls gcm.cache
mathmod.gcm                          # the BMI, produced automatically
$ g++ -std=c++20 -fmodules-ts -x c++ -c main.cpp -o main.o
$ g++ math.o main.o -o prog
$ ./prog
add(2,40)  = 42
seeded(35) = 42
```

整套流程可以跑通。`main.cpp` 导入后能使用 `add` 与 `seeded`，却不能直接引用未导出的 `secret_seed`。BMI 保存在 GCC 管理的 `gcm.cache/` 目录中。

**Clang 18。** 它显式分两步。先用 `--precompile` 将接口编译为 `.pcm`，然后通过 `-fmodule-file=` 告诉使用方去哪里找它。

```
$ clang++ -std=c++20 --precompile math.cppm -o mathmod.pcm
$ clang++ -std=c++20 -fmodule-file=mathmod=mathmod.pcm -c main.cpp -o main_clang.o
$ clang++ -std=c++20 -c mathmod.pcm -o mathmod_clang.o
$ clang++ mathmod_clang.o main_clang.o -o prog_clang
$ ./prog_clang
add(2,40)  = 42
seeded(35) = 42
```

这套流程也能跑通。GCC 使用 `-fmodules-ts`，将 BMI 放在缓存目录。Clang 在 `-std=c++20` 下默认启用相应支持，这里显式生成 `.pcm`，再用 `-fmodule-file=mathmod=...` 建立模块名与文件的映射。两套主流编译器在参数、扩展名和 BMI 管理上的差异，本身就是移植时要面对的问题。

## 陷阱与取舍

**必须先构建 BMI。** 构建系统要理解这项依赖。若先编译使用方，会直接报错。

```
$ g++ -std=c++20 -fmodules-ts -x c++ -c main.cpp -o main.o
mathmod: error: failed to read compiled module: No such file or directory
mathmod: note: imports must be built before being imported
```

传统头文件中的声明直接插入源文件，普通翻译单元通常可独立并行编译。模块的 `import foo;` 要求 foo 的 BMI 已经存在。构建系统必须扫描依赖并按顺序安排模块接口。传统 Make 工程和早期 CMake 的文件级并行模型并不会自动推导这些关系。C++20 确定语法后，编译器和构建工具仍花了多年时间补齐支持，Ninja 和 CMake 也逐步增加了扫描与排序能力。

**BMI 缺乏可移植性。** 它是编译器内部格式，不能指望在不同编译器乃至同一编译器的不同版本之间通用。每套工具链通常都要从源代码重新生成。

**与头文件混用。** 现实工程还会长期使用头文件。工具链支持时，可以用 `import <vector>;` 导入头文件单元。传统的 `#include` 通常集中放在由 `module;` 引入的全局模块片段中，位于命名模块声明之前。位置写错容易引起难懂的报错，头文件单元的支持情况尤其需要实测。

模块能减少重复解析、宏泄漏和顺序依赖，也能更清楚地隐藏库的内部实现。代价是必须管理构建顺序，还需要针对编译器生成 BMI。前面的两套命令说明模块已经能用，落地时仍要考虑工具链差异。

## 一页回顾，第 XI 至 XX 部

第 XI 部从历史讲起。原本为类型安全容器加入的模板，意外发展为编译期编程语言，社区逐渐开始主动利用这种能力。

第 XII 部讨论模板实参推导和 CTAD。编译器从调用中推断实参，C++17 又把推导扩展到类模板，写 `std::pair{1, 2.0}` 就够了。第 XIII 部的移动语义和完美转发，让包装器在不改变值类别的情况下传递参数。这是 `make_unique`、`emplace` 和工厂函数的基础。第 XIV 部的 SFINAE 与检测惯用法允许模板按能力筛选类型，概念则让拒绝原因更容易读懂。第 XV 部的元函数、模板模板参数和索引序列用于编译期查询与变换，`is_integral`、`remove_reference`、`enable_if` 是后续技术的基本词汇。

接下来的设计始终围绕同一个问题展开。哪些类型区别应在编译期保留，哪些应留到运行时处理？

- **第 XVI 部，表达式模板。** 每个子表达式都有自己的类型，`a+b+c` 可以化为一条没有临时向量的循环。代价是生命周期陷阱和冗长的错误信息。
- **第 XVII 部，基于策略的设计。** 每个行为维度都是一个类型参数，无需 `2^N` 个子类即可在编译期组合行为。代价是代码膨胀，且不同组合没有统一的运行时类型。
- **第 XVIII 部，类型擦除。** 需要统一类型时，在边界重新引入受控的动态分派。`std::function`、`std::any`、Rust 的 `dyn` 和 Go 的接口都可借此理解。我们又回到了 CRTP 一章讨论的虚分派。
- **第 XIX 部，constexpr 到 consteval。** 把计算提前到编译期，查找表和常量可直接写入二进制，省掉启动时的计算。
- **第 XX 部，模块。** 用编译过的接口代替反复复制的文本，改变了各部分的组织方式。

**图 26　类型区别应该保留到哪个阶段？**

- 编译期 → 表达式模板，每个子表达式一种类型
- 编译期 → 策略设计，用类型参数表示行为
- 编译期 → constexpr 与 consteval，由编译器求值
- 运行时 → 类型擦除，通过受控分派统一运行时类型
- 工程取舍 → 权衡构建时间、代码体积、运行速度与灵活性

回到第 0 部的主题。C++ 允许你在编译期特化与运行时灵活性之间做选择。单态化用代码体积和编译时间换取速度与内联机会。类型擦除用间接访问换来统一、灵活的运行时类型。`constexpr` 用编译器的时间换运行速度。Android 开发者在同一款应用中就会接触这两端，一边是 ART 上采用泛型擦除的紧凑 Kotlin 代码，另一边是通过 NDK 编译的单态化原生 C++。现在你已经知道这些机制如何实现，各自有什么代价，以及何时值得采用。

<a id="ch23"></a>

# 附录 A　工具链速查

| 命令 | 用途 |
| --- | --- |
| `g++ -O0 -c f.cpp -o f.o` | 只编译，不优化，便于观察目标文件 |
| `g++ -O2 -S f.cpp -o f.s` | 生成优化后的汇编，本书主机为 x86-64 |
| `clang++ --target=aarch64-linux-gnu -O2 -S f.cpp -o f.arm.s` | 生成 AArch64 汇编，便于对照 Android 设备 |
| `nm f.o` | 列出符号。T 为代码段定义，U 为未定义，W 为弱符号，u 为 GNU 唯一符号 |
| `nm -C f.o` | 列出符号并还原修饰前的名字 |
| `echo '_Z...' \| c++filt` | 还原单个修饰名 |
| `objdump -dC f.o` | 反汇编并还原符号名 |
| `readelf -S f` | 查看 ELF 节及大小 |
| `size f` | 查看 .text、.data、.bss 大小 |
| `javac X.java ; javap -c -p X` | 编译 Java 并反汇编字节码，观察类型擦除 |

以下保留原书命令与英文对照。

```
g++ -O0 -c f.cpp -o f.o        compile only, no optimisation, keep it readable
g++ -O2 -S f.cpp -o f.s        emit optimised x86-64 assembly
clang++ --target=aarch64-linux-gnu -O2 -S f.cpp -o f.arm.s   emit ARM (Android) assembly
nm f.o                         list symbols (T=defined text, U=undefined, W=weak/COMDAT, u=unique)
nm -C f.o                      same, demangled
echo '_Z...' | c++filt         demangle one symbol
objdump -dC f.o                disassemble, demangled
readelf -S f                   list ELF sections and sizes
size f                         .text/.data/.bss sizes
javac X.java ; javap -c -p X   compile Java / disassemble bytecode (see erasure)
```

<a id="ch24"></a>

# 附录 B　练习总表

- **1.1**　使用 `javap` 观察 Java 擦除，验证 T 如何变成 Object。
- **2.1**　编译并用 `nm` 观察目标文件，查看链接阶段如何解析 `printf`。
- **3.1**　用 `nm` 和 `c++filt` 验证 `mymax<int>`、`mymax<double>` 是两个函数。
- **3.2**　验证同一类模板的两个实例化各有一套成员函数。
- **3.3**　观察两阶段查找，看看含依赖性错误的模板为何直到实例化才报错。
- **4.1**　比较 C++98 与 C++11 中的 `>>` 和 `auto`。
- **4.2**　用 `if constexpr` 替换 SFINAE 分支。
- **4.3**　写一个 C++20 概念，观察更易读的报错。
- **5.1**　用 C++11 可变参数模板递归求和。
- **5.2**　用 C++17 折叠表达式求和。
- **7.1**　用特化实现 `is_pointer`。
- **7.2**　验证 `constexpr fib(20)` 在汇编里变成字面量 `6765`。
- **7.3**　用 `nm` 验证 `Tag<A>::kTag` 和 `Tag<B>::kTag` 是不同的符号。
- **8.1**　用 `readelf -S` 查看各节，用 `nm` 找到虚函数版本需要的虚表。
- **10.1**　反汇编自己的结课项目注册表。

亲手输入，编译，再反汇编。这就是本书的方法。让编译器用实际结果验证书中的结论。

<a id="ch25"></a>

# 附录 C　读懂汇编，x86-64 与 ARM/aarch64 指令参考

全书一直在把短小的 C++ 函数编译为机器码。如果反汇编清单看起来全是费解的缩写，可以把这份附录当作词典。目标是读懂本书用 g++ 生成的 x86-64 汇编，以及用 Clang 生成的 ARM/aarch64 汇编。后者也是现代 Android 手机上常见的架构。

不必背诵，用到时再查。下面会用通俗的语言解释指令，结合书中出现过的代码，说明两类处理器的异同及原因。

## C.0　用五分钟建立基本认识

CPU 反复做三件事，读取数值，执行小操作，再写回结果。常用的值大多存放在**寄存器**中。寄存器是处理器内部极快的小型存储单元，数量只有几十个，处理器经常需要在寄存器和容量更大、速度更慢的**内存**之间搬运数据。

汇编是机器指令便于阅读的写法。一行通常对应一个操作，例如复制寄存器的值、相加或在相等时跳转。C++ 的 `return a > b ? a : b;` 会变成几条这样的指令。

- **x86-64** 常见于配备 Intel 或 AMD 芯片的笔记本、台式机和服务器。它采用复杂指令集（CISC），指令长度可变，有些算术指令能直接读取内存操作数。
- **ARM/aarch64** 广泛用于手机、平板、Apple Silicon Mac 和越来越多的服务器。AArch64 的 A64 指令集采用精简指令集（RISC）设计，每条指令固定 4 字节，主要通过专门的加载和存储指令访问内存，称为加载／存储架构。

为什么手机偏爱 RISC？一个历史原因是译码器。固定长度的指令较容易解码，有助于简化芯片前端、降低功耗。对靠电池工作的设备而言，每瓦能完成多少工作很重要。今天两类处理器的差距已经缩小，移动设备的技术路线却由此延续下来。

## C.1　两种语法怎么看

初学者最容易混淆的是两套工具链把操作数按相反的顺序打印。

**本书 x86-64 的 g++ 使用 AT&T 语法。** `操作 源, 目的`，目标在右边，寄存器前有 `%`，立即数前有 `$`。

```
mov  %rdi, %rax      # copy rdi INTO rax   (rax = rdi)
add  $1,   %rax      # rax = rax + 1
```

**ARM/aarch64 的目标在前。** `操作 目的, 源1, 源2`，寄存器前无 `%`，立即数用 `#` 标识。

```
mov  x0, x1          # copy x1 INTO x0   (x0 = x1)
add  x0, x0, #1      # x0 = x0 + 1
```

先记住本书采用的约定，**x86 的 AT&T 语法把目标写在最后，ARM 把目标写在最前。**

## C.2　寄存器与调用约定

函数之间必须事先约定参数放在哪里、返回值从哪里取。这套规则叫作**调用约定**，也解释了为什么反汇编里总出现同一批寄存器。

**x86-64 的 System V 约定（Linux、macOS）。** 整数和指针参数依次放在 `%rdi, %rsi, %rdx, %rcx, %r8, %r9`，返回值通常放在 `%rax`。64 位寄存器的低 32 位另有名字，如 `%eax` 对应 `%rax`，`%edi` 对应 `%rdi`。32 位 `int` 常用 e 开头的名字，64 位指针用 r 开头的名字。所以函数接收 `(int a, int b)` 时，参数位于 `%edi` 和 `%esi`。

**aarch64 的 AAPCS64 约定。** 前八个普通整数或指针参数使用 `x0` 至 `x7`，返回值通常用 `x0`。`w0` 是 `x0` 的低 32 位。返回 `int` 时看 `w0`，返回指针时看 `x0`。`sp` 是栈指针。`x29` 常用作帧指针，为调试器提供稳定基准。`x30` 是保存返回地址的**链接寄存器**，这一点与 x86 很不同，稍后讲 `bl` 和 `ret` 时还会看到。

读手机反汇编时先找 **`x0` 或 `w0`**，普通第一个参数和返回值通常都在这里。

## C.3　x86-64 常见指令

### mov 和 movl　复制数值

把值从一处复制到另一处，不做算术运算。`movl` 是 32 位形式，对应这里的 C++ `int`。`mov %edi, %eax` 将第一个整数参数复制到返回寄存器。寄存器间复制很便宜，有时处理器还能通过寄存器重命名消除实际搬运。若 `mov` 要读内存，成本就不同了，可参看后面对 `ldr` 的介绍。

### cmp 和 cmpl　比较两个值

做减法，丢弃数值结果，只保留零、负数等状态标志位，供后续指令使用。`cmp %esi, %edi` 比较两个整数参数。ARM 上也有同样的思路。

### cmovge　条件移动，无分支选择

根据先前 `cmp` 设置的标志位，只在条件成立时把源值复制到目标。`cmovge` 表示有符号大于等于时移动，同族还有 `cmovl`、`cmovne`、`cmovg` 等。没有条件跳转，处理器就无需预测这个分支的方向。

本书中 g++ 把取较大值的 `return a > b ? a : b;` 编译成以下无分支代码。

```
cmp     %esi, %edi       # compare a and b
mov     %esi, %eax       # eax = b
cmovge  %edi, %eax       # if a >= b, eax = a   -> eax now holds max(a,b)
ret
```

**为什么重要？** 条件表达式和 `if` 常被编译为分支。现代 CPU 会预测分支方向并提前执行，猜错后就要丢弃推测结果，重新开始。一次预测失败可能损失约 15 至 20 个周期，实际代价取决于处理器。比较两个难以预测的数值时，`cmov` 可以避免这笔开销。Intel 于 1995 年在 Pentium Pro 引入这组指令，当时不断加深的流水线正让预测失败越来越昂贵。`cmov` 也会形成数据依赖，因此在分支很容易预测时，普通跳转有时更快。

### lea　有效地址计算

`lea` 计算“基址＋索引 × 比例＋偏移”，将结果存入寄存器，完全不访问内存。编译器常借它在一条指令里计算 `x*4 + y` 或 `x + 1`。例如 `lea 1(%rdi), %eax` 实现 `eax = rdi + 1` 的低 32 位结果。ARM 则常用可附带移位的 `add` 完成类似工作。

### call 和 ret　进入和离开函数

x86 的 `call` 将返回地址压入栈内存并跳到函数，`ret` 弹出地址并跳回。ARM 的调用指令会先将返回地址放入寄存器 `x30`。间接调用如 `call *%rax` 常来自虚函数或函数指针，目标较难预测。若编译器无法确定目标，也就很难内联。这是虚调用的重要成本。

### add　加法

把源加到目标上。`add %esi, %eax` 即 `eax = eax + esi`。常见的寄存器整数加法延迟约一个周期，多条独立加法还可并行。它常用作衡量加载、除法和分支预测失败等开销的参照。

### push 和 pop　栈上的暂存空间

`push` 下移栈指针并把值写到栈顶，`pop` 取回该值并上移栈指针。函数用它们保存借用的寄存器，并在返回前恢复。AArch64 则常用 `stp` 和 `ldp` 一次保存或恢复两个寄存器。

### endbr64　间接分支的合法入口

在启用相关保护的 Linux 构建中，函数开头常见 `endbr64`。它标记间接跳转或调用可以合法到达的位置，不参与函数本身的计算。

Intel 在约 2020 年推出的 CET 控制流强制技术，旨在降低控制流被重定向到非预期位置的风险。启用间接分支跟踪（IBT）时，受检查的间接分支必须落在相应的入口指令上，否则处理器会报告异常。配套的影子栈保存受保护的返回地址副本，供返回时核对。阅读汇编时，把 `endbr64` 理解为合法函数入口即可。

## C.4　ARM/aarch64 常见指令

记住，目标写在前面，`#` 标记立即数，`w0` 是 `x0` 的 32 位视图。

### mov　复制值或装入小常量

在寄存器之间复制，或装入可编码的立即数。`mov w0, w1` 表示 `w0 = w1`。与 x86 的 `mov` 作用相同，操作数顺序不同。

### cmp　比较

与 x86 的 `cmp` 一样，做减法、保留标志位、丢弃数值结果，为后续条件指令做准备。书中的例子是 `cmp w0, w1`。

### csel　无分支条件选择

`csel dst, a, b, cond` 实现 `dst = cond ? a : b`。它根据条件从两个寄存器中选一个，作用类似 x86 的 `cmov`。Clang 把 `return a > b ? a : b;` 编译成下面的形式。

```
cmp   w0, w1             # compare a and b
csel  w0, w0, w1, gt     # w0 = (a > b) ? a : b   -> the maximum
ret
```

`csel` 这一行表示在 `w0` 和 `w1` 中选一个写入 `w0`，大于条件成立时选择前者。三条指令就实现了取最大值，没有条件跳转。

**cmovge 与 csel。** 两者都能避开分支预测失败。x86 的 `cmov` 有两个操作数，满足条件时才用源覆盖目标。ARM 的 `csel` 可以指定两个独立的源和另一个目标，选择更灵活。

**为何 ARM 只保留少量条件指令？** 旧式 32 位 ARM 的很多指令都可附带条件，例如 `ADDGT` 和 `MOVEQ`，称为谓词执行。这样做占用指令编码位，也会增加乱序执行的复杂度。设计 AArch64 时，ARM 取消了这种通用形式，保留 `csel`、`csinc`、`cset` 等适用于无分支选择的指令，使编码和执行逻辑更简单。

### ldr 和 str　加载与存储

`ldr` 把内存值读入寄存器，`str` 将寄存器值写回内存。加载／存储架构使用专门的访存指令。`ldr w0, [x0]` 将 `x0` 指向的整数读入 `w0`。`str w0, [sp, #12]` 将 `w0` 写到栈上。方括号表示该地址处的内存，`[sp, #12]` 是栈指针加 12 字节的位置。

**两类指令集的区别。** x86 的 `add (%rdi), %eax` 能在一条指令里读内存并相加。ARM 先用 `ldr` 读入寄存器，再执行 `add`，有需要才用 `str` 写回。指令数多一些，每条的结构更简单、统一。

**访存成本。** 寄存器加法可能只需约 1 个周期，命中 L1 缓存的加载可能要约 4 个周期，一路未命中而访问主存则可能要数百个周期。这些数字因芯片而异。让热点数据小而集中、少沿指针逐层查找、优先用连续数组，背后都是为了减少昂贵的加载。

### stp 和 ldp　成对存取

`stp` 一次保存两个寄存器，`ldp` 一次恢复两个寄存器。AArch64 常用它们完成 x86 的压栈和出栈工作。看书中典型的函数序言和尾声。

```
stp  x29, x30, [sp, #-16]!   # on entry: save frame pointer AND link register
...
ldp  x29, x30, [sp], #16     # on exit: restore both
```

保存的是帧指针 `x29` 和链接寄存器 `x30`。还要调用其他函数的非叶函数通常需要先保留自己的返回地址，因为下一次调用会覆盖 `x30`。`!` 和尾部的 `#16` 分别对应前索引写回和后索引寻址。指令在访存的同时更新 `sp`，把分配或回收栈空间也一起做了。

### bl、blr、b 和 ret　跳转与调用

- **`b`** 无条件跳转，类似 `goto`，可用于循环和条件分支的控制流，不保存返回地址。
- **`bl`** 跳转并链接，调用固定标号处的函数，将返回地址保存在 `x30`。
- **`blr`** 通过寄存器中的地址间接调用，并保存返回地址。虚函数和函数指针常用它。
- **`ret`** 返回，默认跳到 `x30` 中的地址。

本书示例如下。

```
bl   helper              # call helper(); return address into x30
blr  x8                  # call through a pointer/vtable slot in x8
ret                      # jump back to the address in x30
```

**再看链接寄存器。** x86 的 `call` 每次都把返回地址写入栈。ARM 的 `bl` 只写 `x30`。不再调用其他函数的叶函数，通常直接 `ret` 即可，无须为返回地址访问栈。非叶函数则常用前面的 `stp x29, x30` 保存返回地址，因为嵌套的 `bl` 会覆盖它。是否保存 `x30` 因而是判断函数内有无调用的重要线索。

**成本。** 固定目标的 `b` 和 `bl` 通常容易预测。间接调用 `blr` 的目标更难预测，目标未知时还会妨碍内联。分析 Android 虚调用开销时，可以从这种指令入手。

### add　加法

ARM 使用三个操作数，目标可以独立于两个源。`add w0, w0, w1` 表示 `w0 = w0 + w1`，`add x0, x0, #1` 则加上常量。x86 的 `add %esi, %eax` 要覆盖其中一个源。ARM 的 `add w0, w1, w2` 可保留两个输入，还可以在同一指令里指定移位，例如 `add x0, x1, x2, lsl #3`，覆盖了 x86 常用 `lea` 完成的许多计算。

### adrp　取得远处目标的页地址

`adrp` 用相对程序计数器的偏移计算目标所在的 4 KB 页基址。随后的 `add` 或 `ldr` 补上页内偏移，便能定位全局变量、字符串常量或函数。

```
adrp  x0, message              # x0 = page containing 'message' (relative to here)
add   x0, x0, #:lo12:message   # add the low 12 bits -> exact address of 'message'
```

**为什么分两步？** 每条 A64 指令只有 4 字节，装不下完整的 64 位地址。现代代码还常要求位置无关，Android 上的地址空间布局随机化会改变装载位置。相对程序计数器编码偏移需要的位数较少，整体移动代码时仍能使用。`adrp` 以页为单位覆盖约 ±4 GB，再由 `add` 补齐低 12 位。x86-64 有类似的 `%rip` 相对寻址，但变长指令往往能在一条指令里容纳更多偏移信息。

## C.5　把指令连起来读，完整分析一个函数

下面对照两种芯片上取两个整数较大值的函数。C++ 源码相同。

```cpp
int mymax(int a, int b){ return a > b ? a : b; }
```

**x86-64，使用 g++。**

```
endbr64                  # CET landing pad — legal entry point
cmp     %esi, %edi       # compare a (edi) with b (esi)
mov     %esi, %eax       # eax = b
cmovge  %edi, %eax       # if a >= b, eax = a   -> eax holds the max
ret                      # return (answer in eax); pops return address off the stack
```

**aarch64，使用 Clang。**

```
cmp   w0, w1             # compare a (w0) with b (w1)
csel  w0, w0, w1, gt     # w0 = (a > b) ? a : b   -> the max, branchlessly
ret                      # return (answer in w0); jumps to the address in x30
```

两边都先比较并设置标志位，再做无分支选择。x86 用 `cmovge`，ARM 用 `csel`，都避开了这次条件分支的预测风险。第一个参数分别由 `%edi` 和 `w0` 传入，结果经 `%eax` 和 `w0` 返回，符合调用约定。返回机制则各有不同，x86 从栈中弹出地址，ARM 跳到链接寄存器 `x30` 指向的位置。同一个小函数，现在你已能读懂它在两种芯片上的实现。
