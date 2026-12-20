# WidgetCraft • Christmas 🎄

Конструктор новогодних виджетов для iPhone на **SwiftUI + WidgetKit (iOS 17+)**.
Без платных SDK, подписок и ключей доступа.

## Что умеет приложение

- Выбор размера: **Small (2x2)**, **Medium (2x4)**, **Large (4x4)**
- Категории: **Clock & Time**, **Countdown**, **Calendar**, **Winter Activity**, **Photos**
- Живой предпросмотр, темы **Snowy Cozy** (тёмно-синяя/золотая), **Vintage Christmas** (красно-зелёная), **Neon Holiday**
- Стикеры, шрифты, акцентные цвета
- Кнопка **Add to Home Screen** + пошаговая инструкция

## Виджеты (WidgetKit)

| Виджет | Описание |
|---|---|
| Отсчёт до 2027 | Дни / часы / минуты до Нового года + текущее время |
| Новогодние часы | Циферблат с римскими цифрами и стрелками |
| **Пустой циферблат** | Шаблон без готового времени: поле `--:--` и заголовок настраиваются в приложении |
| Адвент-календарь | 24 окошка, сегодняшнее подсвечено |
| Зима и погода | Зимняя карточка с идеей на день. Температура вводится вручную (погодные API требуют ключей — мы их не используем) |
| Чек-лист подарков | Интерактивный: подарки отмечаются прямо на главном экране |
| Плейлист | Название и треки задаёте сами; нажатие открывает приложение «Музыка» |
| Рамка для фото | Ваше фото в праздничной рамке |

## Структура репозитория

```
.
├── project.yml                    # описание проекта для XcodeGen
├── Shared/                        # код, общий для приложения и виджетов
│   ├── Models.swift               #   размеры, категории, темы, шрифты, конфиг
│   ├── ConfigStore.swift          #   хранилище настроек (App Group)
│   ├── Decor.swift                #   фон, гирлянда, циферблат
│   ├── WidgetViews.swift          #   содержимое всех виджетов
│   └── ToggleGiftIntent.swift     #   кнопка чек-листа (AppIntents)
├── WidgetCraft/                   # приложение
│   ├── WidgetCraftApp.swift, ContentView.swift, UI.swift, Sheets.swift
│   ├── Assets.xcassets/           #   иконка (AppIcon) и AccentColor
│   ├── Info.plist, WidgetCraft.entitlements
├── WidgetCraftWidgets/            # расширение WidgetKit
│   ├── WidgetCraftWidgets.swift, Info.plist, *.entitlements
├── scripts/
│   ├── make_icon.py               # генератор иконки (Pillow)
│   └── validate_repo.py           # проверка структуры репозитория
└── .github/workflows/build.yml    # CI: проверка + сборка IPA
```

Файл `.xcodeproj` **не хранится в репозитории** — он создаётся из `project.yml` утилитой [XcodeGen](https://github.com/yonaskolb/XcodeGen).

## Как залить на GitHub и получить IPA

1. Создайте на GitHub новый репозиторий (можно приватный).
2. Распакуйте ZIP и загрузите **содержимое папки** в репозиторий
   (на странице репозитория: *Add file → Upload files* — перетащите все файлы и папки, включая скрытую `.github`;
   если скрытые папки не перетаскиваются, используйте `git`:
   `git init && git add . && git commit -m "init" && git branch -M main && git remote add origin <URL> && git push -u origin main`).
3. Откройте вкладку **Actions**. Workflow **Build IPA** запустится сам при push
   (или нажмите *Run workflow*).
4. Когда сборка станет зелёной, откройте запуск и внизу в разделе **Artifacts** скачайте
   **WidgetCraft-unsigned-ipa** → внутри `WidgetCraft.ipa`.
5. Чтобы IPA появился в *Releases*, создайте тег: `git tag v1.0.0 && git push --tags`.

> ⚠️ Собранный IPA **не подписан** — на iPhone в таком виде он не установится.
> Его нужно подписать вашим Apple ID одним из способов ниже.

## Установка на iPhone

### Sideloadly (Windows / macOS)
1. Скачайте `WidgetCraft.ipa` из Artifacts (распакуйте ZIP-артефакт).
2. Подключите iPhone, откройте Sideloadly, перетащите IPA, введите Apple ID, нажмите **Start**.
3. На iPhone: *Настройки → Основные → VPN и управление устройством* → доверьте профиль.
4. Включите *Режим разработчика* (Настройки → Конфиденциальность и безопасность), если iOS просит.

### AltStore
Откройте IPA в AltStore (*My Apps → +*) и выберите файл.

### Ограничения бесплатного Apple ID
- Подпись действует **7 дней**, затем нужно переустановить/обновить.
- Приложение + виджет-расширение занимают **2 App ID** из лимита недели (10 на аккаунт).
- **App Group** (общий доступ приложения и виджетов к настройкам) при бесплатной подписи может не работать.
  В этом случае виджеты показывают настройки **по умолчанию**, а изменения из приложения не доходят.
  Платный Apple Developer аккаунт или AltStore (он умеет подменять App Group) решают проблему.
  Проверьте после установки: поменяйте тему в приложении и посмотрите, изменился ли виджет.

## Локальная сборка (нужен Mac с Xcode 15+)

```bash
brew install xcodegen
xcodegen generate
open WidgetCraft.xcodeproj
```

В Xcode выберите свою *Team* в Signing & Capabilities для обоих таргетов
(и замените Bundle ID / App Group `group.com.widgetcraft.christmas` на свои), затем Run.

## Иконка

`WidgetCraft/Assets.xcassets/AppIcon.appiconset/icon-1024.png` — стеклянный шар-часы с ёлкой и пряником.
Перегенерировать: `pip install pillow && python3 scripts/make_icon.py WidgetCraft/Assets.xcassets/AppIcon.appiconset/icon-1024.png`

## Если сборка в Actions упала

Откройте шаг **Сборка (Release, без подписи)** или скачайте артефакт `build-log`. Исходники были написаны
без компиляции в Xcode, поэтому возможны мелкие ошибки — пришлите текст ошибки, и её легко исправить.

## Лицензия

Используйте и меняйте как угодно в личных целях.
