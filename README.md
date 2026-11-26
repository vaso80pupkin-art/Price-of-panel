# Калькулятор стоимости бамбуковых панелей

Автономное приложение на русском языке. Рабочая логика, стили и JavaScript находятся в `index.html`; внешние зависимости для калькулятора не требуются.

## Локальный запуск

```bash
npm run build
python3 -m http.server 8080
```

Откройте `http://localhost:8080/`.

## GitHub Pages

Репозиторий: `vaso80pupkin-art/Price-of-panel`

Сайт: https://vaso80pupkin-art.github.io/Price-of-panel/

## Vercel

Проект настроен как статический сайт. При импорте репозитория в Vercel укажите:

- Git repository: `vaso80pupkin-art/Price-of-panel`
- Branch: `main`
- Framework Preset: `Other`
- Build Command: `npm run build`
- Output Directory: `.`
- Install Command: `npm install`

После подключения Vercel будет автоматически деплоить новые коммиты из `main`.

## Структура

- `index.html` — автономное приложение со встроенными стилями, JavaScript и логотипом.
- `package.json` — минимальный скрипт проверки статического проекта.
- `vercel.json` — настройки статического деплоя Vercel.
- `assets/panels/` — 54 изображения панелей; имя каждого файла соответствует артикулу.
- `assets/proposal/` — 4 бланка коммерческого предложения `Blanki_1.png`–`Blanki_4.png`.
- `assets/README.md` — краткое описание каталогов ресурсов.
