# @coralclub/c3 — Браузерная standalone-сборка (HTML / CDN)

Автономная сборка дизайн-системы **Coral Club C3** для прямого подключения в HTML-страницу без сборщиков (Vite / Webpack).

## Состав директории (CDN: `https://dxtmisha.github.io/c3/`)

- [`c3.css`](./c3.css) (`https://dxtmisha.github.io/c3/c3.css`) — все стили дизайн-системы (дизайн-токены, светлая/тёмная темы, палитры, типографика, сетка и стили всех 94 компонентов).
- [`c3.js`](./c3.js) (`https://dxtmisha.github.io/c3/c3.js`) — единый браузерный JS-бандл (Vue 3 с компилятором шаблонов, все 94 компонента `C3*`, зависимости `@dxtmisha/*` и все 179 SVG-иконок).
- [`web-types.json`](./web-types.json) (`https://dxtmisha.github.io/c3/web-types.json`) — полный машиночитаемый справочник всех компонентов (имена тегов, пропсы, допустимые значения enum, значения по умолчанию, слоты и события) для AI-ассистентов и IDE.

> **Для AI-ассистента:** перед использованием любого компонента `C3*` обязательно сверьте точные имена пропсов, допустимые значения, слоты и события в файле [`web-types.json`](https://dxtmisha.github.io/c3/web-types.json) (локально: [`./web-types.json`](./web-types.json)), а правила по цветам, типографике, размерам, адаптивности и иконкам — в разделах ниже.

---

## Подключение в HTML

Подключите стили в `<head>` и скрипт перед закрывающим `</body>`:

```html
<!doctype html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <link rel="stylesheet" href="https://dxtmisha.github.io/c3/c3.css" />
</head>
<body>
  <!-- Контент страницы -->
  <script src="https://dxtmisha.github.io/c3/c3.js"></script>
</body>
</html>
```

> **Примечание (чистый CSS):** в браузерной сборке SCSS-миксины (`@include ui.*`) недоступны, используйте CSS-переменные и классы из `c3.css` (`.c3-font--*`, `.c3-palette--*`, `.c3-dark`).
> **Важно про цвета:** цветовые токены в `c3.css` хранят RGB-триплет (`57, 68, 76`), поэтому в чистом CSS оборачивайте их в `rgb(var(--c3-st-...))` или `rgba(var(--c3-st-...), var(--c3-st-...-opacity, 1))`. Отступы и скругления (`--c3-st-global-distance-space-*`, `--c3-st-selectable-borderRadius-size-*`) используются напрямую через `var(...)`.

---

## Способы использования компонентов

### Вариант 1 — Нативные Web Components (без написания JS)

Все 94 компонента автоматически регистрируются как Custom Elements с тегами `<c3-*>` в light DOM (`shadowRoot: false`), поэтому глобальные стили, CSS-переменные, темы и порталы работают напрямую:

```html
<link rel="stylesheet" href="https://dxtmisha.github.io/c3/c3.css" />
<script src="https://dxtmisha.github.io/c3/c3.js"></script>

<c3-button label="Сохранить" primary icon="check-md"></c3-button>
<c3-badge label="Новинка" palette="positive"></c3-badge>
<c3-alert title="Готово" description="Изменения сохранены" palette="positive"></c3-alert>
```

Особенности режима Web Components:
- Булевые пропсы передаются как HTML-атрибуты без значения (`primary`, `disabled`, `outlined`, `loading`).
- Составные имена пропсов в HTML пишутся в `kebab-case` (`icon-trailing="chevron-right"`, `rounded-full`).
- Сложные объекты/массивы (`list`, `options` и т.п.) задаются через JS-свойства DOM-элемента (`el.list = [...]`), а события компонента приходят как нативные `CustomEvent`.
- Если нужно зарегистрировать Web Components синхронно до завершения `DOMContentLoaded`, вызовите `C3.registerElements()` (или `C3.registerElements(['c3-button', 'c3-badge'])`).
- Чтобы отключить авто-регистрацию Web Components, добавьте атрибут `data-no-elements` на тег `<script src="https://dxtmisha.github.io/c3/c3.js" data-no-elements></script>`.

### Вариант 2 — Vue-приложение через `C3.createApp` / `C3.mount`

Рекомендуемый способ для интерактивных форм, `v-model`, сложной передачи объектов/массивов, слотов и обработки событий. Все 94 компонента уже зарегистрированы глобально:

```html
<link rel="stylesheet" href="https://dxtmisha.github.io/c3/c3.css" />

<div id="app">
  <c3-input v-model="name" label="Имя"></c3-input>
  <c3-button label="Отправить" primary :disabled="!name" @click="submit"></c3-button>
</div>

<script src="https://dxtmisha.github.io/c3/c3.js"></script>
<script>
  C3.createApp({
    data() {
      return {
        name: ''
      }
    },
    methods: {
      submit() {
        alert('Привет, ' + this.name)
      }
    }
  }).mount('#app')
</script>
```

Оба режима можно использовать одновременно на одной странице: Vue-приложение внутри `#app` монтируется до апгрейда Web Components и не конфликтует с тегами `<c3-*>` вне `#app`.

### Глобальный API `window.C3`

| Свойство / метод | Описание |
| --- | --- |
| `C3.createApp(rootComponent?, rootProps?)` | Создаёт Vue 3 приложение со всеми 94 зарегистрированными компонентами `C3*`. |
| `C3.mount(selectorOrEl, rootComponent?, rootProps?)` | Создаёт и сразу монтирует Vue 3 приложение на элемент/селектор. |
| `C3.registerComponents(app)` | Регистрирует все 94 компонента `C3*` на существующем экземпляре Vue `app`. |
| `C3.registerElements(tags?)` | Регистрирует все (или указанные) компоненты как Web Components `<c3-*>` (`shadowRoot: false`). |
| `C3.components` | Словарь всех 94 Vue-компонентов (`{ C3Button, C3Input, ... }`). |
| `C3.Vue` | Полный API Vue 3 (`ref`, `reactive`, `computed`, `watch`, `onMounted` и др.). |
| `C3.makeIcons()` | Регистрирует все 179 иконок C3 (вызывается автоматически при загрузке `c3.js`). |

---

## Справочник компонентов (`web-types.json`)

Полный список компонентов, их пропсов, типов, допустимых значений, слотов и событий доступен по адресу [`https://dxtmisha.github.io/c3/web-types.json`](https://dxtmisha.github.io/c3/web-types.json) (локально: [`./web-types.json`](./web-types.json)).

---

## Правила и справочники дизайн-системы (`ai-resources`)

Ниже собрано полное содержимое всех файлов из `ai-resources/`:
- `ai-resources/c3.md`
- `ai-resources/colors.md`
- `ai-resources/typography.md`
- `ai-resources/sizes.md`
- `ai-resources/responsive.md`
- `ai-resources/icons.md`
- `ai-resources/styling-tokens.md`

---

<!-- Source: ai-resources/c3.md -->

## Архитектура и Правила работы с @coralclub/c3

Цель: 100% соответствие стандартам `ds-c3`. Без хардкода, неверных префиксов и кастомных стилей.

### 1. Базовые правила Vue-компонентов
Все 48 компонентов (`C3*`, `cc-*`) зарегистрированы глобально. **Импорт в `<script setup>` запрещен.**
```html
<!-- ✅ --> <C3Button primary>Нажми</C3Button>
<!-- ❌ --> import { C3Button } from '@coralclub/c3/C3Button'
```

### 2. Верстка и оптимизация DOM
- **Обязательное соблюдение всех стилей из материалов (Zero Style Loss)**: При верстке по файлам материалов дизайна (JSON со стилями `layout-*__style.json`, нодам Figma, инспекции стилей) **ОБЯЗАТЕЛЬНО соблюдать ВСЕ стили до единого** — размеры (`width`, `height`), отступы (`padding`, `margin`), `gap`, скругления (`border-radius`), границы (`border`), параметры шрифта, прозрачность (`opacity`), цвета и палитры. Категорически запрещено забывать, опускать или упрощать любые стили из макета.
- **Минимизация DOM/CSS**: использовать семантичную, чистую структуру элементов без избыточной вложенности и мусорных оберток.
- **Без лишних оберток**: избегать фиктивных `<div>`, задействовать flex/grid, `gap`, встроенные слоты и пропсы C3.
- **Корректная трансляция Figma**: не переносить абсолютное позиционирование там, где нужен flex/grid; все стили переводить в системные токены (`--c3-st-*`, `--c3-palette-*`) и SCSS-миксины `ui.*`.

### 3. Типографика (`c3-font`)
Кастомные `font-size`, `line-height`, `font-weight`, `letter-spacing` запрещены.

**Способ 1: Статичная (HTML-классы `.c3-font--<категория>--<размер>`)**:
- `label` (w500): `xxs, xs, sm, md, lg`
- `body` (w400): `xs, sm, md, lg`
- `heading` (w600): `xxs, xs, sm, md, lg, xl`
- `display` (w600): `xxs, xs, sm, xl`
- `strikethrough` (w500): `xxs, xs, sm, md, lg`
- **Модификаторы языков** (`.c3-font--fontFamily--<язык>`): `global, base, geo, isr, tha, kor, arm`.

**Способ 2: Адаптивная (SCSS-миксины)**:
```scss
@use '@coralclub/c3/ui-properties' as ui;
.my-title {
  @include ui.initByLink('?font.heading.xxs');
  @include ui.mediaMinWidth('lg') { @include ui.initByLink('?font.heading.md'); }
}
```

### 4. Layout и Отступы (`c3-layout`)
Доступны с классом `.c3-layout` или `.c3-main`:
`--c3-layout-[paddingX, paddingY, marginX, marginY, gapX, gapY, bleed, window-paddingX, window-paddingY, width, opacity-disabled]`.

### 5. Адаптивность (Media / Container Queries)
Ручные `@media` и `@container` запрещены.
- **SCSS-миксины** (`@use '@coralclub/c3/ui-properties' as ui;`):
  - Экран: `ui.mediaMinWidth('md')`, `mediaMaxWidth`, `mediaMinMaxWidth`
  - Контейнер: `ui.containerMinWidth('md')`, `containerMaxWidth`, `containerMinMaxWidth`
  - *Брейкпоинты*: `sm` (640), `md` (768), `lg` (1024), `xl` (1280), `2xl` (1536), `3xl` (1920).
- **Адаптивные пропсы**: `adaptive="iconMd|fullSm|containerLg"`.

### 6. Утилитарные классы
`.c3-main` (корневой), `.c3-system` (сброс), `.c3-dark`, `.c3-layout`, `.c3-font--*`, `.c3-palette--*`, `.c3-outline` (outline фокуса).

### 7. Appearances (Варианты отображения)
Передавать строго **один** вариант:
- **Button/Chip**: `primary, secondary, outlined, ghost, link` (Button), `solid` (Chip).
- **Field**: `basic, boxed, tonal, filled, outlined, classic`.

### 8. Композиция компонентов
- `C3Input` → `C3Mask`, `C3Field` (`C3Icon, C3FieldLabel, C3FieldMessage, C3FieldCounter, C3Progress`)
- `C3Select` → `C3Menu`, `C3Field`, `C3SelectValue`
- `C3Tabs` → `C3TabsNavigation`, `C3MotionAxis`
- `C3Button` → `C3Icon`, `C3Progress`
- `C3Window` → `C3Scrollbar`, `C3Button`, `C3Image`

Дефолты: `C3Button` (`size: 'md'`, `primary: true`); `C3Window` close (`secondary, roundedFull, size: 'xs', palette: 'neutral'`).

### 9. Иконки и Изображения (Фон)
- **Иконки**: `icon="home"`, `<C3Icon icon="check-circle" size="lg" />`.
  - *Размеры `C3Icon`*: `2xs, xs, sm, md, lg, 2lg, xl, 2xl, 3xl, 4xl, 5xl, 6xl, 7xl`.
  - *Модификаторы*: `turn, circle, box, overlay, dynamic, secondary, inverse, success, error`.
- **Фоновые Изображения**: `background-image: url(...)` запрещен. Оборачивай `<C3Image :value="img" size="contain|cover" />` в контейнер с имеющимися/относительными размерами.

### 10. Примеры
```html
<!-- Форма входа -->
<div class="c3-main"><div class="login-form">
  <div class="c3-font--heading--md">Вход</div>
  <C3Input label="Email" icon="mail" outlined v-model="email" />
  <C3Input label="Пароль" type="password" icon="lock" outlined v-model="password" />
  <C3Actions align="block">
    <C3Button primary size="lg">Войти</C3Button>
    <C3Button ghost>Забыли пароль?</C3Button>
  </C3Actions>
</div></div>

<!-- Карточка товара -->
<C3Cell padding="md" dynamic>
  <template #icon><C3Image :value="product.image" size="cover" /></template>
  <div class="c3-font--heading--xxs">{{ product.name }}</div>
  <div class="c3-font--body--sm" style="color: var(--c3-st-content-foreground-color-neutral-secondary)">{{ product.description }}</div>
  <template #trailing>
    <div class="c3-font--label--lg">{{ product.price }}₽</div>
    <C3Button size="sm" icon="cart-01">В корзину</C3Button>
  </template>
</C3Cell>

<!-- Snackbar, Tabs, Select, Window -->
<C3Snackbar vertical="bottom" horizontal="right" :limit="4">
  <C3SnackbarItem v-for="i in list" :key="i.id" :palette="i.type" :icon="i.icon" :label="i.title">{{ i.msg }}</C3SnackbarItem>
</C3Snackbar>
<C3Tabs v-model="tab"><C3TabItem name="info" icon="info">Инфо</C3TabItem></C3Tabs>
<C3Select v-model="country" label="Страна" outlined :list="countries" />
<C3Window v-model="isOpen" adaptive="modal" width="md" close-button alignment="center">
  <template #header><C3Header tag="h2">Подтверждение</C3Header></template>
  <p class="c3-font--body--md">Удалить?</p>
  <template #footer><C3Actions align="right"><C3Button ghost @click="isOpen=false">Отмена</C3Button><C3Button palette="negative">Удалить</C3Button></C3Actions></template>
</C3Window>
```

### 11. Чек-лист
1. ☐ Компонент из `ai-types.md` (без кастомных тегов).
2. ☐ Сверены `enum` пропсы с `ai-types.md`.
3. ☐ Нет импортов C3-компонентов в `<script setup>` (они глобальные).
4. ☐ Типографика через `.c3-font--*` (без кастомного `font-size`).
5. ☐ Брейкпоинты через `ui.media*` / `ui.container*`.
6. ☐ Переменные `--c3-layout-*` для layout-отступов.
7. ☐ Оптимизирован DOM/CSS (минимальная вложенность, без Figma-мусора).
8. ☐ Соблюдены 100% стилей из материалов/Figma (размеры, padding, gap, radius, цвета, палитры без пропусков).
9. ☐ Соблюдены все правила цветов и токенов из `ai-resources/colors.md`.

---

<!-- Source: ai-resources/colors.md -->

## Справочник Цветов и Дизайн-Токенов @coralclub/c3

Этот документ содержит полное руководство по цветовой системе, семантическим палитрам и CSS-переменным дизайн-системы Coral Club (`@coralclub/c3`).

---

### 1. Главные правила работы с цветом

1. **Строгий запрет на хардкод**: Любые чистые цвета (`#ffffff`, `#000`, `rgb()`, `hsl()`) в компонентах и стилях **категорически запрещены**.
2. **Без fallback в `var()`**:
   - ❌ `var(--c3-st-content-background-color-neutral-primary, #ffffff)`
   - ✅ `var(--c3-st-content-background-color-neutral-primary)`
3. **Раздельные CSS-свойства бордюров**:
   - ❌ `border: 1px solid var(--c3-st-content-border-color-neutral-primary)`
   - ✅ `border: 1px solid; border-color: var(--c3-st-content-border-color-neutral-primary);`
4. **Приоритет токенов**:
   - **1-й приоритет**: Динамические палитры (`palette="positive"`, `.c3-palette--*`).
   - **2-й приоритет**: Семантические токены ST (`--c3-st-*`).
   - **3-й приоритет**: Объектные токены OT (`--c3-ot-*`).
5. **Строгое использование токенов из макета**: Использовать строго конкретные дизайн-токены, указанные в макете (с добавлением обязательного префикса `--c3-`), а не цвет. Категорически запрещено преобразовывать или подменять токены макета на сторонние произвольные значения (см. раздел 2).

---

### 2. Динамические Палитры (`c3-palette`)

Палитры определяют цветовой контекст для компонента или блока. Управляются через проп `palette` (например, `<C3Button palette="positive">`) или через CSS-класс `.c3-palette--<название>`.

#### Семантические палитры (State & Intent)
Используются для отображения статусов, системных уведомлений и намерений:
- `informative` — информационный контекст (синий): подсказки, баннеры информирования
- `positive` — успех / положительное действие (зеленый): кнопки подтверждения, статус "Оплачено"
- `negative` — ошибка / опасность / отмена (красный): ошибки форм, кнопка "Удалить"
- `warning` — предупреждение / внимание (желтый/оранжевый): предупреждения, статус "Ожидает"
- `neutral` — нейтральное состояние (серый): второстепенные элементы, дефолт

#### Декоративные и брендовые палитры (Color Themes)
Используются для оформления акцентов, категорий товаров, рангов и карточек:

- `jade` (нефритовый / основной брендовый акцент Coral Club)
- `carmine` (карминовый / розовато-красный)
- `iris` (ирис / фиолетовый)
- `redfish` (кораллово-красный)
- `goldenrod` (золотарник / золотисто-янтарный)
- `asparagus` (спаржа / зеленый)
- `slate` (сланец / серо-синий)
- `gray` (нейтральный серый)
- `alpha` (полупрозрачные слои)
- `pistachio` (фисташковый)
- `mint` (мятный)
- `teal` (бирюзовый)
- `celestial` (небесно-голубой)
- `indigo` (индиго)
- `orchid` (орхидея)
- `cerise` (светло-вишневый)

#### Правило использования токенов из макета (Без подмены)
- **Использовать ровно тот токен, который заложен в макете**: Если в стилях/макете указан конкретный токен (например, `var(--st-asemantic-background-color-indigo-mute, ...)` или `var(--st-asemantic-foreground-color-indigo-secondary, ...)`), переносим конкретный токен с обязательным префиксом `--c3-`:
  ```scss
  @include ui.paletteBackground(var(--c3-st-asemantic-background-color-indigo-mute));
  @include ui.paletteColor(var(--c3-st-asemantic-foreground-color-indigo-secondary));
  ```
- **Запрещено произвольно преобразовывать или заменять токены** на сторонние значения (например, на `--c3-palette-basic100`, `--c3-palette-basic800` и т.п.).

#### Применение в SCSS через миксины
- **Токены палитр**: `--c3-palette-basic0`...`basic900`, `--sys-palette` (алиас 300).
- **Доступные миксины**:
  - `@include ui.paletteBackground(...)` — фон по палитре или токену
  - `@include ui.paletteColor(...)` — цвет текста/иконки по палитре или токену
  - `@include ui.paletteBorder(...)` — цвет границы по палитре или токену
  - `@include ui.paletteFill(...)` — заливка SVG по палитре или токену
  - `@include ui.paletteStroke(...)` — обводка SVG по палитре или токену
  - `@include ui.backgroundOpacity(0.25)` — управление прозрачностью фона

```scss
@use '@coralclub/c3/ui-properties' as ui;

.my-badge {
  &__icon {
    @include ui.flexCenter;
    @include ui.paletteBackground(var(--c3-st-asemantic-background-color-indigo-mute));
    @include ui.paletteColor(var(--c3-st-asemantic-foreground-color-indigo-secondary));
  }
}
```

---

### 3. Семантические Токены (ST — `--c3-st-`)

Все переменные объявлены в `:root` (`src/styles/Ui/vars.scss`). Обязателен префикс `c3-`.

Токены со стандартизированным смысловым значением. Они автоматически подстраиваются под тёмную тему (`.c3-dark`).

**Категории ST-токенов**:
- `content-foreground-color-*` (текст и иконки)
- `content-background-color-*` (фоны)
- `content-border-color-*` (границы и разделители)
- `action-*` (интерактивные состояния кнопок и инпутов)
- `interaction-*` (состояния наведения и нажатия)
- `asemantic-*` (асемантические цветовые токены)
- `global-distance-space-*` (пространственные отступы)
- `selectable-borderRadius-*` (скругления углов)
- `elevation-*` (тени и уровни подъема)

#### 3.1. Текст и иконки (`content-foreground-color`)
Используются для свойства `color` и заливки иконок:

- `--c3-st-content-foreground-color-neutral-primary` — Основной текст (высший контраст)
- `--c3-st-content-foreground-color-neutral-secondary` — Второстепенный текст / подписи
- `--c3-st-content-foreground-color-neutral-tertiary` — Текст плейсхолдеров и неактивных подсказок
- `--c3-st-content-foreground-color-neutral-quaternary` — Мутированный текст
- `--c3-st-content-foreground-color-neutral-inverse` — Текст на темном фоне (белый в светлой теме)
- `--c3-st-content-foreground-color-neutral-disabled` — Заблокированный текст (disabled)
- `--c3-st-content-foreground-color-primary-primary` — Основной брендовый цвет текста (Jade 700)
- `--c3-st-content-foreground-color-primary-secondary` — Второстепенный брендовый цвет текста (Jade 600)
- `--c3-st-content-foreground-color-positive-primary` — Зеленый текст успеха
- `--c3-st-content-foreground-color-negative-primary` — Красный текст ошибки
- `--c3-st-content-foreground-color-warning-primary` — Оранжевый текст предупреждения
- `--c3-st-content-foreground-color-informative-primary` — Синий информационный текст

#### 3.2. Фоны (`content-background-color`)
Используются для свойства `background-color`:

- `--c3-st-content-background-color-neutral-primary` — Основной фон страницы / карточек (белый в светлой теме)
- `--c3-st-content-background-color-neutral-secondary` — Фон вторичных блоков и полей
- `--c3-st-content-background-color-neutral-tertiary` — Фон плашек, ховеров и выделений
- `--c3-st-content-background-color-neutral-inverse` — Инверсный фон (темный)
- `--c3-st-content-background-color-neutral-disabled` — Фон заблокированных элементов
- `--c3-st-content-background-color-brand-primary` — Брендовый основной фон
- `--c3-st-content-background-color-positive-primary` — Фон сообщения об успехе
- `--c3-st-content-background-color-negative-primary` — Фон ошибки
- `--c3-st-content-background-color-warning-primary` — Фон предупреждения
- `--c3-st-content-background-color-informative-primary` — Фон инфо-блока

#### 3.3. Границы и линии (`content-border-color`)
Используются для свойства `border-color`:

- `--c3-st-content-border-color-neutral-primary` — Основные разделители и рамки
- `--c3-st-content-border-color-neutral-secondary` — Легкие разделители
- `--c3-st-content-border-color-neutral-tertiary` — Вспомогательные границы
- `--c3-st-content-border-color-neutral-focus` — Граница в фокусе ввода
- `--c3-st-content-border-color-neutral-disabled` — Граница заблокированного элемента
- `--c3-st-content-border-color-positive-primary` — Зеленая рамка успеха
- `--c3-st-content-border-color-negative-primary` — Красная рамка ошибки
- `--c3-st-content-border-color-warning-primary` — Оранжевая рамка предупреждения

#### 3.4. Состояния интерактивности (`action-*`)
Автоматические цвета для кнопок, кликабельных ячеек и инпутов по состояниям (`normal`, `hover`, `active`, `select`, `disabled`):

- **Основное брендовое действие (Primary Action)**:
  - `--c3-st-action-background-color-primary-solid-normal` — Заливка кнопки по умолчанию (Jade 700)
  - `--c3-st-action-background-color-primary-solid-hover` — Ховер заливки (Jade 800)
  - `--c3-st-action-background-color-primary-solid-active` — Нажатие заливки (Jade 900)
  - `--c3-st-action-background-color-primary-solid-select` — Выбранное состояние (Jade 700)
  - `--c3-st-action-background-color-primary-subtle-normal` — Мягкий полупрозрачный фон (25% opacity)
  - `--c3-st-action-foreground-color-onprimary-normal` — Текст на основном фоне (белый)
  - `--c3-st-action-foreground-color-primary-normal` — Текст и иконка для outlined/ghost (Jade 700)

- **Нейтральные интерактивные состояния**:
  - `--c3-st-action-background-color-neutral-subtle-normal`
  - `--c3-st-action-background-color-neutral-subtle-hover`
  - `--c3-st-action-background-color-neutral-subtle-active`
  - `--c3-st-action-background-color-neutral-ghost-hover`
  - `--c3-st-action-border-color-neutral-subtle-normal`

---

### 4. Объектные Токены (OT — `--c3-ot-`)

Низкоуровневые токены палитры (Raw scale). Используются преимущественно системными стилями C3 и миксинами.

**Категории OT-токенов**:
- `dimension-*` (размеры)
- `opacity-*` (прозрачность)
- `shade-*` (оттенки)
- `typography-*` (типографика)
- `light/dark-semantic-color-*` (цветовые шкалы для светлой и темной темы)
- `light-intent-*` (интенты)
- `screen-*` (параметры экранов)
- `index-*` (z-index)

Палитра каждого цвета имеет 14 градаций:
`0, 20, 40, 60, 80, 100, 200, 300, 400, 500, 600, 700, 800, 900`.

Формат именования в CSS:
- `--c3-ot-light-semantic-color-<цвет>-<градация>` (для светлой темы)
- `--c3-ot-dark-semantic-color-<цвет>-<градация>` (для тёмной темы)
- `--c3-ot-light-asemantic-color-<цвет>-<градация>` (асемантические шкалы, в т.ч. Jade)
- `--c3-ot-dark-asemantic-color-<цвет>-<градация>` (асемантические шкалы для тёмной темы)

---

### 5. Поддержка Тёмной Темы (`c3-dark`)

Тёмная тема в C3 включается добавлением класса `.c3-dark` к родителю или контейнеру:

```html
<!-- Глобальная темная тема -->
<div class="c3-main c3-dark">
  <C3Button primary>Кнопка в темной теме</C3Button>
</div>

<!-- Локальный темный блок -->
<header class="c3-dark">
  <C3Input label="Поиск" />
</header>
```

При добавлении класса `.c3-dark` более 100+ токенов `--c3-st-*` переопределяются автоматически. Кастомных хаков и переписывания CSS-классов под тёмную тему делать **не нужно**.

---

<!-- Source: ai-resources/typography.md -->

## Типографика и Шрифты (`c3-font`) (@coralclub/c3)

Этот документ определяет правила использования системы типографики, шрифтовых классов и SCSS-миксинов для библиотеки `@coralclub/c3`.

---

### 1. Главные правила типографики
1. **Запрет на кастомные параметры**: Кастомные `font-size`, `line-height`, `font-weight`, `letter-spacing`, `paragraph-spacing` **СТРОГО ЗАПРЕЩЕНЫ**.
2. **Использование системных классов**: Все шрифтовые стили из макетов (Figma) должны напрямую сопоставляться со стандартизированными классами `.c3-font--<категория>--<размер>`.
3. **Единый источник истины**: Все параметры шрифтов определены в `./src/styles/Ui/classes/c3-font.scss` и базируются на объектных токенах `--c3-ot-typography-*`.

---

### 2. Шрифтовые классы (`.c3-font--<категория>--<размер>`)

#### `label` (font-weight: 500)
Используется для подписей, элементов интерфейса, кнопок, бейджей и мелких акцентов:
- `.c3-font--label--xxs` — размер: scale-75 (12px), интерлиньяж: 100 (16px)
- `.c3-font--label--xs` — размер: enum-13 (13px), интерлиньяж: 100 (16px)
- `.c3-font--label--sm` — размер: scale-87 (14px), интерлиньяж: 100 (16px)
- `.c3-font--label--md` — размер: scale-100 (16px), интерлиньяж: 125 (20px)
- `.c3-font--label--lg` — размер: scale-112 (18px), интерлиньяж: 150 (24px)

#### `body` (font-weight: 400)
Используется для основного контента, описаний, параграфов текста и списков:
- `.c3-font--body--xs` — размер: enum-13 (13px), интерлиньяж: 125 (20px)
- `.c3-font--body--sm` — размер: scale-87 (14px), интерлиньяж: 125 (20px)
- `.c3-font--body--md` — размер: scale-100 (16px), интерлиньяж: 150 (24px)
- `.c3-font--body--lg` — размер: scale-112 (18px), интерлиньяж: 175 (28px)

#### `heading` (font-weight: 600)
Используется для заголовков секций, карточек, модулей и страниц:
- `.c3-font--heading--xxs` — размер: scale-125 (20px), интерлиньяж: 175 (28px)
- `.c3-font--heading--xs` — размер: scale-150 (24px), интерлиньяж: 200 (32px)
- `.c3-font--heading--sm` — размер: scale-175 (28px), интерлиньяж: 225 (36px)
- `.c3-font--heading--md` — размер: scale-200 (32px), интерлиньяж: 250 (40px)
- `.c3-font--heading--lg` — размер: scale-225 (36px), интерлиньяж: 275 (44px)
- `.c3-font--heading--xl` — размер: scale-250 (40px), интерлиньяж: 300 (48px)

#### `display` (font-weight: 600)
Используется для крупных промо-заголовков, баннеров и акцентных цифр:
- `.c3-font--display--xxs` — размер: scale-250 (40px), интерлиньяж: 300 (48px)
- `.c3-font--display--xs` — размер: scale-300 (48px), интерлиньяж: 400 (64px)
- `.c3-font--display--sm` — размер: scale-400 (64px), интерлиньяж: 450 (72px)
- `.c3-font--display--xl` — размер: scale-550 (88px), интерлиньяж: 550 (88px)

#### `strikethrough` (font-weight: 500, text-decoration: line-through)
Используется для зачеркнутых старых цен и скидок:
- `.c3-font--strikethrough--xxs`
- `.c3-font--strikethrough--xs`
- `.c3-font--strikethrough--sm`
- `.c3-font--strikethrough--md`
- `.c3-font--strikethrough--lg`

---

### 3. Модификаторы языковых семейств (`.c3-font--fontFamily--<язык>`)
Применяются для локализованного рендеринга шрифтов под определенные языковые группы:
- `.c3-font--fontFamily--global` — `'Inter', sans-serif` (глобальный / латиница / кириллица)
- `.c3-font--fontFamily--base` — `var(--c3-ot-typography-fontFamily-global)` (базовый системный токен)
- `.c3-font--fontFamily--geo` — `'Noto Sans Georgian', sans-serif` (грузинский язык)
- `.c3-font--fontFamily--isr` — `'Noto Sans Hebrew', sans-serif` (иврит)
- `.c3-font--fontFamily--tha` — `'Noto Sans Thai', sans-serif` (тайский язык)
- `.c3-font--fontFamily--kor` — `'Noto Sans KR', sans-serif` (корейский язык)
- `.c3-font--fontFamily--arm` — `'Noto Sans Armenian', sans-serif` (армянский язык)

---

### 4. Адаптивная типографика в SCSS (миксин `initByLink`)
Если размер или начертание заголовка меняется в зависимости от брейкпоинта экрана, используйте системный миксин `initByLink`:

```scss
@use '@coralclub/c3/ui-properties' as ui;

.my-title {
  // Шрифт для мобильных экранов
  @include ui.initByLink('?font.heading.xxs');

  // Адаптивное увеличение шрифта на экранах >= 1024px
  @include ui.mediaMinWidth('lg') {
    @include ui.initByLink('?font.heading.md');
  }
}
```

---

<!-- Source: ai-resources/sizes.md -->

## Справочник Размеров, Отступов и Скруглений (@coralclub/c3)

Этот документ содержит полное описание дизайн-токенов размеров, отступов (`padding`, `margin`), промежутков (`gap`), радиусов скругления (`border-radius`) и габаритов элементов в дизайн-системе Coral Club (`@coralclub/c3`) из `src/styles/Ui/vars.scss`.

---

### 1. Главные правила работы с размерами и отступами
1. **Строгий запрет на хардкод**: Запрещено указывать произвольные значения `px` (например, `padding: 15px`, `border-radius: 7px`). Все размеры берутся из системных токенов или SCSS-миксинов.
2. **Семантические токены (ST) в приоритете**: Всегда используйте токены отступов `--c3-st-global-distance-space-*` и скруглений `--c3-st-selectable-borderRadius-*` вместо базовых размерных токенов.
3. **Разделение направлений отступов**:
   - `space-inset-*` — для внутренних отступов со всех сторон (`padding`).
   - `space-inline-*` — для горизонтальных отступов (`padding-left/right`, `margin-left/right`, `column-gap`).
   - `space-stack-*` — для вертикальных отступов (`padding-top/bottom`, `margin-top/bottom`, `row-gap`).
4. **Использование SCSS-миксинов**:
   - `@include ui.padding(var(--c3-st-global-distance-space-inset-md))`
   - `@include ui.gap(var(--c3-st-global-distance-space-inline-sm))`
   - `@include ui.borderRadius(var(--c3-st-selectable-borderRadius-size-md))`

---

### 2. Шкала отступов (Spacing / Distance Tokens)

#### Внутренние отступы (`--c3-st-global-distance-space-inset-*`)
- `--c3-st-global-distance-space-inset-none` — 0px
- `--c3-st-global-distance-space-inset-x` — 2px (минимальный микро-отступ)
- `--c3-st-global-distance-space-inset-xs` — 4px
- `--c3-st-global-distance-space-inset-sm` — 6px
- `--c3-st-global-distance-space-inset-md` — 8px (базовый компактный шаг)
- `--c3-st-global-distance-space-inset-lg` — 10px
- `--c3-st-global-distance-space-inset-xl` — 12px
- `--c3-st-global-distance-space-inset-2xl` — 16px (базовый стандартный шаг)
- `--c3-st-global-distance-space-inset-3xl` — 20px
- `--c3-st-global-distance-space-inset-4xl` — 24px
- `--c3-st-global-distance-space-inset-5xl` — 28px
- `--c3-st-global-distance-space-inset-6xl` — 32px
- `--c3-st-global-distance-space-inset-7xl` — 36px
- `--c3-st-global-distance-space-inset-8xl` — 40px
- `--c3-st-global-distance-space-inset-9xl` — 48px

#### Горизонтальные отступы и промежутки (`--c3-st-global-distance-space-inline-*`)
- Идентичны шкале inset от `none` (0px) до `9xl` (48px).
- Применяются для `gap-x`, `margin-inline`, горизонтальных паддингов карточек и кнопок.

#### Вертикальные отступы и промежутки (`--c3-st-global-distance-space-stack-*`)
- Идентичны шкале inset от `none` (0px) до `9xl` (48px).
- Применяются для `gap-y`, `margin-block`, вертикального ритма между секциями и полями.

---

### 3. Радиусы скругления (Border Radius Tokens)

Токены `--c3-st-selectable-borderRadius-size-*` определяют стандартные скругления углов:
- `--c3-st-selectable-borderRadius-size-none` — 0px (прямые углы)
- `--c3-st-selectable-borderRadius-size-x` — 2px (микро-скругление)
- `--c3-st-selectable-borderRadius-size-xs` — 4px (бейджи, мелкие теги)
- `--c3-st-selectable-borderRadius-size-sm` — 6px (инпуты, контролы)
- `--c3-st-selectable-borderRadius-size-md` — 8px (кнопки, чипы, выпадающие списки)
- `--c3-st-selectable-borderRadius-size-lg` — 10px (карточки, баннеры)
- `--c3-st-selectable-borderRadius-size-xl` — 12px (модальные окна, блоки)
- `--c3-st-selectable-borderRadius-size-2xl` — 16px (крупные контейнеры)
- `--c3-st-selectable-borderRadius-size-pill` — 160px (полное скругление капсулы / circle / pill)

---

### 4. Базовые габаритные токены (Dimension Tokens `--c3-ot-dimension-*`)

Низкоуровневые объектные токены точных размеров в пикселях:
- `--c3-ot-dimension-0` — 0px
- `--c3-ot-dimension-6` — 1px (тонкие границы / divider)
- `--c3-ot-dimension-12` — 2px
- `--c3-ot-dimension-25` — 4px
- `--c3-ot-dimension-37` — 6px
- `--c3-ot-dimension-50` — 8px
- `--c3-ot-dimension-62` — 10px
- `--c3-ot-dimension-75` — 12px
- `--c3-ot-dimension-88` — 14px
- `--c3-ot-dimension-100` — 16px
- `--c3-ot-dimension-125` — 20px
- `--c3-ot-dimension-150` — 24px
- `--c3-ot-dimension-175` — 28px
- `--c3-ot-dimension-200` — 32px
- `--c3-ot-dimension-225` — 36px
- `--c3-ot-dimension-250` — 40px
- `--c3-ot-dimension-300` — 48px
- `--c3-ot-dimension-350` — 56px
- `--c3-ot-dimension-400` — 64px
- `--c3-ot-dimension-450` — 72px
- `--c3-ot-dimension-500` — 80px
- `--c3-ot-dimension-600` — 96px
- `--c3-ot-dimension-700` — 112px
- `--c3-ot-dimension-800` — 128px
- `--c3-ot-dimension-900` — 144px
- `--c3-ot-dimension-1000` — 160px
- `--c3-ot-dimension-1100` — 176px
- `--c3-ot-dimension-1200` — 192px
- `--c3-ot-dimension-1300` — 208px
- `--c3-ot-dimension-1400` — 224px
- `--c3-ot-dimension-1500` — 240px
- `--c3-ot-dimension-1600` — 256px
- `--c3-ot-dimension-2000` — 320px
- `--c3-ot-dimension-2250` — 360px
- `--c3-ot-dimension-2400` — 384px

---

### 5. Размеры компонентов (Component Sizes)

#### Стандартные размеры компонентов (`C3Button`, `C3Input`, `C3Chip` и др.)
- `xs` — 28px (высота кнопки/инпута)
- `sm` — 36px
- `md` — 44px (базовый размер по умолчанию)
- `lg` — 52px
- `xl` — 60px

#### Размеры иконок (`C3Icon`)
- `2xs` — 12px
- `xs` — 14px
- `sm` — 16px
- `md` — 20px (размер по умолчанию)
- `lg` — 24px
- `2lg` — 28px
- `xl` — 32px
- `2xl` — 36px
- `3xl` — 40px
- `4xl` — 48px
- `5xl` — 56px
- `6xl` — 64px
- `7xl` — 72px

#### Размеры окон и диалогов (`C3Window`, `C3Dialog`, `C3Modal`)
- `xs` — 360px
- `sm` — 480px
- `md` — 640px
- `lg` — 800px
- `xl` — 1024px
- `full` — 100vw / 100%

---

### 6. Layout-отступы (`.c3-layout`)
Адаптивные CSS-переменные для глобальной сетки страниц:
- `--c3-layout-paddingX` — 16px на mobile (`2xl`), 24px на tablet/desktop (`4xl`)
- `--c3-layout-paddingY` — 16px на mobile (`2xl`), 24px на tablet/desktop (`4xl`)
- `--c3-layout-marginX` — 16px на mobile, 32px на tablet (`6xl`), 80px на desktop (`dimension-500`), 96px на xl (`dimension-600`), 176px на 2xl/3xl (`dimension-1100`)
- `--c3-layout-gapX`, `--c3-layout-gapY` — 8px на mobile (`md`), 12px на tablet/desktop (`xl`)
- `--c3-layout-bleed` — вылет контента до краев экрана (равен `--c3-layout-marginX` на mobile, 0 на desktop)
- `--c3-layout-width` — максимальная адаптивная ширина рабочей зоны (`min(100vw, 1640px)`)

---

<!-- Source: ai-resources/responsive.md -->

## Адаптивная верстка и Media / Container Queries (@coralclub/c3)

Этот документ определяет стандарты адаптивной верстки, правила работы с брейкпоинтами, медиа- и контейнерными запросами, а также layout-переменными для библиотеки `@coralclub/c3`.

---

### 1. Главные правила адаптивности
1. **Прямые медиа-запросы ЗАПРЕЩЕНЫ**: Использование сырых `@media screen { ... }` и `@container { ... }` в компонентах и стилях **СТРОГО ЗАПРЕЩЕНО** (PROHIBITED).
2. **Только системные миксины**: Всегда используйте SCSS-миксины библиотеки из `@coralclub/c3/ui-properties` (`mediaMinWidth`, `mediaMaxWidth`, `containerMinWidth` и др.).
3. **Mobile-First подход**: Базовые стили объявляются без оберток медиа-запросов (для мобильных устройств), а адаптивные изменения накладываются через `ui.mediaMinWidth(...)`.

```scss
@use '@coralclub/c3/ui-properties' as ui;

.my-component {
  // Базовые мобильные стили
  display: block;
  width: 100%;

  // Экранный медиа-запрос (экраны >= 768px)
  @include ui.mediaMinWidth('md') {
    width: 50%;
  }

  // Экранный медиа-запрос (экраны < 640px)
  @include ui.mediaMaxWidth('sm') {
    padding: 8px;
  }

  // Контейнерный запрос (ширина контейнера >= 1024px)
  @include ui.containerMinWidth('lg') {
    display: grid;
    grid-template-columns: 1fr 1fr;
  }
}
```

---

### 2. Брейкпоинты (Breakpoints)
- `'sm'` (640px) — мобильные устройства (landscape) / малые планшеты
- `'md'` (768px) — планшеты (портретная ориентация)
- `'lg'` (1024px) — ноутбуки / планшеты (альбомная ориентация)
- `'xl'` (1280px) — десктопные мониторы
- `'2xl'` (1536px) — большие экраны
- `'3xl'` (1920px) — Full HD / Ultra-wide мониторы

---

### 3. Доступные SCSS-миксины

#### Экранные запросы (Media Queries)
- `@include ui.mediaMinWidth('size')` — условие `@media screen and (min-width: ...)`
- `@include ui.mediaMaxWidth('size')` — условие `@media screen and (max-width: ... - 1px)`
- `@include ui.mediaMinMaxWidth('min', 'max')` — условие диапазона от `min` до `max`

#### Контейнерные запросы (Container Queries)
- `@include ui.containerMinWidth('size')` — условие `@container (min-width: ...)`
- `@include ui.containerMaxWidth('size')` — условие `@container (max-width: ... - 1px)`
- `@include ui.containerMinMaxWidth('min', 'max')` — диапазон контейнера от `min` до `max`

---

### 4. Адаптивные пропсы компонентов C3
Компоненты библиотеки поддерживают встроенное адаптивное поведение через проп `adaptive`:
- `adaptive="iconMd"` — переключение иконки/текста на брейкпоинте `md`
- `adaptive="fullSm"` — разворачивание на всю ширину на мобильных экранах (`sm`)
- `adaptive="containerLg"` — адаптация по ширине родительского контейнера `lg`
- `adaptive="modal"` — трансформация окна в шторку/модалку в зависимости от размера экрана

---

### 5. Layout & Spacing Tokens (`c3-layout`)
Для согласованной адаптивной разметки и отступов используйте CSS-переменные, доступные при наличии класса `.c3-layout` или `.c3-main`:
- `--c3-layout-paddingX`, `--c3-layout-paddingY` — внутренние поля контейнера layout
- `--c3-layout-marginX`, `--c3-layout-marginY` — внешние отступы контентного блока
- `--c3-layout-gapX`, `--c3-layout-gapY` — отступы между колонками/строками сетки
- `--c3-layout-bleed` — компенсационный отрицательный отступ (вылет за поля)
- `--c3-layout-window-paddingX`, `--c3-layout-window-paddingY` — отступы внутри модальных окон
- `--c3-layout-width` — адаптивная ширина контентной области
- `--c3-layout-opacity-disabled` — системное значение прозрачности для заблокированных элементов

---

<!-- Source: ai-resources/icons.md -->

## Справочник Иконок @coralclub/c3

Этот документ содержит полное описание всех 179 иконок дизайн-системы Coral Club (`@coralclub/c3`), импортируемых через модуль `@coralclub/c3/media` (`src/library/media.ts`).

---

### 1. Базовые правила использования

Иконки выводятся через глобальный компонент `<C3Icon />` или через проп `icon` у других компонентов C3 (`C3Button`, `C3Input`, `C3TabItem`, `C3SnackbarItem` и др.).

```html
<!-- Использование в компоненте C3Icon -->
<C3Icon icon="cart-01" size="md" />

<!-- Использование через проп иконки в компонентах C3 -->
<C3Button icon="check-circle" primary>Сохранить</C3Button>
<C3Input icon="search-md" placeholder="Поиск..." />
```

#### Доступные размеры `size`
`2xs` (12px), `xs` (14px), `sm` (16px), `md` (20px), `lg` (24px), `2lg` (28px), `xl` (32px), `2xl` (36px), `3xl` (40px), `4xl` (48px), `5xl` (56px), `6xl` (64px), `7xl` (72px).

#### Доступные модификаторы фонов/цветов
- `turn` (поворот)
- `circle` (круглый контейнер)
- `box` (квадратный контейнер)
- `overlay` (наложение)
- `dynamic` (динамический цвет)
- `secondary` (второстепенный цвет)
- `inverse` (инвертированный)
- `success` (зеленый статус)
- `error` (красный статус)

---

### 2. Группировка иконок по категориям

#### 📍 Навигация и стрелки (Arrows & Navigation)
- `arrow-down-lg` — Стрелка вниз (большая)
- `arrow-up-lg` — Стрелка вверх (большая)
- `arrow-left-lg` — Стрелка влево (большая)
- `arrow-right-lg` — Стрелка вправо (большая)
- `arrow-top-left-lg` — Стрелка вверх-влево
- `arrow-top-right-lg` — Стрелка вверх-вправо
- `arrow-bottom-left-lg` — Стрелка вниз-влево
- `arrow-bottom-right-lg` — Стрелка вниз-вправо
- `arrow-sorting-h` — Горизонтальная сортировка
- `arrow-sorting-v` — Вертикальная сортировка
- `chevron-down` — Шеврон вниз (раскрытие списка)
- `chevron-left` — Шеврон влево (назад)
- `chevron-right` — Шеврон вправо (вперед/переход)
- `chevron-up` — Шеврон вверх (сворачивание)

#### 👤 Пользователи и профиль (User & Account)
- `user-01` — Пользователь / Профиль (стиль 1)
- `user-02` — Пользователь / Профиль (стиль 2)
- `user-add` — Добавить пользователя / регистрация
- `user-check` — Подтвержденный / активный пользователь
- `user-down` — Понижение пользователя
- `user-group` — Группа пользователей / команда / сеть
- `user-id` — Идентификатор пользователя / удостоверение
- `user-left` — Исключение / уход пользователя
- `user-remove` — Удаление пользователя
- `user-right` — Назначение / передача пользователя
- `user-up` — Повышение ранга / статуса пользователя
- `login` — Вход в систему / авторизация
- `logout` — Выход из системы

#### 🛒 Интернет-магазин и финансы (E-commerce & Finance)
- `cart-01` — Корзина покупок (стиль 1)
- `cart-02` — Корзина покупок (стиль 2)
- `catalog-01` — Каталог товаров (стиль 1)
- `catalog-02` — Каталог товаров (стиль 2)
- `credit-card` — Банковская карта / оплата
- `bank` — Банк / реквизиты / банковский перевод
- `wallet` — Кошелек / баланс / выплаты
- `receipt` — Чек / накладная / детализация заказа
- `safe` — Сейф / накопления / безопасность
- `tag` — Ценник / тег / скидка
- `delivery-package-01` — Посылка / доставка (стиль 1)
- `delivery-package-02` — Посылка / доставка (стиль 2)
- `delivery-package-03` — Посылка / доставка (стиль 3)
- `delivery-truck` — Грузовик доставки / логистика
- `bonus-possible-01` — Возможные бонусы / баллы (стиль 1)
- `bonus-possible-02` — Возможные бонусы / баллы (стиль 2)
- `gift-01` — Подарок / акция / промо (стиль 1)
- `gift-02` — Подарок / акция / промо (стиль 2)

#### 📄 Документы, файлы и закладки (Files & Bookmarks)
- `file-01` — Документ / файл (стиль 1)
- `file-02` — Документ / файл (стиль 2)
- `folder-01` — Папка (стиль 1)
- `folder-02` — Папка (стиль 2)
- `folder-03` — Папка (стиль 3)
- `folder-add-01` — Создать папку
- `folder-remove-01` — Удалить папку
- `book` — Книга / справочник / документация
- `bookmark` — Закладка (контурная)
- `bookmark-check` — Закладка с галочкой
- `bookmark-minus` — Удалить из закладок
- `bookmark-plus` — Добавить в закладки
- `solid-bookmark` — Закладка (закрашенная)
- `paper-clip` — Прикрепленный файл / скрепка

#### 📱 Устройства и медиа (Media & Devices)
- `camera` — Камера / фото
- `image-01` — Изображение / галерея (стиль 1)
- `image-02` — Изображение / галерея (стиль 2)
- `image-03` — Изображение / галерея (стиль 3)
- `mobile` — Мобильный телефон / адаптивный вид
- `monitor` — Монитор / десктоп
- `mouse` — Компьютерная мышь / скролл
- `browser` — Браузер / веб-страница
- `placeholder` — Плейсхолдер изображения / заглушка

#### 💬 Сообщения и связи (Communication & Chat)
- `mail-01` — Почта / e-mail (стиль 1)
- `mail-02` — Почта / e-mail (стиль 2)
- `message-dots-01` — Сообщение с точками / чат (стиль 1)
- `message-dots-02` — Сообщение с точками / чат (стиль 2)
- `message-text-01` — Текстовое сообщение (стиль 1)
- `message-text-02` — Текстовое сообщение (стиль 2)
- `phone` — Телефонный звонок / контакт
- `send-01` — Отправить / бумажный самолетик (стиль 1)
- `send-02` — Отправить / бумажный самолетик (стиль 2)

#### ⚙️ Элементы управления и действия (UI Controls & Actions)
- `search-md` — Поиск (средний)
- `search-xl` — Поиск (большой)
- `edit-01` — Редактировать / карандаш (стиль 1)
- `edit-02` — Редактировать / карандаш (стиль 2)
- `edit-03` — Редактировать / карандаш (стиль 3)
- `copy` — Копировать в буфер обмена
- `download` — Скачать файл / экспорт
- `upload` — Загрузить файл / импорт
- `save` — Сохранить изменения
- `refresh` — Обновить / перезагрузить / повторить
- `trash` — Корзина / удалить
- `trash-full` — Корзина заполнена
- `trash-x` — Удалить элемент из корзины
- `eye-on` — Показать пароль / видимость
- `eye-off` — Скрыть пароль / скрыто
- `settings-01` — Настройки / шестеренка (стиль 1)
- `settings-02` — Настройки / шестеренка (стиль 2)
- `settings-03` — Настройки / фильтры-слайдеры (стиль 3)
- `share-01` — Поделиться / экспортировать ссылку (стиль 1)
- `share-02` — Поделиться / экспортировать ссылку (стиль 2)
- `grabber-01` — Маркер перетаскивания (drag-and-drop)
- `dots-h` — Горизонтальное троеточие / меню
- `dots-v` — Вертикальное троеточие / контекстное меню
- `menu-01` — Меню гамбургер (стиль 1)
- `menu-02` — Меню гамбургер (стиль 2)
- `menu-03` — Меню гамбургер (стиль 3)

#### ✅ Статусы, индикаторы и значки (Status & Indicators)
- `check-circle` — Галочка в круге / успех
- `check-md` — Галочка (средняя)
- `check-sm` — Галочка (маленькая)
- `x-circle` — Крестик в круге / отмена
- `x-md` — Крестик закрытия (средний)
- `x-sm` — Крестик закрытия (маленький)
- `solid-x-clear` — Закрашенный крестик очистки
- `alert-circle` — Восклицательный знак в круге / предупреждение
- `info-circle` — Информация в круге / подсказка
- `help-circle` — Справка / вопрос в круге
- `plus-circle` — Плюс в круге / добавить
- `plus-md` — Плюс (средний)
- `plus-sm` — Плюс (маленький)
- `plus-square` — Плюс в квадрате
- `minus-circle` — Минус в круге / уменьшить
- `minus-md` — Минус (средний)
- `minus-sm` — Минус (маленький)
- `minus-square` — Минус в квадрате
- `status-dot` — Точка статуса (стандарт)
- `status-dot-02` — Точка статуса (стиль 2)
- `clock` — Часы / время / история
- `calendar` — Календарь / дата
- `notification` — Уведомления / колокольчик
- `notification-on` — Активные уведомления / колокольчик с точкой
- `notification-off` — Отключенные уведомления

#### 📍 Геолокация и карты (Location & Maps)
- `location-pin` — Пин на карте / метка
- `location-map` — Карта / карта региона
- `location-globe` — Глобус / международный
- `location-pointer` — Курсор геолокации / текущее местоположение
- `location-pointer-off` — Геолокация отключена
- `solid-location-pointer` — Закрашенный курсор геолокации

#### 📊 Макеты, макеты страниц и графики (Layout & Charts)
- `bar-chart-01` — Столбчатая диаграмма (стиль 1)
- `bar-chart-02` — Столбчатая диаграмма (стиль 2)
- `dashboard-01` — Дашборд / обзор (стиль 1)
- `dashboard-02` — Дашборд / обзор (стиль 2)
- `dataflow-01` — Поток данных / процесс (стиль 1)
- `dataflow-02` — Поток данных / процесс (стиль 2)
- `layout-01` — Сетка макета (стиль 1)
- `layout-02` — Сетка макета (стиль 2)
- `layout-03` — Сетка макета (стиль 3)
- `layout-04` — Сетка макета (стиль 4)
- `layout-column` — Колонки макета
- `layout-feed` — Лента новостей / поток
- `layout-grid` — Отображение сеткой
- `layout-list` — Отображение списком
- `component` — Компонент UI / модуль

#### ⇱ Размеры и управление окнами (Window Controls)
- `maximize` — Развернуть на весь экран
- `maximize-01` — Развернуть (стиль 1)
- `minimize` — Свернуть окно
- `minimize-02` — Свернуть (стиль 2)

#### 💎 Ранги, статусы и прочее (Ranks & Miscellaneous)
- `crown-01` — Корона / VIP / Премиум-ранг
- `diamond-01` — Бриллиант / Высокий статус (стиль 1)
- `diamond-02` — Бриллиант / Высокий статус (стиль 2)
- `heart` — Избранное / лайк (контур)
- `solid-heart` — Избранное / лайк (закрашенный)
- `thumbs-up` — Лайк / Нравится
- `thumbs-down` — Дизлайк / Не нравится
- `light-bulb-01` — Лампочка / идея / совет (стиль 1)
- `light-bulb-02` — Лампочка / идея / совет (стиль 2)
- `link-01` — Ссылка / URL (стиль 1)
- `link-02` — Ссылка / URL (стиль 2)
- `change-up` — Рост / изменение вверх
- `change-down` — Спад / изменение вниз
- `cloud` — Облако / синхронизация
- `cloud-up` — Загрузка в облако
- `cloud-down` — Скачивание из облака
- `solid-cloud` — Закрашенное облако
- `circle` — Круг (пустой)
- `square` — Квадрат (пустой)
- `filter-asc` — Сортировка по возрастанию
- `filter-desc` — Сортировка по убыванию

---

### 3. Полный алфавитный реестр (179 иконок)

- `alert-circle` [Статусы] — Предупреждение / Восклицательный знак
- `arrow-bottom-left-lg` [Навигация] — Стрелка вниз-влево
- `arrow-bottom-right-lg` [Навигация] — Стрелка вниз-вправо
- `arrow-down-lg` [Навигация] — Стрелка вниз
- `arrow-left-lg` [Навигация] — Стрелка влево
- `arrow-right-lg` [Навигация] — Стрелка вправо
- `arrow-sorting-h` [Навигация] — Горизонтальная сортировка
- `arrow-sorting-v` [Навигация] — Вертикальная сортировка
- `arrow-top-left-lg` [Навигация] — Стрелка вверх-влево
- `arrow-top-right-lg` [Навигация] — Стрелка вверх-вправо
- `arrow-up-lg` [Навигация] — Стрелка вверх
- `bank` [Финансы] — Банк / реквизиты
- `bar-chart-01` [Аналитика] — График / диаграмма (v1)
- `bar-chart-02` [Аналитика] — График / диаграмма (v2)
- `bonus-possible-01` [Магазин] — Бонусные баллы (v1)
- `bonus-possible-02` [Магазин] — Бонусные баллы (v2)
- `book` [Документы] — Книга / справка
- `bookmark` [Документы] — Закладка контурная
- `bookmark-check` [Документы] — Закладка сохранена
- `bookmark-minus` [Документы] — Удалить из закладок
- `bookmark-plus` [Документы] — Добавить в закладки
- `briefcase-01` [Профиль] — Портфель / работа (v1)
- `briefcase-02` [Профиль] — Портфель / работа (v2)
- `briefcase-03` [Профиль] — Портфель / работа (v3)
- `browser` [Медиа] — Браузер / сайт
- `calendar` [Статусы] — Календарь / дата
- `camera` [Медиа] — Фотокамера
- `cart-01` [Магазин] — Корзина (v1)
- `cart-02` [Магазин] — Корзина (v2)
- `catalog-01` [Магазин] — Каталог товаров (v1)
- `catalog-02` [Магазин] — Каталог товаров (v2)
- `change-down` [Аналитика] — Спад / понижение
- `change-up` [Аналитика] — Рост / повышение
- `check-circle` [Статусы] — Галочка в круге (успех)
- `check-md` [Статусы] — Галочка (средняя)
- `check-sm` [Статусы] — Галочка (маленькая)
- `chevron-down` [Навигация] — Шеврон вниз
- `chevron-left` [Навигация] — Шеврон влево
- `chevron-right` [Навигация] — Шеврон вправо
- `chevron-up` [Навигация] — Шеврон вверх
- `circle` [Фигуры] — Пустой круг
- `clock` [Статусы] — Часы / время
- `cloud` [Облако] — Облачное хранилище
- `cloud-down` [Облако] — Скачать из облака
- `cloud-up` [Облако] — Загрузить в облако
- `component` [Макет] — Компонент
- `copy` [Управление] — Копировать
- `credit-card` [Финансы] — Банковская карта
- `crown-01` [Ранги] — Корона / VIP
- `dashboard-01` [Макет] — Дашборд (v1)
- `dashboard-02` [Макет] — Дашборд (v2)
- `dataflow-01` [Макет] — Поток данных (v1)
- `dataflow-02` [Макет] — Поток данных (v2)
- `delivery-package-01` [Доставка] — Посылка (v1)
- `delivery-package-02` [Доставка] — Посылка (v2)
- `delivery-package-03` [Доставка] — Посылка (v3)
- `delivery-truck` [Доставка] — Грузовик доставки
- `diamond-01` [Ранги] — Бриллиант (v1)
- `diamond-02` [Ранги] — Бриллиант (v2)
- `dots-h` [Управление] — Меню 3 точки (гориз.)
- `dots-v` [Управление] — Меню 3 точки (верт.)
- `download` [Управление] — Скачать
- `edit-01` [Управление] — Редактировать (v1)
- `edit-02` [Управление] — Редактировать (v2)
- `edit-03` [Управление] — Редактировать (v3)
- `eye-off` [Управление] — Скрыть
- `eye-on` [Управление] — Показать
- `file-01` [Документы] — Файл (v1)
- `file-02` [Документы] — Файл (v2)
- `filter-asc` [Аналитика] — Сортировка по возрастанию
- `filter-desc` [Аналитика] — Сортировка по убыванию
- `folder-01` [Документы] — Папка (v1)
- `folder-02` [Документы] — Папка (v2)
- `folder-03` [Документы] — Папка (v3)
- `folder-add-01` [Документы] — Создать папку
- `folder-remove-01` [Документы] — Удалить папку
- `gift-01` [Магазин] — Подарок (v1)
- `gift-02` [Магазин] — Подарок (v2)
- `grabber-01` [Управление] — Перетаскивание (drag handle)
- `heart` [Оценки] — Избранное (контур)
- `help-circle` [Статусы] — Помощь / Вопрос
- `home-01` [Навигация] — Главная (v1)
- `home-02` [Навигация] — Главная (v2)
- `image-01` [Медиа] — Картинка (v1)
- `image-02` [Медиа] — Картинка (v2)
- `image-03` [Медиа] — Картинка (v3)
- `info-circle` [Статусы] — Информация
- `layout-01` [Макет] — Сетка (v1)
- `layout-02` [Макет] — Сетка (v2)
- `layout-03` [Макет] — Сетка (v3)
- `layout-04` [Макет] — Сетка (v4)
- `layout-column` [Макет] — Колонки
- `layout-feed` [Макет] — Лента
- `layout-grid` [Макет] — Сетка блоков
- `layout-list` [Макет] — Список
- `light-bulb-01` [Разное] — Идея / Лампочка (v1)
- `light-bulb-02` [Разное] — Идея / Лампочка (v2)
- `link-01` [Разное] — Ссылка (v1)
- `link-02` [Разное] — Ссылка (v2)
- `location-globe` [Геолокация] — Глобус
- `location-map` [Геолокация] — Карта
- `location-pin` [Геолокация] — Пин метки
- `location-pointer` [Геолокация] — Курсор гео
- `location-pointer-off` [Геолокация] — Гео отключено
- `login` [Профиль] — Вход
- `logout` [Профиль] — Выход
- `mail-01` [Связь] — Почта (v1)
- `mail-02` [Связь] — Почта (v2)
- `maximize` [Окна] — Развернуть
- `maximize-01` [Окна] — Развернуть (v1)
- `menu-01` [Навигация] — Гамбургер меню (v1)
- `menu-02` [Навигация] — Гамбургер меню (v2)
- `menu-03` [Навигация] — Гамбургер меню (v3)
- `message-dots-01` [Связь] — Чат точки (v1)
- `message-dots-02` [Связь] — Чат точки (v2)
- `message-text-01` [Связь] — Чат текст (v1)
- `message-text-02` [Связь] — Чат текст (v2)
- `minimize` [Окна] — Свернуть
- `minimize-02` [Окна] — Свернуть (v2)
- `minus-circle` [Управление] — Минус в круге
- `minus-md` [Управление] — Минус (средний)
- `minus-sm` [Управление] — Минус (маленький)
- `minus-square` [Управление] — Минус в квадрате
- `mobile` [Медиа] — Смартфон
- `monitor` [Медиа] — Монитор
- `mouse` [Медиа] — Мышь
- `notification` [Статусы] — Колокольчик
- `notification-off` [Статусы] — Уведомления выкл
- `notification-on` [Статусы] — Уведомления вкл
- `paper-clip` [Документы] — Скрепка
- `phone` [Связь] — Звонок
- `placeholder` [Медиа] — Заглушка
- `plus-circle` [Управление] — Плюс в круге
- `plus-md` [Управление] — Плюс (средний)
- `plus-sm` [Управление] — Плюс (маленький)
- `plus-square` [Управление] — Плюс в квадрате
- `receipt` [Финансы] — Чек заказа
- `refresh` [Управление] — Обновить
- `safe` [Финансы] — Сейф
- `save` [Управление] — Сохранить
- `search-md` [Управление] — Поиск (средний)
- `search-xl` [Управление] — Поиск (большой)
- `send-01` [Связь] — Самолетик (v1)
- `send-02` [Связь] — Самолетик (v2)
- `settings-01` [Управление] — Настройки (v1)
- `settings-02` [Управление] — Настройки (v2)
- `settings-03` [Управление] — Фильтры (v3)
- `share-01` [Поделиться] — Поделиться (v1)
- `share-02` [Поделиться] — Поделиться (v2)
- `solid-bookmark` [Документы] — Закладка залитая
- `solid-cloud` [Облако] — Облако залитое
- `solid-heart` [Оценки] — Сердце залитое
- `solid-location-pointer` [Геолокация] — Гео курсор залитый
- `solid-x-clear` [Управление] — Крестик в круге залитый
- `square` [Фигуры] — Квадрат
- `status-dot` [Статусы] — Точка статуса
- `status-dot-02` [Статусы] — Точка статуса (v2)
- `tag` [Магазин] — Тег / ценник
- `thumbs-down` [Оценки] — Дизлайк
- `thumbs-up` [Оценки] — Лайк
- `trash` [Управление] — Корзина
- `trash-full` [Управление] — Корзина полная
- `trash-x` [Управление] — Корзина очистка
- `upload` [Управление] — Загрузить
- `user-01` [Профиль] — Юзер (v1)
- `user-02` [Профиль] — Юзер (v2)
- `user-add` [Профиль] — Добавить юзера
- `user-check` [Профиль] — Юзер проверен
- `user-down` [Профиль] — Юзер вниз
- `user-group` [Профиль] — Группа юзеров
- `user-id` [Профиль] — ID юзера
- `user-left` [Профиль] — Юзер ушел
- `user-remove` [Профиль] — Удалить юзера
- `user-right` [Профиль] — Юзер вправо
- `user-up` [Профиль] — Повысить юзера
- `wallet` [Финансы] — Кошелек
- `x-circle` [Управление] — Крестик в круге
- `x-md` [Управление] — Крестик (средний)
- `x-sm` [Управление] — Крестик (маленький)

---

<!-- Source: ai-resources/styling-tokens.md -->

## Справочник Дизайн-Токенов и Стилизации Компонентов (@coralclub/c3)

Комплексное руководство по архитектуре дизайн-токенов, конфигурации `properties.json`, интеграции со SCSS и работе с динамическими палитрами в библиотеке компонентов Coral Club (`@coralclub/c3`).

---

### 1. Архитектура Дизайн-Токенов

В дизайн-системе `@coralclub/c3` токены организованы в строгую **3-уровневую иерархию**:

```
1. Объектные токены (OT: --c3-ot-*)  ──>  2. Семантические токены (ST: --c3-st-*)  ──>  3. Составные пресеты
(Базовые шкалы: размеры, типографика)      (Смысловые цвета, отступы, состояния)           (Layout, Текст, Тени)
                                                                                                    │
                                                                                                    ▼
                                                                                      4. Component properties.json
                                                                                      (Автогенерация через dxt-ui)
```

1. **Объектные токены (OT — `--c3-ot-*` / `{ot.*}`)**:
   - Низкоуровневые точные шкалы: фиксированные размеры (`{ot.dimension.100}` = `16px`, `{ot.dimension.6}` = `1px`), прозрачности (`{ot.opacity.*}`), базовые типографические шкалы (`{ot.typography.*}`), брейкпоинты экранов (`{ot.screen.*}`).
   - Определены в `:root` и используются системными миксинами и семантическими токенами.

2. **Семантические токены (ST — `--c3-st-*` / `{st.*}`)**:
   - Токены с конкретным функциональным назначением: цвета контента (`{st.content.foreground.color.*}`), фонов (`{st.content.background.color.*}`), интерактивных действий (`{st.action.background.color.*}`), отступов (`{st.global.distance.space.inset.*}`) и скруглений (`{st.selectable.borderRadius.size.*}`).
   - **Автоматически адаптируются под темную тему** (`.c3-dark`).

3. **Составные пресеты (Composite Presets)**:
   - Групповые токены разметки и оформления: адаптивная сетка (`{layout.*}`), шрифтовые наборы (`{st.text.*}`), параметры теней (`{st.elevation.*}`).

4. **Файл конфигурации компонента (`properties.json`)**:
   - Единый источник истины стилей компонента. На основе `properties.json` утилита `npx dxt-ui <Component>` автоматически генерирует `styleToken.scss`, `props.ts`, `*.vue`, `stories` и документацию.

---

### 2. Каталог Токенов

#### 2.1 Отступы и расстояния (`{st.global.distance.space.*}`)

Для задания отступов используются токены из трех функциональных групп:
- `inset.*` — внутренние отступы (`padding`).
- `inline.*` — горизонтальные отступы (`padding-left/right`, `margin-left/right`, `column-gap`).
- `stack.*` — вертикальные отступы (`padding-top/bottom`, `margin-top/bottom`, `row-gap`).

| Токен в `properties.json` | CSS-переменная | Значение в px | Применение |
|:---|:---|:---|:---|
| `{st.global.distance.space.inset.none}` | `--c3-st-global-distance-space-inset-none` | `0px` | Сброс отступов |
| `{st.global.distance.space.inset.x}` | `--c3-st-global-distance-space-inset-x` | `2px` | Микро-отступы, сдвиги |
| `{st.global.distance.space.inset.xs}` | `--c3-st-global-distance-space-inset-xs` | `4px` | Компактные бейджи, лоадеры |
| `{st.global.distance.space.inset.sm}` | `--c3-st-global-distance-space-inset-sm` | `6px` | Внутренние отступы контролов |
| `{st.global.distance.space.inset.md}` | `--c3-st-global-distance-space-inset-md` | `8px` | Базовый малый шаг (инпуты, кнопки) |
| `{st.global.distance.space.inset.lg}` | `--c3-st-global-distance-space-inset-lg` | `10px` | Средние отступы элементов |
| `{st.global.distance.space.inset.xl}` | `--c3-st-global-distance-space-inset-xl` | `12px` | Паддинги кнопок, ячеек |
| `{st.global.distance.space.inset.2xl}` | `--c3-st-global-distance-space-inset-2xl` | `16px` | Стандартный шаг карточек и контейнеров |
| `{st.global.distance.space.inset.3xl}` | `--c3-st-global-distance-space-inset-3xl` | `20px` | Просторные карточки |
| `{st.global.distance.space.inset.4xl}` | `--c3-st-global-distance-space-inset-4xl` | `24px` | Отступы секций и модальных окон |
| `{st.global.distance.space.inset.5xl}` | `--c3-st-global-distance-space-inset-5xl` | `28px` | Крупные блоки |
| `{st.global.distance.space.inset.6xl}` | `--c3-st-global-distance-space-inset-6xl` | `32px` | Секционные отступы |
| `{st.global.distance.space.inset.7xl}` | `--c3-st-global-distance-space-inset-7xl` | `36px` | Разделители секций |
| `{st.global.distance.space.inset.8xl}` | `--c3-st-global-distance-space-inset-8xl` | `40px` | Большие отступы страниц |
| `{st.global.distance.space.inset.9xl}` | `--c3-st-global-distance-space-inset-9xl` | `48px` | Максимальный шаг сетки |

---

#### 2.2 Фиксированные размеры (`{ot.dimension.*}`)

Используются для точных размеров (`width`, `height`, `border-width`, диаметры иконок и чекбоксов):

- `{ot.dimension.6}`: `1px` — Тонкие границы, разделители
- `{ot.dimension.12}`: `2px` — Границы контролов, чекбоксов, бейджей
- `{ot.dimension.25}`: `4px` — Микро-размеры
- `{ot.dimension.37}`: `6px` — Индикаторы
- `{ot.dimension.50}`: `8px` — Точки, мелкие маркеры
- `{ot.dimension.62}`: `10px` — Размер маркеров
- `{ot.dimension.75}`: `12px` — Иконки 2xs
- `{ot.dimension.88}`: `14px` — Иконки xs
- `{ot.dimension.100}`: `16px` — Иконки sm, высота мелких бейджей
- `{ot.dimension.125}`: `20px` — Иконки md, компактные чекбоксы
- `{ot.dimension.150}`: `24px` — Иконки lg, стандартные чекбоксы / радио
- `{ot.dimension.175}`: `28px` — Высота контролов xs, иконки 2lg
- `{ot.dimension.200}`: `32px` — Иконки xl, кнопки xs
- `{ot.dimension.225}`: `36px` — Высота кнопок sm
- `{ot.dimension.250}`: `40px` — Кнопки md (компакт), иконки 3xl
- `{ot.dimension.300}`: `48px` — Высота кнопок md (стандарт), иконки 4xl
- `{ot.dimension.350}`: `56px` — Высота кнопок xl, инпутов
- `{ot.dimension.400}`: `64px` — Крупные аватары, иконки 6xl
- `{ot.dimension.500}`: `80px` — Отступы десктопного layout
- `{ot.dimension.600}`: `96px` — XL отступы
- `{ot.dimension.1000}`: `160px` — Минимальная ширина карточек/меню
- `{ot.dimension.1100}`: `176px` — 2XL отступы layout

---

#### 2.3 Радиусы скругления (`{st.selectable.borderRadius.size.*}`)

- `{st.selectable.borderRadius.size.none}`: `0px` — Прямые углы
- `{st.selectable.borderRadius.size.x}`: `2px` — Микро-скругление
- `{st.selectable.borderRadius.size.xs}`: `4px` — Мелкие теги, бейджи, чипы
- `{st.selectable.borderRadius.size.sm}`: `6px` — Чекбоксы, инпуты, мелкие кнопки
- `{st.selectable.borderRadius.size.md}`: `8px` — Стандартные кнопки, выпадающие меню
- `{st.selectable.borderRadius.size.lg}`: `10px` — Карточки, баннеры, секции
- `{st.selectable.borderRadius.size.xl}`: `12px` — Модальные окна, диалоги
- `{st.selectable.borderRadius.size.2xl}`: `16px` — Крупные контейнеры
- `{st.selectable.borderRadius.size.pill}`: `160px` — Полное скругление (Radio, Pill-кнопки, Chips round)

---

#### 2.4 Цветовые Семантические Токены (ST)

##### Контент (Текст и Иконки) — `{st.content.foreground.color.*}`
- `{st.content.foreground.color.neutral.primary}` — Основной высококонтрастный текст
- `{st.content.foreground.color.neutral.secondary}` — Второстепенный текст, описания
- `{st.content.foreground.color.neutral.tetriary}` — Плейсхолдеры, отключенные элементы
- `{st.content.foreground.color.neutral.invert.primary}` — Инверсный текст (на темном фоне)
- `{st.content.foreground.color.info.primary}` — Информационный синий текст/иконки
- `{st.content.foreground.color.positive.primary}` — Зеленый цвет успеха
- `{st.content.foreground.color.negative.primary}` — Красный цвет ошибки
- `{st.content.foreground.color.warning.primary}` — Оранжевый цвет предупреждения
- `{st.content.foreground.color.primary.primary}` — Основной брендовый цвет текста/иконок (Jade 700)
- `{st.content.foreground.color.primary.secondary}` — Второстепенный брендовый цвет текста/иконок (Jade 600)
- `{st.action.foreground.color.primary.normal}` — Брендовый цвет текста для outlined/ghost кнопок (Jade 700)
- `{st.action.foreground.color.onprimary.normal}` — Текст на основном цветном фоне (белый)

##### Фоны — `{st.content.background.color.*}` и `{st.action.background.color.*}`
- `{st.content.background.color.default.solid.normal}` — Основной фон страницы / карточек
- `{st.content.background.color.neutral.subtle}` — Светлый нейтральный фон плашек
- `{st.content.background.color.info.explicit}` / `mute` / `onsubtle` / `subtle` — Фоны инфо-статусов
- `{st.content.background.color.positive.explicit}` / `subtle` — Фоны успеха
- `{st.content.background.color.negative.explicit}` / `subtle` — Фоны ошибки
- `{st.action.background.color.primary.solid.normal}` — Основной брендовый цвет кнопок и активных чекбоксов (Jade 700)
- `{st.action.background.color.primary.solid.hover}` — Ховер основного фона (Jade 800)
- `{st.action.background.color.primary.solid.active}` — Активное нажатие (Jade 900)
- `{st.action.background.color.primary.subtle.normal}` — Мягкий полупрозрачный фон (secondary)
- `{st.action.background.color.neutral.ghost.normal}` — Прозрачный фон (ghost)
- `{st.action.background.color.neutral.ghost.hover}` — Подсветка при наведении
- `{st.action.background.color.neutral.ghost.focus}` — Фокус фона

##### Границы — `{st.content.border.color.*}` и `{st.action.border.color.*}`
- `{st.content.border.color.default.normal}` — Базовые границы и рамки
- `{st.content.border.color.neutral.implicit}` — Тонкие внутренние разделители
- `{st.content.border.color.neutral.explicit}` — Четкие контрастные границы
- `{st.action.border.color.neutral.subtle.normal}` — Границы outlined кнопок и чипов
- `{st.interaction.border.color.neutral.normal}` — Границы неактивных чекбоксов / инпутов
- `{st.interaction.border.color.neutral.hover}` — Границы контролов при наведении

---

#### 2.5 Типографические пресеты (`{st.text.*}`)

Объединяют семейство шрифта, размер (`font-size`), интерлиньяж (`line-height`), плотность (`font-weight`) и трекинг:

| Пресет в `properties.json` | Категория | Размер / Интерлиньяж | Начертание | Назначение |
|:---|:---|:---|:---|:---|
| `{st.text.label.xxs}` | Label | 12px / 16px | 500 (Medium) | Микро-бейджи |
| `{st.text.label.xs}` | Label | 13px / 16px | 500 (Medium) | Компактные подписи |
| `{st.text.label.sm}` | Label | 14px / 16px | 500 (Medium) | Кнопки sm, чипы, бейджи |
| `{st.text.label.md}` | Label | 16px / 20px | 500 (Medium) | Стандартные кнопки md |
| `{st.text.label.lg}` | Label | 18px / 24px | 500 (Medium) | Крупные кнопки, табы |
| `{st.text.body.xs}` | Body | 13px / 20px | 400 (Regular) | Сноски, мелкие описания |
| `{st.text.body.sm}` | Body | 14px / 20px | 400 (Regular) | Описания инпутов, подсказки |
| `{st.text.body.md}` | Body | 16px / 24px | 400 (Regular) | Основной текст, лейблы |
| `{st.text.body.lg}` | Body | 18px / 28px | 400 (Regular) | Лид-параграфы |
| `{st.text.heading.xxs}` | Heading | 20px / 28px | 600 (SemiBold) | Заголовки карточек |
| `{st.text.heading.xs}` | Heading | 24px / 32px | 600 (SemiBold) | Заголовки модулей |
| `{st.text.heading.sm}` | Heading | 28px / 36px | 600 (SemiBold) | Подзаголовки секций |
| `{st.text.heading.md}` | Heading | 32px / 40px | 600 (SemiBold) | Заголовки секций |
| `{st.text.heading.lg}` | Heading | 36px / 44px | 600 (SemiBold) | Заголовки страниц |
| `{st.text.heading.xl}` | Heading | 40px / 48px | 600 (SemiBold) | Главные промо-заголовки |
| `{st.text.display.sm}` | Display | 64px / 72px | 600 (SemiBold) | Hero-числа, промо-баннеры |

---

#### 2.6 Адаптивный Layout (`{layout.*}`)

Адаптивные токены сетки для отзывчивых страниц:
- `{layout.paddingX}` — Горизонтальные поля страницы (`16px` на мобильных, `24px` на десктопе)
- `{layout.paddingY}` — Вертикальные поля страницы (`16px` на мобильных, `24px` на десктопе)
- `{layout.marginX}` — Адаптивные внешние отступы контента
- `{layout.gapX}` / `{layout.gapY}` — Промежутки между колонками и карточками
- `{layout.bleed}` — Компенсационный вылет до краев экрана
- `{layout.opacity.disabled}` — Системная прозрачность заблокированных элементов (`0.38` / `0.5`)

---

#### 2.7 Тени и Элевация (`{st.elevation.*}`)

- `{st.elevation.onLight.focus.sm}` — Тонкое кольцо фокуса контролов (чипы, радио)
- `{st.elevation.onLight.focus.md}` — Стандартное кольцо фокуса (чекбоксы, кнопки, инпуты)
- `{st.elevation.onLight.card.sm}` — Легкая тень карточки
- `{st.elevation.onLight.modal.md}` — Тень всплывающих окон и штор

---

### 3. Синтаксис `properties.json` в C3

Файл `properties.json` в `src/components/Ui/<Component>/properties.json` управляет генерацией SCSS-стилей, TypeScript-типов и Storybook-метаданных.

#### 3.1 Ключевые конструкции и префиксы

- `"main": "{d.<name>}"` — Подключение базовых стилей конструктора (например, `"main": "{d.checkbox}"`, `"main": "{d.button}"`).
- `"{st.<path>}"` / `"{ot.<path>}"` / `"{layout.<path>}"` — Прямое использование токенов дизайн-системы.
- `"comp": { ... , "_type": "var" }` — Локальные CSS-переменные компонента (`--c3-<comp>-<var>`).
- `"{??comp.<var>}"` — Ссылка на локальную CSS-переменную компонента.
- `"#subElement"` — Селектор дочернего BEM-элемента (`.c3-<comp>__<subElement>`).
- `"~modifier"` — Селектор BEM-модификатора (`.c3-<comp>--<modifier>`).
- `"checked"`, `"focus"`, `"hover"`, `"focus-within"`, `"disabled"`, `"readonly"` — Состояния и псевдоклассы.
- `"media|md"`, `"media-max|sm"`, `"container|md"` — Медиа- и контейнерные запросы.
- `"palette-background"`, `"palette-color"`, `"palette-border"`, `"palette-gradient"` — Свойства с автоматической привязкой к динамической палитре.
- `"@@palette": "{palette}"` — Директива генерации палитр компонента.
- `"_category": "style"` — Группировка вариантов в Storybook.
- `"_default": true / "value"` — Значение модификатора по умолчанию.

---

### 4. Динамическая Система Палитр (`@@palette`)

Для поддержки пропса `palette` (например, `<C3Button palette="positive">` или `<C3Checkbox palette="iris">`):

1. **В `properties.json`**:
   - Используйте `palette-background`, `palette-color` или `palette-border` для элементов, которые должны окрашиваться в цвет палитры.
   - В конце файла добавьте директиву `"@@palette": "{palette}"`:

   ```json
   "checked": {
     "#icon": {
       "palette-background": "{st.action.background.color.primary.solid.normal}",
       "border-opacity": "0",
       "hover": {
         "palette-background": "{st.action.background.color.primary.solid.hover}"
       }
     }
   },
   "@@palette": "{palette}"
   ```

2. **Автогенерация через `npx dxt-ui <Component>`**:
   - `styleToken.scss` получает миксины `@include ui.paletteBackground(...)`, `@include ui.paletteColor(...)`.
   - `props.ts` получает типизацию всех 21+ палитр C3 (`propsValues.palette` и `PropsToken.palette`).
   - `*.vue` получает BEM-класс `[`c3-palette c3-palette--${props.palette}`]: inArray(propsValues.palette, props.palette)` в `classesToken`.

#### Доступные палитры:
- **Семантические**: `informative` (синий), `positive` (зеленый), `negative` (красный), `warning` (оранжевый), `neutral` (серый).
- **Декоративные и брендовые**: `jade` (основной брендовый акцент), `carmine`, `iris`, `redfish` (коралловый бренд), `goldenrod`, `asparagus`, `slate`, `gray`, `alpha`, `pistachio`, `mint`, `teal`, `celestial`, `indigo`, `orchid`, `cerise`.

---

### 5. Примеры Реальных Компонентов C3

#### 5.1 `Checkbox/properties.json`
```json
{
  "main": "{d.checkbox}",
  "comp": {
    "size": "{ot.dimension.150}",
    "color": "{st.interaction.border.color.neutral.normal}",
    "_type": "var"
  },
  "#body": {
    "gap": "{st.global.distance.space.inline.lg}"
  },
  "#item": {
    "color": "{??comp.color}"
  },
  "#icon": {
    "circle": "{??comp.size}",
    "background-color": "{st.interaction.background.color.ghost.normal}",
    "border-style": "solid",
    "border-width": "{ot.dimension.12}",
    "border-color": "{??comp.color}",
    "border-radius": "{st.selectable.borderRadius.size.sm}",
    "hover": {
      "background-color": "{st.interaction.background.color.ghost.hover}",
      "border-color": "{st.interaction.border.color.neutral.hover}"
    }
  },
  "#loading": {
    "padding": "{st.global.distance.space.inset.xs}"
  },
  "#label": {
    "font": "{st.text.body.md}"
  },
  "#description": {
    "font": "{st.text.body.sm}",
    "color": "{st.content.foreground.color.neutral.tetriary}"
  },
  "media|md": {
    "comp": {
      "size": "{ot.dimension.125}"
    },
    "#body": {
      "gap": "{st.global.distance.space.inline.md}"
    },
    "#label": {
      "font": "{st.text.body.sm}"
    }
  },
  "focus-within": {
    "#icon": {
      "background-color": "{st.interaction.background.color.ghost.focus}",
      "box-shadow": "{st.elevation.onLight.focus.md}"
    }
  },
  "checked": {
    "comp": {
      "color": "{st.action.foreground.color.onprimary.normal}",
      "_type": "var"
    },
    "#icon": {
      "palette-background": "{st.action.background.color.primary.solid.normal}",
      "border-opacity": "0",
      "hover": {
        "palette-background": "{st.action.background.color.primary.solid.hover}"
      }
    }
  },
  "disabled": {
    "opacity": "{layout.opacity.disabled}"
  },
  "adaptive": {
    "_default": "rightMd"
  },
  "@@palette": "{palette}"
}
```

#### 5.2 `Chip/properties.json`
```json
{
  "main": "{d.chip}",
  "=?icon-factor": "1.20",
  "palette-color": "{st.action.foreground.color.neutral.normal}",
  "border-style": "solid",
  "border-width": "1px",
  "border-radius": "{st.selectable.borderRadius.size.xs}",
  "palette-border": "{st.action.border.color.neutral.subtle.normal}",
  "focus-visible": {
    "box-shadow": "{st.elevation.onLight.focus.sm}"
  },
  "hover": {
    "palette-background": "{st.action.background.color.neutral.subtle.hover}",
    "border-opacity": "0"
  },
  "disabled": {
    "opacity": "0.5"
  },
  "solid": {
    "palette-background": "{st.action.background.color.neutral.subtle.normal}",
    "border-opacity": "0",
    "selected": {
      "color": "{st.action.foreground.color.onprimary.normal}",
      "palette-background": "{st.action.background.color.primary.solid.normal}",
      "hover": {
        "palette-background": "{st.action.background.color.primary.solid.hover}"
      }
    },
    "_type": "state",
    "_category": "style",
    "_default": true
  },
  "size": {
    "xs": {
      "padding": "{st.global.distance.space.inset.xs}",
      "height": "{ot.dimension.125}",
      "font": "{st.text.label.xs}"
    },
    "sm": {
      "padding": "{st.global.distance.space.inset.xl}",
      "height": "{ot.dimension.150}",
      "font": "{st.text.label.sm}"
    },
    "md": {
      "padding": "{st.global.distance.space.inset.2xl}",
      "height": "{ot.dimension.200}",
      "font": "{st.text.label.md}"
    },
    "_default": "md"
  },
  "round": {
    "border-radius": "{st.selectable.borderRadius.size.pill}"
  },
  "@@palette": "{palette}"
}
```

---

### 6. Правила и Антипаттерны

#### ❌ Антипаттерн 1: Хардкод статических значений
```json
// ❌ ЗАПРЕЩЕНО: Сырые пиксели и hex-цвета
{
  "padding": "8px",
  "color": "#333333",
  "border-radius": "6px"
}

// ✅ ПРАВИЛЬНО: Всегда ссылаться на токены системы
{
  "padding": "{st.global.distance.space.inset.md}",
  "color": "{st.content.foreground.color.neutral.primary}",
  "border-radius": "{st.selectable.borderRadius.size.sm}"
}
```

#### ❌ Антипаттерн 2: Ручное редактирование `styleToken.scss`
```scss
// ❌ ЗАПРЕЩЕНО: Править styleToken.scss вручную
// Любые изменения затрутся при следующей генерации!

// ✅ ПРАВИЛЬНО: Менять свойства в properties.json и запускать:
// npx dxt-ui <Component>
```

#### ❌ Антипаттерн 3: CSS-сокращения без разделения свойств
```scss
// ❌ ЗАПРЕЩЕНО: Совмещать border и цвет в одно свойство
border: 1px solid var(--c3-st-content-border-color-neutral-primary);

// ✅ ПРАВИЛЬНО: Разделять структуру и цвет
border-style: solid;
border-width: var(--c3-ot-dimension-6);
border-color: var(--c3-st-content-border-color-neutral-primary);
```

#### ❌ Антипаттерн 4: Прямые `@media` и `@container` запросы
```scss
// ❌ ЗАПРЕЩЕНО: Сырые медиа-запросы в SCSS
@media screen and (min-width: 768px) { ... }

// ✅ ПРАВИЛЬНО: Использовать SCSS-миксины из ui-properties или media|* в JSON
@include ui.mediaMinWidth('md') { ... }
```
