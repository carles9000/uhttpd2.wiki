## Compiler

En esta version inicial usaremos Visual Studio 2022

In this initial version we will use Visual Studio 2022 

## Hbp file

Ejemplo fichero hbp para compilar con hbmk2 

hbp file example to compile with hbmk2 

```php
-n
-w1
-es2
-inc
-head=full
-mt

app\app.prg
app\web_basic.prg

-Llib
-luhttpd2

# WAPI_OutputDebugString()
hbwin.hbc
```

## Compile 

```php
c:\harbour\bin\hbmk2 app.hbp -comp=msvc64
```