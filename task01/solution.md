# Решение. Задание 1

Код лежит в `main.py`.

```python
def get_rectangle_area(length, width):
    return length * width


def get_rectangle_perimeter(length, width):
    return 2 * (length + width)


# Длина прямоугольника.
length = 5
# Ширина прямоугольника.
width = 10

print('Площадь:', get_rectangle_area(length, width))
print('Периметр:', get_rectangle_perimeter(length, width))
```

Вывод:

```
Площадь: 50
Периметр: 30
```
