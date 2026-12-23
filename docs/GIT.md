# Git: LFS, .gitignore, ветки, конфликт, релиз (день 9, лабы 3–4)

Что настроено в репозиториях практики и чем это проверено.

## 1. Git LFS

### Зачем

Git хранит каждую версию бинарного файла, поэтому частые правки ассетов раздувают
`.git`. Git LFS кладёт в репозиторий маленький pointer-файл с хешем, а сам контент —
на LFS-сервер. GitHub ограничивает файл в обычном репозитории: push с файлом >100 МБ
отклоняется.

### Что отслеживается

| Репозиторий | Паттерны (`git lfs track`) |
| --- | --- |
| `timmy.demo` | `*.png` `*.wav` `*.ogg` `*.ttf` `*.otf` |
| `eyesore.demo` | `*.uasset` `*.umap` `*.png` `*.otf` `*.ttf` `*.wav` `*.ogg` |
| `neo.demo` | `*.png` `*.ttf` `*.otf` `*.jar` `*.wav` `*.ogg` |
| `roblox.demo` | `*.png` `*.rbxl` `*.rbxmx` `*.wav` `*.ogg` |

`.gitattributes` создаётся командой `git lfs track` и коммитится вместе с проектом:

```
$ git lfs track "*.png"
Tracking "*.png"
$ cat .gitattributes
*.png filter=lfs diff=lfs merge=lfs -text
```

### Проверка на чистом клоне

Демо на реальном PNG (`neo.demo/lwjgl3/icons/logo.png`, 9545 байт):

```
$ git lfs ls-files
9ac6265a86 * assets/sprite.png

$ git cat-file -p :assets/sprite.png
version https://git-lfs.github.com/spec/v1
oid sha256:9ac6265a867fbabf4c4c45dcef20c9f2f4ecf91df358cc87fef32ba3bce0edc5
size 9545

$ git clone /tmp/lfs-demo /tmp/lfs-clone
$ stat -c%s /tmp/lfs-clone/assets/sprite.png
129                       # pointer, а не картинка

$ cd /tmp/lfs-clone && git lfs install --local && git lfs pull
$ stat -c%s assets/sprite.png
9545
$ cmp assets/sprite.png .../logo.png && echo IDENTICAL
IDENTICAL
```

Вывод: без `git lfs install`/`git lfs pull` в клоне лежит pointer-файл (129 байт) —
проект «сломан»; после `pull` приходят настоящие байты.

### Важно: track только для новых файлов

`git lfs track` действует на файлы, добавляемые **после** него. Все ассеты в наших
репо уже лежат в истории обычными блобами, поэтому `git lfs ls-files` в них пуст.

Перевести существующую историю:

```
git lfs migrate import --include="*.png,*.uasset,*.umap" --everything
git push --force-with-lease
```

`migrate` переписывает коммиты и меняет хеши — только своя ветка, только после бэкапа.

## 2. .gitignore

| Репозиторий | Правила |
| --- | --- |
| `timmy.demo` | `.godot/`, `android/`, `Build/`, `*.zip`, `.idea/`, `.vscode/`, `*.log`, `*.tmp` |
| `eyesore.demo` | `Binaries/`, `DerivedDataCache/`, `Intermediate/`, `Saved/`, `Build/`, `Plugins/**/{Binaries,Intermediate}/`, `.vs/`, `.idea/`, `.vscode/`, `*.log`, `*.tmp` |
| `neo.demo` | `.gradle/`, `*/build/`, `local.properties`, `.idea/`, `.vscode/`, `*.log`, `*.tmp`, `*.class`, `hs_err_pid*` |
| `roblox.demo` | `*.rbxl.lock`, `.rojo/`, `.idea/`, `.vscode/`, `*.log`, `*.tmp` |
| хаб | `.idea/`, `.vscode/`, `*.log`, `*.tmp`, `.obsidian/workspace*.json` |

Проверка `git check-ignore -v` (файл → правило):

```
$ git -C timmy.demo check-ignore -v .godot/x Build/y.zip .idea/a run.log
.gitignore:2:.godot/    .godot/x
.gitignore:6:Build/     Build/y.zip
.gitignore:10:.idea/    .idea/a
.gitignore:12:*.log     run.log
```

## 3. Ветка, merge и конфликт

Демо (`feature/network` против `main`):

```
$ git checkout -b feature/network && ... && git commit -m "feat: network note"
$ git checkout master && ... && git commit -m "docs: main note"
$ git merge feature/network
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
```

В файле появляются маркеры `<<<<<<< / ======= / >>>>>>>`; разрешаем, затем
`git add` + `git commit`. Итог:

```
$ git log --oneline --graph --decorate --all
*   021e782 (HEAD -> master) merge: resolve README conflict
|\
| * fdbad54 (feature/network) feat: network note
* | 631cb95 docs: main note
|/
* 7525d94 add sprite
* 55b2787 init
```

## 4. README и релиз

README каждого проекта содержит: питч, запуск, управление, что реализовано, версии
движка/Java и предупреждение про Git LFS. Релизы:

| Репозиторий | Тег | Артефакт |
| --- | --- | --- |
| `timmy.demo` | `v0.4.0` | `Timmy-v0.4.0-{windows,linux}-x86_64.zip` |
| `eyesore.demo` | `v0.4.0` | `eyesore-Linux-Shipping-0.4.0.zip` |
| `neo.demo` | `v1.1.0` | `CoinQuest-1.1.0.jar` |
| `roblox.demo` | `v0.2.0` | `build/RobloxQuest.rbxl` |

## 5. Чек-лист сайта

- [x] `.gitattributes` закоммичен, `git lfs ls-files` показывает ассеты (демо-репо).
- [x] Чистый клон скачивает реальные файлы, а не pointer (проверено `cmp`).
- [x] `build/`, `Saved/`, `.godot/`, `.idea/`, `*.log` исключены, `check-ignore -v`
      подтверждает правила.
- [x] README: питч, запуск, управление, реализованное, предупреждение про LFS.
- [x] Тег + Release с архивом билда.
