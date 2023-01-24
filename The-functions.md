# Introduction
To recreate the printf function I've used the help of a few other functions, namely:

```c
static int	ft_printf_p(unsigned long n, char *base, int i, int flag);
static int	ft_putnbr_base(long long int n, char *base, int i);
static int	ft_printf_s(char *s);
static int	ft_call_print(char s, va_list arg);
int		ft_printf(const char *s, ...);
```

## ft_prinft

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

So we declare a variable of va_list type and name it `arg` and then initialize it by using the macro `va_start(arg, s)`. We use those arguments in `va_start()` because, according to the manual:

> `void va_start(va_list ap, last);` The argument last is the name of the last argument before the variable argument list, that is, the last argument of which the calling function knows the type.

So in the prototype, `ap` is the _va_list_ `arg` and `last` is the last argument before the variable argument list `s`.