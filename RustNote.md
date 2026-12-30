# Rust Note

## 1. Rust 基础

### 1.1 Rust 简介

Rust 诞生于 2006 年，Mozilla 于 2009 年开始赞助该项目，于 2010 年开源。Rust 是一门系统编程语言，它的设计目标是提供一种安全、并发、实用的编程语言。

### 1.2 Rust 版本历史

1. 早期阶段(2006 - 2010) Mozilla研究院的格雷顿·霍尔（Graydon Hoare）在 2006 年首次开发。
2. 0.1 版本 (2012) 第一个官方预览版
3. 1.0 版本 (2015) 第一个稳定版本
4. 1.90.0 版本 (2025-09-19) 最新版本(截止学习日)

版本按照 6 周更新一个正式版本的速度进行迭代

Edition 版本

- `2015` - rust 初始版本，无兼容细节

### 1.3 工具介绍

1. `rustc` 编译器 - Rust 语言的编译器

    - `rustc --version` - 查看 rustc 版本
    - `rustc --help` - 查看 rustc 帮助

2. `cargo` 包管理工具 - Rust 语言的包管理工具

    - `cargo new <project name>` - 创建一个新的 Rust 项目
    - `--vcs` - 指定版本控制系统（如 git）
    - `--lib` - 创建一个库项目
    - `cargo build` - 编译项目，会将编译后的文件放在 `target` 目录下（debug/release 中）
    - `--release` - 在优化模式下构建可执行文件
    - `cargo run` - 编译并运行项目
    - `cargo check` - 检查当前项目是否能通过编译（不会生成可执行文件）
    - `cargo test` - 测试项目
    - `cargo doc` - 生成项目文档
    - `--open` - 生成文档后自动打开
    - `cargo publish` - 发布项目项目到 crates.io
    - `cargo clean` - 清理项目
    - `cargo update` - 更新项目依赖(忽略 Cargo.lock 文件中的小版本锁定)

3. `rustup` 工具链管理器 - Rust 语言的工具链管理器

    - `rustup self update` - 更新 rustup 工具本身
    - `rustup self uninstall` - 卸载 rust 所有程序
    - `rustup update` - 更新 rust 工具链
    - `rustup install nightly` - 安装 nightly 版本的 rust 工具链
    - `rustup default nightly` - 设置默认工具链为 nightly 版本

### 1.4 环境

参考官方文档 [安装 Rust](https://www.rust-lang.org/zh-CN/tools/install)。

- 安装: `curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh`
- 配置: `export PATH="$HOME/.cargo/bin:$PATH"`
- 校验: `rustc --version`
- 升级: `rustup update`
- 卸载: `rustup self uninstall`

### 1.5 Hello World

```rust
// hello.rs
fn main() {
    println!("Hello, world!");
}
```

运行：

1. rustc 编译运行

    - 编译: `rustc hello.rs`
    - 运行: `./hello`

2. cargo 管理运行

    - 创建项目: `cargo new hello`
    - 运行: `cargo run`
    - 编译: `cargo build`

说明:

- `println!` 是一个宏，用于打印输出到控制台。（宏在 Rust 中以感叹号结尾）

### 1.6 cargo 命令

- `cargo new <project name>` - 创建一个新的 Rust 项目
  - `--vcs` - 指定版本控制系统（如 git）
  - `--lib` - 创建一个库项目
- `cargo build` - 编译项目，会将编译后的文件放在 `target` 目录下（debug/release 中）
  - `--release` - 在优化模式下构建可执行文件
- `cargo run` - 编译并运行项目
- `cargo check` - 检查当前项目是否能通过编译（不会生成可执行文件）
- `cargo test` - 测试项目
- `cargo doc` - 生成项目文档
  - `--open` - 生成文档后自动打开
- `cargo publish` - 发布项目项目到 crates.io
- `cargo clean` - 清理项目
- `cargo update` - 更新项目依赖(忽略 Cargo.lock 文件中的小版本锁定)

cargo 默认会创建一个如下的项目结构：

```shell
.
├── Cargo.toml
└── src
    └── main.rs
```

- `Cargo.toml` - 项目配置文件
- `src` - 项目源码目录

## 2. Rust 通用基础

### 2.1 变量

#### 2.1.1 变量声明

Rust 中使用 `let` 关键字声明变量。变量后面可以跟一个冒号 `:` 和类型名，但是不是必须的，Rust 可以根据变量的值推断出类型。还可以将类型放在变量值的后面

```rust
fn main() {
    let a: i32 = 5; // 显式指定类型
    let b = 5; // 根据值推断类型
    let c: i32; // 未初始化变量
    let d = 5i32; // 后缀指定类型
}
```

#### 2.1.2 不可变变量

Rust 中的变量默认是不可变的，使用 `let` 关键字声明。定义后不可再次赋值。但是可以被再次定义来遮蔽。

```rust
fn main() {
    let x = 5;
    println!("The value of x is: {}", x);   // 5

    // x = 6; // error: cannot assign twice to immutable variable

    let x = 7;  // 正常工作
    println!("The value of x is: {}", x);   // 7
}
```

### 2.2 常量

常量使用 const 声明，因为常量始终不可变，无需也无法使用 mut 关键字，且常量定义需要标注类型，无法将需要运行时计算（函数返回等）的值赋值给常量

```rust
const THREE_HOUR_SECONDS: u32 = 60 * 60 * 3;
```

### 2.3 变量遮蔽（shadow）

在同一个作用域下，变量可以使用 let 重复声明（且可以是不同的类型），后面声明的变量可以对前面声明的变量进行遮蔽，被遮蔽的变量不会立即释放，会等到作用域结束才会释放

```rust
fn main() {
    let x = 5;

    let x = x + 1;
    println!("x = {}", x);   // x = 6

    let x = "hello";
    println!("x = {}", x);   // x = hello
}
```

在不同作用域下，内部能够遮蔽外部变量

```rust
fn main() {
    let x = 5;

    let x = x + 1;
    println!("x = {}", x); // x = 6
    {
        let x = "hello";
        println!("x = {}", x); // x = hello
    }
    println!("x = {}", x); // x = 6
}
```

### 2.4 数据类型-标量类型（scalar）

#### 2.4.1 整数类型

| 长度 | 有符号 | 无符号 | 备注 |
| ---- | ------ | ------ | --------- |
| 8 bit | i8 | u8 | 范围: [-128, 127] [0, 255] |
| 16 bit | i16 | u16 | 范围: [-32768, 32767] [0, 65535] |
| 32 bit | i32（默认） | u32 | 范围: [-2 ^ 31, 2 ^ 31 - 1] [0, 2 ^ 32 - 1] (总共约 42亿) |
| 64 bit | i64 | u64 | 范围: [-2 ^ 63, 2 ^ 63 - 1] [0, 2 ^ 64 - 1] (总共约 1.8 * 10 ^ 19) |
| 128 bit | i128 | u128 | 范围: [-2 ^ 127, 2 ^ 127 - 1] [0, 2 ^ 128 - 1] |
| arch | isize | usize | 在 32 位架构上为 32 位，64 位架构上为 64 位 |

表达方式:

| 数字字面量 | 示例 | 备注 |
| --------- | --------- | --------- |
| Decimal | `1_000` | 十进制，等同于 `1000` |
| Hex | `0x1a` | 十六进制表示，等于 26 |
| Octal | `0o17` | 八进制表示，等于 15 |
| Binary | `0b101` | 二进制表示，等于 5 |
| Byte | `b'A'` | 字节字面量，等于 65。实际类型为 `u8`。 |

其他特点

- Rust 对整数字面量的默认推导类型为 `i32`
- 可以使用字面量+类型后缀，来指定类型，如 `100u32` 表示 `100` 这个数的类型为 `u32`

整数溢出

Rust 中在 debug 模式下，整数溢出会导致程序 panic。在 release 模式下，会进行 wrapping 操作，即溢出后会从最小值开始计数。

```rust
fn main() {
    let mut item: u8 = 250;
    item = item + 10;
    println!("item = {}", item);
}
```

- 使用 `cargo build` 构建后运行，会报错： `attempt to add with overflow`
- `使用 cargo build --release` 构建后运行，会正常运行，输出 `item = 4`

标准库中提供了一些额外的方法处理整数溢出的情况:

- 以 `wrapping_` 为前缀的方法会在溢出的时候进行环绕
- 以 `checked_` 为前缀的方法会在溢出的时候返回 `None`
- 以 `overflowing_` 为前缀的方法会返回一个元组，第一个元素为计算结果，第二个元素为是否溢出
- 以 `saturating_` 为前缀的方法会在溢出的时候返回最大值或最小值

```rust
fn main() {
    let item: u8 = 250;
    // wrapping item = 4
    println!("wrapping item = {:?}", item.wrapping_add(10));
    // checked item = None
    println!("checked item = {:?}", item.checked_add(10));
    // overflowing item = (4, true)
    println!("overflowing item = {:?}", item.overflowing_add(10));
    // saturating item = 255
    println!("saturating item = {:?}", item.saturating_add(10));
}
```

#### 2.4.2 浮点数类型

| 长度 | 类型 | 备注 |
| ---- | ------ | --------- |
| 32 bit | f32 | 单精度浮点数 |
| 64 bit | f64 | 双精度浮点数(默认) |

#### 2.4.3 数值运算

| 运算符 | 示例 | 解释 | 是否可重载 |
| -- | -- | -- | -- |
| + | expr + expr | 算术加法 | Add |
| += | var += expr | 算术加法并赋值 | AddAssign |
| - | expr - expr | 算术减法 | Sub |
| -= | var -= expr | 算术减法并赋值 | SubAssign |
| * | expr * expr | 算术乘法 | Mul |
| *= | var *= expr | 算术乘法并赋值 | MulAssign |
| / | expr / expr | 算术除法（向 0 截取最接近的整数） | Div |
| /= | var /= expr | 算术除法并赋值（向 0 截取最接近的整数） | DivAssign |
| % | expr % expr | 算术取余 | Rem |

#### 2.4.4 布尔类型

布尔类型 (bool) 只有两个值：`true` 和 `false`。布尔类型占用 1 个字节。

```rust
fn main() {
    let t = true;
    let f: bool = false;
}
```

#### 2.4.5 字符类型

字符类型(char)使用单引号指定，占用 4 个字节。使用的是 Unicode 编码。

```rust
fn main() {
    let c = 'c';
    let a: char = 'Ä';
    let emoji = '😄';
}
```

### 2.5 数据类型-复合类型（compound）

Rust 内置了两种复合类型：元组(tuple)和数组(array)

#### 2.5.1 元组（tuple）

特点:

- 元组是一个固定长度的有序集合，声明后无法增减元素
- 元组使用圆括号 `()` 定义，元素之间用逗号分隔
- 元组可以包含不同类型的元素
- 元组的元素可以通过索引访问，索引从 0 开始。例如 `let t = (1, 2, 3); let a = t.0;`
- 元组的元素可以通过模式匹配解构赋值，例如 `let (a, b, c) = (1, 2, 3);`
- 不带有任何元素的元组成为单元元组（unit tuple），值和类型均为: `()`
- 一个表达式没有明确的返回值，就会隐式返回单元元组 `()`

```rust
fn main() {
    let a: (i32, f64, char) = (1, 2.5, 'a');
    println!("a = {:?}", a); // a = (1, 2.5, 'a')
    println!("a0 = {:?}", a.0); // a0 = 1
    let b = empty();
    println!("b = {:?}", b); // b = ()
}

fn empty() {
    println!("返回单元元组的函数")
}
```

#### 2.5.2 数组（array）

特点：

- 数组是一个固定长度的有序集合，声明后长度不可改变
- 数组使用方括号 `[]` 定义，元素之间用逗号分隔
- 数组的元素类型必须相同
- 数组的元素可以通过索引访问，索引从 0 开始。例如 `let a = [1, 2, 3]; let b = a[0];`
- 数组的类型定义为 `[类型; 长度]`。例如 `let a: [i32; 3] = [1, 2, 3];`
- 数组也可以使用 `[值; 长度]` 定义。例如 `let a: [i32; 3] = [100; 3];`，等价于 `let a = [100, 100, 100];`
- 数组的索引越界可能会通过编译，也可能会导致运行时 panic

### 2.6 语句与表达式

- 语句的指令会执行某些行为却不返回值
- 表达式的指令则会在执行结束后产生一个值作为结果，表达式的结尾没有分号，如果一个表达式，在结尾添加分号，就会变成语句。

注意：不能以是否以分号结尾来区分语句和表达式，但通常语句的结尾会有分号，而表达式的结尾没有分号。

例子：

在 Rust 中，使用 let 关键字创建变量并绑定值时使用的指令是语句。故 `let x = (let y = 5);` 将会报错。因为 `let y = 5` 是一个语句，而不是表达式。

### 2.7 函数

函数定义的完整语法：

```rust
fn 函数名(参数1: 类型1, 参数2: 类型2) -> 返回值类型 {
    // 函数体
}
```

- `fn` 为函数关键字
- 函数名为标识符，遵循 Rust 蛇形命名法（snake case）
- 参数为可选的，可以没有，也可以有多个。每个参数都有名称和类型
- 返回值类型为可选的，使用 `-> 类型` 表示。若无返回，Rust 会隐式返回单元元组
- 函数体为大括号 `{}` 中的代码块
- 函数的返回值等同于函数体最后一个表达式的值。也可以使用 `return` 关键字指定一个值提前从函数中返回。

### 2.8 注释

Rust 中使用 `//` 进行单行注释。进行多行注释的时候，需要每一行都以 `//` 开头。

Rust 的编码风格通常在代码行的上一行进行注释。

Rust 还支持 `///` 进行文档注释，支持 markdown 语法。用来编写函数的文档注释。

### 2.9 if 表达式

if 表达式的完整语法:

```rust
if 条件 {
    // 条件为 true 时执行
} else {
    // 条件为 false 时执行
}
```

- if 中的条件，必须是一个 bool 类型的表达式，不能是其他类型的表达式。Rust 不会自动进行类型转换。例如 无法使用 `if 1 { }` 这样的表达式。
- else 语句块并非必须
- 可以嵌套使用 `else if` 语句块，来添加多个条件分支
- if 是一个表达式，它会返回一个值
- if 的所有分支可能返回的值都必须是同一种类型。如果类型不同，会触发编译错误。
- 在 let 语句中可以使用 if 表达式 `let x = if 条件 { 值1 } else { 值2 };`

### 2.10 loop 循环

loop 循环的完整语法:

```rust
loop {
    // 循环体
}
```

- loop 循环会无限执行，直到使用 `break` 关键字跳出循环
- loop 是表达式，可以在 break 语句中返回值 `break 返回值;`
- 定义 loop 的时候，可以添加标签，标签必须以 `'` 开头，定义如下： `'tag_name: loop {}`
- 可以使用 `break 'tag_name;` 跳出指定的循环
- 可以使用 `continue 'tag_name;` 跳过指定的循环

```rust
use rand::Rng;
fn main() {
    let mut a = 0;
    let base = 5;
    let result_num = loop {
        let rand_num = rand::thread_rng().gen_range(1..=100);
        a += 1;
        if rand_num % base == 0 {
            break rand_num;
        }
    };
    println!("循环了:{a}次; 获得的{base}的倍数是:{result_num}");
}
```

### 2.11 while 循环

while 循环的完整语法:

```rust
while 条件 {
    // 条件为真实时执行的循环体
}
```

```rust
fn main() {
    let mut i = 1;
    while i < 100 {
        if i % 2 == 0 {
            println!("{} 是偶数", i);
        }
        i += 1;
    }
}
```

### 2.12 for 循环

for 循环主要用来做集合迭代，防止索引越界

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    for i in a {
        println!("{}", i);
    }
}
```

## 3. 所有权

所有权，是 Rust 用来管理堆内存的一种机制。从堆上申请的内存空间，始终都只会被一个作用域所持有其内存的管理权限，当该作用域结束后，所持有的堆内存空间即可被安全的释放。

> 堆和栈
>
> 在编程语言中，内存主要分为堆和栈两种。
>
> 栈内存：栈内存是一种线性数据结构，它的访问速度快，但是容量较小。栈内存主要用来存储在编译时即可确定大小的内存，如内置的整型、浮点型、布尔型等。
>
> 堆内存：堆内存是一种非线性数据结构，它的访问速度慢(需要进行随机寻址)，但是容量大(通常取决于操作系统)。堆内存主要用来存储无法在编译时确定大小的内存，如字符串、数组等。
>
> 例如：在调用一个函数时，传入函数的值（包括指向堆内存的指针）以及函数体内的本地变量都会被推入栈，当函数执行完后，这些值也会被从栈上移除。

### 3.1 所有权规则

- Rust 中的每一个值都有一个对应的所有者
- 在同一时间内，值有且仅有一个所有者
- 当所有者离开自己的作用域后，它持有的值就会被丢弃

### 3.2 变量作用域

使用 `{}` 可以创建出一个新的作用域，在离开 `}` 后，作用域内的变量就会被销毁。

### 3.3 内存与分配

在 Rust 中，创建一个存储在堆上的变量时，会在堆和栈上分别分配一块内存。以 `String` 类型为例，`String` 类型在栈上存储了一个指向堆内存的指针，以及字符串的长度和容量。实际内存布局如图所示。当 S1 变量到作用域结束，会自动调用 `drop` 函数，释放堆空间内存。

![rust_String_memory](./excalidraw/rust_String_memory.png)

#### 3.4 移动

在 Rust 中，以下几种情况会存在移动：

- 变量赋值
- 函数调用
- 函数返回

移动的本质：对栈空间的变量内容进行复制，堆空间的数据保持不变。内存变化如下。复制出 S2 后，S1 失效，不能再使用。

![rust_String_memory_move](./excalidraw/rust_String_memory_move.png)

对数据存储在堆上的变量进行赋值时，会发生移动。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 被移动到 s2 中，s1 失效
    println!("{}", s2);
    // println!("{}", s1);  // 编译错误，s1 已失效
}
```

直接将堆变量传递给函数，也会发生移动。

```rust
fn main() {
    let s1 = String::from("hello");
    show(s1);
    // println!("{}", s1);  // 编译错误，s1 已失效
}

fn show(s: String) {
    println!("{}", s);
}
```

将堆变量做为函数返回值进行返回时，也会发生移动。

```rust
fn main() {
    let s1 = String::from("hello");
    println!("{:p}", s1.as_ptr());  // 0x143605e10
    let s2 = show(s1);
    println!("{:p}", s2.as_ptr());  // 0x143605e10
    // println!("{}", s1);  // 编译错误，s1 已失效
}

fn show(s: String) -> String {
    println!("{:p}", s.as_ptr());  // 0x143605e10
    println!("{}", s);  // hello
    s
}
```

#### 3.5 克隆

如果确实需要对堆上的数据进行复制，需要使用 `clone` 方法。新产生的 s2 所指向的数据与 s1 不同。克隆的本质实际上是对栈和堆上的数据都进行了复制。示例如图所示。

![rust_String_memory_clone](./excalidraw/rust_String_memory_clone.png)

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();  // s1 的数据克隆了一份到 s2 中，s1 未失效
    println!("s2={}, s2的地址={:p}", s2, s2.as_ptr());  // s2=hello, s2的地址=0x11f605e20
    println!("s1={}, s1的地址={:p}", s1, s1.as_ptr());  // s1=hello, s1的地址=0x11f605e10
}
```

#### 3.6 借用（引用）

借用分为可变借用和不可变借用，其本质内存模型均如下图所示，s2 在栈区存储一个指向 s1 变量的引用，在使用 s2 的时候，rust 会自动进行解引用。故可以直接操作 s1 指向堆区的数据。可变借用和不可变借用区别如下。

- 不可变借用：只能读取数据，不能修改数据，同一个变量，可以存在多个不可变借用。（共享读）
- 可变借用：可以读取数据，也可以修改数据，一个变量，如果需要创建可变借用，那么需要确保没有任何其他借用（包括不可变借用和可变借用）（独占写）

![rust_String_memory_borrow](./excalidraw/rust_String_memory_borrow.png)

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = &s1;  // s2 借用了 s1 的数据
    println!("s1={}, s1本来的地址={:p}, s1数据地址={:p}", s1, &s1, s1.as_ptr()); // s1=hello, s1本来的地址=0x16f9fa0c8, s1数据地址=0x145804300
    println!("s2={}, s2本来的地址={:p}, s2数据地址={:p}", s2, &s2, s2.as_ptr()); // s2=hello, s2本来的地址=0x16f9fa0e0, s2数据地址=0x145804300
    let s1_addr = &s1 as *const String;
    let s2_var = s2 as *const String;
    println!("s1_addr={:p}", s1_addr); // s1_addr=0x16f9fa0c8
    println!("s2_var={:p}", s2_var); // s2_var=0x16f9fa0c8
}
```

在判断一个变量是否可以创建可变借用的时候，rust 会自动检查并判断其他借用作用域，对于一个在后文中未使用的借用，rust 会自动将其释放

```rust
fn main() {
    let mut s1 = String::from("hello");
    let s2 = &s1;  // s2 借用了 s1 的数据

    println!("s2={}", s2);

    let s3 = &mut s1;  // s3 以可变的方式借用 s1，此处会自动判断 s2，s2 在后文中未被使用，故可以正常创建 s3
    println!("s3={}", s3);

    // println!("s2={}", s2);  // 如果此处取消注释，s2 的作用域会到此处才算结束，导致 s3 无法正常创建。编译报错
}
```

题外话

为什么字符串可变，字符串字面量不可变？

- 字符字面量实际是一个不可变的字符串切片(&str)，相当于只是一个字符串的只读借用。故无法修改其值。

```rust
fn print_type_of<T>(_: &T) {
    println!("类型: {}", std::any::type_name::<T>());
}

fn main() {
    let s1 = "hello";
    let s2 = String::from("hello");
    print_type_of(&s1);  // &str
    print_type_of(&s2);  // alloc::string::String
}
```

#### 3.7 copy trait

Rust 提供了一个名为 Copy 的 trait，用来标注存储在栈上的数据类型。如果一个类型实现了 Copy trait，那么这个类型在赋值、函数调用、函数返回时，会自动进行复制，而不是移动。
如果一个类型本身或其任意成员实现了 Drop trait，那么这个类型就无法实现 Copy trait。
通常一些简单的标量类型，都可以实现 Copy trait
