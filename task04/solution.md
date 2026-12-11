# Решение. Задание 4

Код лежит в `main.py`.

```python
bash = 31
c_and_c_plus_plus = 29
c_sharp = 11
html_css = 36
java = 19
javascript = 37
sql = 34

def analyze_skills():
    # Среди всех переменных найдите минимальное и максимальное значение.
    # Напечатайте фразы, описанные в задании (две строки).
    min_value = min(bash, c_and_c_plus_plus, c_sharp, html_css, java, javascript, sql)
    max_value = max(bash, c_and_c_plus_plus, c_sharp, html_css, java, javascript, sql)
    print('Доля питонистов, у которых есть наименее популярный навык (в %):', min_value)
    print('Доля питонистов, у которых есть наиболее популярный навык (в %):', max_value)

# Не удаляйте вызов функции.
analyze_skills()
```

Вывод:

```
Доля питонистов, у которых есть наименее популярный навык (в %): 11
Доля питонистов, у которых есть наиболее популярный навык (в %): 37
```
