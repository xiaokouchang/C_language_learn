# 概念

C语言是一门**面向过程、编译型**的计算机编程语言

# main函数

main函数是程序的入口，一个工程中main函数有且仅有一个。

# 数据类型

```c
数据类型    字节数        名称
char       1         字符数据类型
short      2         短整型
int        4         整形
long       4         长整型
long long  8         更长的整型
float      4         单精度浮点数
double     8         双精度浮点数
```

## 大小端

**大端（存储）模式**：数据的低位保存在内存的高地址中，数据的高位，保存在内存的低地址中
**小端（存储）模式**：数据的低位保存在内存的低地址中，数据的高位，保存在内存的高地址中。

```c
//方法1
int check_sys()
{
	int i = 1;
	//0x1000
	return (*(char*)&i);
}

//方法2
int check_sys()
{
	union
	{
		int i;
		char c;
	}un;
	un.i = 1;
	return un.c;
}
```

## 浮点数在内存的存储

浮点数的表示：

(-1) ^ S * M * 2^E
(-1) ^ S表示符号位，当S=0，V为正数；当S=1，V为负数。
M 表示有效数字，大于等于1，小于2。
2 ^ E表示指数位

例如：十进制的5.0，写成二进制是101.0 ，相当于1.01×2^2 ，S = 0，M = 2，E = 2



对于32位的浮点数，最高的1位是符号位s，接着的8位是指数E，剩下的23位为有效数字M。

对于64位的浮点数，最高的1位是符号位S，接着的11位是指数E，剩下的52位为有效数字M。



![](D:\VS_code\学习\编程\c\图片\浮点数存储模型.png)

**M**：1 ≤ M < 2，M可以写成1.xxxxxx 的形式，其中xxxxxx表示小数部分。在计算机内部保存M时，默认这个数的第一位总是1，因此可以被舍去，只保存后面的xxxxxx部分。比如保存1.01的时候，只保存01，等到读取的时候，再把第一位的1加上去。这样做的目的，是节省1位有效数字。以32位浮点数为例，留给M只有23位，将第一位的1舍去以后，等于可以保存24位有效数字。

**E：**

E为一个无符号整数，如果E为8位，它的取值范围为0~255；如果E为11位，它的取值范围为0~2047。但是，我们知道，科学计数法中的E是可以出现负数的，所以IEEE 754规定，存入内存时E的真实值必须再加上一个中间数，对于8位的E，这个中间数是127；对于11位的E，这个中间数是1023。比如，2^10的E是10，所以保存成32位浮点数时，必须保存成10+127=137，即10001001。

**E不全为0或不全为1**

指数E的计算值减去127（或1023），得到真实值，再将有效数字M前加上第一位的1。
比如：
0.5（1/2）的二进制形式为0.1，由于规定正数部分必须为1，即将小数点右移1位，则为1.0*2^(-1)，其阶码为-1+127=126，表示为01111110，而尾数1.0去掉整数部分为0，补齐0到23位00000000000000000000000，则其二进制表示形式为:0   01111110    00000000000000000000000

**E全为0**
指数E等于1-127（或者1-1023）即为真实值，
有效数字M不再加上第一位的1，而是还原为0.xxxxxx的小数。这样做是为了表示±0，以及接近于
0的很小的数字。

**E全为1**
这时，如果有效数字M全为0，表示±无穷大（正负取决于符号位s）；

```c
int n = 9;
float* pFloat = (float*)&n;
printf("n的值为：%d\n", n);
printf("*pFloat的值为：%f\n", *pFloat);
//1001
//0 00000000 00000000000000000001001
//S    E              M
//0    0       0.1001*2^(1-127) = 0.1001*2^(-126)
*pFloat = 9.0;
//1001.0
//1.001 * 2 ^ 3
//S = 0,M = 1.001,E = 3
//E = 3+127 = 130 = 10000010
//S     E              M
//0 10000010 00100000000000000000000
printf("num的值为：%d\n", n);
printf("*pFloat的值为：%f\n", *pFloat);
```



# 常量和变量

（1）**常量**：值不能改变的量

```c
#include <stdio.h>
enum Color
{
    RED,    //0
    BLUE,   //1
    GREEN   //2
};
int main()
{
    // 字面常量
    3.14;
    6000;

    // const修饰的常变量
    // 常变量的意思是pi的值是3.14,值不能改变,但实质上还是变量
    const float pi = 3.14f;

    // define定义的标识符常量
    #define MAX 100
    printf("MAX: %d\n", MAX);

    // 枚举常量
    // 默认是从0开始向下递增的
    printf("RED: %d\n", RED);
    printf("BLUE: %d\n", BLUE);
    printf("GREEN: %d\n", GREEN);
    return 0;
}
```

（2）**变量**：值可以改变的量

当局部变量和全局变量同名的时候，局部变量优先使用。

# 作用域

**概念**：限定这个名字的可用性的代码范围

**局部变量的作用域**：变量所在的局部范围。

**全局变量的作用域**：整个工程

# 生命周期

**概念**：变量的创建到变量的销毁之间的一个时间段

**局部变量的生命周期**：进入作用域生命周期开始，出作用域生命周期结束。

**全局变量的生命周期**：整个程序

# 字符串

**概念**：由双引号引起来的一串字符称为字符串，字符串的结束标志是 ‘ \0 ’ ，不是字符串内容。

# 转义字符

| 转义字符 |                             释义                             |
| :------: | :----------------------------------------------------------: |
|    \?    |      在书写连续多个问号时使用，防止他们被解析成三字母词      |
|   \\'    |                      用于表示字符常量'                       |
|    \“    |                用于表示一个字符串内部的双引号                |
|    \     |       用于表示一个反斜杠，防止它被解释为一个转义序列符       |
|    \a    |                        警告字符，蜂鸣                        |
|    \b    |                            退格符                            |
|    \f    |                            进纸符                            |
|    \n    |                             换行                             |
|    \t    |                          水平制表符                          |
|    \v    |                          垂直制表符                          |
|   \ddd   | ddd表示1~3个八进制的数字。 如： \130 ---> X，这里\130是被解析成1个转义字符 |
|   \xdd   |           dd表示2个十六进制数字。 如： \x30 --->0            |

# 语句

C语言有5种，分别是表达式语句、函数调用语句、控制语句、复合语句、空语句。

## 控制语句

1. 条件判断语句（分支语句）：if语句、switch语句；
2. 循环执行语句：do while语句、while语句、for语句；
3. 转向语句：break语句、goto语句、continue语句、return语句。

### 条件判断语句

if ... else ...

1. 表达式的结果为真，表达式执行。
2. **C语言中0表示假，非0表示真。**
3. else和离它最近的if匹配（悬空else）

```c
1. 单分支
if(表达式)
{
    语句;
}

2. 双分支
if(表达式)
{
    语句;
}
else
{
    语句;
}

3. 多分支
if(表达式)
{
    语句;
}
else if(表达式)
{
    语句;
}
else
{
    语句;
}
```

switch ... case ...

```c
1. 
switch(整型表达式)
{
	case 整形常量表达式:
		语句;
        break;//break将语句划分为不同的分支部分,如果没有break,则执行下一个case;有直接跳出switch
    //每个switch语句中只能出现一条default子句
	//default可以出现在语句列表的任何位置
    //而且语句流会像执行一个case标签一样执行default子句。
    default://上面的所有case语句都不满足执行default语句。
        语句;
}
```



### 循环执行语句

```c
初始化
while(判断)
{
    循环语句;
    调整循环条件;
}

for(初始化; 判断; 调整循环条件)
{
	循环语句;
}

//do...while至少进行一次循环然后判断
do
{
    循环语句;
}
while(判断)
```

### goto语句

终止程序在某些深度嵌套的结构的处理过程。break只能从最内层循环退出到上一层的循环，跳出多层循环需要用到goto语句

```c
	char input[10] = { 0 };
	system("shutdown -s -t 60");
again:
	printf("电脑将在1分钟内关机，如果输入：我是猪，就取消关机!\n请输入:>");
	scanf("%s", input);
	if (0 == strcmp(input, "我是猪"))
	{
		system("shutdown -a");
	}
	else
	{
		goto again;
	}
```



# 函数

## 类型

常用的库函数

自定义函数

## 常用的库函数

### strlen

```c
//strlen函数返回的是在字符串中'\0'前面出现的字符个数(不包含'\0)
//参数指向的字符串必须要以'\0'结束
//注意函数的返回值为size_t,是无符号的
size_t strlen(const char * str);

//计数器方式
int my_strlen(const char * str)
{
	int count = 0;
	while(*str)
	{
		count++;
		str++;
	}
	return count;
}
//不能创建临时变量计数器
//递归
int my_strlen(const char * str)
{
	if(*str == '\0')
    {
		return 0;
    }
	else
    {
		return 1+my_strlen(str+1);
    }
}
//指针-指针的方式
int my_strlen(char *s)
{
	char *p = s;
	while(*p != ‘\0’)
    {
		p++;
    }
	return p-s;
}
```

### strcpy

```c
//源字符串必须以'\0'结束,会将源字符串中的'\0'拷贝到目标空间
//目标空间必须足够大,以确保能存放源字符串,目标空间必须可变
char* strcpy(char * destination, const char * source );


char *my_strcpy(char *dest, const char*src)
{
	char *ret = dest;
	assert(dest &&src);
	while((*dest++ = *src++));
	return ret;
}
```

### strcat

```c
//源字符串必须以'\0'结束,目标空间必须有足够的大,能容纳下源字符串的内容,目标空间必须可修改。不允许字符串自己给自己追加
char * strcat ( char * destination, const char * source );

char *my_strcat(char *dest, const char*src)
{
	char *ret = dest;
	assert(dest && src);
	while(*dest)
	{
		dest++;
	}
	while((*dest++ = *src++));
	return ret;
}
```

### strcmp

```c
//第一个字符串大于第二个字符串,则返回大于0的数字
//第一个字符串等于第二个字符串,则返回0
//第一个字符串小于第二个字符串,则返回小于0的数字

int my_strcmp (const char * src, const char * dst)
{
	int ret = 0 ;
	assert(src && dest);
	while( ! (ret = *(unsigned char *)src - *(unsigned char *)dst) && *dst)
    {
		++src, ++dst;
    }
	if ( ret < 0 )
    {
		ret = -1 ;
    }
	else if ( ret > 0 )
    {
		ret = 1 ;
    }
	return( ret );
}
```

### strncpy

```c
//拷贝num个字符从源字符串到目标空间,如果源字符串的长度小于num,则拷贝完源字符串之后
//在目标的后边追加0,直到num个
char * strncpy ( char * destination, const char * source, size_t num);
```

### strncat

```c
//将source的前num个字符追加到destination,并且额外追加一个结尾\0
//如果source里C字符串的实际长度小于num,则只复制到它自带的终止符为止
char * strncat ( char * destination, const char * source, size_t num);


```

### strncmp

```c
//比较到出现另个字符不一样或者一个字符串结束或者num个字符全部比较完
int strncmp(const char * str1, const char * str2, size_t num);

```

### strstr

```c
//返回指向str1中第一次出现str2的指针,如果str2不是str1的子串,返回空指针NULL
char * strstr ( const char *str1, const char * str2);

char * strstr (const char * str1, const char * str2)
{
	char *cp = (char *) str1;
	char *s1, *s2;
	if ( !*str2 )
    {
		return((char *)str1);
    }
	while (*cp)
	{
		s1 = cp;
		s2 = (char *) str2;
		while ( *s1 && *s2 && !(*s1-*s2) )
        {
            s1++, s2++;
		}
		if (!*s2)
        {
			return(cp);
        }
		cp++;
	}
	return(NULL);
}
```

### strtok

```c
//sep参数是个字符串,定义了用作分隔符的字符集合
//第一个参数指定一个字符串,它包含了0个或者多个由sep字符串中一个或者多个分隔符分割的标记
//strtok函数找到str中的下一个标记,并将其用\0结尾,返回一个指向这个标记的指针。
//(注：strtok函数会改变被操作的字符串,所以在使用strtok函数切分的字符串一般都是临时拷贝的内容并且可修改)
//strtok函数的第一个参数不为NULL,函数将找到str中第一个标记，strtok函数将保存它在字符串中的位置。
//strtok函数的第一个参数为NULL,函数将在同一个字符串中被保存的位置开始，查找下一个标记如果字符串中不存在更多的标记,则返回NULL指针
char * strtok ( char * str, const char * sep );
```

### strerror

```c
//返回错误码,所对应的错误信息
char * strerror(int errnum);
```

### memcpy

```c
void * memcpy ( void * destination, const void * source, size_t num );
//函数memcpy从source的位置开始向后复制num个字节的数据到destination的内存位置
//这个函数在遇到'\0'的时候并不会停下来
//如果source和destination有任何的重叠,复制的结果都是未定义的

void * memcpy ( void * dst, const void * src, size_t count)
{
	void * ret = dst;
	assert(dst&&src);
	while (count--) 
    {
		*(char *)dst = *(char*)src;
		dst = (char *)dst + 1;
		src = (char *)src + 1;
	}
	return(ret);
}
```

### memmove

```c
//和memcpy的差别就是memmove函数处理的源内存块和目标内存块是可以重叠的
//如果源空间和目标空间出现重叠,就得使用memmove函数处理
void * memmove( void * destination, const void * source, size_t num);


void * memmove ( void * dst, const void * src, size_t count)
{
	void * ret = dst;
	if (dst <= src || (char *)dst >= ((char *)src + count))
    {
		while (count--)
        {
			*(char *)dst = *(char *)src;
			dst = (char *)dst + 1;
			src = (char *)src + 1;
		}
	}
	else 
    {
		dst = (char *)dst + count - 1;
		src = (char *)src + count - 1;
        while (count--)
        {
			*(char *)dst = *(char *)src;
			dst = (char *)dst - 1;
			src = (char *)src - 1;
		}
	}
	return(ret);
}
```

### memcmp

```c
//比较从ptr1和ptr2指针开始的num个字节
//返回＜0:ptr1内存小于ptr2
//返回0:前num字节内容完全一样
//返回＞0:ptr1这块内存大于ptr2
int memcmp (const void * ptr1,const void * ptr2,size_t num);
```

### 字符分类函数

| 函数     | 参数符合以下条件返回真                                       |
| -------- | ------------------------------------------------------------ |
| iscntrl  | 任何控制字符                                                 |
| isspace  | 空白字符：空格，换页'\f'，换行'\n'，回车'\r'，制表符'\t'，垂直制表符'\v' |
| isdigit  | 十进制数字0~9                                                |
| isxdigit | 十六进制数字，包括所有十进制数字，小写字母a~f，大写字母A~F   |
| islower  | 小写字母a~z                                                  |
| isupper  | 大写字母A~Z                                                  |
| isalpha  | 字母a~z或A~Z                                                 |
| isalnum  | 字母或者数字，a~z、A~Z，0~9                                  |
| ispunct  | 标点符号，任何不属于数字或者字母的图形字符(可打印)           |
| isgraph  | 任何图形字符                                                 |
| isprint  | 任何可打印字符，包括图形字符和空白字符                       |

### 字符转换

```c
int tolower ( int c );//转成小写
int toupper ( int c );//转成大写
```



## 实参和形参

实参：真实传给函数的参数。进行函数调用时，实参必须有确定的值才能将值传送给形参。

形式参数：函数名后括号中的变量。

因为形式参数只有在函数被调用的过程中进行实例化（分配内存单元），所以叫形式参数。

形式参数当函数调用完成之后就自动销毁了。形式参数只在函数中有效。

**实参和形参使用的不是同一份空间。形参实例化后是实参的一份临时拷贝。**

```c
ret_type fun_name(para1)
{
	statement;//代码块
}
ret_type 返回类型
fun_name 函数名
para1 函数参数
```

## 函数调用

**传值调用**

函数的形参和实参分别占有不同内存块，对形参的修改不会影响实参。

**传址调用**
传址调用：函数外部创建变量的内存地址传递给函数参数的一种调用函数的方式。函数内部可以直接操作函数外部的变量。

**嵌套调用**

在一个函数中调用另一个函数。**函数可以嵌套调用，但是不能嵌套定义。**

## 函数访问

**链式访问**

把一个函数的返回值作为另外一个函数的参数。

## 函数的声明和定义

**函数声明**

告诉编译器有一个函数叫什么，参数是什么，返回类型是什么。但是具体是不是存在，函数声明决定不了。函数的声明一般出现在函数的使用之前。**满足先声明后使用**。**函数的声明一般要放在头文件中的。**

**函数定义**

函数的定义：函数的具体实现，交待函数的功能实现。

## **函数递归**

**递归**：一个过程或函数在其定义或说明中有直接或间接调用自身的一种方法。

**必要条件**：

1. 存在限制条件，当满足这个限制条件的时候，递归便不再继续。

1. 每次递归调用之后越来越接近这个限制条件。

	​	  

# 数组

**概念**：一组相同类型元素的集合

## 创建

```c
type_t       arr_name[数组大小]
数组的元素类型 数组名
```

## 初始化

```c
int arr1[10] = {1,2,3};
// 数组大小固定 10；前 3 个是 1、2、3，剩余元素自动初始化为 0

int arr2[] = {1,2,3,4};
// 没有指定大小，编译器根据初始化列表元素个数确定，长度 = 4

int arr3[5] = {1, 2, 3, 4, 5};
// 大小指定为 5，初始化列表刚好填满，长度 5

char arr4[3] = {'a',98, 'c'};
// 98 是字符 'b' 的 ASCII 码，数组长度 3，内容：'a','b','c'

char arr5[] = {'a', 'b', 'c'};
// 由列表决定长度，长度 3，没有'\0'，不是C风格字符串

char arr6[] = "abc";
// 字符串自带结束标志 '\0'，数组长度 4：'a','b','c','\0'
```

## 使用

**下标**：数组的每个元素都有一个下标，下标是从0开始的。通过下标访问操作符[ ]访问数组。

## 数组在内存中的存储

数组在内存中是连续存放的。数组的第1个元素在低地址，最后一个元素在高地址。

![](D:\VS_code\学习\编程\c\图片\数组在内存的存储.png)

## 二维数组

### 初始化

二维数组如果有初始化，行可以省略，列不能省略

```c
int arr1[3][4] = { 1,2,3,4 };
// 3 行 4 列；顺序填充 1,2,3,4，其余元素自动初始化为 0
// 内容：
// 1 2 3 4
// 0 0 0 0
// 0 0 0 0

int arr2[3][4] = { {1,2},{4,5} };
// 3 行 4 列；按行初始化，每行没写完的补 0，没给出的行全部为 0
// 内容：
// 1 2 0 0
// 4 5 0 0
// 0 0 0 0

int arr3[][4] = { {2,3},{4,5} };
// 列必须写 4，行数由内层大括号数量自动推导为 2；每行剩余元素补 0
// 等价于 int arr3[2][4]；
// 内容
// 2 3 0 0
// 4 5 0 0
```

### 在内存中的存储

![](D:\VS_code\学习\编程\c\图片\二维数组在内存中的存储.png)

## 数组越界

数组的下标是有范围限制的。数组的下标规定是从0开始的，如果数组有n个元素，最后一个元素的下标就是n-1。
所以数组的下标如果小于0，或者大于n-1，就是数组越界访问了，超出了数组合法空间的访问。

**数组在访问时应检查下标。二维数组的行和列也可能存在越界。**

## 数组作为函数参数

**数组名是数组首元素的地址。**

2种特殊情况：

sizeof(数组名)，计算整个数组的大小，sizeof内部单独放一个数组名，数组名表示整个数
组。

&数组名，取出的是数组的地址。&数组名，数组名表示整个数组。

数组地址和首元素地址的值相同，但类型不同，加减运算步长不一样。

# 操作符

## 算术操作符

1. 除了 % 操作符之外，其他的几个操作符可以作用于整数和浮点数。
2. 对于 / 操作符如果两个操作数都为整数，执行整数除法。只要有浮点数执行的就是浮点数除法。
3. % 操作符的两个操作数必须为整数。返回的是整除之后的余数。

```c
+ - * / %
```

## 移位操作符

1. 右移一位，正数等价除2。负数算术右移是向下取整，不等于除以2
2. 移位数量不能是负数，也不能 ≥ 该类型总位数，属于未定义行为。
3. 移位优先级低于加减，高于关系运算符

```c
<<(左移操作符)
规则:左边抛弃、右边补0
int num = 10;
//00000000 00000000 00000000 00001010
num << 1;//num左移没有赋值,实际上num的值不变
//00000000 00000000 00000000 00010100
printf("%d\n", num);
```

```c
>>(右移操作符)

逻辑移位
左边用0填充，右边丢弃
无符号数、有符号数的正数
int num = 10;
//00000000 00000000 00000000 00001010  --- 原码
num = num >> 1;
//00000000 00000000 00000000 00000101  --- 原码	
printf("%d\n", num); 

算术移位
左边用原该值的符号位填充，右边丢弃
有符号数的负数
int num = -10;
//10000000 00000000 00000000 00001010  --- 原码
//11111111 11111111 11111111 11110101  --- 反码
//11111111 11111111 11111111 11110110  --- 补码
num = num >> 1;
//11111111 11111111 11111111 11111011  --- 补码
//11111111 11111111 11111111 11111010  --- 反码
//10000000 00000000 00000000 00000101  --- 原码
printf("%d\n", num);
```

## 位操作符

```c
& 按位与   --- 全1为1,否则为0
^ 按位或   --- 有1为1,全0为0
| 按位异或 --- 不同为1,相同为0
```

```c
int num1 = 1;
// 01
int num2 = 2;
// 10
num1 & num2; // 01 & 10 = 00 = 0
num1 | num2; // 01 | 10 = 11 = 3
num1 ^ num2; // 01 ^ 10 = 11 = 3
```

## 赋值操作符

修改原来的值

```c
//赋值运算符
= 
int a = 10;
int x = 0;
int y = 20;
//连续赋值
a = x = y+1;
a = x;
x = y+1;

//复合赋值符
+= -= *= /= &= ^= |= >>= <<=
int x = 10;
//效果一样
x = x + 10;
x += 10;//复合赋值s
```

## 单目操作符

```c
!        逻辑反操作
//c语言中非0表示真,0表示假
printf("%d\n",!2); //2

-        负值
+        正值

&        取地址
int num = 10;
printf("%p\n",&num);

sizeof   操作数的类型长度（以字节为单位）
//sizeof是运算符,不是函数
//操作对象是变量: sizeof var可以不加括号
//操作对象是类型名: sizeof(type)括号不能省
int a = 10;
printf("%d\n", sizeof(a));   // ✅ 合法，求变量 a 的大小
printf("%d\n", sizeof(int)); // ✅ 合法，求类型 int 的大小
printf("%d\n", sizeof a);    // ✅ 合法：sizeof 作用于变量时，括号可以省略
printf("%d\n", sizeof int);  // ❌ 非法：sizeof 作用于类型，必须带括号

~        对一个数的二进制按位取反
//对有符号数,~x = -x - 1
int num = -10;
//10000000 00000000 00000000 00001010 --- 原码
//11111111 11111111 11111111 11110101 --- 反码
//11111111 11111111 11111111 11110110 --- 补码
printf("%d\n", ~num);
//00000000 00000000 00000000 00001001 --- ~num

--       前置、后置--
++       前置、后置++
*        间接访问操作符(解引用操作符)
(类型)    强制类型转换
```

## 关系操作符

```c
>
>=
<
<=
!= 用于测试“不相等”
== 用于测试“相等”
```

## 逻辑操作符

```c
&& 逻辑与
a && b
a真,会判断b,b真为1,b假为0
短路特性:a为假,结果为假,不执行b

|| 逻辑或
a || b
a假,才判断b;b真为1,b假为0
短路特性:a为真(非0),结果为1,b不执行
```

## 条件操作符

```c
exp1 ? exp2 : exp3
```

## 逗号表达式

```c
逗号表达式,从左向右依次执行
整个表达式的结果是最后一个表达式的结果
exp1, exp2, exp3, …expN
```

## 下标引用、函数调用和结构成员

```c
[] 下标引用操作符
操作数: 数组名 + 索引值
() 函数调用操作符
接受一个或者多个操作数:第一个操作数是函数名,剩余的操作数就是传递给函数的参数

//访问结构体成员
.   结构体.成员名
->  结构体指针->成员名
```

## 表达式求值

表达式求值的顺序一部分是由操作符的优先级和结合性决定。

lexp：左值表达式，表示一块可以标识的内存位置，适合放在赋值左边

rexp：右值表达式，泛指任意表达式

L-R：同优先级运算符，**先算左边，再算右边**。

R-L：同优先级运算符，**先算右边，再算左边**。

| 操作符 | 描述               |         用法示例          |   结果类型   | 结合性 | 是否控制求值顺序 |
| :----: | ------------------ | :-----------------------: | :----------: | :----: | :--------------: |
|  （）  | 聚组               |         (表达式)          | 与表达式相同 |  N/A   |        否        |
|  （）  | 函数调用           |    rexp(rexp,...,rexp)    |     rexp     |  L-R   |        否        |
|  [ ]   | 下标引用           |        rexp[rexp]         |     lexp     |  L-R   |        否        |
|   .    | 访问结构成员       |     lexp.member_name      |     lexp     |  L-R   |        否        |
|   ->   | 访问结构指针成员   |     rexp->member_name     |     lexp     |  L-R   |        否        |
|   ++   | 后缀自增           |          lexp++           |     rexp     |  L-R   |        否        |
|   --   | 后缀自减           |          lexp--           |     rexp     |  L-R   |        否        |
|   !    | 逻辑取反           |           !rexp           |     rexp     |  R-L   |        否        |
|   ~    | 按位取反           |           ~rexp           |     rexp     |  R-L   |        否        |
|   +    | 单目，表示正值     |           +rexp           |     rexp     |  R-L   |        否        |
|   -    | 单目，表示负值     |           -rexp           |     rexp     |  R-L   |        否        |
|   ++   | 前缀自增           |          ++lexp           |     rexp     |  R-L   |        否        |
|   --   | 前缀自减           |          --lexp           |     rexp     |  R-L   |        否        |
|   *    | 间接访问           |           *rexp           |     lexp     |  R-L   |        否        |
|   &    | 取地址             |           &lexp           |     rexp     |  R-L   |        否        |
| sizeof | 取长度，用字节表示 | sizeof rexp  sizeof(类型) |     rexp     |  R-L   |        否        |
| (类型) | 类型转换           |        (类型)rexp         |     rexp     |  R-L   |        否        |
|   *    | 乘法               |        rexp * rexp        |     rexp     |  L-R   |        否        |
|   /    | 除法               |        rexp / rexp        |     rexp     |  L-R   |        否        |
|   %    | 整数取余           |        rexp % rexp        |     rexp     |  L-R   |        否        |
|   +    | 加法               |        rexp + rexp        |     rexp     |  L-R   |        否        |
|   -    | 减法               |        rexp - rexp        |     rexp     |  L-R   |        否        |
|   <<   | 左移               |       rexp << rexp        |     rexp     |  L-R   |        否        |
|   >>   | 右移               |       rexp >> rexp        |     rexp     |  L-R   |        否        |
|   >    | 大于               |        rexp > rexp        |     rexp     |  L-R   |        否        |
|   >=   | 大于等于           |       rexp >= rexp        |     rexp     |  L-R   |        否        |
|   <    | 小于               |        rexp < rexp        |     rexp     |  L-R   |        否        |
|   <=   | 小于等于           |       rexp <= rexp        |     rexp     |  L-R   |        否        |
|   ==   | 等于               |       rexp == rexp        |     rexp     |  L-R   |        否        |
|   !=   | 不等于             |       rexp != rexp        |     rexp     |  L-R   |        否        |
|   &    | 按位与             |        rexp & rexp        |     rexp     |  L-R   |        否        |
|   ^    | 按位异或           |        rexp ^ rexp        |     rexp     |  L-R   |        否        |
|   \|   | 按位或             |       rexp \| rexp        |     rexp     |  L-R   |        否        |
|   &&   | 逻辑与             |       rexp && rexp        |     rexp     |  L-R   |        是        |
|  \|\|  | 逻辑或             |      rexp \|\| rexp       |     rexp     |  L-R   |        是        |
|   ?:   | 条件操作符         |    rexp ? rexp : rexp     |     rexp     |  N/A   |        是        |
|   =    | 赋值               |        lexp = rexp        |     rexp     |  R-L   |        否        |
|   +=   | 以...加            |       lexp += rexp        |     rexp     |  R-L   |        否        |
|   -=   | 以...减            |       lexp -= rexp        |     rexp     |  R-L   |        否        |
|   *=   | 以...乘            |       lexp *= rexp        |     rexp     |  R-L   |        否        |
|   /=   | 以...除            |       lexp /= rexp        |     rexp     |  R-L   |        否        |
|   %=   | 以..取模           |       lexp %= rexp        |     rexp     |  R-L   |        否        |
|  <<=   | 以...左移          |       lexp <<= rexp       |     rexp     |  R-L   |        否        |
|  >>=   | 以...右移          |       lexp >>= rexp       |     rexp     |  R-L   |        否        |
|   &=   | 以...与            |       lexp &= rexp        |     rexp     |  R-L   |        否        |
|   ^=   | 以...异或          |       lexp ^= rexp        |     rexp     |  R-L   |        否        |
|  \|=   | 以...或            |       lexp \|= rexp       |     rexp     |  R-L   |        否        |
|   ,    | 逗号               |        rexp，rexp         |     rexp     |  L-R   |        是        |

## 隐式类型转换

**整型提升**：C的整型算术运算总是至少以缺省整型类型的精度来进行的。为了获得这个精度，表达式中的字符和短整型操作数在使用之前被转换为普通整型，这种转换称为整型提升。

**整型提升的意义：**

CPU 的整型运算单元（ALU）和通用寄存器，通常是以**int**的宽度作为标准运算宽度。硬件不直接对 `char`、`short` 这类更短的数据做运算。

因此，在表达式中参与运算时，如果类型的宽度小于 `int`：

- 如果该类型的取值范围可以用 `int` 完整表示，就先转换成 `int`；
- 如果范围超出 `int`，则转换成 `unsigned int`。

转换完成之后，才会进入 ALU 计算。

注意两点：

1. 这是运算前的临时转换，**变量本身类型不会改变**；运算结束赋值回去时，再按需截断、转换。

2. **整型提升**：把比较窄的类型（char、short）先进行整形提升为 int

   **寻常算术转换**：整形提升完后，两边类型不一样（例如int 和 long），统一成同一个类型。提升是更早一步。

   **低---> 高**：int ---> unsigned int ---> long int ---> unsigned long int ---> float ---> double --->long double

   **比较窄的类型**：signed short、unsigned short、signed char、unsigned char、_bool

**流程：**

原码(32位) ---> 反码(按位取反) ---> 补码(+1) ---> 截断(char保留低8位，short保留低16位) ---> 提升 (signed 正数添加 0，有符号负数添加 1，无符号添加 0。补充到32位) ---> 反码(-1，无符号不用到这步) ---> 原码(按位取反)

```c
char a = -1;
//10000000000000000000000000000001   --- 原码
//11111111111111111111111111111110   --- 反码
//11111111111111111111111111111111   --- 补码
//11111111 - a -- 截断之后             --- 截断    
//11111111111111111111111111111111   --- 提升
//11111111111111111111111111111110   --- 反码
//10000000000000000000000000000001   --- 原码
signed char b = -1;
//10000000000000000000000000000001
//11111111111111111111111111111110
//11111111111111111111111111111111
//11111111 - a -- 截断之后
//11111111111111111111111111111111 - 提升
//11111111111111111111111111111110 - 反码
//10000000000000000000000000000001 - 原码
unsigned char c = -1;
//10000000000000000000000000000001
//11111111111111111111111111111110
//11111111111111111111111111111111
//11111111 - c -- 截断之后
//00000000000000000000000011111111 - 提升
```

```c
//a和b需要进行整形提升,结果改变
char a = 0xb6;
//10110110 --- 补码 182
//11111111 11111111 11111111 10110110 --- 提升
//10000000 00000000 00000000 01001001 --- 反码
//10000000 00000000 00000000 01001010 --- 原码 -74
short b = 0xb600;
//10110110 00000000 --- 补码 46592
//11111111 11111111 11111111 10110110 00000000 --- 提升
//10000000 00000000 00000000 01001001 11111111 --- 反码
//10000000 00000000 00000000 01001010 11111110 --- 原码 -19198
int c = 0xb6000000;
//10110110 00000000 00000000 00000000

// -74 != 182
if (a == 0xb6)
{
	printf("a");
}
// -19198 != 46592
if (b == 0xb600)
{
	printf("b");
}
if (c == 0xb6000000)
{
	printf("c");
}
```

**char a = -1;以原码形式计算，char a = 0xb6;以补码形式开始计算。**

```c
//%u和%d在这里的区别是什么
char c = 1;
printf("%u\n", sizeof(c));    // 1
printf("%u\n", sizeof(+c));   // 4
printf("%u\n", sizeof(-c));   // 4
```

- **sizeof(变量)**：取变量本身类型，不计算表达式值，**不进行整形提升**

- **&c 取地址**：类型不变

- **赋值c = xxx**：右边会转换为左边变量类型，不是提升给左边

- 数组下标 a[i]本质 *(a+i)，i参与加法会走算术转换

  ```c
  //a[i]本质是*(a+i),+触发整形提升:整型下标i先整型提升,再和指针做指针加法,不是两个数单纯按位相加
  int a[10];
  char i = 2;
  a[i];      // 等价于 *(a + i),地址 = a 的原始地址 + sizeof(int) * 2
  ```

  

# 关键字

```c
auto      break   case     char 	const   continue  default   do     double    else 
enum      extern  float    for      goto    if        int       long   register  return short     signed  sizeof   static   struct  switch    typedef   union  unsigned  void   volatile  while
```

**typedef**

```c
// 类型重命名
#include<stdio.h>
#typedef unsigned int uint
int main()
{
    //num1和num2的类型是一样的
    uint num1;
    unsigned int num2;
    return 0;
}
```

**static**

static是用来修饰变量和函数的
1. 修饰局部变量，称为静态局部变量。static可以改变变量的生命周期，让静态局部变量出了作用域依然存在，到程序结束，生命周期才结束。
2. 修饰全局变量，称为静态全局变量。一个全局变量被static修饰，这个全局变量只能在本源文件内使用，不能在其他源文件内使用。
3. 修饰函数，称为静态函数。一个函数被static修饰，这个函数只能在本源文件内使用，不能在其他源文件内使用。

**define定义常量和宏**

```c
// define定义标识符常量
#define MAX 1000
// define定义宏
#define ADD(x, y) ((x)+(y))
```

# 指针

## 概念

**内存**：程序的运行都是在**内存**中进行的

**每个内存单元的大小**：1个字节。

**指针(地址)**：内存中一个最小单元的编号，每个内存单元都有地址

## 指针变量

1. **含义**：用来存放内存地址的变量，指针变量创建在内存中（在内存中分配空间）。通过&（取地址操作符）取出变量的地址

2. **大小**：32位系统下是4个字节，64位系统下是8个字节

3. **定义**： type + *

```c
#include<stdio.h>
int main()
{
	int num = 10;//在内存中开辟一块空间
	int* tmp = &num;//取出变量num的地址,使用&操作符,指针变量占用4个字节的空间,这里是将num的4个字节的第一个字节的地址存放在tmp变量中,tmp为整形指针变量
	*num = 20;
	printf("%d\n",num);
	return 0;
}
```

## 运算

**指针 +- 整数**

**指针 + 整数**：指针向后移动 n 个元素

**指针 - 整数**：指针向前移动 n 个元素

指针的类型决定了指针向前或者向后走一步有多大（距离）

```c
int n = 10;
char* pc = (char*)&n;
int* pi = &n;
printf("%p\n", &n);
printf("%p\n", pc);
printf("%p\n", pc + 1);//向后移动1个字节
printf("%p\n", pi);
printf("%p\n", pi + 1);//向后移动4个字节
```

```c
//方法1
*vp = 0;
vp = vp + 1;

//方法2
#define N_VALUES 5
float values[N_VALUES];
float* vp;
for (vp = &values[0]; vp < &values[N_VALUES];)
{
	*vp++ = 0;
}

//方法3
for(int i = 0; i < N_VALUES; i++)
{
    values[i] = 0;
}
```

**指针 - 指针**

**前提**：两个指针必须指向同一个连续数组（或者尾后地址）

指针1 - 指针2 = 两个指针之间的元素个数，**不是字节数**

差值（元素数） = (地址数值差)  / sizeof(指针指向类型)

返回值类型是 `ptrdiff_t`（有符号长整型，头文件 `<stddef.h>`）。不能直接用 int 强转。

```c
//__int64代表64位有符号整数,等价于long long,占8个字节
typedef __int64          ptrdiff_t;
```

```c
int my_strlen(char *s)
{
	char *p = s;
	while(*p != '\0' )
    {
		p++;
	}
	return p-s;
}
```

<hr>

**关系运算**

允许指向数组元素的指针与指向数组最后一个元素后面的那个内存位置的指针比较，但是不允许与
指向第一个元素之前的那个内存位置的指针进行比较。

```c
for(vp = &values[N_VALUES-1]; vp >= &values[0];vp--)
{
	*vp = 0;
}
```

<hr>

## 解引用

指针的类型决定了，对指针解引用时可以修改几个字节。

```c
int n = 0x11223344;
char *pc = (char *)&n;
int *pi = &n;
*pc = 0; // 00 22 33 44
*pi = 0; // 00 00 00 00
```

## 野指针

**含义**：指针指向的位置是不可知的（随机的、不正确的、没有明确限制的）
**成因**：

1. 指针未初始化，默认是随机值，一般使用NULL初始化指针
2. 越界访问，例如：当指针指向的范围超出数组的范围
3. 指针指向的空间释放

**解决方法**

1. 指针初始化
2. 指针越界时进行检查
3. 指针指向空间释放即使置NULL
4. 避免返回局部变量的地址
5. 指针使用之前检查有效性

## 指针与数组

指针+下标计算的是数组下标为i的地址，可以通过指针来访问数组

```c
int arr[] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 0 };
int *p = arr; //指针存放数组首元素的地址
int sz = sizeof(arr) / sizeof(arr[0]);
int i = 0;
for (i = 0; i<sz; i++)
{
	printf("%d ", *(p + i));
}
return 0;
```

## 二级指针

**含义**：存储指针变量的地址

```c
int num = 10;
int* pa = &num;
int** ppa = &pa;
**ppa = 20;//*ppa找到pa,再解引用找到num的地址
```

## 指针数组

**含义**：存放指针的数组，是数组。

```c
int* arr3[5];//一个数组,有五个元素,每个元素是一个整形指针
```

![](D:\VS_code\学习\编程\c\图片\整形指针数组.png)

## 数组指针

**含义**：能够指向数组的指针，是指针。

```c
int *p1[10];//指针数组
int (*p2)[10];//数组指针
//解释：p2先和*结合,说明p2是一个指针变量,指向的是一个大小为10个整型的数组。所以p2是一个指针,指向一个数组,叫数组指针
//注意：[]的优先级要高于*号的,所以必须加上()来保证p2先和*结合。
```

二维数组的首元素是二维数组的第一行，可以通过数组指针来接收



```c
int arr[5];//int数组,5个int元素
int *parr1[10];//10个int指针的数组(指针数组),数组里存放的是int*
int (*parr2)[10];//指向含10个int的数组的指针(数组指针)
int (*parr3[10])[5];//存放10个指向int[5]的数组指针的数组(数组指针)
```



## &数组名 VS 数组名

&arr是数组的地址。数组的地址+1，跳过整个数组的大小。

数组名是数组首元素的地址，数组首元素的地址+1，跳到数组下一个元素。

## const修饰指针变量

1. const如果放在*的左边，修饰的是指针指向的内容，保证指针指向的内容不能通过指针来改
变。但是指针变量本身的内容可变。
2. const如果放在*的右边，修饰的是指针变量本身，保证了指针变量的内容不能修改，但是指
针指向的内容，可以通过指针改变。

```c
#include <stdio.h>
//代码1
void test1()
{
	int n = 10;
	int m = 20;
	int* p = &n;
	*p = 20;//ok?
	p = &m; //ok?
}
void test2()
{
	//代码2
	int n = 10;
	int m = 20;
	const int* p = &n;
	*p = 20;//ok?
	p = &m; //ok?
}
void test3()
{
	int n = 10;
	int m = 20;
	int* const p = &n;
	*p = 20; //ok?
	p = &m; //ok?
}
int main()
{
	//测试无cosnt的
	test1();
	//测试const放在*的左边
	test2();
	//测试const放在*的右边
	test3();
	return 0;
}
```

## 字符指针

```c
//将常量字符串的首字符h的地址存放到指针变量pstr中
const char* pstr = "hello world";
```

```c
//str3和str4指向的是一个同一个常量字符串。C/C++会把常量字符串存储到单独的一个内存区域,当几个指针。
//指向同一个字符串的时候,他们实际会指向同一块内存。
//用相同的常量字符串去初始化不同的数组的时候就会开辟出不同的内存块。所以str1和str2不同，str3和str4不同。
char str1[] = "hello bit.";
char str2[] = "hello bit.";
const char *str3 = "hello bit.";
const char *str4 = "hello bit.";
if(str1 ==str2)
	printf("str1 and str2 are same\n");
else
	printf("str1 and str2 are not same\n");
if(str3 ==str4)
	printf("str3 and str4 are same\n");
else
	printf("str3 and str4 are not same\n");
```

## 函数指针

**含义**：保存函数的地址

```c
//尝试调用位于内存地址0处的函数
//void (*)():函数指针类型,指向一个无参数、无返回值的函数
//(void (*)())0:把整数0强制转换成这个函数指针类型,也就是让这个函数指针的值为地址0
//*(void (*)())0:解引用这个函数指针,对于函数指针,解引用本质还是得到函数本身
//(...)():调用这个函数
(*(void (*)())0)();

//代码2
//signal是函数,接收int+一个void(*)(int)的函数指针;返回值同样是void(*)(int)类型的函数指针

//void(*)(int):函数指针类型,指向参数为int、返回void的函数
//signal(int, void(*)(int)):signal是一个函数,两个形参:
//第一个:int
//第二个:函数指针void(*)(int)
//外层void (* ... )(int):代表signal的返回值,也是一个函数指针:指向接收int、返回void的函数
void (*signal(int , void(*)(int)))(int);

//简化
typedef void(*pfun_t)(int);
pfun_t signal(int, pfun_t);
```

## 函数指针数组

**含义**：将函数的地址保存到一个数组中。

```c
//p先和[]结合,说明p是数组,数组的内容是int (*)()类型的函数指针
int (*p[10])();
```

**用途**

```c
#include <stdio.h>
int add(int a, int b)
{
	return a + b;
}
int sub(int a, int b)
{
	return a - b;
}
int mul(int a, int b)
{
	return a*b;
}
int div(int a, int b)
{
	return a / b;
}
int main()
{
    int x, y;
	int input = 1;
	int ret = 0;
    int (*p[5])(int x, int y) = { 0, add, sub, mul, div }; //函数指针数组,转移表
	while (input)
	{
		printf( "*****************************\n" );
		printf( "*****  1:add *** 2:sub  *****\n" );
		printf( "*****  3:mul *** 4:div  *****\n" );
		printf( "*****************************\n" );
		printf( "请选择:" );
		scanf("%d", &input);
		if ((input <= 4 && input >= 1))
		{
			printf( "输入操作数:" );
			scanf( "%d %d", &x, &y);
			ret = (*p[input])(x, y);
		}
		else
        {
			printf( "输入有误\n" );
			printf( "ret = %d\n", ret);
		}
	return 0;
}
```

## 指向函数指针数组的指针

指向函数指针数组的指针是一个指针，指针指向一个数组，数组的元素都是函数指针

```c
void test(const char* str)
{
	printf("%s\n", str);
}
int main()
{
	//函数指针pfun
	void (*pfun)(const char*) = test;
	//函数指针的数组pfunArr
	void (*pfunArr[5])(const char* str);
	pfunArr[0] = test;
	//指向函数指针数组pfunArr的指针ppfunArr
	void (*(*ppfunArr)[5])(const char*) = &pfunArr;
	return 0;
}
```

## 回调函数

**含义**：通过函数指针调用的函数。如果你把函数的指针（地址）作为参数传递给另一个函数，当这个指针被用来调用其所指向的函数

回调函数不是由该函数的实现方直接调用，而是在特定的事件或条件发生时由另外的一方调用的，用于对该事件或条件进行响应。

```c
//qsort用来排序任意类型数组,需要自定义实现比较函数
//使用
#include <stdio.h>
//qosrt函数的使用需要实现比较函数
int int_cmp(const void * p1, const void * p2)
{
	return (*(int*)p1 - *(int*)p2);
}
int main()
{
	int arr[] = { 1, 3, 5, 7, 9, 2, 4, 6, 8, 0 };
	int i = 0;
	qsort(arr, sizeof(arr) / sizeof(arr[0]), sizeof (int), int_cmp);
	for (i = 0; i< sizeof(arr) / sizeof(arr[0]); i++)
	{
		printf( "%d ", arr[i]);
	}
	printf("\n");
	return 0;
}


//模拟实现
#include <stdio.h>
int int_cmp(const void * p1, const void * p2)
{
	return (*( int *)p1 - *(int *) p2);
}
void _swap(void *p1, void * p2, int size)
{
	int i = 0;
	for (i = 0; i< size; i++)
	{
		char tmp = *((char*)p1 + i);
		*(( char*)p1 + i) = *((char*) p2 + i);
		*(( char *)p2 + i) = tmp;
	}
}
void bubble(void *base, int count , int size, int(*cmp )(void *, void *))
{
	int i = 0;
	int j = 0;
    for (i = 0; i< count - 1; i++)
	{
		for (j = 0; j<count-i-1; j++)
		{
			if (cmp ((char *) base + j*size , (char *)base + (j + 1)*size) > 0)
			{
				_swap(( char *)base + j*size, (char *)base + (j + 1)*size, size);
			}
		}
	}
}
int main()
{
	int arr[] = { 1, 3, 5, 7, 9, 2, 4, 6, 8, 0 };
	//char *arr[] = {"aaaa","dddd","cccc","bbbb"};
	int i = 0;
	bubble(arr, sizeof(arr) / sizeof(arr[0]), sizeof (int), int_cmp);
	for (i = 0; i< sizeof(arr) / sizeof(arr[0]); i++)
	{
		printf( "%d ", arr[i]);
	}
	printf("\n");
	return 0;
}
```

## sizeof与指针和数组

sizeof(数组名)，这里的数组名表示整个数组，计算的是整个数组的大小。

&数组名，这里的数组名表示整个数组，取出的是整个数组的地址。

除此之外所有的数组名都表示首元素的地址。

```c
//一维数组
int a[] = {1,2,3,4};
//数组名,表示数组大小
printf("%d\n",sizeof(a));       //16
//数组到指针的隐式类型转换,变成int*,指针大小为8
printf("%d\n",sizeof(a+0));     //8
//*a表示第1个元素的大小,为int
printf("%d\n",sizeof(*a));      //4
//a+1指向第2个元素是int*的指针
printf("%d\n",sizeof(a+1));     //8
//a[1]是第2个元素的大小为4
printf("%d\n",sizeof(a[1]));    //4
//&a是数组指针,类型int (*)[4],本质还是指针
printf("%d\n",sizeof(&a));      //8
//&a是取数组地址,*&a是解引用数组指针,得到数组本身
printf("%d\n",sizeof(*&a));     //16
//&a是数组指针;&a + 1仍然是数组指针,指针大小
printf("%d\n",sizeof(&a+1));    //8
//&a[0]是首元素地址,int*
printf("%d\n",sizeof(&a[0]));   //8
//&a[0]+1指向第二个int的int*,指针
printf("%d\n",sizeof(&a[0]+1)); //8


//字符数组
char arr[] = {'a','b','c','d','e','f'};
//arr是数组名
//arr在sizeof中不发生数组退化,代表整个数组,6个char,每个1字节
printf("%d\n", sizeof(arr));//6
//arr+0:数组名退化为首元素指针char*,指针大小为8。
printf("%d\n", sizeof(arr+0));//8
//*arr等价arr[0],类型是char,大小为1
printf("%d\n", sizeof(*arr));//1
//arr[1]是char类型,大小是1
printf("%d\n", sizeof(arr[1]));//1
//&arr是数组指针char (*)[6],本质还是指针,大小是8
printf("%d\n", sizeof(&arr));//8
//&arr+1仍然是数组指针,指针类型,大小是8
printf("%d\n", sizeof(&arr+1));//8
//&arr[0] + 1是char*,指针,大小是8
printf("%d\n", sizeof(&arr[0]+1));//8

//arr退化为&arr[0],数组末尾没有'\0',函数会继续扫描数组后面未知内存,直到碰到0字节。结果是任意值
printf("%d\n", strlen(arr));
//arr + 0和arr地址、类型完全一样,结果不确定。
printf("%d\n", strlen(arr+0));
//*arr是'a',是char数值(97),不是指针。把这个整数强行当成地址去访问内存,非法访问,程序崩溃。
printf("%d\n", strlen(*arr));
//arr[1]是'b',数值98。拿字符的值当内存地址,非法访问,程序崩溃
printf("%d\n", strlen(arr[1]));
//&arr是char (*)[6],传参隐式转为char*,地址等于数组首地址。后续扫描没有保证遇到'\0',结果不确定
printf("%d\n", strlen(&arr));
//&arr是数组指针,+1一次性跳过整个数组(偏移6字节),指向数组后方未知内存。从这里向后找'\0',结果随机。
printf("%d\n", strlen(&arr+1));
//&arr[0] + 1等价&arr[1],指向'b',从这个位置向后扫描,没有终止符保证,结果随机。
printf("%d\n", strlen(&arr[0]+1));


//字符数组
char arr[] = "abcdef";
//sizeof内数组不退化,整个数组包含'\0',7个char。
printf("%d\n", sizeof(arr)); 
//arr+0是表达式,数组退化成char*,指针大小是8
printf("%d\n", sizeof(arr+0));
//*arr是char('a'),大小是1
printf("%d\n", sizeof(*arr));
//arr[1]是char('b'),大小是1
printf("%d\n", sizeof(arr[1]));
//&arr类型char (*)[7]数组指针,指针占8个字节
printf("%d\n", sizeof(&arr));
//&arr + 1,仍然是数组指针,指针占8
printf("%d\n", sizeof(&arr+1));
//&arr[0]+1是char*,指针占8。
printf("%d\n", sizeof(&arr[0]+1));//8

//arr退化成&arr[0],从a到f,然后遇到'\0',不计入终止符,结果是6
printf("%d\n", strlen(arr));
//arr+0和arr地址一样,结果是6。
printf("%d\n", strlen(arr+0));
//*arr是'a',值97,把97直接当成内存地址访问,程序崩溃
printf("%d\n", strlen(*arr));
//arr[1]是'b',值98,把98直接当成内存地址访问,程序崩溃
printf("%d\n", strlen(arr[1]));
//&arr是数组指针,传参隐转为char*,地址等于数组首地址
printf("%d\n", strlen(&arr));
//&arr是指向长度为7的数组的指针,+1向后偏移7字节,指向数组后面未知内存
printf("%d\n", strlen(&arr+1));
//&arr[0]+1等价&arr[1],从'b'开始：b c d e f \0,一共5个有效字符
printf("%d\n", strlen(&arr[0]+1));


//字符指针
char *p = "abcdef";
//p类型是char*,指针变量,大小为8
printf("%d\n", sizeof(p));
//p+1是char*指针,指针大小为8
printf("%d\n", sizeof(p+1));
//*p是char('a'),大小是1
printf("%d\n", sizeof(*p));
//p[0]等价*p,类型是char,大小是1
printf("%d\n", sizeof(p[0]));
//&p是char**(指向指针变量p的指针),指针大小是8
printf("%d\n", sizeof(&p));
//&p是char**,+1后仍然是char**指针,大小是8
printf("%d\n", sizeof(&p+1));
//&p[0]+1是char*指针,大小是8
printf("%d\n", sizeof(&p[0]+1));
//p指向'a',往后走到'\0',有效字符是6个
printf("%d\n", strlen(p));
//p+1指向'b'：b c d e f \0,一共5个
printf("%d\n", strlen(p+1));
//*p是'a',数值是97,传整数当地址,非法访问
printf("%d\n", strlen(*p));
//p[0]就是'a'
printf("%d\n", strlen(p[0]));
//&p是char**,隐式转换为char*,此时访问的是指针变量p本身这块栈内存,结果随机
printf("%d\n", strlen(&p));
//&p+1指向指针变量p的后方栈内存,结果随机
printf("%d\n", strlen(&p+1));
//&p[0]+1等价于p + 1,指向'b',结果是5
printf("%d\n", strlen(&p[0]+1));


//二维数组
int a[3][4] = {0};
//sizeof中数组名不退化,取整个二维数组总大小,结果为3*4*4=48
printf("%d\n",sizeof(a));
//a[0][0]是单个int元素,结果为4
printf("%d\n",sizeof(a[0][0]));
//a[0]代表第0行这个一维数组,sizeof里面不退化,结果是4*4=16
printf("%d\n",sizeof(a[0]));
//a[0]+1,一维数组退化成int*,指针,结果是8
printf("%d\n",sizeof(a[0]+1));
//*(a[0]+1)等价a[0][1],单个int,结果是4
printf("%d\n",sizeof(*(a[0]+1)));
//a在表达式退化为指向一维数组的指针int (*)[4],a+1是数组指针,指针大小为8
printf("%d\n",sizeof(a+1));
//a+1指向第1行,解引用得到第1行一维数组a[1],sizeof取该行大小,为16
printf("%d\n",sizeof(*(a+1)));
//&a[0]是int (*)[4],+1是数组指针,指针大小为8
printf("%d\n",sizeof(&a[0]+1));
//&a[0]+1指向a[1],解引用就是一维数组a[1],大小是16
printf("%d\n",sizeof(*(&a[0]+1)));
//a退化为数组指针,*a等价于a[0],第一行一维数组,大小是16
printf("%d\n",sizeof(*a));
//sizeof只看类型,运行时不访问,a[3]类型是int[4],所以大小是16,虽然下标越界,这里是合法的
printf("%d\n",sizeof(a[3]));
```



## 传参

### 一维数组传参

```c
//一维数组传参：int  arr[]/int  arr[N]/int*  arr三者形参等价
//指针数组传参：int* arr[]/int* arr[N]/int** arr三者形参等价
void test(int arr[])//ok
{
}
void test(int arr[10])//ok
{
}
void test(int* arr)//ok
{
}
void test2(int* arr[20])//ok
{
}
void test2(int** arr)//ok
{
}
int main()
{
	int arr[10] = { 0 };
	int* arr2[20] = { 0 };
	test(arr);
	test2(arr2);
}
```

### 二维数组传参

```c
//函数形参的设计只能省略行,不能省略列
void test(int arr[3][5])//ok
{}
void test(int arr[][])//wrong
{}
void test(int arr[][5])//ok
{}
void test(int *arr)//wrong,类型不匹配,是一维数组传参
{}
void test(int* arr[5])//wrong,是指针数组,类型不匹配
{}
void test(int (*arr)[5])//ok,是数组指针
{}
void test(int **arr)//wrong,是二级指针,类型不匹配
{}
int main()
{
	int arr[3][5] = {0};
	test(arr);//退化为指向第一行的指针,类型是：int (*)[5](指向含5个int的数组指针)
}
```

### 一级指针传参

```c
#include <stdio.h>
void test(int *p, int sz)
{}

int main()
{	
    //方法1
    int num = 10;
    test(&num, 1);
    
    //方法2
	int arr[10];
	test(arr, 10);
	
    //方法3
    int* ptr = NULL;
    test(ptr, 1);
    
    //方法4
    int* p = (int*)malloc(sizeof(int)*4);
    test(p, 16);
    
    //方法5
    test(NULL, 1);
    return 0;
}
```

### 二级指针传参

```c
#include <stdio.h>
void test(int **p, int sz)
{}
int main()
{	
    //方法1 --- 一级指针的地址
    int* num = NULL;
    test(&num, 1);
    
    //方法2 --- 指针数组的数组名
	int* arr[10];
	test(arr, 10);
	
    //方法3 --- 二级指针本身
    int** ptr = NULL;
    test(ptr, 1);
    
    //方法4 --- 动态内存分配
    int** p = (int**)malloc(sizeof(int*)*4);
    test(p, 16);
    
    //方法5 --- 空指针
    test(NULL, 1);
    return 0;
}
```

## 经典题目

```c
//第1题
int a[5] = { 1, 2, 3, 4, 5 };
//&a + 1跨过一整个数组(5个int)指向数组后面紧邻的位置
int* ptr = (int*)(&a + 1);
//a + 1:数组名退化为int*,指向a[1]
printf("%d,%d", *(a + 1), *(ptr - 1)); // 2 5


//第2题
//指针运算看指向类型的大小
struct Test
{
	int Num;
	char *pcName;
	short sDate;
	char cha[2];
	short sBa[4];
}*p;
struct Test* p = 0x100000;
//假设p的值为0x100000
//结构体Test类型的变量大小是20个字节
int main()
{
	printf("%p\n", p + 0x1);//指针运算,类型struct Test*,+20,00000000000100020
	printf("%p\n", (unsigned long)p + 0x1);//数字运算,+1,0000000000100001
	printf("%p\n", (unsigned int*)p + 0x1);//指针运算,+4,0000000000100004
	return 0;
}


//第3题
int a[4] = { 1, 2, 3, 4 };
//&a是int (*)[4],数组指针,+1跳过整个数组(16字节),指向数组后面
//ptr1[-1]等价*(ptr1 - 1),往前回退一个int,指向a[3],值是4
int *ptr1 = (int *)(&a + 1);
//(int)a把地址转为普通整数,单纯数值+1,指向a[0]内部第二个字节
//小端下,从这个位置读取4字节:00 00 00 02,结果是0x02000000,输出结果是2000000
//大端下,64位指针是8字节,int只有4字节,把a的地址强转int,高32位直接丢掉,再加1、转回指针,得到的是一个非法地址,程序崩溃
int *ptr2 = (int *)((int)a + 1);
printf( "%x,%x", ptr1[-1], *ptr2);


//第4题
//逗号表达式取最右边的结果,等价于int a[3][2] = { 1, 3, 5 };
int a[3][2] = { (0, 1), (2, 3), (4, 5) };
int* p;
p = a[0];//p指向第1行元素
printf("%d", p[0]);//取a[0][0],1


//第5题
//&p[4][2] = a首地址 + (4 * 4 + 2) * sizeof(int) = a首地址 + 18 * sizeof(int)
//&a[4][2] = a首地址 + (4 * 5 + 2) * sizeof(int) = a首地址 + 22 * sizeof(int)
//-4
//10000000 00000000 00000000 00000100
//11111111 11111111 11111111 11111011
//11111111 11111111 11111111 11111100
//0xFF FF FF FC
int a[5][5];
int(*p)[4];
p = a;
printf("%p,%d\n", &p[4][2] - &a[4][2], &p[4][2] - &a[4][2]);

//第6题
int aa[2][5] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10 };
//1 2 3 4 5
//6 7 8 9 10
int* ptr1 = (int*)(&aa + 1);
int* ptr2 = (int*)(*(aa + 1));
//&aa+1跨过整个数组(一共10个int),指向数组后方
//ptr1 - 1回退1个int,指向最后一个元素10,*(ptr1 - 1)=10

//*(aa + 1)就是第1行数组名,退化成&aa[1][0](指向6)
//ptr2 - 1回退一个int,aa[0][4],值为5
printf("%d,%d", *(ptr1 - 1), *(ptr2 - 1));//10,5


//第7题
//pa类型char**,一开始pa = a,pa存&a[0]
//pa++:向后移动一个char*,pa变成&a[1]
//*pa就是a[1],指向字符串"at"`
char *a[] = {"work","at","alibaba"};
char**pa = a;
pa++;
printf("%s\n", *pa);

//第8题
char *c[] = {"ENTER","NEW","POINT","FIRST"};
// c[0] → "ENTER"
// c[1] → "NEW"
// c[2] → "POINT"
// c[3] → "FIRST"

char**cp[] = {c+3,c+2,c+1,c};
// cp[0] = &c[3]
// cp[1] = &c[2]
// cp[2] = &c[1]
// cp[3] = &c[0]

char*** cpp = cp;
// cpp 初始 = &cp[0]

printf("%s\n", **++cpp);//POINT
//cpp -> &cp[0],++cpp -> &cp[1],*cpp = cp[1] = &c[2] = c + 2,**cpp=c[2]
printf("%s\n", *--*++cpp+3);
//cpp -> &cp[1] -> cp+2
//++cpp->cp[2],*cpp->cp[2] = c+1
//--(c+1) = c+0,*(c+0)="ENTER","ENTER" + 3 = "ER"
printf("%s\n", *cpp[-2]+3);
//cpp=&cp[2],*cpp[-2] = *(cpp-2) = cp[0] = &c[3] = "FIRST","FIRST"+3=ST
printf("%s\n", cpp[-1][-1]+1);
//cpp[-1][-1]==*( (c+2) - 1 ) ==c[1] == "NEW","NEW"+1="EW"
```



# 结构体

## **概念**

描述复杂类型，结构体是一些值的集合，这些值称为成员变量。

## 声明

```c
//声明
struct tag
{
	member-list;//成员变量
}variable-list;//定义变量,注意分号

//匿名结构体
struct
{
	int a;
	char b;
	float c;
}x;
struct
{
	int a;
	char b;
	float c;
}a[20], *p;
//两个声明是完全不同的两个类型

typedef struct Stu
{
	char name[20];//名字
	int age;//年龄
	char sex[5];//性别
	char id[20];//学号
}Stu；//分号不能丢
```

## 自引用

在结构体中包含一个类型为该结构本身的成员

```c
typedef struct Node
{
	int data;
	struct Node* next;
}Node;
```



## 定义和初始化

```c
struct Point
{
	int x;
	int y;
}p1; //声明类型的同时定义变量p1

//定义结构体变量p2
struct Point p2; 

//初始化：定义变量的同时赋初值
struct Point p3 = {x, y};

//结构体嵌套初始化
struct Stu s = {"zhangsan", 20};//初始化
struct Node
{
	int data;
	struct Point p;
	struct Node* next;
}n1 = {10, {4,5}, NULL};
struct Node n2 = {20, {5, 6}, NULL};
```

## 大小

**内存对齐的原因**

1. 平台原因(移植原因)：
    不是所有的硬件平台都能访问任意地址上的任意数据的；某些硬件平台只能在某些地址处取某些特定类型的数据，否则抛出硬件异常。
2. 性能原因：
    数据结构(尤其是栈)应该尽可能地在自然边界上对齐。
    原因在于，为了访问未对齐的内存，处理器需要作两次内存访问；而对齐的内存访问仅需要一次访问。

**规则**

1. 第一个成员在与结构体变量偏移量为0的地址处。

2. 其他成员变量要对齐到某个数字（对齐数）的整数倍的地址处。
    对齐数 = 编译器默认的一个对齐数与该成员大小的较小值。
    VS中默认的值为8

3. 结构体总大小为最大对齐数（每个成员变量都有一个对齐数）的整数倍。

4. 如果嵌套了结构体的情况，嵌套的结构体对齐到自己的最大对齐数的整数倍处，结构体的整
    体大小就是所有最大对齐数（含嵌套结构体的对齐数）的整数倍。

  **让占用空间小的成员尽量集中在一起。结构体的内存对齐是拿空间来换取时间的做法。**

  ```c
  struct S1
  {
  	char c1;//1字节,偏移0,补3填充
  	int i;  //4字节,偏移4
  	char c2;//1字节,偏移8,补3填充
  };
  #pragma pack(1)//设置默认对齐数为1
  struct S2
  {
  	char c1;//偏移0
  	char c2;//偏移1
  	int i;//偏移4
  };
  #pragma pack()//取消设置的默认对齐数，还原为默认
  int main()
  {
  	//输出的结果是什么？
  	printf("%d\n", sizeof(struct S1));//12
  	printf("%d\n", sizeof(struct S2));//8
      return 0;
  }
  ```

  写一个宏，计算结构体中某变量相对于首地址的偏移，并给出说明
  考察： offsetof 宏的实现

## 访问

通过点操作符（.）访问的。点操作符接受两个操作数。

```c
struct Stu
{
    char name[20];
    int age;
}
struct S s;
strcpy(s.name,"zhangsan");
//s.name = "zhangsan";//数组名会转化为指向首元素的指针,不能直接赋值
s.age = 20;//使用.访问age成员
```

## 传参

**结构体传参的时候，要传结构体的地址。**函数传参的时候，参数是需要压栈的。如果传递一个结构体对象的时候，结构体过大，参数压栈的的系统开销比较大，会导致性能的下降。

```c
struct S
{
	int data[1000];
	int num;
};
struct S s = {{1,2,3,4}, 1000};
//结构体传参
void print1(struct S s)
{
	printf("%d\n", s.num);
}
//结构体地址传参
void print2(struct S* ps)
{
	printf("%d\n", ps->num);
}
int main()
{
	print1(s); //传结构体
	print2(&s); //传地址
	return 0;
}
```

# 位段

## 定义

位 段 允 许 在 一 个 结 构 体 中 直 接 指 定 某 个 成 员 占 用 的 二 进 制 位 数。

**类 型** - - - 只 能 是 int、unsigned int、signed int 、char或 Bool（C99 新 增）。
**位 数** - - - 正 整 数，表 示 该 成 员 占 用 的 二 进 制 位 数。

```c
struct 结构体名 
{
    类型 成员名 : 位数;  // 位段定义
    // 其他成员
};
//结构体A中_a，_b，_c，_d总共是2 + 5 + 10 + 30 为 47 个 比 特 位，int 为 整 型，总 共 有 4 * 8 = 32个比特位。2 个 int 是 32 * 2 = 64 个 比 特 位，大 于 47 个 比 特 位，所 以 为 8 个 字 节。
struct A
{
	int _a:2;//2个比特位
	int _b:5;//5个比特位
	int _c:10;
	int _d:30;
};
printf("%d\n", sizeof(struct A));//8
```

## 内存分配

1. 位段的空间上是按照需要以4个字节（ int ）或者1个字节（ char ）的方式来开辟的。

2. 位段涉及很多不确定因素，位段是不跨平台的，注重可移植的程序应该避免使用位段。

   ```c
   #include <stdio.h>
   struct S
   {
   	char a : 3;
   	char b : 4;
   	char c : 5;
   	char d : 4;
   };
   int main()
   {
   	struct S s = { 0 };
       //10的二进制位是00000010,char a规定存3个比特位发生截断,在第1个字节只存010
   	s.a = 10;
       //12的二进制位是00001100,char b规定存4个比特位发生截断,在第1个字节只存1100,所以第1个字节存的 	 是01100010,即62
   	s.b = 12;
       //3的二进制位是00000011,char c规定存5个比特位发生截断,在第2个字节存00011,所以第2个字节存的是 	 00000011,即3
   	s.c = 3;
       //4的二进制位是00000100,char d规定存4个比特位发生截断,在第3个字节存0100,所以第3个字节存的是 	00000100,即4。
   	s.d = 4;
   	printf("%zd\n", sizeof(struct S));//3
   	return 0;
   }
   ```

   ## 跨平台问题
   
   1. int 位段被当成有符号数还是无符号数是不确定的。
   
   2. 位段中最大位的数目不能确定。（16位机器最大16，32位机器最大32，写成27，在16位机
       器会出问题。
   
   3. 位段中的成员在内存中从左向右分配，还是从右向左分配标准尚未定义。
   
   4. 当一个结构包含两个位段，第二个位段成员比较大，无法容纳于第一个位段剩余的位时，是
       舍弃剩余的位还是利用，这是不确定的。

     **总结**：跟结构体相比，位段可以达到同样的效果，但是可以很好的节省空间，但是有跨平台的问题存在。

# 枚举

## 定义

枚举类型是C语言中一种用户自定义数据类型，用于将一组相关的命名常量组合在一起，枚举的本质是用标识符代 表整数常量，每个标识符对应一个默认或指定的整数值。

## 格式

```c
//枚举名 - - -   可选(若省略则为匿名枚举),用于标识该枚举类型
//枚举常量 - - - 必须是唯一的标识符,代表枚举中的具体取值
//初始值 - - -   可选,若不指定,第一个常量默认值为0,后续常量值依次递增1

enum 枚举名
{
    枚举常量1 = 初始值,
    枚举常量2,
    ...
    枚举常量n
};


//使用枚举并声明常量
enum Color 
{
    RED,    
    GREEN,  
    BLUE    
};
enum Color myColor = GREEN;

//匿名枚举,省略枚举名
enum 
{
    MON, TUE, WED, THU, FRI, SAT, SUN
} today = THU;  //today的值为3(从0开始)
```

## 赋值规则

**显示赋值**

可给任意枚举常量赋整数值

```c
enum Season 
{
    SPRING = 1,       // 1
    SUMMER = 5,      // 5
    AUTUMN = 3,      // 3
    WINTER           // 4（3+1）
};

```

**隐式递增**

未赋值的常量从上一个常量的值+1自动获取

```c
enum Week 
{
    MON,    // 0
    TUE,     // 1
    WED     // 2
};
```

## 优点

1. 增加代码的可读性和可维护性

2. 和#define定义的标识符比较枚举有类型检查，更加严谨

3. 防止了命名污染（封 装）

4. 便于调试

5. 使用方便，一次可以定义多个常量
   

# 联合

## 定义

联合体也被称作共用体是C语言中一种用户自定义复合数据类型，与结构体类似，都可以包含不同类型的成员

## 语法格式

```c
//联合体名 - - - 可选(若省略则为匿名联合体),用于标识该联合体类型
//成员 - - - 可包含不同类型的数据(如int、char、数组、结构体等)
union 联合体名
 {
    数据类型 成员名1;
    数据类型 成员名2;
    ...
    数据类型 成员名n;
};
```

## 特点

1. 所有成员共享同一段内存空间，同一时刻只能存储一个成员的值

2. 联合体的大小由最大成员的大小决定，而非所有成员之和。

3. 同一时刻只能使用一个成员。
   

# 必备知识

## 常用的ASCII码

![ASCII编码](D:\VS_code\gitee\c-language-learning\图片\ASCII编码.png)

## 原码、反码、补码

1. **原码**：真值直接写，符号位（负数为1，正数为0） + 绝对值二进制

2. **反码**：正数同原码；负数：符号不变，其余按位取反

3. **补码**：正数同原码；负数：反码 + 1

范围（8 位）：\(-128 + 127)，-128 没有原码和反码。补码固定 10000000

8 位补码，大于 127 的数，减去 256 就是它的有符号值。

## 
