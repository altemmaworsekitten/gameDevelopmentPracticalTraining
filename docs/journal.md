# Журнал задач

Таблица связывает задачу с артефактом: коммитом, скриншотом, измерением.
Нужна для критерия защиты «Самостоятельность» (день 10, п. 4.1).

| Дата | Задача | Что сделано | Артефакт | Результат |
| --- | --- | --- | --- | --- |
| 14.12.2026 | День 1. Godot .NET: установка, проект, персонаж, Input Map, экспорт | Проект `timmy.demo`, движение героя, анимации, `Camera2D` | `timmy.demo` коммиты `9ff45c0`…`8d8f6fe`, тег `v0.1.0` | Ок: персонаж ходит, билд Win/Linux |
| 15.12.2026 | День 2. Физика, враги, пикапы, HUD, `GameState` | Тайловая карта, слои, враги, `PickupItem`, HUD на сигнале | `8d8f6fe`, PR #1 `2569603`, тег `v0.2.0`, билды `Build/` | Ок: играбельный прототип |
| 16.12.2026 | День 3. Unreal Paper2D: спрайт, флипбук, ортокамера, C++ | `eyesore.demo`, `UPROPERTY`/`UFUNCTION`, Enhanced Input | коммиты `e36d85e`, `6256cf0` | Ок: каркас 2D-игры в UE |
| 17.12.2026 | День 4. UMG, Niagara, звук, Shipping build | HUD, эффекты, hit-stop, упаковка проекта | `3204d21`, `c0f8957`, релиз `v0.3.0` | Ок: билд Linux, релиз на GitHub |
| 18.12.2026 | День 5. LibGDX + Kotlin: CoinQuest | Атлас, Box2D, Scene2D HUD, fat JAR | `d77cd83`, `CoinQuest-1.0.0.jar` | Ок: JAR запускается вне IDE |
| 19.12.2026 | День 6. Roblox Studio, Luau, клиент-сервер, RemoteEvent | Сцена, `ColorServer`/`ColorClient`, `GameConfig` | `2f9fa87`, `ecc1bdd` | Ок: E меняет цвет блока |
| 21.12.2026 | День 7. leaderstats, DataStore, HUD, публикация | Монеты/счёт/таймер, сохранение, магазин рывка, публикация | `bf43f95`, `857a7b8` | Ок: место опубликовано |
| 22.12.2026 | День 8. Лабы: питч/баланс (Roblox), векторы (Godot), State/Pool/Observer (Unreal), замер (LibGDX) | 8.2 Godot: конус обзора циклопа, плавная камера, замеры диагонали и FPS | `timmy.demo/Scripts/EnemyStanding.cs`, `Scripts/TimmyPlayer.cs`, `Tests/MovementProbe.cs` | Ок (8.2): диагональ = ось 160 px/s; конус 90°/90 px; камера 0.10 px после 1 с при 30 и 144 FPS. Остальные лабы — TODO |
| 23.12.2026 | День 8. Лабы: питч/баланс, векторы, State/Pool/Observer, замер | 8.3 Unreal: State (`Idle/Chase/Attack/Dead`) + Object Pool (32 снаряда) + Observer (HUD ← GameState) | `eyesore.demo/Source/eyesore/Core/MetroDemo.h`, `MetroDemo.cpp` | Ок (8.3): лог `state -> 0..3`, `shooter fires (pool 1/32)`, HUD подписан/отписан. 8.1/8.2/8.4 — TODO |
| 23.12.2026 | День 8. Лабы: питч/баланс, векторы, State/Pool/Observer, замер | 8.1 Roblox: питч, core loop, таблица 9 параметров баланса, план прогонов ±20 % | `roblox.demo/README.md`, `CHANGELOG.md` | Ок (8.1): числа из `GameConfig`; ощущения прогонов — `TODO` (Roblox Studio на этой машине не запускается) |
| 23.12.2026 | День 9. Лабы: сеть Roblox/Godot/Unreal, Git LFS, релизы | 9.1 Roblox: проверка типа/диапазона индекса цвета (`ColorCycle.set`), кулдаун по игроку, владение (`GetPlayerFromCharacter`), отказ подделке | `roblox.demo/src/ReplicatedStorage/ColorCycle.luau`, `src/ServerScriptService/ColorServer.server.luau`, `DashServer.server.luau`, `docs/TESTING.md` | Ок (9.1): `ChangeColor:FireServer(999)` → `rejected colour index 999` + `Notify`. F7-прогон — в Studio |
| 23.12.2026 | День 9. Лабы: сеть Roblox/Godot/Unreal, Git LFS, релизы | 9.2 Godot: `NetworkManager` (host/join, спавн), `Player.tscn` + `MultiplayerSynchronizer`, RPC с проверкой sender, отключение пира | `timmy.demo/Scripts/NetworkManager.cs`, `Scripts/NetworkLevel.cs`, `Scenes/Player.tscn`, `Tests/NetworkProbe.cs` | Ок (9.2): два процесса видят друг друга, позиция синхронизируется в обе стороны, RPC доходит до сервера |
| 23.12.2026 | День 9. Лабы: сеть Roblox/Godot/Unreal, Git LFS, релизы | 9.3 Unreal: `AEyesoreGameState` (`ReplicatedUsing`+`DOREPLIFETIME`), `AEyesoreHeroAvatar` (`bReplicates`, `SetReplicateMovement`), `ServerHeroAction` (`Server, Reliable`, `HasAuthority`) | `eyesore.demo/Source/eyesore/Core/EyesoreNetwork.h`, `EyesoreNetwork.cpp`, `MetroDemo.cpp` | Ок (9.3): listen-сервер + 2 клиента — на клиентах `OnRep_HeroPosition`/`OnRep_HeroHealth`, на сервере `ServerHeroAction from client pos …`. Ограничение: только listen-сервер. 9.1/9.4 — TODO |
| 24.12.2026 | День 10. Билды Win/Linux/Web, презентации, ответы | TODO | TODO | TODO |
| 25.12.2026 | Дифференцированный зачёт | Дневник, презентации, защита | TODO | TODO |
