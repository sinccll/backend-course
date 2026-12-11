# Решение. Задание 2

Код лежит в `main.py`.

```python
def calculate_watering(plant_type, number_of_plants, volume_per_plant=2.5):
    total = number_of_plants * volume_per_plant
    print(f'{plant_type} {number_of_plants} шт.: для полива требуется {total} л воды.')


calculate_watering('Огурцы', 20, 3)
calculate_watering('Ананасы', 4)
```

Вывод:

```
Огурцы 20 шт.: для полива требуется 60 л воды.
Ананасы 4 шт.: для полива требуется 10.0 л воды.
```
