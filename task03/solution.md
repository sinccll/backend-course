# Решение. Задание 3

Код лежит в `main.py`.

```python
from math import factorial as fact
from random import randint as rnd

value = rnd(1, 10)
result = fact(value)
print('Факториал числа', value, 'равен', result)
```

Пример вывода (число случайное):

```
Факториал числа 6 равен 720
```
