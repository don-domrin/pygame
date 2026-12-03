# Практика по Python: «Арена» и «Золотая лихорадка»

Две учебные консольные игры, в каждой три итерации. Название репозитория — `pygame`, но текущие программы работают в терминале и не требуют установки Pygame. Для кода итерации 03 нужен Python 3.10 или новее.

## Запуск из корня репозитория

| Итерация | «Арена» | «Золотая лихорадка» |
| --- | --- | --- |
| 01 | `python auditorium_01/arena_v01_duel.py` | `python selfstudy_01/coinrush_v01.py` |
| 02 | `python auditorium_02/arena_v02_grid.py` | `python selfstudy_02/coinrush_v02.py` |
| 03 | `python auditorium_03/main.py` | `python selfstudy_03/main.py` |

При запуске 03 удобнее сначала перейти в папку игры (`cd auditorium_03` или `cd selfstudy_03`), затем выполнить `python main.py`: каждая игра сохраняет свой `records.json` в текущем рабочем каталоге.

В «Арене» 03 игроки ходят по очереди: `w/a/s/d` — движение, `f` — выстрел, `q` — выход. В «Золотой лихорадке» 03 можно перемещаться `w/a/s/d`, повторить движение командой вроде `d4`, подождать несколько шагов числом или выйти через `q`.

## Контакт

[cyberianin](https://github.com/cyberianin)

## English

This repository contains two classroom Python games, Arena and Gold Rush, in three iterations. Despite the repository name, the current scripts run in a terminal and do not require Pygame. Iteration 03 needs Python 3.10 or later. The table above lists the entry points for all iterations.

For iteration 03, run `python main.py` from `auditorium_03` or `selfstudy_03` so each game writes its own `records.json`. In Arena, use `w/a/s/d` to move, `f` to shoot, and `q` to quit. In Gold Rush, use `w/a/s/d` to move, a command like `d4` to repeat a move, a number to wait, and `q` to quit.
