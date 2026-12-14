# 🍑 Pink Peach Studio

**RU** · [EN](#english)

Простая оболочка над [ComfyUI](https://github.com/comfyanonymous/ComfyUI) для генерации картинок на **Krea 2**. Снаружи — промпт, пара главных ручек и большая картинка. Внутри — все настройки нод, если они нужны.

Приложение само запускает ComfyUI, открывает студию в своём окне и закрывает ComfyUI, когда закрываешь окно. Графа нод не видно.

## Что умеет
- **Три слоя:** промпт и ▶ → «Основные» (модель, размер, сид, вариации, LoRA и любые ручки, которые ты вынесешь сам) → «Все настройки» (каждая ручка каждой ноды).
- **LoRA** с графиком слоёв у каждой: композиция, лицо, детали — отдельно.
- **Веер:** один параметр в нескольких значениях, лист картинок с подписями.
- **Caption:** Qwen пишет промпт по картинке или разворачивает идею.
- **Сценарист:** короткие строки про персонажа (или двоих), свет и камеру — Qwen пишет из них большой промпт сцены, пустое придумывает сам.
- **Стили:** каталог мудбордов, приклеиваются к промпту.
- Лента картинок, полноэкранный просмотр со слайдшоу, сравнение до/после постобработки.
- Сцены (снимки настроек в файлах), 41 тема, звук окончания, свои горячие клавиши.
- Русский и английский интерфейс.
- Проверка моделей: студия сама скажет, какого файла не хватает, куда его положить и где скачать.

## Что нужно
- **Windows** и видеокарта **NVIDIA**.
- **ComfyUI** — портативная сборка для Windows: [релизы ComfyUI](https://github.com/comfyanonymous/ComfyUI/releases). Распакуй и один раз запусти её `run_nvidia_gpu.bat`, чтобы она докачала своё.
- **Модели:**

| Файл | Куда | Где взять |
|---|---|---|
| BSS DesireX Krea2 (`BSS_DesireX3_Amateur_INT8_ConvRot.safetensors`) | `ComfyUI\models\diffusion_models` | [Civitai](https://civitai.red/models/2945475/bss-desirex-krea2?modelVersionId=3429083) |
| `qwen3vl_4b_heretic_fp8.safetensors` (5,2 ГБ) | `ComfyUI\models\text_encoders` | [Hugging Face](https://huggingface.co/tuanlai001/Qwen3VL-4B-Instruct-Heretic/blob/f198b9c662802caca08994f90b083f89d5f95fd0/qwen3vl_4b_heretic_fp8.safetensors) |
| `sharp_vae_bf16.safetensors` (254 МБ) | `ComfyUI\models\vae` | [Hugging Face](https://huggingface.co/Merserk/Qwen-Image-VAE-Sharp/tree/main) |

Подойдёт и другая модель Krea 2 — выбери её в «Основных».

## Как запустить
1. Скачай zip со страницы [Releases](../../releases) и распакуй куда угодно (не в Program Files). Папка `nodes` должна лежать рядом с exe.
2. Запусти `Pink Peach Studio.exe`. Он найдёт ComfyUI сам или спросит папку.
3. Windows может показать «Windows защитила ваш компьютер»: у exe нет платной цифровой подписи. Нажми **Подробнее → Выполнить в любом случае**.

Гайд по студии — в окне «Заметка» внутри неё. **F11** — весь экран.

Картинки сохраняются в **`ComfyUI\output`** (кнопка 📁 на картинке открывает эту папку). Поменять папку: «Все настройки» → Compare & Save → `custom_path`.

> ⚠ Кнопку 🎵 «Музыка и голос» не включай: она для нодпаков Qwen3-TTS и YuE2, без них не работает.

Если ComfyUI не запустился, причина будет в логе на экране запуска (кнопка «Скопировать»).

---

## English

A simple shell over [ComfyUI](https://github.com/comfyanonymous/ComfyUI) for image generation with **Krea 2**. On the surface — a prompt, a few key knobs and a big image. Underneath — every node setting, when you need it.

The app starts ComfyUI by itself, opens the studio in its own window and closes ComfyUI when you close the window. No node graph in sight.

## Features
- **Three layers:** prompt and ▶ → “Basics” (model, size, seed, variations, LoRAs and any knobs you pin yourself) → “All settings” (every knob of every node).
- **LoRAs** with a per-LoRA layer curve: composition, face, details — separately.
- **Fan:** one parameter at several values, a labeled sheet of images.
- **Caption:** Qwen writes a prompt from an image or expands an idea.
- **Writer:** short lines about a character (or two), light and camera — Qwen turns them into a long scene prompt and invents whatever you left empty.
- **Styles:** a moodboard catalog glued to the prompt.
- Image strip, full-screen viewer with slideshow, before/after post-processing compare.
- Scenes (settings snapshots in files), 41 themes, a done sound, custom hotkeys.
- Russian and English interface.
- Model check: the studio tells you which file is missing, where to put it and where to get it.

## Requirements
- **Windows** and an **NVIDIA** GPU.
- **ComfyUI** — the Windows portable build: [ComfyUI releases](https://github.com/comfyanonymous/ComfyUI/releases). Unpack it and run its `run_nvidia_gpu.bat` once so it finishes setting itself up.
- **Models:** see the table above (Krea 2 model → `diffusion_models`, Qwen3-VL encoder → `text_encoders`, Sharp VAE → `vae`). Another Krea 2 model works too — pick it in “Basics”.

## Getting started
1. Download the zip from [Releases](../../releases) and unpack it anywhere (not into Program Files). Keep the `nodes` folder next to the exe.
2. Run `Pink Peach Studio.exe`. It finds ComfyUI by itself or asks for the folder.
3. Windows may say “Windows protected your PC”: the exe has no paid code signature. Click **More info → Run anyway**.

The studio guide is in its “Note” window. **F11** — full screen.

Images are saved to **`ComfyUI\output`** (the 📁 button on an image opens it). To change the folder: “All settings” → Compare & Save → `custom_path`.

> ⚠ Don't turn on the 🎵 “Music and voice” button: it's for the Qwen3-TTS and YuE2 node packs and doesn't work without them.

If ComfyUI doesn't start, the reason is in the log on the start screen (the “Copy” button).
