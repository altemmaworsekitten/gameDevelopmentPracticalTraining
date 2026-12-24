# Практика по разработке игр

Учебные проекты практики по разработке игр. Этот репозиторий только
индексирует их — инструкции по сборке, управление и текущее состояние
живут в репозиториях проектов.

## Проекты

| Проект | Движок | Что это | Репозиторий | Лицензия |
| --- | --- | --- | --- | --- |
| **timmy.demo** | Godot 4.8 (.NET, C#) | 2D-проект подземелья: тайловая карта с физикой, враги, предметы, HUD и игровой цикл с меню. | [timmy.demo](https://github.com/altemmaworsekitten/timmy.demo) | код MIT · арт CC BY 4.0 |
| **eyesore.demo** | Unreal Engine 5.8 (C++, Paper2D) | Киберпанк-экшен в метро: анимированное меню, три волны врагов, катана, рывок и финальная сцена. | [eyesore.demo](https://github.com/altemmaworsekitten/eyesore.demo) | код MIT · арт CC BY 4.0 |
| **neo.demo** | LibGDX 1.14 (Kotlin, JVM) | Кроссплатформенный 2D-платформер: физика Box2D, атлас TexturePacker, HUD на Scene2D, готовый JAR и пакеты Construo. | [neo.demo](https://github.com/altemmaworsekitten/neo.demo) | код MIT · арт CC BY 4.0 |
| **roblox.demo** | Roblox (Luau) | 3D-обби: leaderstats и DataStore, серверный сбор монет, HUD на ScreenGui, магазин рывка, два цветовых блока через RemoteEvents, NPC с Pathfinding и таймер раунда 120 с. | [roblox.demo](https://github.com/altemmaworsekitten/roblox.demo) | код MIT · контент Roblox |

## Питчи

Питч на 30 секунд по каждому проекту (хук · жанр · core loop · USP · статус). Полные
формулировки — в README репозиториев:

- **Timmy** (Godot 4.8) — «2D-аркада в подземелье: ловушки, монеты, циклопы с конусом обзора и мультиплеер на двоих» — [timmy.demo](https://github.com/altemmaworsekitten/timmy.demo)
- **EYESORE** (Unreal 5.8) — «киберпанк-экшен в метро: три волны, катана, рывок, State-машина и пул снарядов» — [eyesore.demo](https://github.com/altemmaworsekitten/eyesore.demo)
- **CoinQuest** (LibGDX) — «2D-платформер: пять монет, патрульный враг, Box2D и один атлас» — [neo.demo](https://github.com/altemmaworsekitten/neo.demo)
- **RobloxQuest** (Roblox) — «сбор монет на одной карте с общим цветным блоком и погоней NPC» — [roblox.demo](https://github.com/altemmaworsekitten/roblox.demo)

## Рефлексии

Личные отчёты по каждому проекту — в [Reflection/README.md](Reflection/README.md).

## Git: LFS, ветки, релизы

Настройка репозиториев (`.gitattributes`, `.gitignore`), демо LFS на чистом клоне,
merge с конфликтом и чек-лист — [docs/GIT.md](docs/GIT.md).

## Журнал задач

Дата → задача → артефакт → результат, для критерия защиты «Самостоятельность» —
[docs/journal.md](docs/journal.md).

## Лицензирование

Хаб (текст, ссылки, README) посвящён общественному достоянию по
[CC0 1.0](LICENSE). У каждого проекта свои лицензии — см. таблицу выше и
файлы `LICENSE` / `LICENSE-ART.md` в репозиториях проектов.
