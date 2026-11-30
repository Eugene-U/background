# background

Форк [hyprglaze](https://github.com/slastra/hyprglaze) — Wayland shader wallpaper daemon для Hyprland. Рендерит GLSL-эффекты на фоне рабочего стола через `wlr-layer-shell`, с учётом окон, курсора и аудио.

## Что оставлено

В этой версии оставлены 4 эффекта:

| Effect | Описание |
|--------|----------|
| `starfield` | Полёт через 3D-звёздное поле с реакцией на курсор и музыку |
| `voltaic` | Электрические дуги между окнами, с аудио-реакцией |
| `cellbloom` | Живая колония клеток под "микроскопом", реагирует на окна, курсор и музыку |
| `memphis` | Плоские Memphis-формы с наложениями, движением и аудио-реакцией |

По умолчанию: `effect = "starfield"`, `theme = "Rosé Pine"`.

## Требования

- Hyprland **>= 0.55** с Lua-конфигом (`hyprland.lua`)
- Zig **>= 0.17**
- Системные зависимости: `wayland`, `mesa`/`libglvnd` (EGL/GLESv2), `libpulse`, `stb`, `wayland-scanner`

Arch Linux:

```bash
sudo pacman -S zig wayland mesa libglvnd stb libpulse
```

## Сборка и запуск

```bash
zig build
zig build run -- --effect starfield --theme "Rosé Pine"
```

Полезные команды:

```bash
zig build run -- --list-effects
zig build run -- --list-themes
zig build run -- --output DP-1
zig build test
```

Установка в систему (бинарник попадёт в `/usr/bin/hyprglaze`, удобно для автозапуска):

```bash
sudo zig build --release=safe --prefix /usr
```

## Конфигурация

Конфиг по умолчанию: `~/.config/hypr/hyprglaze.toml` (перезагружается на лету).

```toml
effect = "starfield"
theme = "Rosé Pine"

# output = "DP-1"
# output_wait = 60

[transition]
duration = 0.25
# fade_in = 1.0

[starfield]
stars = 2500
jumps = true
# sink = "..."

[voltaic]
arc_rate = 1.0
# music = true
# sink = "..."

[cellbloom]
size = 1.0
speed = 1.0
color = 5
lens = 1.0
light = "focus" # focus | cursor | fixed
# music = true
# sink = "..."

[memphis]
size = 1.0
speed = 1.0
ink = 5
paper = -1
tint = 0.24
# music = true
# sink = "..."
```

Аудио-реактивные эффекты берут звук через PipeWire/PulseAudio. Если нужно выбрать другой sink, посмотри `pactl list short sinks` и задай `sink = "..."` в секции эффекта.

## Запуск с Hyprland

Пример для `hyprland.lua`:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("hyprglaze --output DP-1 &")
end)
```

Без `--output` демон запустится на мониторе, который был в фокусе на момент старта.

## Лицензия

MIT. Оригинальный copyright: © 2026 Shaun Lastra ([hyprglaze](https://github.com/slastra/hyprglaze)).  
См. [LICENSE](LICENSE).
