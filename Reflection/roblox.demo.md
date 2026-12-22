# Рефлексия · roblox.demo (Roblox + Luau, дни 6–7)

## Что сделал

- Собрал место `RobloxQuest` в Roblox Studio и держу его исходники в Rojo:
  `default.project.json` описывает дерево, `src/` синхронизируется в Studio.
- День 6 — клиент-серверная связка: LocalScript в `StarterPlayerScripts`
  ловит `E` и шлёт `RemoteEvent`, `ColorServer` в `ServerScriptService`
  выбирает цвет и меняет `Workspace.ColorBlock`; серверный cooldown не даёт
  менять цвет слишком часто.
- День 7 — экономика: `leaderstats` (Coins, Score, Time), монеты начисляет
  сервер (`Touched` → `+10 Coins`, `+1 Score`, один раз), сохранение через
  `DataStoreService`/`UpdateAsync` в `pcall`, HUD на `ScreenGui`
  (`Frame`, `TextLabel`, `TextButton`), тосты через `Notify`, покупка рывка
  за 50 монет, NPC с `Humanoid` и `PathfindingService` (PATROL/CHASE).
- ДЗ: вторая платформа и лестница из трёх частей в `Level`; `ColorBlock2` с
  отдельным `ChangeColor2`, общий модуль `ColorCycle` вместо копии скрипта;
  таймер раунда 120 с с блокировкой покупки и тостом «Время вышло».

## Что узнал

- Клиент-серверная модель: клиент только просит, сервер решает; `RemoteEvent`
  против `RemoteFunction`, репликация `leaderstats` и `Workspace`.
- Контейнеры: `ServerScriptService`, `ReplicatedStorage`, `StarterPlayerScripts`,
  `StarterGui`; почему серверный `Script` не кладут в `Workspace`.
- Luau: таблицы, замыкания, `task.wait`/`task.delay`, `pcall` для облачных
  вызовов, `--!strict` и аннотации типов.
- `Touched` работает и при `CanCollide = false`; `Anchored` обязателен для
  статики.
- Rojo: карта проекта, `$path`, синхронизация в открытый place. Выбран
  осознанно: `.rbxl` — один файл, его неудобно диффить и хранить в git, а
  официального Roblox Studio для Linux нет. Поэтому код лежит текстом в
  `src/`, место собирается через `rojo build`, а Studio только запускает и
  показывает сцену.

## Сложности

- В Studio для неопубликованного места `GetDataStore` бросает ошибку, а
  `PlayerData` умирал на этой строке до `PlayerAdded` — не создавались
  `leaderstats`, из-за чего молча не работали монеты и клиентский LocalScript
  (он ждал `leaderstats`). Обёрнул в `pcall`: игра работает без облака,
  отключается только сохранение.
- Клиентский LocalScript не попадал в place: каталог `src/StarterPlayerScripts`
  создан после запуска `rojo serve`, и Rojo не следил за ним. Перезапуск
  проекта в Rojo вернул наблюдение; в выводе — правило «новый каталог после
  `serve` не подхватывается».
- `FindFirstAncestorOfClass("Model")` вместо `otherPart.Parent` — устойчивее к
  аксессуарам и частям не того родителя.
- Официального Roblox Studio для Linux нет — Studio запускали через Vinegar
  (Flatpak с Wine), поэтому отладка шла по логам и синхронизации Rojo, а не
  через родную платформу.

## Результат

- `roblox.demo` — играбельный прототип: монеты и счёт, сохранение, HUD, рывок,
  цветные блоки на двоих, NPC; исходники в Rojo, сборка `rojo build`.
- Проверено в Playtest: сбор монет, `E`/`R` на цветные блоки, раунд 120 с,
  покупка рывка; публикация и Content Ratings — вручную в аккаунте.
