---

tags: [算法设计, C语言, 编程基础, 语法, 数据类型]
date: 2024-01-01
difficulty: 基础
related:
  - [[线性表]]
  - [[栈]]
  - [[队列]]
  - [[算法复杂度]]
---

# C语言基础语法

## 概述

C语言是一种通用的、过程式的结构化编程语言，由Dennis Ritchie于1972年在贝尔实验室开发。它是系统编程的首选语言，同时也广泛适用于应用开发，特别在AI时代，C语言由于代码运行快而获得更多的青睐。C语言提供了丰富的数据类型、控制结构和内存管理功能，是学习和实现各种[[数据结构]]及其算法设计的理想语言。

## 编程环境获得更多的青睐
- **编译器**：GCC、Clang、Visual Studio 等
- **开发环境**：VSCode、Eclipse 等
- **标准库**：C标准库（libc）或 GNU C库（glibc）
- **AI工具**：如Trae、 GitHub Copilot 等
- **中文编码**：UTF-8、GBK、GB2312 等

## 第一个C程序

```c
#include <stdio.h> // 预处理指令，包含标准输入输出库

int main() {
    printf("Hello, World!\n"); 
    return 0;
}
```

## 基本数据类型

### 整型
```c
int a = -10;          // 基本整型，根据平台可能是16位或32位
short b = 5;          // 短整型，16位整数
long c = 1000000L;    // 长整型，根据平台可能是32位或64位
long long d = 10000000000LL; // 长长整型，至少64
unsigned int e = 10;  // 无符号整型
```

### 浮点型
```c
float pi = 3.14159f;     // 单精度浮点，约7位有效数字
double e = 2.718281828;  // 双精度浮点，约15位有效数字
long double phi = 1.6180339887L; // 长双精度浮点，约33位有效数字
```

### 字符型
```c
char ch = 'A';        // 单个字符，占用1个字节，存储ASCII码
char str[] = "Hello"; // 字符串，sizeof(str)为6（包括结束符'\0'）
```

### 布尔型
```c
bool isTrue = true; // 布尔型，占用1个字节，存储真或假
```

## 运算符
- **算术运算符**：`+`, `-`, `*`, `/`, `%`
- **关系运算符**：`==`, `!=`, `<`, `    >`, `<=`, `>=`
- **逻辑运算符**：`&&`, `||`, `!`   
- **位运算符**：`&`, `|`, `^`, `~`, `<<`, `>>`
- **赋值运算符**：`=`, `+=`, `-=`, `*=`, `/=`, `%=` 等
- **其他运算符**：`sizeof`, `&`（取地址）, `*`（解引用）等
  
### 取余运算示例
```c
int a = 10;
int b = 3;
int c = a % b;  // c的值为1
```

### 逻辑运算示例
```c
int a = 5;
int b = 10;
int c = (a > 0) && (b > 0);  // c的值为1（真）
int d = (a < 0) || (b > 0);  // d的值为1（真）
int e = !d;  // e的值为0（假）
```

## 控制结构

### 条件语句
```c
if (condition) {
    // 条件为真执行
} 
else if (another_condition) {
    // 另一个条件为真执行
} 
else {
    // 否则执行
}

// 三元运算符
int max = (a > b) ? a : b;
```

#### 示例
```c
int num = 10;
if (num > 0) {
    printf("Positive\n");
} 
else if (num < 0) {
    printf("Negative\n");
} 
else {
    printf("Zero\n");
}

// 三元运算
int abs_value = (num >= 0) ? num : -num;
printf("Absolute value: %d\n", abs_value);
```

### 循环语句
```c
// for循环
for (int i = 0; i < 10; i++) {
    printf("%d ", i);
}

// while循环
int i = 0;
while (i < 10) {
    printf("%d ", i);
    i++;
}

// do-while循环
int i = 0;
do {
    printf("%d ", i);
    i++;
} while (i < 10);
```

## 函数

### 函数定义
```c
// 函数声明
int add(int a, int b);

// 函数定义
int add(int a, int b) {
    return a + b;
}

// 主函数
int main() {
    int result = add(5, 3);
    printf("Result: %d\n", result);
    return 0;
}
```

### 参数传递
- **值传递**：把实参的值复制给形参，函数在修改形参时不影响实参
- **地址传递**：把实参的地址复制给形参，函数在修改形参时也修改实参

#### 值传递示例
```c
void increment(int x) {
    x++;
}

// 主函数
int main() {
    int a = 10;
    increment(a);
    printf("a: %d\n", a);  // 输出: 10
    return 0;
}
```

#### 地址传递示例
```c
void increment(int *x) {
    (*x)++;
}

// 主函数
int main() {
    int a = 10;
    increment(&a);
    printf("a: %d\n", a);  // 输出: 11
    return 0;
}   
```

## 数组

### 一维数组
```c
int arr[5] = {1, 2, 3, 4, 5};
int arr2[] = {1, 2, 3};  // 自动确定大小

// 访问元素
printf("%d\n", arr[0]);  // 输出: 1
```

### 多维数组
```c
int matrix[3][3] = {
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};
```

## 指针

### 基本概念
指针是存储内存地址的变量。

```c
int a = 10;
int *ptr = &a;  // ptr指向a的地址

printf("Value: %d\n", *ptr);    // 输出: 10
printf("Address: %p\n", ptr);   // 输出地址
```

### 指针运算
```c
int arr[] = {1, 2, 3, 4, 5};
int *ptr = arr;

printf("%d\n", *ptr);      // arr[0]
printf("%d\n", *(ptr+1));  // arr[1]
```

## 结构体

### 定义结构体
```c
struct Student {
    char name[50];
    int age;
    float gpa;
};

// 使用结构体
struct Student s1 = {"Alice", 20, 3.8};

// 结构体指针
struct Student *ptr = &s1;
printf("Name: %s\n", ptr->name);
```

## 输入输出

### 标准输入输出
```c
#include <stdio.h>

int main() {
    int num;
    printf("Enter a number: ");
    scanf("%d", &num);
    printf("You entered: %d\n", num);
    return 0;
}
```

### 文件操作
```c
#include <stdio.h>

int main() {
    FILE *file = fopen("data.txt", "w");
    if (file != NULL) {
        fprintf(file, "Hello, World!\n");
        fclose(file);
    }
    return 0;
}
```

## 内存管理

### 动态内存分配
```c
#include <stdlib.h>

int main() {
    // 分配内存
    int *arr = (int*)malloc(5 * sizeof(int));

    // 使用内存
    if (arr != NULL) {
        
        for (int i = 0; i < 5; i++) {
            arr[i] = i * 2;
        }
    }

    // 释放内存
    free(arr);
    return 0;
}
```

## 预处理器

### 宏定义
```c
#define PI 3.14159
#define MAX(a,b) ((a) > (b) ? (a) : (b))
#define DEBUG 1

#ifdef DEBUG
    printf("Debug mode\n");
#endif
```

## 重要概念

### 编译过程
1. **预处理**：处理宏和头文件
2. **编译**：转换为汇编代码
3. **汇编**：转换为机器码
4. **链接**：生成可执行文件

### 作用域规则
- **局部变量**：函数内部
- **全局变量**：文件作用域
- **静态变量**：保持值不变

### 存储类别
- **auto**：自动变量
- **static**：静态变量
- **extern**：外部变量
- **register**：寄存器变量

## 编程规范

### 蛇型命名
- 变量：小写字母，下划线分隔
- 函数：小写字母，下划线分隔
- 常量：大写字母，下划线分隔

### 驼峰命名
- 首单词首字母小写，后续单词首字母大写： `camelCase`
- 适用于变量、函数、指针、结构体等客体
- 常量使用全大写蛇型命名

### 代码风格
- 使用有意义的变量名
- 添加适当的注释
- 保持代码缩进一致
- 函数长度适中

## 常见错误

### 语法错误
- 命名错误：首字母错误、下划线错误、使用C关键字、使用特殊字符（比如空格）等
- 变量名或函数名等拼写错误
- 缺少分号
- 括号不匹配
- 类型不匹配

### 逻辑错误
- 数组越界
- 空指针访问
- 内存泄漏

### 运行时错误
- 除零错误
- 文件操作失败
- 内存访问越界
