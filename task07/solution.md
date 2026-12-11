# Решение. Задание 7

Код лежит в `main.py`.

```python
# Импортировать функцию для получения случайного значения
# и присвоить ей псевдоним rnd
from random import randint as rnd


# Объявить функцию get_dumplings_recommendation(),
# которая вернёт (return) случайное число в заданном диапазоне.
def get_dumplings_recommendation(min_value, max_value):
    # Получение случайного числа в нужном диапазоне:
    return rnd(min_value, max_value)


# Вызвать функцию get_dumplings_recommendation() и напечатать заданную фразу.
print('Оптимальным количеством пельменей на сегодня будет', get_dumplings_recommendation(25, 30))
```

Пример вывода (число случайное, от 25 до 30):

```
Оптимальным количеством пельменей на сегодня будет 28
```
