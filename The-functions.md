# Introduction

To recreate the printf function I've used the help of a few other functions, namely:

```c
static int	ft_printf_p(unsigned long n, char *base, int i, int flag);
static int	ft_putnbr_base(long long int n, char *base, int i);
static int	ft_printf_s(char *s);
static int	ft_call_print(char s, va_list arg);
int		ft_printf(const char *s, ...);
```

# Table of Contents

- [Introduction](#introduction)
- [The functions](#the-functions)
  - [ft_prinft](#ft_prinft)
  - [ft_call_print](#ft_call_print)
    - [NOTE](#note)
  - [ft_printf_s](#ft_printf_s)
  - [ft_putnbr_base](#ft_putnbr_base)
  - [ft_printf_p](#ft_printf_p)

# The functions

## ft_prinft

_**The ft_printf has an int return type and it returns the total of characters printed.**_

```c
int	ft_printf(const char *s, ...)
{
	va_list	arg;
	int		chars;
	int		i;

	chars = 0;
	i = -1;
	va_start(arg, s);
	while (s && s[++i])
	{
		if (s[i] != '%')
		{
			chars++;
			write(1, &s[i], 1);
		}
		else
			chars += ft_call_print(s[++i], arg);
	}
	va_end(arg);
	return (chars);
}
```


***
In the ft_printf functions we use variadic arguments to reiceve a list of **n** arguments (_**n** being any number of arguments_) and iterate through them. According to the manual:

> A function may be called with a varying number of arguments of varying types. The include file <stdarg.h> declares a type _va_list_ and defines three macros for stepping through a list of arguments whose number and types are not known to the called function.
> The called function must declare an object of type va_list which is used by the macros va_start(), va_arg(), and va_end().
> The va_start() macro initializes ap for subsequent use by va_arg() and va_end(), and must be called first. 

We declare a variable of va_list type and name it `arg` and then initialize it by using the macro `va_start(arg, s)`. We use those arguments in `va_start()` because, according to the manual:

> `void va_start(va_list ap, last);` The argument last is the name of the last argument before the variable argument list, that is, the last argument of which the calling function knows the type.

In the prototype of _va_start_, `ap` is the _va_list_ `arg` and `last` is the last argument before the variable argument list `s`.

Now, we iterate through the char pointer `s` and print the characters while they are different from `%`. A `%` means that the following character is one of these conversions: `cspdiuxX%`. To handle the conversions, i've created the following function:

## ft_call_print

```c
static	int	ft_call_print(char s, va_list arg)
{
	int	i;
	int	j;

	i = 1;
	if (s == 'c')
	{
		j = va_arg(arg, int);
		write(1, &j, 1);
	}
	else if (s == 's')
		i = ft_printf_s(va_arg(arg, char *));
	else if (s == 'd' || s == 'i')
		i = ft_putnbr_base(va_arg(arg, int), "0123456789", 10);
	else if (s == '%')
		write(1, "%%", 1);
	else if (s == 'x')
		i = ft_putnbr_base(va_arg(arg, unsigned int), "0123456789abcdef", 16);
	else if (s == 'X')
		i = ft_putnbr_base(va_arg(arg, unsigned int), "0123456789ABCDEF", 16);
	else if (s == 'u')
		i = ft_putnbr_base(va_arg(arg, unsigned int), "0123456789", 10);
	else if (s == 'p')
		i = ft_printf_p(va_arg(arg, long int), "0123456789abcdef", 16, 0);
	return (i);
}
```

### **NOTE**
* va_arg(va_list ap, type);

> The va_arg() macro expands to an expression that has the type and value of the next argument in the call. The argument ap is the va_list ap initialized by va_start(). Each call to va_arg() modifies ap so that the next call returns the next argument. The argument type is a type name specified so that the type of a pointer to an object that has the specified type can be obtained simply by adding a * to type.

Meaning that, according to the manual, va_arg(va_list ap, type) will always call the next argument on the va_list, and you must specify it's type. You will know the type according to the flag that was passed.

The call printf function will reiceve as arguments the `char s` that corresponds to the conversion and the `va_list arg`. It also has a counter `i` that starts in 1 (the minimum chars you will print). Depending on which flag we receive, we will print one of the following:

* c -> char
* s -> string/char *
* d || i -> signed decimal integer
* x || X -> unsigned hexadecimal integer (X is for capital letters)
* u -> unsigned decimal integer
* p -> pointer address

After printing the argument, we will return an integer that totals the value of printed characters. In the main printf function we will add that returned value to a char counter. To print the arguments (except the flag is `c`, if so we just use the `write` function and return 1) we will use one of the following functions:

## ft_printf_s

```c
static int	ft_printf_s(char *s)
{
	int	i;

	if (!s)
		return (ft_printf_s("(null)"));
	i = 0;
	while (s[i])
	{
		write(1, &s[i], 1);
		i++;
	}
	return (i);
}
```

The `ft_printf_s` function prints a string and returns it's length **_if_** the `char *s` is different from null. If `*s` is null, the function prints `(null)` ans returns `6` as the length.

## ft_putnbr_base

```c
static int	ft_putnbr_base(long long int n, char *base, int i)
{
	int	c;

	c = 0;
	if (n < 0)
	{
		c += ft_printf_s("-");
		n = -n;
	}
	if (n / i > 0)
		c += ft_putnbr_base(n / i, base, i);
	write(1, &base[n % i], 1);
	c++;
	return (c);
}
```

The `ft_putnbr_base` function prints a number in the base `char *base` and returns it's length. I've used it to print all numbers (except for the pointers address)'.

## ft_printf_p

```c
static int	ft_printf_p(unsigned long n, char *base, int i, int flag)
{
	int				c;

	c = 0;
	if (!n && flag == 0)
		return (ft_printf_s("(nil)"));
	if (flag == 0)
		c += ft_printf_s("0x");
	if (n / i > 0)
		c += ft_printf_p(n / i, base, i, ++flag);
	write(1, &base[n % i], 1);
	c++;
	return (c);
}
```
The `ft_printf_p` prints a pointer's address and returns it's length **_if_** the `unsigned long n` is different from 0. If `n` is 0, the function prints `(nil)` ans returns `5` as the length.