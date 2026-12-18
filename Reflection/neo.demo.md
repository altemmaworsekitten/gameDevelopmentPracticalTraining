# Рефлексия · neo.demo (LibGDX 1.14 + Kotlin, день 5)

## Что сделал

- Сгенерировал проект в gdx-liftoff (`core` + `lwjgl3`, Kotlin), подключил
  Box2D и gdx-freetype.
- Реализовал `CoinQuest`: бег, прыжок, пять монет, патрульный враг, HUD
  (здоровье + монеты), пауза, экраны победы и поражения.
- Физика на Box2D с фиксированным шагом 1/60 и аккумулятором; монеты —
  сенсоры, а удаление тел откладывается до шага мира.
- Собрал атлас спрайтов через TexturePacker, загрузку через `AssetManager`,
  HUD на Scene2D (`Stage`, `Table`, `ProgressBar`, `Label`), шрифт с
  кириллицей через FreeType.
- Собрал runnable JAR и Construo-пакеты с мини-JVM.

## Что узнал

- Разделение `core` / `lwjgl3` / `Gdx.*`; жизненный цикл
  `create` / `render` / `dispose`.
- Kotlin: `data class`, `sealed interface` с исчерпывающим `when`,
  null-safety на границе с Java-API.
- Box2D: метры и PPM, тела, фикстуры и сенсоры, `ContactListener` и правило
  «не удалять тело внутри контакта».
- Atlas + `AssetManager`, Scene2D и `Skin`, `InputMultiplexer`.

## Сложности

- Прыжок срабатывал от касания бока платформы: определил опору по точке
  контакта (ниже центра игрока), а не по факту касания.
- Удаление монеты внутри `beginContact` давало «World is locked» —
  перенёс `destroyBody` в очередь после шага физики.
- В `default.fnt` нет кириллицы — сгенерировал шрифт из TTF через
  gdx-freetype.
- На Wayland LWJGL не создавал окно — принудительно выбрал X11 при наличии
  `DISPLAY`.

## Результат

- `neo.demo` v1.0.0 — запускается `./gradlew lwjgl3:run`, собирается
  `lwjgl3:jar`, есть Construo-пакеты; проверен в окне (рендер, ввод, сбор
  монет, урон, пауза, рестарт).
