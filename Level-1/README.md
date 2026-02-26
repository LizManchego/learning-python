# Level 1 - Basic exercises




## Program 1:
Imprimir un mensajeEscribe un programa que imprima "Hello World".

``` 
print("Hello World")
```

> Hello World





## Program 2:
Operaciones aritméticas (Suma y División) Escribe un programa para realizar operaciones de suma y división.

```
#Suma
num1 = float(input("Enter the first number for addition: "))
num2 = float(input("Enter the second number for addition: "))
sum_result = num1 + num2
print(f"sum: {num1} + {num2} = {sum_result}")
```

> Enter the first number for addition: 5
> Enter the second number for addition: 6
> sum: 5.0 + 6.0 = 11.0

```
    # División
    num3 = float(input("Enter the dividend for division: "))
    num4 = float(input("Enter the divisor for division: "))

    if num4 == 0:
        print("Error: Division by zero is not allowed.")
    else:
        div_result = num3 / num4
        print(f"Division: {num3} / {num4} = {div_result}")
```

> Enter the dividend for division: 25
> Enter the divisor for division: 5
> Division: 25.0 / 5.0 = 5.0





## Program 3:
Área de un triánguloEscribe un programa para calcular el área de un triángulo.

```
    # Ingreso de base y altura
    base = float(input("Enter the length of the base of the triangle: "))
    height = float(input("Enter the height of the triangle: "))

    # Cálculo del área
    area = 0.5 * base * height

    # Resultado
    print(f"The area of the triangle is: {area}")
```

> Enter the length of the base of the triangle: 10
> Enter the height of the triangle: 15
> The area of the triangle is: 75.0 




## Program 4:
Intercambiar dos variablesEscribe un programa para intercambiar los valores de dos variables usando una variable temporal.

```
    a = input("Enter the value of the first variable (a): ")
    b = input("Enter the value of the second variable (b): ")

    print(f"Original values: a = {a}, b = {b}")

    # Intercambio
    temp = a
    a = b
    b = temp

    print(f"Swapped values: a = {a}, b = {b}")
```

> Enter the value of the first variable (a): 5 
> Enter the value of the second variable (b): 9 
> Original values: a = 5, b = 9 
> Swapped values: a = 9, b = 5 




## Program 5:
Generar un número aleatorioEscribe un programa para generar un número aleatorio entre 1 y 100.

```
    import random

    print(f"Random number: {random.randint(1, 100)}")
```
> Random value: 79 





## Program 6:
Conversión de Kilómetros a MillasEscribe un programa para convertir kilómetros a millas.

```
    kilometros = float(input("Enter distance in kilometers: "))

    # Factor de conversión
    conversion_factor = 0.621371

    millas = kilometros * conversion_factor
    print(f"{kilometros} kilometers is equal to {millas} miles")
```
> Enter distance in kilometers: 100 
> 100.0 kilometers is equal to 62.137100000000004 miles 




## Program 7: 
Conversión de Celsius a FahrenheitEscribe un programa para convertir grados Celsius a Fahrenheit.

```
celsius = float(input("Enter temperature in Celsius: "))

# Fórmula: Fahrenheit = (Celsius * 9/5) + 32
fahrenheit = (celsius * 9/5) + 32

print(f"{celsius} degrees Celsius is equal to {fahrenheit} degrees Fahrenheit")
```

> Enter temperature in Celsius: 37 
> 37.0 degrees Celsius is equal to 98.6 degrees Fahrenheit 




## Program 8:
Mostrar el calendarioEscribe un programa para mostrar el calendario de un mes y año específicos.

```
    import calendar

    year = int(input("Enter year: "))
    month = int(input("Enter month: "))

    cal = calendar.month(year, month)
    print(cal)
```




## Program 9:
Resolver una ecuación cuadráticaEscribe un programa para resolver la ecuación cuadrática $ax^2 + bx + c = 0$.

```
    import math

    # Ingreso de coeficientes
    a = float(input("Enter coefficient a: "))
    b = float(input("Enter coefficient b: "))
    c = float(input("Enter coefficient c: "))

    # Cálculo del discriminante
    discriminant = b2 - 4*a*c

    if discriminant > 0:
        # Dos raíces reales y distintas
        root1 = (-b + math.sqrt(discriminant)) / (2*a)
        root2 = (-b - math.sqrt(discriminant)) / (2*a)
        print(f"Root 1: {root1}")
        print(f"Root 2: {root2}")
    elif discriminant == 0:
        # Una raíz real (repetida)
        root = -b / (2*a)
        print(f"Root: {root}")
    else:
        # Raíces complejas
        real_part = -b / (2*a)
        imaginary_part = math.sqrt(abs(discriminant)) / (2*a)
        print(f"Root 1: {real_part} + {imaginary_part}i")
        print(f"Root 2: {real_part} - {imaginary_part}i")
```




## Program 10:
Intercambio sin variable temporalEscribe un programa para intercambiar dos variables sin usar una variable auxiliar.

```
    a = 5
    b = 10

    # Intercambio estilo 
    a, b = b, a

    print("After swapping:")
    print("a =", a)
    print("b =", b)
```




## Program 11:
Verificar número Positivo, Negativo o CeroEscribe un programa para verificar si un número es positivo, negativo o cero.

```
    num = float(input("Enter a number: "))

    if num > 0:
        print("Positive number")
    elif num == 0:
        print("Zero")
    else:
        print("Negative number")
```




## Program 12:
Verificar Par o ImparEscribe un programa para verificar si un número es par o impar.

```
    num = int(input("Enter a number: "))

    if num % 2 == 0:
        print("This is a even number")
    else:
        print("This is a odd number")
```




## Program 13:
Verificar Año BisiestoEscribe un programa para verificar si un año es bisiesto.

```
    year = int(input("Enter a year: "))

    if (year % 400 == 0) and (year % 100 == 0):
        print("{0} is a leap year".format(year))
    elif (year % 4 == 0) and (year % 100 != 0):
        print("{0} is a leap year".format(year))
    else:
        print("{0} is not a leap year".format(year))
```




## Program 14:
Verificar Número PrimoEscribe un programa para comprobar si un número es primo.

```
    num = int(input("Enter a number: "))
    flag = False # Variable de control

    if num == 1:
        print(f"{num}, is not a prime number")
    elif num > 1:
        # Buscar factores
        for i in range(2, num):
            if (num % i) == 0:
                flag = True # Se encontró un factor
                break

    # Verificar el estado de la bandera
    if flag:
        print(f"{num}, is not a prime number")
    else:
        print(f"{num}, is a prime number")
```


