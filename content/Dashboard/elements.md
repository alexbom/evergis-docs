# Элементы

> [!danger] У каждого элемента обязателен `id` = slot-id родителя
> Значение `id` элемента должно совпадать со slot-id, который ожидает контейнер-родитель (`alias`, `chart`, `value`, ...). Неверный slot → элемент не отрисуется. Таблица slot-id и чек-лист — [[authoring|Правила генерации]].

## Обзор

Элементы — «листовые» компоненты, отображающие отдельные значения внутри контейнеров. Регистрируются в `elements/registry.ts` (типобезопасно через `as const satisfies ElementComponentRegistry`) по строковому ключу (`type`). Рендерятся через [[utils|утилиту]] `getRenderElement`.

Все принимают `ContainerProps` (`type`, `elementConfig`, `renderElement`, `style?`). Каждый элемент имеет тройку типов `<Name>Options` / `<Name>Config` / `<Name>Props` (см. [[types#Элементы|сводную таблицу]]). В карточках ниже указан литерал `type` и поля, реально читаемые из `<Name>Options`.

При рендере с `wrap: false` пайплайн передаёт авторский `elementConfig.style` и условное скрытие через `style?: CSSProperties` на существующий корень элемента. Для скалярного содержимого стиль применяется к существующему владельцу слота, если он предусмотрен шаблоном. При `wrap: true` оформление несёт общая обёртка значения. Подробности — [[conditional-formatting|Условное форматирование]].

**Каждый элемент обязан иметь поле `id`** — это **slot** (зарезервированное место) внутри parent-контейнера. Контейнер рендерит конкретный slot через `renderElement({ id: "<slot>" })` и ожидает фиксированные ключи (`alias`, `value`, `chart`, `legend`, `title`, `description`, `bgImage`, `icon`, `units`, ...). Если `id` элемента не совпадает с ожидаемым slot-id контейнера — элемент не отрисуется. Три slot-id универсальны и допустимы у любого контейнера: `title` и `titleIcon` уходят в заголовок, `bgImage` — в слой фона под содержимым (см. [[containers#Универсальные слоты|Контейнеры]]); единственное исключение — `Divider`, у которого фона нет. Таблица slot-id по контейнерам и шапкам — в [[concepts#ID контейнеров и элементов|разделе про id]]. В примерах ниже slot-id выбран под типовой контейнер-родитель.

**Подстановки.** `value`, `defaultValue`, `options.label`, `options.placeholder` и `options.title` любого элемента проходят через резолвер строк конфига (`%filter`, `$dashboard:`, `{attr}`, `%project`, …) при рендере через `getRenderElement` — см. [[concepts#Подстановки в строках конфига|Основные понятия]]. Сами элементы получают уже подставленные строки.

Список `type`-литералов и их `<Name>` (некоторые типы носят имя, отличное от компонента):

| `type` | `<Name>` |
|---|---|
| `button` | `ElementButton` |
| `camera` | `ElementCamera` |
| `chart` | `ElementChart` |
| `tags` | `ElementChips` (исторически `chips`) |
| `control` | `ElementControl` |
| `icon` | `ElementIcon` |
| `image` | `ElementImage` |
| `legend` | `ElementLegend` |
| `link` | `ElementLink` |
| `markdown` | `ElementMarkdown` |
| `modal` | `ElementModal` |
| `slideshow` | `ElementSlideshow` |
| `svg` | `ElementSvg` |
| `table` | `ElementTable` |
| `tooltip` | `ElementTooltip` |
| `uploader` | `ElementUploader` |

---

## ElementButton

**Назначение:** Кнопка для [[actions|Actions]], внешнего обработчика или URL из атрибута объекта. Её же рисуют [[containers#ControlsGroupContainer|ControlsGroupContainer]] и [[containers#TabsContainer|TabsContainer]] — со слитыми наборами вида группы и нажатостью. Также используется внутри [[containers#AddFeatureContainer|AddFeatureContainer]], в слоте `button` у [[containers#ExportPdfContainer|ExportPdfContainer]] / [[containers#TaskContainer|TaskContainer]] и в слотах `submitButton` / `createButton` / `saveButton` / `deleteButton` у [[containers#VoteContainer|VoteContainer]]: вид задаёт элемент, обработчик — контейнер. У AddFeature, ExportPdf и Vote отсутствие соответствующего элемента означает отсутствие кнопки; текст берётся из `value`, а при `null` или отсутствии значения — из `options.title`.

Подписи кнопок AddFeature, ExportPdf, Vote и Task поддерживают стандартные [[concepts#Подстановки в строках конфига|подстановки]] (`%project`, `$dashboard:`, `{attr}`, …); внутри строки DataSource атрибуты берутся из текущей записи.

**Типы:** `type = "button"` · `ElementButtonOptions` (`ConfigButtonOptions & Pick<ConfigOptions, "icon" | "radius" | "title" | "noMargin" | "withDivider" | "width">`) · `ElementButtonProps`. См. [[types#Элементы|сводную таблицу]].

**Props:** `ContainerProps` (без `elementConfig`/`onClick`) + `elementConfig?: ElementButtonConfig` + **`ElementButtonOverrides`** — поведение, которое передаёт контейнер-хозяин:

| Prop | Тип | Описание |
|---|---|---|
| `title` | `string` | Текст кнопки; перекрывает `value` и `options.title` |
| `icon` | `ReactNode` | Готовая иконка (например, спиннер ожидания) |
| `bgColor` | `string` | Цвет кнопки (например, цвет статуса у Task); перекрывает `options.bgColor` |
| `disabled` | `boolean` | Кнопка недоступна; перекрывает `options.disabled` |
| `active` | `boolean` | Нажатый вид `IconButton` — его передаёт группа, когда действия кнопки действуют, а набора «нажатая» нет |
| `onClick` | `VoidFunction` | Обработчик; с ним кнопка рисуется и без ссылки в атрибуте |
| `attributes` | `ClientFeatureAttribute[]` | Атрибуты конкретной записи; при отсутствии берутся из контекста виджета |

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `value` | `string` / `number` | Текст кнопки; `null` или отсутствие значения позволяет использовать `options.title` |
| `attributeName` | `string` | Имя атрибута, содержащего URL для открытия |
| `actions` | `ConfigActionInvocation[]` | Click-вызовы на узле, вне `options`; кнопка с Actions видна и без URL |

**Опции (`options`):** поля [[options#ConfigButtonOptions|ConfigButtonOptions]] + `icon`, `radius`, `title`, `noMargin`, `withDivider`, `width`.

| Опция | Тип | Описание |
|---|---|---|
| `variant` | `"solid" \| "soft" \| "outline" \| "ghost"` | Заливка и обводка. По умолчанию `"solid"` |
| `bgColor` | `string` | Цвет кнопки — произвольный CSS-цвет; перекрывает флаги цвета. У `solid` — заливка, у `soft` — подложка, у `outline` — рамка (при наведении кнопка заливается этим цветом), у `ghost` — текст и подложка наведения. Оттенки наведения и нажатия вычисляются |
| `fontColor` | `string` | Цвет текста и иконки (шрифтовой и SVG по адресу) — во всех состояниях, кроме недоступного: недоступная кнопка серая. Держится и при наведении, поэтому у `outline` должен читаться и на заливке `bgColor` |
| `width` | `CssSize` | Ширина кнопки: число — пиксели, строка — CSS-значение (`"100%"`, `"8rem"`). Высота — из `size`. Перекрывает `width` из `style`, переданного контейнером. С `iconTop` подпись переносится по словам внутри ширины. В ряду [[containers#ControlsGroupContainer\|ControlsGroup]] ширину держит ячейка ряда, в меню свёрнутых кнопок опция не действует |
| `primary`, `secondary`, `error`, `violet` | `boolean` | Флаги цвета (приоритет в этом порядке). Без `bgColor` и флагов — `primary`; нейтральная — `primary: false` |
| `size` | `"small" \| "medium" \| "large" \| "xlarge"` | Высота 24 / 32 / 40 / 48; по умолчанию `"medium"` |
| `shape` | `"square" \| "round"` | Скругление по размеру / пилюля-круг |
| `radius` | `number` | Скругление вручную, px |
| `icon` | `IconTypesKeys` | Иконка кнопки: имя иконки шрифта, а также адрес картинки или идентификатор ресурса. SVG рисуется инлайном и красится цветом текста кнопки, растровая картинка — как есть ([[components#ButtonIcon\|ButtonIcon]]) |
| `iconRight` | `boolean` | Иконка справа от текста |
| `iconTop` | `boolean` | Иконка над текстом, текст по центру с переносом по словам; перекрывает `iconRight` |
| `title` | `string` | Подпись при отсутствии `value` или при `value: null`; поддерживает подстановки |
| `noMargin` | `boolean` | Убрать нижний отступ обёртки узла |
| `withDivider` | `boolean` | Разделитель после узла кнопки |
| `disabled` | `boolean` | Кнопка недоступна: клик и actions не срабатывают |

**Поведение:**
- Приоритет подписи: внешний prop `title` → `value` → `options.title`. Явное `value: ""` сохраняет кнопку без подписи, `value: 0` выводится как «0».
- Общий рендерер применяет корневой `style`, `noMargin` и `withDivider`. Для нативных слотов AddFeature, ExportPdf, Vote и Task это делает [[components#ContainerButton (internal)|ContainerButtonView]]; без явных настроек обёртка не добавляется, раскладка сохраняется.
- Приоритет клика: обработчик Actions → внешний `onClick` → `window.open(url)` из `attributeName`. Без обработчика и строковой ссылки кнопка **не рендерится**.
- Без обработчика и без опций внешнего вида (`ELEMENT_BUTTON_APPEARANCE_KEYS`: `variant`, `bgColor`, `fontColor`, флаги цвета, `size`, `shape`, `radius`, `icon`, `iconRight`, `iconTop`) — прежняя кнопка-ссылка `ImageContainerButton`. `width` к опциям вида не относится и действует на обе кнопки.
- Ширина и `fontColor` ставятся inline-стилем кнопки (`getElementButtonStyle`) поверх `style` контейнера; иконка наследует цвет текста.
- Прежнее имя цвета `color` не поддерживается: кнопка с ним рисуется цветом по умолчанию, валидатор client-new отдаёт ошибку `removed-option`.
- Если задана хоть одна опция внешнего вида или есть обработчик Actions/`onClick` — `IconButton` из `@evergis/uilib-gl` (пропсы собирает `getElementButtonProps` из `elements/ElementButton/utils/`).

```tsx
// кнопка-ссылка
{ id: "button", type: "button", attributeName: "report_url", value: "Открыть отчёт" }

// кнопка-ссылка в виде IconButton
{
  id: "button",
  type: "button",
  attributeName: "report_url",
  value: "Отчёт",
  options: { variant: "soft", size: "small", icon: "download", iconRight: true }
}

// кнопка действия без URL; filter enabled получает boolean
{
  id: "enable", type: "button", value: "Включить",
  actions: [{ type: "setFilters", options: { filters: { enabled: { value: true } } } }]
}
```

---

## ElementCamera

**Назначение:** Галерея снимков с камеры видеонаблюдения. Асинхронно подгружает снимки и таймлайн.

**Типы:** `type = "camera"` · `ElementCameraOptions` · `ElementCameraProps`. См. [[types#Элементы|сводную таблицу]].

**Props (`CameraAttributeProps`):**

| Prop | Тип | Описание |
|---|---|---|
| `type` | `WidgetType?` | Виджет |
| `elementConfig` | `ElementCameraConfig?` | Конфиг камеры |
| `renderElement` | `RenderElementFunction?` | Рендер слотов |
| `style` | `CSSProperties?` | Стиль существующего `AttributeGalleryContainer` |
| `field` | `ReactElement?` | Дополнительный элемент над галереей, внутри `AttributeLabel` |

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `attributeName` | `string` | Имя атрибута, содержащего URL камеры |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `expandable` | `boolean` | Разрешить раскрытие галереи |
| `expanded` | `boolean` | Развёрнута ли галерея по умолчанию |

**Зависимости:** `useCameraAttribute(cameraUrl)` — `galleryImages`, `totalCount`, `isLoadingSnapshot`, `isLoadingTimeline`

**Поведение:** `isLoadingSnapshot` → `LinearProgress`; нет снимков → `NoLiveSnapshot`; есть → `SmallPreview` + `Preview` (галерея)

```tsx
{ id: "value", type: "camera", attributeName: "cameraUrl", options: { expandable: true } }
```

---

## ElementChart

**Назначение:** Обёртка для [[components|компонента]] `Chart`. Получает конфиг через `useWidgetConfig`. Поддерживает вертикальные и горизонтальные столбцы, линии, круговую диаграмму, полосу долей, радар, пузырьковую диаграмму и календарь.

**Типы:** `type = "chart"` · `ElementChartOptions` · `ElementChartProps`.

**Опции (`ElementChartOptions` Pick):**

| Опция | Тип | Описание |
|---|---|---|
| `chartType` | `"bar" \| "line" \| "pie" \| "stack" \| "horizontalBar" \| "radar" \| "bubble" \| "calendar"` | Тип графика. Ниже приведены примеры для слота `chart` в [[containers#ChartContainer\|ChartContainer]] |
| `barLayout` | `"grouped" \| "stacked"` | Для вертикальных столбцов с несколькими сериями. По умолчанию столбцы стоят рядом. При `"stacked"` серии образуют одну стопку на категорию |
| `lineStacked` | `boolean` | Для `line`. При `true` значения последовательно складываются в порядке серий, область между соседними границами получает цвет серии. Одна серия закрашивается до нуля. По умолчанию линии рисуются отдельно |
| `relatedDataSources` | `ConfigRelatedDataSource[]` | Источники и поля серий. `bubble` и `calendar` берут первую запись. Для `bubble` укажите координаты в [[types#ConfigBubble\|ConfigBubble]] |
| `axis` | [[types#ConfigChartAxisOptions\|ConfigChartAxisOptions]] | Настройки осей и сетки для `line`, `bar`, `horizontalBar` и `bubble` |
| `markers` | `BarChartMarker[] \| string` | Маркеры на барчарте (массив или имя датасорса) |
| `showLabels` | `boolean` | У `bar` показывает шкалу значений, если не задано `axis.values.hide` |
| `showMarkers` | `number` | Шаг показа маркеров |
| `showTotal` | `boolean` | Показывать итог. У `horizontalBar` сумма по умолчанию стоит справа от строки. При `false` она доступна в подсказке |
| `totalWord` | `string` | Слово для итога |
| `totalAttribute` | `string` | Имя атрибута для итога |
| `expandable` | `boolean` | Разрешить сворачивание |
| `expanded` | `boolean` | Развёрнут ли по умолчанию |
| `defaultColor` | `string` | Цвет по умолчанию (PieChart-секторов) |
| `dotSnapping` | `boolean` | Привязка к ближайшей точке обычной линии. В режиме серий привязка к категории включается автоматически |
| `height`, `width` | `number` | Размеры тела графика в пикселях (без `fill` контейнера). Дефолты по типу — ниже |
| `radius` | `number` | Радиус PieChart |
| `padding` | `number` | Внутренние отступы |
| `fontColor` | `string` | Цвет текста |
| `angle` | `number` | Угол поворота подписей оси |
| `barWidth` | `number` | Ширина столбца BarChart |
| `cornerRadius` | `number` | Закругление столбцов BarChart |
| `shownItems` | `number` | Сколько записей сначала показать в легенде категорий. Легенды серий, пузырей и календаря показывают все записи |
| `otherItems` | `number` | Сколько категорий оставить до объединения хвоста в «Другое». В режиме серий, у `bubble` и `calendar` ограничение не применяется |

```tsx
{
  id: "chart",
  type: "chart",
  options: {
    chartType: "bar",
    relatedDataSources: [
      { dataSourceName: "floors_ds", attributeName: "count", attributeTitle: "floor", axis: { type: "y" } }
    ],
    axis: {
      categories: { title: { text: "Этаж" } },
      values: { title: { text: "Количество помещений" }, hide: false },
      grid: true
    },
    showTotal: true
  }
}
```

#### Настройка осей и сетки

В `options.axis` задайте подписи по смыслу данных. При смене `bar` на `horizontalBar` подпись «Этаж» переместится вместе с категориями на вертикальную ось, а «Количество помещений» окажется под столбцами.

| Тип диаграммы | `categories` | `values` | Сетка по умолчанию |
|---|---|---|---|
| `bar`, в том числе без `chartType` | X, категории | Y, высота столбцов | Выключена |
| `horizontalBar` | Y, названия строк | X, длина столбцов | Выключена |
| `line` | X, категории | Y, значения серий | Зависит от скрытия шкал в источниках, см. **Оси линейного графика** |
| `bubble` | X, поле `xAttribute` | Y, поле `yAttribute` | Включена |

- `title.text` задаёт подпись оси. Для горизонтальной оси `title.align` принимает `"left"`, `"center"` или `"right"`. Подпись выводит [[containers#ChartContainer|ChartContainer]].
- Для вертикальной оси `title.position` задаёт размещение сбоку (`"side"`) или сверху (`"top"`). Обычно подписи располагаются по центру снизу и сбоку слева. У `bubble` по умолчанию горизонтальная подпись прижата вправо, вертикальная находится сверху.
- `hide: true` убирает деления и значения шкалы. Подпись оси и маркеры остаются. У `bar` шкала значений по умолчанию скрыта, для её показа задайте `values.hide: false`.
- `axis.grid` управляет сеткой независимо от видимости шкал. Например, `grid: true` сохраняет сетку, даже если у обеих осей задано `hide: true`.

Пример для `horizontalBar`. Названия этажей остаются слева, под диаграммой видна подпись единиц измерения без числовой шкалы.

```ts
{
  id: "chart",
  type: "chart",
  options: {
    chartType: "horizontalBar",
    axis: {
      categories: { title: { text: "Этаж", position: "top" } },
      values: { title: { text: "Площадь, м²", align: "right" }, hide: true },
      grid: true
    },
    relatedDataSources: [
      { dataSourceName: "floors_ds", attributeTitle: "floor", attributeName: "area" }
    ]
  }
}
```

#### Совмещение серий

В режиме серий график строит общую ось по исходным ключам категорий в порядке первого появления. Например, серии с ключами «А, Б» и «Б, В» дадут ось «А, Б, В». Отсутствующее значение отображается в подсказке как «нет данных». Обычная линия прерывается на пропуске, а для накопления пропуск даёт нулевой вклад. Подробнее о построении модели — [[utils#buildChartSeriesModel|buildChartSeriesModel]].

В подсказке видны название категории, значения серий и их единицы. `attributeUnits` читается из записи этой серии и категории. Если имя поля не задано, используются единицы из формата атрибута. У вертикальной стопки и линии с накоплением серии перечислены сверху вниз в обратном порядке и показан итог.

#### Геометрия тела по типу

Без `fill` контейнера размеры тела берутся из `width`/`height`, а если они не заданы — из дефолтов типа:

| Тип | Ширина без `width` | Высота |
|---|---|---|
| `pie` | 154 (`DEFAULT_CHART_WIDTH`) | Равна диаметру. `height` на круг не влияет и пустой бокс под ним не создаёт |
| `bar` | По числу категорий: `категории × (barWidth + padding)`, но не меньше 154. Пока данных нет — 300 (`MAX_CHART_WIDTH`) | `height`, по умолчанию 90 |
| `line` | 154 | `height` плюс строка горизонтальных подписей осей |
| `horizontalBar` | По ширине слота, длинные названия переносятся | По содержимому. При ограниченной высоте прокручиваются строки, видимая шкала X остаётся на месте |
| `stack` | `100%` слота | Толщина полосы — `height` |
| `radar` | 154 | Без `height` равна ширине, максимум 500 пикселей |
| `bubble` | 154 | По умолчанию 346 пикселей |
| `calendar` | 154 | По содержимому. При `fill` с заданной высотой контейнера сетка подстраивается под ячейку, при нехватке места появляется прокрутка |

С `fill` контейнера ширина и высота измеряются по ячейке — см. [[containers#Как работает `fill`|Как работает fill]].

#### Горизонтальные столбцы

У `horizontalBar` запись `relatedDataSources` задаёт серию. `attributeTitle` определяет категорию строки, `attributeName` — значение сегмента, `alias` и `axis.color` — имя и цвет в легенде и подсказке. Положительные значения откладываются вправо от нуля, отрицательные — влево. Доля считается от суммы модулей, итог складывается со знаками. Например, для +10 и −3 подсказка покажет 77%, 23% и итог 7. Клик по строке запускает настроенное действие, а при его отсутствии применяет фильтр категории. См. [[actions#Поверхности клика и совместимость|Actions]].

#### Радар

Используйте `radar`, чтобы сравнить несколько объектов по одним и тем же критериям. В примере источник `ratings` содержит по строке на критерий (`criterion`), а поля `north` и `south` хранят оценки двух районов по одной шкале.

Каждая категория образует луч, каждая серия — контур. Задайте хотя бы одну серию и от **3 до 12 разных категорий**. Если категорий меньше или больше либо встречается отрицательное значение, вместо радара появится пояснение. Ноль даёт точку в центре. При пропуске маркер исчезает, контур соединяет соседние известные точки, а подсказка показывает «нет данных».

```ts
{
  id: "chart",
  type: "chart",
  options: {
    chartType: "radar",
    width: 420,
    relatedDataSources: [
      {
        dataSourceName: "ratings",
        attributeTitle: "criterion",
        attributeName: "north",
        alias: "Северный",
        axis: { color: "#2563eb" }
      },
      {
        dataSourceName: "ratings",
        attributeTitle: "criterion",
        attributeName: "south",
        alias: "Южный",
        axis: { color: "#d97706" }
      }
    ]
  }
}
```

#### Пузырьковая диаграмма

У `bubble` каждая строка первого источника задаёт отдельный пузырь. В примере координата X показывает выручку предприятия, Y — прибыль, а площадь пузыря — число сотрудников. Предприятия одной отрасли (`attributeTitle`) получают один цвет.

Задайте поля координат в [[types#ConfigBubble|bubble]] внутри `relatedDataSources[0]`. По обеим осям допустимы нулевые и отрицательные значения. Показатель площади (`attributeName`) должен быть строго положительным. Если хотя бы одно из трёх значений отсутствует или не приводится к конечному числу, строка пропускается.

Подписи осей задаются в `options.axis`. Если они отсутствуют, график использует `bubble.xTitle` и `bubble.yTitle`. Если нет и этих полей, на осях нет названий, а в подсказке видны имена полей координат.

```ts
{
  id: "chart",
  type: "chart",
  options: {
    chartType: "bubble",
    width: 560,
    axis: {
      categories: { title: { text: "Выручка, млн ₽" } },
      values: { title: { text: "Прибыль, млн ₽" } },
      grid: false
    },
    relatedDataSources: [
      {
        dataSourceName: "companies",
        attributeTitle: "industry",
        attributeName: "employees",
        bubble: {
          xAttribute: "revenue",
          yAttribute: "profit",
          sizeTitle: "Число сотрудников"
        }
      }
    ]
  }
}
```

#### Календарь

У `calendar` поле `attributeTitle` первого источника содержит дату, `attributeName` — числовое значение, а `alias` задаёт название показателя в подсказке. Каждая колонка соответствует неделе с понедельника. Календарь охватывает все дни от первой до последней корректной даты.

Например, если за 5 мая поступили две записи со значениями 3 и 4, в ячейке будет 7. День с нулём получит цвет по шкале. День без числовых значений останется серым с пометкой «Нет данных». Правила разбора дат и расчёта шкалы описаны в [[utils#getCalendarItems|getCalendarItems]].

```ts
{
  id: "chart",
  type: "chart",
  options: {
    chartType: "calendar",
    width: 760,
    relatedDataSources: [
      {
        dataSourceName: "requests",
        attributeTitle: "created_at",
        attributeName: "count",
        alias: "Заявки"
      }
    ]
  }
}
```

#### Оси линейного графика

Для `line` общие настройки `options.axis` дополняют параметры каждой серии в `relatedDataSources[].axis` ([[types#ConfigAxis|ConfigAxis]]).

| Поле | Тип | Описание |
|---|---|---|
| `type` | `"x" \| "y"` | Роль источника. По умолчанию `"y"` — источник без явного `type` считается осью значений |
| `side` | `"left" \| "right"` | Сторона шкалы серии, по умолчанию `"left"`. У отдельных линий каждая сторона имеет свой диапазон. При `lineStacked: true` все серии накапливаются по общей левой шкале |
| `color` | `string` | Цвет линии, заливки и метки в легенде |
| `title` | `string` | Для каждой стороны берётся первая непустая подпись серии. Слева приоритет у непустого `options.axis.values.title.text` |
| `hide` | `boolean` | Скрывает шкалу стороны, если так настроены все её серии и не задано `options.axis.values.hide` |

Конфиги, созданные до появления `axis`, хранят те же настройки плоскими полями `chartAxis` / `axisColor` / `hideAxis`. Они помечены `@deprecated`, но продолжают читаться — см. [[utils#resolveAxis|`resolveAxis`]].

Положение обеих подписей задаёт `options.axis.values.title.position`. При `"side"` подписи стоят вертикально по бокам, при `"top"` — над графиком у соответствующего края. Для правой подписи задайте `axis.title` у серии с `side: "right"`.

Если на стороне одна серия с заданным `axis.color`, подпись получает её цвет. В остальных случаях используется `options.fontColor` или `palette.textDisabled`.

**Отступы по макету:**
- вертикальная подпись — колонка по тексту (одна строка — 12px, две — 24px) и 4px до значений шкалы; тело графика между подписями измеряется по факту, поэтому перенос подписи на вторую строку не раздвигает график, а сужает поле;
- подпись центрируется по полю графика, а не по всей высоте вместе с подписями оси X;
- горизонтальная подпись — строка 12px и 9px до верхней линии сетки (значение шкалы выступает над линией, так что до него остаются те же 4px);
- значения шкалы → поле графика — 9px.

Значения шкалы форматируются ещё в генераторе оси (`tickFormat`), до того как d3 измерит ширину шкалы. Раньше текст подменялся после отрисовки, и отформатированное значение (`30` → `30,0`) оказывалось шире замера и заезжало на подпись оси.

**Две шкалы.** Левая и правая шкалы используют общее число делений (`LINE_CHART_Y_TICKS = 4`) и отдельные минимумы (`min`, `rightMin`). Явное `options.axis.values.hide` действует сразу на обе стороны. Если параметр пропущен, видимость каждой стороны зависит от `axis.hide` её серий.

Без явного `options.axis.grid` сетка выключена, если есть левые серии, все они скрывают шкалу, а справа серий нет или все они тоже скрывают шкалу. Чтобы управлять сеткой напрямую, задайте `grid`, как в примере ниже.

```tsx
{
  id: "chart",
  type: "chart",
  options: {
    chartType: "line",
    axis: {
      categories: { title: { text: "Год", align: "left" } },
      values: { title: { text: "Выручка, млн ₽", position: "top" } },
      grid: true
    },
    relatedDataSources: [
      {
        dataSourceName: "revenue_ds", attributeName: "value", attributeTitle: "year", alias: "Выручка",
        axis: { side: "left", color: "#e6007e" }
      },
      {
        dataSourceName: "carbon_ds", attributeName: "value", attributeTitle: "year", alias: "Выработка УЕ",
        axis: { side: "right", color: "#6cc24a", title: "Выработка УЕ в год" }
      }
    ]
  }
}
```

---

## ElementChips

**Назначение:** Теги-чипы, разобранные из строки атрибута по разделителю. Используется для отображения категорий, тегов, статусов.

**Типы:** `type = "tags"` (не `"chips"`) · `ElementChipsOptions` · `ElementChipsProps`. См. [[types#Элементы|сводную таблицу]].

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `attributeName` | `string` | Имя атрибута со строкой тегов |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `separator` | `string` | Разделитель тегов (default: `,`) |
| `bgColor` | `string` | Цвет фона чипов |
| `fontColor` | `string` | Цвет текста чипов |
| `fontSize` | `string` | Размер шрифта чипов |
| `colorAttribute` | `string` | Имя атрибута, определяющего цвет чипа |
| `variants` | `IOption[] \| ChipOption[]` | Готовый набор чипов `{ text, color }`. Если задан и не пуст, значение атрибута не разбирается: выводятся именно эти чипы |

**Поведение:** с непустым `variants` — чипы из него (`text`, `color`); иначе `attribute.value.split(separator)` → массив тегов → `DashboardChip`. Цвет чипа: `color` варианта → значение атрибута `colorAttribute` → `bgColor`.

```tsx
{ id: "value", type: "tags", attributeName: "categories", options: { separator: ";", bgColor: "#e3f2fd", fontColor: "#1565c0" } }
```

---

## ElementControl

**Назначение:** Управляющий элемент для редактирования атрибута объекта (только в FeatureCard). Загружает варианты из источника данных.

**Типы:** `type = "control"` · `ElementControlOptions` · `ElementControlProps`. См. [[types#Элементы|сводную таблицу]].

**Props:** `ContainerProps` (всегда использует `WidgetType.FeatureCard`)

**Опции:**

| Опция | Тип | Описание |
|---|---|---|
| `relatedDataSource` | `string` | Источник данных для вариантов выбора |
| `label` | `string` | Подпись элемента управления |
| `width` | `number` | Ширина элемента в px (уходит в CSS-строку, проценты не поддерживаются). По умолчанию `100%` |
| `placeholder` | `string` | Placeholder |
| `control` | `ConfigControl` | Конфиг контрола: `{ type, targetAttributeName, attributeName, variants, iconAttribute, icon }` |

`ConfigControl.type`: `"dropdown"` \| `"chips"` \| `"checkbox"` \| `"string"` \| `"text"` (`text` — многострочное поле [[containers#Подтипы EditContainer\|`EditText`]], у элемента `control` не используется).

**Иконки вариантов.** `control.iconAttribute` — атрибут записи `relatedDataSource` с иконкой варианта. У `control.variants` иконка берётся из их собственного поля `icon`. `control.icon` — запасная иконка для варианта без своей. Значение — имя иконки шрифта, адрес или идентификатор ресурса картинки (см. [[utils#getOptionIcon|`getOptionIcon`]]). Иконка видна и в списке, и в поле у выбранного значения.

**Поведение:** загружает items из `dataSource`, по выбору вызывает `changeControls({ [targetAttributeName]: value })`. Проверяет `isEditable` из `layerInfo`.

**Значение по умолчанию.** Приоритет: выбор пользователя (`controls[targetAttributeName]`) → значение атрибута объекта → `defaultValue` элемента. `defaultValue` поддерживает подстановки (см. [[concepts#Подстановки в строках конфига|Основные понятия]]), например `"$dashboard:scenario"`. Он фиксируется при открытии карточки — берётся первое непустое значение (хук `useFirstNonEmptyValue` в `ElementControl/hooks`), поэтому смена фильтра дашборда не затирает выбор. В `controls` дефолт не записывается и при сохранении не уходит, пока пользователь не выберет значение сам. `label` и `placeholder` тоже проходят через подстановки.

```tsx
{
  id: "value",
  type: "control",
  defaultValue: "$dashboard:scenario",
  options: {
    relatedDataSource: "statusDs",
    control: { type: "dropdown", targetAttributeName: "status", attributeName: "id" },
    label: "Статус объекта"
  }
}
```

---

## ElementIcon

**Назначение:** Иконка из библиотеки `@evergis/uilib-gl`, из значения атрибута или первое изображение из атрибута-вложения.

**Типы:** `type = "icon"` · `ElementIconOptions` · `ElementIconProps`. См. [[types#Элементы|сводную таблицу]].

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `value` | `IconTypesKeys` | Статическое имя иконки из библиотеки |
| `attributeName` | `string` | Имя атрибута: содержит имя иконки либо, при `subType: Attachments`, список вложений |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `fontSize` | `string` | Размер иконки в px — числовая строка (`"24"`); единицы не указываются, `px` дописывается сам |
| `fontColor` | `string` | Цвет иконки; у иконки-вложения перекрашивает только SVG |

**Поведение:** если указан `attributeName` — берёт значение атрибута как `IconTypesKeys`; иначе `elementConfig.value`. Атрибут ищется среди атрибутов, пришедших в `renderElement` (у DataSource inner-шаблонов — атрибуты текущей записи), с фолбэком на `useWidgetContext`.

**Атрибут-вложение (`subType: Attachments`).** Значение — список файлов (JSON-строка или `Attachment[]`, разбирается `parseAttachments`), поэтому вместо глифа рендерится внутренний `AttachmentIcon`:

- берётся **первое изображение** списка (фильтр `IMAGE_FILE_TYPES` по `mimeType`, как у [[elements#ElementImage|ElementImage]]), остальные файлы пропускаются;
- адрес — `getResourceUrl(link)`: id ресурса разворачивается в `/sp/resources/file/<id>`, внешняя ссылка берётся как есть;
- **SVG** (`image/svg+xml`) рисуется инлайном через `SvgImage` размером `fontSize` и перекрашивается `fontColor` — как [[elements#ElementSvg|ElementSvg]]; внутри плитки его, как и обычный SVG, перекрашивает цвет контейнера;
- **растр** (png/jpg/webp…) грузится с авторизацией (`useFetchImageWithAuth`) и рисуется `<img>` размером `fontSize` × `fontSize` (`object-fit: contain`), без перекраски; в режиме `bigIcon` плитки размер задаёт контейнер (3rem);
- изображений среди вложений нет (пусто, только pdf/docx…) или файл ещё не загружен — элемент не рендерится, глифа `icon_undefined` нет.

Работает для любого слота, который рисует `type: "icon"`, — в первую очередь `icon` и `titleIcon`. В редакторе дашборда настраивается тем же полем «Иконка» → «Из атрибута»: атрибуты-вложения в списке помечены значком вложения.

```tsx
{ id: "icon", type: "icon", value: "star", options: { fontSize: "24", fontColor: "#f39c12" } }

// первое изображение из вложений объекта; SVG перекрашивается в fontColor
{ id: "titleIcon", type: "icon", attributeName: "photos", options: { fontSize: "20", fontColor: "#3b82f6" } }
```

---

## ElementImage

**Назначение:** Изображение из атрибута объекта, файлового ресурса, произвольного URL или вложения. Загружает с авторизацией через [[hooks|хук]] `useFetchImageWithAuth`.

**Типы:** `type = "image"` · `ElementImageOptions` · `ElementImageProps`. См. [[types#Элементы|сводную таблицу]].

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `value` | `string` | Статический URL или путь ресурса |
| `attributeName` | `string` | Имя атрибута, **значение** которого содержит URL изображения (или атрибут-вложение) |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `resourceId` | `string` | Id файлового ресурса — разворачивается в `/sp/resources/file/<id>` |
| `url` | `string` | Адрес картинки; проходит через `getResourceUrl` — `http…` берётся как есть, остальное разворачивается в `/sp/resources/file/<url>` |
| `width` | `CssSize` | Ширина изображения: число — px, строка — любое CSS-значение |
| `height` | `CssSize` | Высота изображения |
| `fit` | `"cover" \| "contain" \| "fill" \| "none" \| "scale-down"` | CSS `object-fit` — как изображение масштабируется внутри своего бокса |

**Поведение:** адрес резолвится в [[utils|`getImageUrl`]] — первый непустой источник выигрывает:

```
options.resourceId → options.url → value → attributeName
```

Все источники проходят через `getResourceUrl` (как и у [[elements#ElementSvg|ElementSvg]]): `http…` берётся как есть, остальное разворачивается в `/sp/resources/file/<url>`. Из значения атрибута берётся первый адрес до разделителя `;`. Если атрибут имеет `subType === Attachments`, строковый канал даёт `null` и картинка грузится каналом вложений (`useAttachmentItems` + `useAttachmentPreviewImages`, берётся первое изображение). Настройки атрибута в слое (`attributesConfiguration.attributes[].icon`) элемент `image` **не читает** — это источник только для `attributeIcon` у [[elements#ElementSvg|ElementSvg]]. Если адреса нет — элемент не рендерится. Размеры собираются через [[utils|`getWrapperSizeStyle`]] и уходят в CSS; в HTML-атрибут `width` попадает только числовое (пиксельное) значение.

SVG-ресурс отображается как обычная картинка (`<img>`), без перекраски — для inline-SVG с управлением цветом есть [[elements#ElementSvg|ElementSvg]].

```tsx
// статический URL
{ id: "image", type: "image", value: "https://example.com/pic.png", options: { width: 200 } }

// универсальный слот фона контейнера: слой под содержимым, `fit` перебивает дефолтный cover
{ id: "bgImage", type: "image", value: "https://example.com/bg.png", options: { fit: "cover" } }

// из атрибута объекта, вписать в бокс без искажений
{ id: "image", type: "image", attributeName: "photoUrl", options: { width: "100%", height: 160, fit: "cover" } }

// готовый адрес из конфига
{ id: "image", type: "image", options: { url: "https://example.com/logo.png", width: 24, height: 24 } }

// файловый ресурс по id
{ id: "image", type: "image", options: { resourceId: "3f1c...", width: 48 } }
```

---

## ElementLegend

**Назначение:** Легенда чарта. Отображает список элементов с цветовой меткой и подписью. Берёт данные из `useChartData` по `chartId`.

**Типы:** `type = "legend"` · `ElementLegendOptions` · `ElementLegendProps`. См. [[types#Элементы|сводную таблицу]].

**Props:** `ContainerProps` + `element: ConfigContainerChild`

**Опции:**

| Опция | Тип | Описание |
|---|---|---|
| `chartId` | `string` | `id` дочернего элемента-чарта, к которому привязана легенда |
| `twoColumns` | `boolean` | Отображать легенду в две колонки |
| `relatedDataSources` | `ConfigRelatedDataSource[]` | Источники данных (для line-чарта — оси Y). Имя записи в легенде берётся из `alias`, цвет метки — из `axis.color` |
| `fontSize` | `string` | Размер шрифта элементов легенды |
| `column` | `boolean` | Направление записей: `false` — в ряд, `true` — столбиком. Не задано — легенда сама по себе идёт столбиком, а внутри [[containers#ChartContainer\|ChartContainer]] раскладку выбирает контейнер (под графиком — в ряд, сбоку — столбиком). Явная опция перебивает выбор контейнера |

Легенда читает `chartType` у элемента, на который указывает `chartId`. У `radar`, `horizontalBar`, линейной стопки и у графиков `bar` и `line` с несколькими сериями в легенде видны серии в порядке `relatedDataSources`. Имя берётся из `alias` или `attributeName`, цвет совпадает с цветом серии. У обычной линии с одной серией легенда показывает ось Y, а у `pie` и `bar` с одной серией — категории. Если у графика задан `expanded`, легенда видна, пока график развёрнут.

У `bubble` легенда показывает каждую категорию один раз и поясняет, какой показатель задаёт площадь пузыря. У `calendar` первая запись обозначает дни без данных, за ней идут диапазоны от меньших значений к большим. Диапазоны не реагируют на клик.

Легенда серий служит для чтения. Фильтр или действие по категории запускается кликом по самому графику, например по строке `horizontalBar`. Когда легенда показывает категории, клики используют действия связанного элемента `chart`. Его действия перекрывают действия `ChartContainer`, а пустой `chart.actions: []` отключает наследование. Синтетическая запись «Другое» пропускается. См. [[actions#Поверхности клика и совместимость|Поверхности клика]].

```tsx
{ id: "legend", type: "legend", options: { chartId: "chart", twoColumns: false, fontSize: 12 } }
```

Легенда в ряд вне контейнера графика:

```tsx
{ id: "legend", type: "legend", options: { chartId: "chart", column: false } }
```

---

## ElementLink

**Назначение:** Ссылка из значения атрибута. Внешние ссылки (`http...`) открываются в новой вкладке, внутренние — через `LocalLink` (popover со ссылкой и копированием).

**Типы:** `type = "link"` · `ElementLinkOptions` · `ElementLinkProps`. См. [[types#Элементы|сводную таблицу]].

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `attributeName` | `string` | Имя атрибута, содержащего URL |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `simple` | `boolean` | Простой `<a>` без стилизации |
| `title` | `string` | Статический текст ссылки (вместо URL из атрибута) |

**Поведение:** `attribute.value` → `getResourceUrl` → если начинается с `http` → `ExternalLink`; иначе → `LocalLink`.

```tsx
{ id: "value", type: "link", attributeName: "docUrl", options: { simple: true, title: "Документация" } }
```

---

## ElementMarkdown

**Назначение:** Рендеринг Markdown-контента с поддержкой раскрытия по длине. Полезен для описаний объектов, инструкций.

**Типы:** `type = "markdown"` · `ElementMarkdownOptions` · `ElementMarkdownProps`. См. [[types#Элементы|сводную таблицу]].

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `value` | `string` | Статический Markdown-контент |
| `attributeName` | `string` | Имя атрибута, содержащего Markdown-текст |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `expandLength` | `number` | Число символов до скрытия текста. `0` = не скрывать |
| `noMargin` | `boolean` | Убрать внешний margin обёртки |
| `typography` | `MarkdownTypography` | Пер-тег типографика: `{ h1..h6, p, li, code }` → `{ fontSize, lineHeight, fontWeight, letterSpacing, textTransform, marginTop, marginBottom }`. Незаданные теги/свойства берут дефолт `MarkdownWrapper` (см. [[types#Типографика markdown\|Типы]]) |

**Поведение:** контент из `elementConfig.value` или `attributes[attributeName].value`. Рендерит через `react-markdown` с `rehype-raw`, `rehype-sanitize` (схема расширена — разрешён атрибут `style`), `remark-gfm`. При `expandLength > 0` и превышении длины показывает `LegendToggler` «Подробнее» / «Свернуть».

```tsx
{
  id: "value",
  type: "markdown",
  attributeName: "description",
  options: {
    expandLength: 300,
    typography: {
      h1: { letterSpacing: "-0.02em" },
      h2: { fontSize: "1.25rem", marginBottom: "0.5rem", letterSpacing: "0.2em", textTransform: "uppercase" },
      p: { fontSize: "0.875rem", lineHeight: "1.4" }
    }
  }
}
```

---

## ElementModal

**Назначение:** Иконка-кнопка, открывающая общий диалог с конфигом из массива `config.modals[]` по `id`.

**Типы:** `type = "modal"` · `ElementModalOptions` · `ElementModalProps`. См. [[types#Элементы|сводную таблицу]].

**Props:** `type` (по умолчанию `WidgetType.Dashboard`), `elementConfig?: ElementModalConfig`, `attributes?: ClientFeatureAttribute[]`. Явные атрибуты сохраняют запись, из которой открыто окно.

**Опции:**

| Опция | Тип | Описание |
|---|---|---|
| `modalId` | `string` | **Обязательный.** ID модала из `config.modals` |
| `icon` | `IconTypesKeys` | Иконка кнопки (default: `"new_window"`) |

**Поведение:** находит `ConfigModal` по `modalId` и вызывает менеджер `useWidgetModals`. Сама иконка больше не владеет `Dialog`: содержимое через `ContainerChildren` рендерит общий `WidgetModalHost`. Заголовок (`ConfigModal.options.title`) проходит через подстановки строк конфига так же, как подписи элементов (см. [[concepts#Подстановки в строках конфига|Основные понятия]]). Нужен штатный Dashboard/FeatureCard-провайдер с менеджером окон.

**Открытие:** ElementModal и openModal Action используют общий WidgetModalHost: один диалог на modalId. Повторное открытие обновляет атрибуты/результат задачи/параметры. Заголовок, содержимое и запросы получают контекст этого открытия. При закрытии/смене контекста дальнейшие callback модалки прекращаются.

**Условное скрытие:** `WidgetModalHost` передаёт `isOpen={visible}` в `Dialog` из `@evergis/uilib-gl`. Видимость из conditional formatting управляет открытием и закрытием окна вместе с подложкой.

**Источники модалки (`dataSources`):** библиотека лениво загружает их в области окна и обновляет по фильтрам, карте и autoSync. Запросы прежнего открытия не могут перезаписать новое. Источники страницы/корня с таким же именем сохраняют приоритет. Новые окна передают onModalToggle metadata managed:true, чтобы client-new не выполнял второй запрос без контекста. Подробнее: [[actions]] и [[setup#Подключение Actions]].

**Загрузка:** общий host показывает `DashboardLoading`, когда собственные источники окна ещё загружаются и ни один их результат не пришёл (`isLoading && !loaded.length` у [[hooks#useModalSources / useModalAutoSync (internal)|useModalSources]]). Загрузка страницы не блокирует окно. При наличии результатов содержимое остаётся; данные обновляются по ключу резолвленного запроса, `debounce` и autoSync. Поздние ответы закрытого/заменённого открытия не применяются.

**Раскладка окна (по макету):** отступ окна `3rem` сверху, по бокам и снизу (`MODAL_PADDING`), зазор заголовок → содержимое `2rem`, скругление `borderRadius.large` (0.75rem), тень `0 0.1875rem 0.3125rem rgba(0,0,0,.15)`. Заголовок — Regular 24/28 (`fonts.standard` + размер), цвет `palette.textPrimary`; крестик — глиф 1rem в правом верхнем углу строки заголовка. Область содержимого держит `scrollbar-gutter: stable` — место под скроллбар зарезервировано всегда, и его появление не дёргает окно; правый отступ содержимого уменьшен на ширину скроллбара client-new (`MODAL_SCROLLBAR_WIDTH` = 0.75rem), чтобы край контента совпадал с крестиком. Прямые дети модалки, как и дети страницы, оборачиваются карточкой `ContainerWrapper` (`ContainerChildren isMain`); `noBorders` снимает с неё только тень и отступ, поэтому модалка отдельно делает её фон прозрачным и убирает `backdrop-filter` — иначе поверх шапки под каждым ребёнком лежала бы белая размытая подложка.

**Слоты модалки (прямые дети `children`):**

| slot-id | Где рисуется |
|---|---|
| `titleIcon` | иконка перед текстом заголовка, отступ 0.5rem — как у заголовка контейнера |
| `bgImage` | картинка фона шапки (`type: "image"`: URL в корневом `value`, `attributeName` или `options.resourceId`); геометрию и якорь задаёт `options.header`, масштаб — собственный `options.fit` (по умолчанию `cover`) |

Оба слота берутся **только из прямых детей** модалки (`MODAL_SLOT_IDS`): обычный `renderElement` ищет `id` по структурному поддереву (`findDashboardNode`), и `titleIcon`/`bgImage` вложенного контейнера всплыл бы в заголовок модалки. Поэтому `hooks/useModalContent` строит отдельный `renderSlot`, который видит только слоты модалки. В тело (`ContainerChildren`) слоты не попадают — они в `NON_TRACK_SLOT_IDS`.

Оба рендера получают `onContainerChange` хоста как `onChange`, как и рендер страницы: сетка с `editMode` в теле окна отдаёт правки наружу, и хост сохраняет их в `config.modals`. Окно при каждом открытии собирается из конфига заново, поэтому правка, которую хост не сохранил, после переоткрытия пропадает. См. [[setup#Сохранение изменений раскладки|Подключение]].

**Фон шапки (`options.header`, `ConfigModalHeaderOptions`):** абсолютный слой под заголовком и содержимым (`components/ModalHeaderBackground`) — раскладку окна не сдвигает; окно — хост слоя (`position: relative` + `isolation: isolate`), фон заголовка uilib-gl прозрачен. Слой рисуется, если задан `gradient`, `overlay` или есть слот `bgImage`; иначе в DOM ничего нет. Порядок снизу вверх: градиент → картинка `bgImage` → `overlay`; маска `bottomBlur` ложится на слой целиком.

| Опция | Тип | Описание |
|---|---|---|
| `gradient` | `boolean` | Градиентный рисунок из шапки карточки (`headers/assets/header-gradient.png`), растянут по ширине (`cover`, прижат к верху) |
| `height` | `number` | Высота шапки от верхнего края окна, px. По умолчанию 82px (`MODAL_HEADER_HEIGHT`) |
| `withPadding` | `boolean` | Отступ 0.5rem сверху и по бокам, скругление `borderRadius.medium`; нижний край шапки остаётся на `height` |
| `bottomBlur` | `boolean` | Растворение книзу — до прозрачного к 95% высоты. **По умолчанию включено**, `false` выключает |
| `bgPosition` | `"left" \| "right" \| "top" \| "bottom"` | Якорь картинки `bgImage` (`object-position`), по умолчанию центр. При `cover` в низкой шапке заметны в основном `top`/`bottom`; «картинка прижата к краю» — `fit: "contain"` у слота + `bgPosition: "right"`. Без слота `bgImage` — предупреждение валидатора `orphan-option` |
| `overlay` | `string` | CSS `background` поверх картинки: цвет или градиент. Работает и без картинки (заливка шапки) |

**Конфигурация модалки (`config.modals[]`, `ConfigModal`; поля `options.*` — `ConfigModalOptions`):**

| Поле | Тип | Описание |
|---|---|---|
| `id` | `string` | ID модалки, на который ссылается `ElementModal.options.modalId` или `openModal.options.modalId` |
| `options.title` | `string` | Заголовок диалога |
| `options.maxWidth` | `string` | CSS `max-width` диалога |
| `options.minWidth` | `string` | CSS `min-width` диалога |
| `options.minHeight` | `string` | CSS `min-height` диалога |
| `options.header` | `ConfigModalHeaderOptions` | Фон шапки — см. выше |
| `dataSources` | `ConfigDataSource[]` | Источники только этой модалки — грузятся при открытии, а не со страницей |
| `actions` | `ConfigActionDefinition[]` | Локальный реестр определений, перекрывающий одноимённые Actions страницы/корня |
| `children` | `ConfigModalContentItem[]` | Содержимое модалки (рендерится через `ContainerChildren`) и слоты `titleIcon` / `bgImage`. Элемент — узел конфига (`ConfigContainerChild`) или ссылка `ConfigModalContentRef` (`{ containerId }`) на существующий узел: [[utils#getRenderElement\|getRenderElement]] рисует найденный по `id` узел. Ссылкой считается объект без `templateName`, `type` и `children` |

```tsx
// Кнопка-открытие в children контейнера
{ id: "open_details", type: "modal", options: { modalId: "detailsModal", icon: "info" } }

// Сама модалка — на корневом уровне config
modals: [
  {
    id: "detailsModal",
    options: { title: "Подробности", maxWidth: "800px", minHeight: "400px" },
    // Грузится при открытии модалки, а не вместе со страницей
    dataSources: [{ name: "sales", layerName: "sales_layer" }],
    children: [
      {
        id: "sales_chart", templateName: "Chart",
        children: [{ id: "chart", type: "chart", options: {
          chartType: "bar",
          relatedDataSources: [{ dataSourceName: "sales", attributeTitle: "product", attributeName: "total" }]
        } }]
      },
      { id: "txt", type: "markdown", attributeName: "description" }
    ]
  },
  {
    id: "forestModal",
    options: {
      title: "Лесные насаждения",
      // Шапка 114px с картинкой, затемнённой сверху
      header: {
        height: 114,
        withPadding: true,
        overlay: "linear-gradient(180deg, rgba(17, 37, 47, 0.5) 0%, rgba(17, 37, 47, 0) 100%)"
      }
    },
    children: [
      { id: "titleIcon", type: "icon", value: "tree" },
      { id: "bgImage", type: "image", value: "https://example.com/forest.png" },
      { id: "txt", type: "markdown", attributeName: "description" }
    ]
  },
  {
    id: "gradientModal",
    // Только градиент из шапки карточки — без картинки
    options: { title: "Доступные мне", header: { gradient: true } },
    children: [{ id: "txt", type: "markdown", attributeName: "description" }]
  }
]
```

---

## ElementSlideshow

**Назначение:** Слайдшоу изображений с поддержкой полноэкранного просмотра. Может использовать источник данных или атрибут объекта.

**Типы:** `type = "slideshow"` · `ElementSlideshowOptions` · `ElementSlideshowProps`. Локальный тип — `DashboardSlideshowProps` (Pick от `ElementSlideshowProps`) в `elements/ElementSlideshow/types.ts`.

**Props (`DashboardSlideshowProps`):**

| Prop | Тип | Описание |
|---|---|---|
| `config` | `ConfigContainer?` | Конфиг виджета |
| `elementConfig` | `ElementSlideshowConfig?` | Конфиг слайдшоу |
| `type` | `WidgetType?` | Виджет |
| `renderElement` | `RenderElementFunction?` | Рендер слотов |
| `style` | `CSSProperties?` | Стиль существующего `SmallPreviewContainer` |

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `attributeName` | `string` | Имя атрибута, содержащего URL изображений (через разделитель) или вложения (`subType: Attachments`); с `relatedDataSource` — имя поля записей источника с URL |

**Опции (`options`, `ElementSlideshowOptions` Pick):**

| Опция | Тип | Описание |
|---|---|---|
| `relatedDataSource` | `string` | Источник данных с изображениями: URL берутся из поля `attributeName` его записей |
| `expandable` | `boolean` | Разрешить сворачивание |
| `expanded` | `boolean` | Развёрнут ли по умолчанию |
| `controls` | `ConfigControl[]` | Маппинг полей источника на поля слайдшоу; `controls[0].attributeLink` включает режим вложений |

**Поведение:** если атрибут — вложение (`subType: Attachments`) или у `controls[0]` задан `attributeLink` — показываются изображения из вложений (`useAttachmentItems`, фильтр `IMAGE_FILE_TYPES`). Иначе, если `relatedDataSource` → из features датасорса; иначе `getSlideshowImages({ element, attribute })`. Открывает `Preview` галерею по клику.

```tsx
{ id: "slideshow", type: "slideshow", attributeName: "photos", options: { relatedDataSource: "photosDs", expandable: true } }
```

---

## ElementSvg

**Назначение:** SVG-изображение, загружаемое по URL. Поддерживает три источника URL: атрибут объекта, иконка слоя, статическое значение.

**Типы:** `type = "svg"` · `ElementSvgOptions` (`fontColor` + `NumericSizeOptions`) · `ElementSvgProps`. См. [[types#Элементы|сводную таблицу]].

**Props:** `ContainerProps` + опционально `layerInfo`, `attributes`

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `attributeIcon` | `string` | Имя атрибута, из **настроек** которого берётся иконка (`icon.resourceId \|\| icon.url` в `attributesConfiguration` слоя) |
| `attributeName` | `string` | Имя атрибута, **значение** которого содержит URL SVG |
| `value` | `string` | Статический путь к SVG-ресурсу |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `width` | `number` | Ширина, px |
| `height` | `number` | Высота, px |
| `fontColor` | `string` | Цвет заливки SVG (через CSS `color`) |

**Поведение:** [[utils|`getSvgUrl`]]`({ elementConfig, layerInfo, attributes })` → `getResourceUrl(url)` → `SvgImage`. Порядок источников — первый непустой выигрывает: `attributeIcon` → `attributeName` → `value`. Разбор `attributeIcon` вынесен в утилиту [[utils|`getAttributeIconUrl`]] (читает `icon` из `attributesConfiguration` слоя).

```tsx
{ id: "icon", type: "svg", attributeName: "iconUrl", options: { width: 32, height: 32, fontColor: "#2980b9" } }
```

---

## ElementTable

**Назначение:** Представление структурированных данных таблицей — единственный поддерживаемый вид для [[containers#StructuredDataContainer|StructuredDataContainer]]. Данные, схему и колбэки правки берёт из контекста родительского контейнера, поэтому вне него не рендерится.

**Типы:** `type = "table"` · `ElementTableOptions` · `ElementTableProps`. См. [[types#Элементы|сводную таблицу]].

**Props:** `ElementTableProps` (`ContainerProps` с `elementConfig: ElementTableConfig`)

**Slot-id:** `data` — единственное место, где элемент работает.

**Блокировка на время сохранения.** Пока идёт цепочка сохранения через actions (`event: "save"`), контекст контейнера выставляет `locked`, и все ячейки таблицы только на чтение, даже при включённом `editMode` (редактор доступен при `canEdit && !locked`).

**Колонки — это видимая часть схемы контейнера** (`attributesDescription`): сколько атрибутов описано и в каком порядке, столько колонок и в том же порядке, без скрытых (`hidden: true`). Своего отбора у представления нет — состав колонок правится схемой контейнера, а не опциями элемента. Скрытый атрибут выпадает только из колонок (`useTableView`): контекст контейнера отдаёт его строке, и [[actions|Actions]] строки получают его значение наравне с видимыми.

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `sort` | `boolean` | Разрешить сортировку кликом по заголовку: по возрастанию → по убыванию → исходный порядок. Сортировка локальная и только визуальная — в фильтр уходит исходный порядок строк |
| `editOnly` | `boolean` | Оставить только правку существующих строк: кнопки «Добавить» и колонки удаления не будет. Поверх `editMode` контейнера — без правки убирать нечего |
| `width` | `CssSize` | Ширина САМОЙ ТАБЛИЦЫ. Задана — колонки встают по содержимому, предел ячейки снимается, лишнее уходит в горизонтальную прокрутку таблицы. Не путать с `width` отдельной колонки — он живёт в описании атрибута ([[containers#StructuredDataContainer\|attributesDescription]]) |
| `height` | `CssSize` | Высота САМОЙ ТАБЛИЦЫ: строки прокручиваются внутри неё, шапка липнет к верху. Только конкретные единицы — процент не разрешается |

**Редакторы ячеек по типу атрибута:** `String` → `Input`, `Int32`/`Int64`/`Double` → `NumberInput`, `Boolean` → `Checkbox`, `DateTime` → `DatePicker`. Редактор появляется при трёх условиях сразу: у контейнера включён `editMode`, атрибут помечен `isEditable`, тип редактируем. `isEditable` берётся от источника только там, где в него и пишут: у [[containers#StructuredDataContainer|источника без слоя]] его запрет не действует, и колонку закрывает лишь `attributesDescription`. Атрибут любого другого типа показывается только на чтение, даже с `isEditable: true`; логическое значение и на чтение рисуется галкой, но неактивной.

**Только правка (`editOnly`).** Ячейки правятся как обычно, а состав строк закрыт: ни кнопки «Добавить», ни колонки удаления. Нужен таблицам, строки которых задаёт не пользователь, — источник или значение фильтра, а в дашборде уточняются только значения. Опция объявлена у представления, но разбирает её [[containers#StructuredDataContainer|контейнер]]: кнопку добавления рисует он, а право удаления раздаёт представлению вместе с остальным контекстом — так значение читается один раз, и кнопке с колонкой не на чем разойтись. Пока черновик чист, панель под таблицей не рендерится вовсе: класть в неё нечего.

**Ширина колонки.** Колонка с `width` в описании атрибута получает ровно эту ширину в пикселах: она ставится инлайном на каждую ячейку колонки сразу тремя пределами (`width`, `min-width`, `max-width`), потому что раскладка таблицы автоматическая и одной `width` для неё мало — это лишь пожелание. Значением каждого предела идёт переменная колонки с запасным значением из конфига: пока перетаскивания нет, работает запасное. Колонки без `width` остаются на попечении раскладки. Заголовок узкой колонки обрезается многоточием, а место под значок сортировки не сжимается — иначе длинный псевдоним выдавил бы значок за край ячейки.

**Ручное изменение ширины (`resizable`).** У каждой ячейки такой колонки — и в шапке, и в каждой строке — есть ручка на правой границе. Тот же компонент и тот же жест, что двигают границы ячеек сетки дашборда: пользователю это одно действие, оно выглядит одинаково и работает там, где на границу навели, а не только в первой строке. Ручка прозрачна, заходит на содержимое по три пикселя с каждой стороны границы, а сама цветная линия появляется только при наведении и во время перетаскивания. Помечена тем же маркером, что и ручки сетки, поэтому нажатие на ней не начинает перетаскивание ячейки, в которой лежит таблица.

Жест общий (`useResizeDrag`): снимок на нажатии, предпросмотр прямо в DOM на движении, запись результата один раз на отпускание. Мышь при этом ведут по документу, поэтому отпускание за пределами окна тоже завершает жест. Стартовая ширина берётся с той ячейки, за границу которой потянули, а не из конфига: у колонки без `width` её выбрала раскладка, и тянуть надо от того, что видно. Уже 48 px колонка не ужимается.

Ширина колонки считается по ВНЕШНЕМУ краю ячейки (`box-sizing: border-box`): жест меряет её именно так, и без этого первый же шаг перетаскивания прибавлял бы к колонке её поля — 16 px у заголовка. Клик, которым заканчивается перетаскивание, гасится: мышь отпускают уже за пределами ручки, браузер шлёт `click` их общему предку, и без этого жест заканчивался бы сортировкой по колонке (в сетке — сменой выделения ячейки).

Предпросмотр идёт переменными `--table-col-<индекс>` на самой таблице, а ячейки колонок берут из них все три предела ширины — то есть шаг жеста меняет свойства одного узла, ровно как сетка меняет свой шаблон треков. На время жеста фиксируются ВСЕ колонки, а не только та, которую тянут: раскладка таблицы автоматическая, и без этого соседние перераспределялись бы на первом же шаге, дёргая таблицу в начале перетаскивания. По той же причине в состояние на отпускании уходят ширины всех колонок — иначе соседи прыгнули бы обратно. Растянутые ширины живут только в рантайме и перебивают конфигурационные: обратно в конфиг они не пишутся, а разрешение тянуть от `editMode` не зависит.

**Перенос текста (`multiline`).** Значение переносится по словам вместо обрезки многоточием, и строка таблицы растёт под содержимое. Перенос разрешён и посреди слова: колонка бывает уже одного длинного слова (ссылка, артикул), и без этого оно вылезло бы за заданную ширину, сделав её бессмысленной. Переключается на всех трёх видах ячейки сразу — тексте только на чтение, кнопке закрытой правки и невидимой копии под редактором, — иначе высота ячейки менялась бы от входа в правку.

**Многострочный ввод (`control: "textarea"`).** Только у строковой колонки без списка: у числа и даты опция ни на что не влияет, а цвет, вложения и список разбираются раньше. Колонка всегда переносит значение по словам (как с `multiline`) и вдобавок сохраняет переносы строк самого значения (`white-space: pre-wrap`, проп `$lineBreaks` у `cellWrapMixin`), иначе набранные через `Enter` строки слились бы в одну. Редактор — `Textarea` из uilib-gl в `CellTextareaField`. Высоту ему задаёт невидимая копия под ним: в правке она повторяет набранное, а не отформатированное значение, с пробелом в конце (без него перенос строки в самом конце не дал бы новой строки в копии) и растит строку таблицы по мере ввода. Поэтому отступы, рамка, шрифт и высота строки у поля ровно как у копии, а собственной прокрутки у поля нет.

**Колонка цвета (`colorPicker`).** Ветка стоит раньше разбора типа: значение строковое и по типу от обычного не отличается, цветом его делает только опция в схеме. На чтение — плашка цвета плюс само значение текстом; плашка повторяет маркер легенды графика, чтобы цвет всюду обозначался одинаково. Строка, которую `Color` не разобрал, показывается без плашки. С `editMode` контейнера и `isEditable` атрибута на месте плашки стоит `ColorPicker` из `@evergis/uilib-gl` с прозрачностью; в черновик уходит hex — `#rrggbb`, а при альфе меньше единицы `#rrggbbaa`. У пустой ячейки палитра открывается на чёрном: своего значения там ещё нет, а `Color` без валидной строки не собрать.

**Колонка со списком (`variants` / `relatedDataSource`).** Ветка стоит сразу после цвета и раньше разбора типа: вводить можно только то, что в списке, поэтому редактор у колонки свой, какой бы ни был тип. Готовый список (`listOptions`) и контрол приносит схема представления из контекста контейнера — ячейка источники сама не ищет. `DropdownCell` (`control: "dropdown"`, по умолчанию) живёт на том же `useCellEditing`, что и остальные редакторы: вне фокуса — подпись выбранного пункта, на фокус — `Dropdown` с поиском. Своего «открыться сразу» у `Dropdown` нет, поэтому `useDropdownAutoOpen` на входе в правку кликает по его полю — иначе список раскрывался бы вторым кликом, а с Tab-а ещё и Enter-ом. Значения пунктов `Dropdown` сравнивает строго и только строками, поэтому значения передаются ему строками, а выбранное возвращается исходным значением пункта; выбор закрывает правку (`close` из `useCellEditing`). `ChipsCell` (`control: "chips"`) — ряд `CustomChip` фильтра-чипсов, видимый всегда: клик пишет значение, клик по выбранному — `null`; без права правки клики гасятся, а указатель у кнопок обычный. Совпадение значения с пунктом сравнивается строками (`isSameListValue`): у варианта из конфига значение бывает строкой, а в числовой ячейке лежит число.

**Колонка вложений (`subType: "Attachments"`).** Ветка срабатывает раньше разбора типа: тип у атрибута строковый, вложениями его делает уточнение в схеме, и без этого в ячейке оказался бы сырой JSON. В черновик значение кладётся строкой JSON, а не массивом: тип ячейки не должен меняться от самой правки.

Сама ячейка показывает один файл — значок типа и имя, — а несколько схлопывает в строку со значком `link` и счётчиком («Объектов: 3»). Иначе не выйдет: колонка таблицы узкая, а файлов у объекта бывает полтора десятка. Клик по одиночному файлу на чтении открывает галерею (`Preview` со скачиванием), клик по счётчику разворачивает список в поп-апе. На правку поп-ап открывает любой клик по ячейке, в том числе по пустой: другого места, откуда добавить первый файл, у колонки нет. Удаление единственного файла при этом осталось в самой ячейке — корзина рядом с именем, поп-ап ради него не нужен.

В поп-апе стоит тот же набор, что у [[containers#AttachmentContainer|контейнера вложений]], собранный из его же компонентов: `AttachmentsHeader` с подписью колонки, счётчиком и переключателем «плитка / список», `AttachmentsGrid`/`AttachmentsList`, `ShowMoreButton` и `AddButton`. Видимых файлов сразу три, вид по умолчанию — список; обе величины зашиты константами и опциями не выносятся — поп-ап у колонки один на все таблицы. Кнопка добавления и корзины у файлов появляются только с `editMode` контейнера и `isEditable` атрибута. Величины у поп-апа свои, с макета, и переопределены в его `styled.ts`, а не в компонентах контейнера — вложения в карточке объекта от них не меняются: ширина `19.5rem` и поля `1.25rem`, значок файла `1rem`, имя `1rem` цветом `primary`, дата `0.75rem`, переключатель вида `0.875rem`, «Показать ещё» серое (`textSecondary`) со значком `expand` (проп `iconKind` у `ShowMoreButton`, по умолчанию `arrow_down`).

Источников добавления три, все — готовые части контейнера вложений. «С компьютера» грузит файл через `api.file.upload` в папку из `parentResourceId` атрибута и ограничивает выбор его же `fileExtensions`. «Из каталога» зовёт колбэк [[setup|`selectAttachmentsFromCatalog`]] виджета; не выдан — пункт недоступен. «По ссылке» открывает `AttachmentLinkDialog`. Настройки загрузки живут у описания атрибута, а не у контейнера: своего узла-элемента с опциями у колонки нет, зато колонок вложений в таблице может быть несколько, и складывать их файлы в одно место незачем.

**Стиль значений (`style`).** Шрифт колонки из описания атрибута идёт инлайном на ячейку, поверх её ширины: своих размеров у стиля нет, поэтому раскладку колонки он не трогает.

**Значок сортировки не двигает таблицу.** Пока `sort` включён, место под него в заголовке занято всегда — сам значок только прячется. Иначе он менял бы ширину колонки, появляясь и исчезая, и таблицу дёргало бы на каждый клик по заголовку, вместе с телом (по замеру — колонки уезжают на 3–16 px). Оба направления рисуются значком в `1rem`, поэтому переключение asc/des ширину тоже не трогает.

**Формат значения.** Вне фокуса ячейка всегда показывает значение через `stringFormat` (`formatAttributeValue`), редактор подставляется на фокус — иначе форматирование пришлось бы дублировать внутри инпута. Пустые ячейки при сортировке всегда внизу, независимо от направления.

**Правку открывает фокус.** Ячейка вне правки — кнопка, и она же таб-стоп: Tab по таблице ставит курсор сразу в поле нужной ячейки, отдельный `Enter` не нужен, а из открытой ячейки Tab идёт в следующую, закрывая предыдущую. `Enter` и `Escape` закрывают редактор, но фокус оставляют на ячейке — иначе он падал бы в `body` и следующий Tab пошёл бы с начала страницы; с закрытой ячейки `Enter` открывает поле снова. Поэтому состояний у ячейки три, а не два: закрыта, закрыта под фокусом (вышли по `Enter`/`Escape`) и открыта — без среднего возврат фокуса на кнопку тут же открывал бы правку заново. Действие по умолчанию у закрывающего `Enter` гасится: что нажать, браузер смотрит уже после обработчиков, а к этому моменту в фокусе стоит кнопка ячейки, и правка открылась бы тем же нажатием. В многострочном поле (`textarea`) `Enter` и `Shift+Enter` переносят строку, а закрывает правку `Ctrl+Enter` (на macOS `Cmd+Enter`) или `Escape`.

Колонки с `isEditable: false` Tab пропускает — таб-стопа у них нет. Логическая колонка зависит от версии `@evergis/uilib-gl`: пока её `Checkbox` прятал свой инпут атрибутом `hidden`, тот выпадал из таб-порядка и галка правилась только мышью; после фикса (инпут не скрыт, а прозрачен и вынесен из потока) колонка проходится Tab-ом, переключается пробелом, а фокус видно по рамке вокруг галки.

**Ширина ячейки при правке.** Редактор кладётся поверх невидимой копии значения: копия остаётся в потоке и держит ширину колонки прежней, а поле ввода занимает ровно ширину ячейки (собственная ширина инпута по содержимому снимается `min-width: 0`). Без этого таблица дёргалась бы на каждый вход в правку — контролы uilib по умолчанию просят ~14rem.

**Выход из правки — клик снаружи**, а не `blur`: `DatePicker` уводит фокус из поля уже на клике по иконке календаря, и по `blur` редактор закрывался бы раньше, чем календарь успевал открыться. Слушается `mousedown` на документе, клики внутри `#portal-root` (там живут выпадающие слои uilib, включая календарь) считаются «своими». С клавиатуры уход виден по `relatedTarget` события `focusout`: фокус ушёл на соседнюю ячейку — правка закрыта, фокус «в никуда» (внутренности `DatePicker`) уходом не считается.

**Дата и время.** Выбор времени в `DatePicker` включается, только если время есть в `stringFormat.format` (`hh:mm…`) — иначе правилось бы то, чего в ячейке не видно. `DatePicker` повторяет текущее значение на каждый уход фокуса из поля, поэтому повтор отбрасывается сравнением по моменту времени — иначе строка помечалась бы изменённой от одного лишь открытия календаря. Пропы `withTime`/`withHeader` передаются явно: `DatePicker` из `@evergis/uilib-gl` добирает дефолты через лодашевый `defaults(props, …)`, который пишет прямо в объект пропсов, а React в dev-режиме его замораживает — без явных пропов рендер падает с «Cannot add property withTime, object is not extensible».

**Собственный бокс таблицы.** `width`/`height` здесь — размер САМОЙ ТАБЛИЦЫ, а не контейнера: она получает собственный скролл-контейнер, и то, что в него не влезло, прокручивается внутри. Размеров нет — бокса нет: таблица растёт под содержимое, а лишнее, как и раньше, прокручивает область представления контейнера (`options.width`/`height` [[containers#StructuredDataContainer|контейнера]] отмеряют место всему контейнеру, вместе с заголовком и панелью кнопок).

Что меняет каждый из размеров:

- **`width`** — колонки перестают втискиваться в выданную ширину и встают по содержимому (`width: max-content`), предел ячейки в `20rem` снимается, значения не режутся многоточием. Иначе вышла бы бессмыслица: бокс с прокруткой при обрезанных значениях. При fill-ширине (`"100%"`) бокс вдобавок получает `contain: inline-size` — без этого процент от раскладки, которая меряет себя содержимым (ряд плиток, трек `auto`), вырождается в `auto`, и таблица распирает её изнутри.
- **`height`** — строки прокручиваются внутри бокса, липкая шапка липнет к его верху, а заголовок контейнера и панель кнопок остаются на месте. Только конкретные единицы (`240`, `"14rem"`, `"50vh"`): между областью представления и таблицей стоит блочная обёртка элемента с высотой `auto`, и процент в ней не разрешается. «Занять всю выданную высоту» — это `height` контейнера, в том числе `"100%"` для трека сетки.

Один заданный размер включает прокрутку по обеим осям — `overflow-x: auto` с `overflow-y: visible` в CSS невозможен.

**Липкая шапка прозрачна.** Своего фона у неё нет и быть не может: контейнер красится цветом из конфига, и закрашенная шапка осталась бы прямоугольником чужого цвета, как только этот цвет поменяли. Строки под неё не заезжают потому, что тело таблицы отсекается (`clip-path`) ровно на то, на сколько шапка его накрыла: низ шапки минус верх тела. Разница считается по факту, а не по величине прокрутки, поэтому одинаково работает и когда прокручивает собственный бокс таблицы, и когда её прокручивает область представления контейнера.

```tsx
{ id: "data", type: "table", options: { sort: true, width: "100%", height: "14rem" } }
```

---

## ElementTooltip

**Назначение:** Иконка с всплывающей подсказкой при наведении. Текст берётся из атрибута или статического значения.

**Типы:** `type = "tooltip"` · `ElementTooltipOptions` · `ElementTooltipProps`. См. [[types#Элементы|сводную таблицу]].

**Поля конфига (корневой уровень `ConfigContainerChild`):**

| Поле | Тип | Описание |
|---|---|---|
| `value` | `string` | Статический текст тултипа |
| `attributeName` | `string` | Имя атрибута, содержащего текст тултипа |

**Опции (`options`):**

| Опция | Тип | Описание |
|---|---|---|
| `icon` | `IconTypesKeys` | Иконка (default: `"question"`) |

```tsx
{ id: "value", type: "tooltip", attributeName: "hint", options: { icon: "info" } }
```

---

## ElementUploader

**Назначение:** Компонент загрузки файлов на сервер. После загрузки может обновить значение фильтра для перезапроса данных.

**Типы:** `type = "uploader"` · `ElementUploaderOptions` · `ElementUploaderProps`. См. [[types#Элементы|сводную таблицу]].

**Опции:**

| Опция | Тип | Описание |
|---|---|---|
| `fileExtensions` | `string` | Допустимые файлы через запятую, как в атрибуте `accept`: расширения (`".csv"`, можно без точки) и MIME-типы (`"application/pdf"`, `"image/*"`); регистр не важен (default: `".txt,.csv,.py"`). Неподходящие файлы при выборе и перетаскивании отбрасываются с уведомлением: их имена и допустимые форматы (`dashboard:uploadUnsupported`, `dashboard:uploadUnsupportedHint`) |
| `multiSelect` | `boolean` | Разрешить загрузку нескольких файлов |
| `compact` | `boolean` | Компактный вид: зона загрузки в одну строку высотой `2rem`, одиночный файл — строкой вместо карточки |
| `parentResourceId` | `string` | ID родительского ресурса (папка на сервере) |
| `icon` | `IconTypesKeys` | Иконка зоны загрузки (default: `"upload"`) |
| `title` | `string` | Текст зоны загрузки (default: «Перетащите файл или нажмите, чтобы выбрать», ключ `dashboard:uploadTitle`) |
| `filterName` | `string` | Имя фильтра, в который уходят id загруженных файлов |

**Вид:** два режима, полный (по умолчанию) и компактный (`compact: true`).

- **Без `multiSelect`** пустой элемент — пунктирная зона загрузки. Загруженный файл её заменяет: в полном виде карточкой с крупной иконкой формата и статусом «Загружено», в компактном — строкой на сплошном фоне. Пока файл не удалён, второй не загрузить ни кликом, ни перетаскиванием. Из нескольких перетащенных файлов берётся первый подходящий.
- **С `multiSelect`** зона остаётся наверху, под разделителем растёт список файлов: иконка формата, имя цветом ссылки. Новые файлы добавляются в конец.
- Пока файл грузится или удаляется, вместо иконки формата крутится серый спиннер, имя приглушено, корзины нет: отмены загрузки api не умеет, а повторный клик по корзине второй запрос не отправит.
- Корзина появляется при наведении на строку или карточку и при фокусе с клавиатуры; на устройствах без hover видна всегда.
- Клик по имени загруженного файла (или Enter/пробел на нём — имя доступно с клавиатуры) открывает `Preview` из uilib-gl: картинки показываются, прочие файлы — иконкой формата со скачиванием (через `api.catalog.getFile`, как у [[containers#AttachmentContainer|вложений]]). Клики по списку файлов внутри зоны диалог выбора файла не открывают.

**Поведение:** каждый файл грузится через `api.file.upload` (с перезаписью) отдельно: строка появляется сразу, а сбой одного файла убирает только его строку и показывает уведомление (`dashboard:uploadError`) с именем файла. Повторно загруженный одноимённый файл приходит тем же ресурсом и заменяет свою прежнюю строку. Файл, брошенный мимо зоны (на карточку одиночного файла), игнорируется. В `filters[filterName]` через `changeFilters` уходит массив `resourceId` **только загруженных** файлов: загружающиеся в него не попадают, и фильтр меняется лишь при смене состава загруженных. Удаление — через `api.file.deleteResource`; если сервер отказал, строка остаётся и показывается уведомление (`dashboard:uploadDeleteError`) с именем файла. Список файлов живёт в состоянии элемента и после перезагрузки страницы из значения фильтра не восстанавливается.

```tsx
{
  id: "uploader",
  type: "uploader",
  options: {
    fileExtensions: ".csv,.xlsx",
    filterName: "dataFile",
    parentResourceId: "upload_folder_id",
    multiSelect: true,
    compact: true
  }
}
```

В [[containers#UploadContainer|UploadContainer]] элемент лежит в слоте `uploader`, поэтому и `id` у него `"uploader"`.

---

## Связанные разделы

[[containers|Контейнеры]] | [[concepts|Основные понятия]] | [[hooks|Хуки]] | [[options|Опции]] | [[types|Типы]]

## Actions элементов

Поле `actions?: ConfigActionInvocation[]` на узле поддерживают `icon`, `svg`, `image`, `link`, `button` и кликабельные части `chart`. Обработчик ближайшего элемента подавляет родительское действие. Actions заменяют старый переход `ElementLink`; без Actions прежнее поведение сохраняется. `ElementButton` с Actions видна без URL и внешнего `onClick`. Элементы внутри повторяемых строк получают атрибуты этой строки. См. [[actions|Actions]].

Для `legend` исполняются Actions связанного графика. `table` получает действия строк от [[containers#StructuredDataContainer|StructuredDataContainer]], а не из собственного конфига; в режиме редактирования строки и их вложенные элементы не запускают Actions. `modal` открывает окно через общий менеджер и не является произвольной click-привязкой Actions.
