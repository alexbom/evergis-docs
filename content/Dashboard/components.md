# Компоненты

## Обзор

Переиспользуемые React-компоненты из `components/`. Используются внутри контейнеров, элементов и шапок. Props этих компонентов не входят в типизированные реестры `ContainerComponentRegistry`/`ElementComponentRegistry` (см. [[types|Типы]]) — это внутренние компоненты, не зарегистрированные в registry.

---

## AddButton

**Назначение:** Общая на весь дашборд кнопка «добавить»: серая скруглённая, со значком и подписью. Экспортируется одним styled-компонентом `AddButtonRow` (обёртка над `IconButton` из `@evergis/uilib-gl`) — вложения ([[containers|`AttachmentContainer`]]) и таблица структурированных данных ([[containers|`StructuredDataContainer`]]) добавляют одинаковой кнопкой, разница только в значке.

**Props:** собственных нет — принимает пропсы `IconButton` (`icon`, `onClick`, `children` как подпись).

Размеры сняты с макета: высота 24, поля 10, просвет между значком и подписью 6, значок и подпись по 14. Значок приглушён цветом иконки, подпись остаётся `textPrimary`.

```tsx
<AddButtonRow icon="plus" onClick={onAdd}>{t("addRow")}</AddButtonRow>
```

---

## AddFeatureButton

**Назначение:** Прежняя кнопка добавления объекта на слой карты. Пока остаётся в публичном барреле `components/index.tsx`, но [[containers#AddFeatureContainer|AddFeatureContainer]] её больше не использует: дочерние конфиги кнопок рендерятся через **ContainerButton**.

**Props:**
| Prop | Тип | Default |
|---|---|---|
| `title` | `string?` | — |
| `icon` | `IconTypesKeys?` | `"feature_add"` |
| `layerName` | `string?` | — |
| `geometryType` | `OgcGeometryType \| EditGeometryType?` | — |

> Логика `useFeatureCreator` закомментирована, текущий обработчик — no-op.

```tsx
<AddFeatureButton icon="feature_add" title="Добавить объект" layerName="myLayer" />
```

---

## ButtonIcon

**Назначение:** Иконка [[elements#ElementButton|ElementButton]] по адресу картинки или идентификатору ресурса (`options.icon`, не имя иконки шрифта). SVG загружается с токеном, рисуется инлайном и красится текущим цветом текста кнопки — следует её состояниям; растровый файл рисуется как есть. Квадрат 1rem; размер иконок группы (`iconSize`) меняет только его.

**Props:**
- `url: string` — готовый адрес картинки (после `resolveIconValue`).

```tsx
<IconButton icon={<ButtonIcon url="/sp/resources/file/3f9c…" />}>Отчёт</IconButton>
```

---

## Chart

**Chart** отображает диаграмму по `options.chartType`. `useChartLayout` выбирает режим серий и рассчитывает размеры, `useChartPresentation` готовит подписи, маркеры и подсказки. Доступные действия по клику зависят от вида диаграммы. См. [[actions#Поверхности клика и совместимость|Actions]].

**Props (`ChartProps`):**
| Prop | Тип |
|---|---|
| `config` | `ConfigContainer` |
| `element` | `ConfigContainerChild` — конфиг чарт-элемента |
| `elementConfig` | `ConfigContainerChild` |
| `type` | `WidgetType` |
| `renderElement` | `RenderElementFunction` |
| `style` | `CSSProperties?` — стиль существующего корня графика: `ChartWrapper` вне fill, `ChartFillMeasure` при fill |

**Зависимости внутренних хуков:** [[hooks|хуки]] `useChartData`, `useChartChange`, `useChartAxisTitles`, `useChartAxisTickFormat`, `useWidgetContext`, `useGlobalContext`, `useResizeBox` (в fill-режиме — ячейка; при вертикальных подписях осей — тело между ними). Для сегмента, пузыря или дня календаря используется `useChartActions`, для категории в режиме серий — `useChartCategoryActions`. Оба сохраняют исходное имя и запись независимо от форматированной подписи.

**Режим `fill`:** читается из контекста `FillContext`, который выставляет `ChartContainer`. При `fill` обёртка `ChartFillMeasure` измеряет ячейку через `useResizeBox`. У `horizontalBar` она также измеряет доступную высоту при заданной высоте контейнера вне `fill`. Подробно — [[containers#Как работает fill|ChartContainer]].

**Подписи осей (`line`):** компонент рисует подписи осей Y вокруг тела графика — вертикально по бокам (`axis.titlePosition: "side"`) либо строкой над телом (`"top"`). Разметка подписей — внутренние компоненты `AxisTitlesTop` и `AxisTitleSideSlot` (`components/Chart/components/AxisTitles.tsx`). Ширина вертикальной подписи зависит от числа строк текста, поэтому тело между подписями (`LineChartBody`) измеряется `useResizeBox`, а не вычисляется. Высота строки горизонтальных подписей известна заранее и вычитается из тела только в fill-режиме (вне fill обёртка честно растёт на эту строку). См. [[elements#Оси линейного графика|ElementChart]].

**Положение поля графика (`line`):** после отрисовки d3 компонент сообщает контейнеру отступы поля (области линий и сетки) через `ChartPlotContext` — в `customize` по `xScale.range()` и offset-размерам тела. По ним [[containers#ChartContainer|ChartContainer]] выравнивает подпись оси X и легенду. Без контейнера провайдера нет, и отчёт не отправляется.

**Поля SVG (`line`):** снизу резервируется полоса под подписи оси X (`LINE_CHART_LABEL_MARGIN`), сверху — выступ верхнего деления шкал (`Y_AXIS_LABEL_OVERHANG`): d3 центрирует подпись деления на линии сетки, и в fill `overflow: hidden` у `ChartFillMeasure` срезал бы её наполовину. Добавленное сверху поле компенсируется в `xAxisPadding` — `draw.ts` вычитает верхнее поле и из нижней границы поля графика.

**Поля SVG (`bar`):** при видимых значениях шкалы (`showLabels`) сверху и снизу резервируется тот же выступ (`Y_AXIS_LABEL_OVERHANG`). Барчарт обёрнут в `BarChartContainer` с `overflow-x: hidden` — из-за него и по вертикали содержимое не `visible`, и без резерва крайние деления (например, «0» внизу) срезались наполовину даже вне fill. Поле добавляется только внутри SVG, внешние размеры обёрток не меняются.

**Виды диаграмм**

- `bar` — `BarChartView` для одного ряда данных. При двух и более осях значений `MultiBarChartView` рисует столбцы рядом (`grouped`) или стопкой (`stacked`).
- `line` — `LineChartView`. Обычные линии сохраняют пропуски между категориями в режиме серий. При `lineStacked: true` области показывают накопление по общей левой шкале.
- `pie` — PieChart из `@evergis/charts`
- `stack` — `StackBar`, одна полоса с долями.
- `horizontalBar` — `HorizontalBarChartView`, отдельная строка сегментов на категорию. Шкала X остаётся видимой при прокрутке строк.
- `radar` — `RadarChartView` строит контуры серий по общим категориям. Сектор и подпись луча выбирают одну категорию.
- `bubble` — `BubbleChartView` рисует крупные пузыри первыми, чтобы мелкие оставались видны поверх них.
- `calendar` — `CalendarChartView` раскладывает дни по неделям. Шаг сетки меняется от 12 до 24 пикселей.

Примеры настройки см. в [[elements#Радар|описании радара]], [[elements#Пузырьковая диаграмма|пузырьковой диаграммы]] и [[elements#Календарь|календаря]].

### ChartWrapper

Обёртка с loading skeleton и размерами (`width`, `height`). Принимает также `style?: CSSProperties`, применяемый к `ChartWrapperContainer` поверх рассчитанных `width`/`height`, и `onClick?: MouseEventHandler<HTMLDivElement>`: кликабельный график останавливает всплытие до Action родительского контейнера.

---

## ChartLegend

**Назначение:** Показывает категории, серии или диапазоны значений. У `bubble` выводит все категории и подпись площади из `bubble.sizeTitle` или `attributeName`.

**Props:**
| Prop | Тип |
|---|---|
| `data` | `PieChartDisplayedData` |
| `loading` | `boolean` |
| `chartElement` | `ConfigContainerChild?` |
| `twoColumns` | `boolean` |
| `column` | `boolean?` — записи столбиком (`true`) или в ряд (`false`); не задано — раскладку выбирает контейнер |
| `fontSize` | `string \| number` |
| `type` | `WidgetType` |
| `seriesOnly` | `boolean?` — показать все серии или диапазоны календаря без обработки кликов по записям |
| `style` | `CSSProperties?` — стиль корневого `Flex` легенды |

Запись легенды категорий вызывает [[hooks#useChartActions (internal)|useChartActions]] связанного элемента `chart`. `rawName` сохраняет ключ фильтра при форматировании подписи. Синтетическая запись «Другое» и легенда обычной линии пропускают клик. При `seriesOnly` легенда выводит все серии или диапазоны календаря без фильтрации и кнопки раскрытия. Клик по такой легенде не всплывает к контейнеру.

---

## ConditionalSlot (internal)

**Назначение:** Хелперы стиля и видимости слотов для [[conditional-formatting|условного форматирования]]. Компонента в папке нет — только `components/ConditionalSlot/utils.ts`; в публичном барреле `components/index.tsx` не экспортируется. Шаблоны применяют результат к своим **существующим** обёрткам слотов (`ContainerAlias`, `ContainerValue`, `ContainerUnits`, `ProgressTotal`, ...), поэтому для `visibility`/`style` слота новых DOM-обёрток не появляется.

**Функции:**

| Функция | Сигнатура | Что возвращает |
|---|---|---|
| `getSlotVisibilityStyle` | `(node, ...ids) => CSSProperties` | `{ display: "none" }`, если среди детей `node` есть слоты с этими `id` и **все** они скрыты (`visibility: false`), иначе `{}`. Сворачивает общую обёртку группы слотов (например, строку `value` + `units`), не размонтируя содержимое |
| `getSlotStyle` | `(node, id) => CSSProperties` | Авторский `style` слота плюс стиль его видимости. Для скалярного слота: значение рендерится без обёртки элемента, поэтому стиль несёт обёртка-владелец |
| `getSlotOwnerStyle` | `(node, id, value: ReactNode) => CSSProperties` | Выбор между двумя первыми: `value` — React-элемент (свой корень уже несёт стиль) → `getSlotVisibilityStyle`; скаляр → `getSlotStyle` |

Видимость читается через `isConditionallyVisible`, стиль скрытия — через `getConditionalVisibilityStyle` (см. [[conditional-formatting#Типы и чистые функции|Условное форматирование]]).

**Используется в:** [[containers|контейнерах]] `Camera`, `Chart`, `DataSourceProgress`, `Edit`, `Filters`, `Icon`, `Image`, `OneColumn`, `Progress`, `RoundedBackground`, `Slideshow`, `TwoColumn`; [[headers|шапках]] `FeatureCardBackgroundHeader` (слот `icon`) и `FeatureCardSlideshowHeader` (слот `slideshow`); компонентах **ContainerBackground** (слот `bgImage`) и **HiddenTitleItems**.

```tsx
// Внутренний код шаблона: строка «значение + единицы» схлопывается, только когда скрыты оба слота
<ContainerValue style={getSlotVisibilityStyle(elementConfig, "value", "units")}>
  {renderElement({ id: "value" })}
  <ContainerUnits style={getSlotStyle(elementConfig, "units")}>{units}</ContainerUnits>
</ContainerValue>
```

---

## ContainerBackground

**Назначение:** Фоновое изображение контейнера — универсальный слот `bgImage`. Рендерит ребёнка со слотом `bgImage` внутри абсолютного слоя `ContainerBackgroundLayer`, который лежит **под** содержимым контейнера. Слота нет в конфиге — в DOM не появляется ничего: ни обёртки, ни пустого слоя.

**Props (`ContainerBackgroundProps` = `Pick<ContainerProps, "elementConfig" | "renderElement">`):**
| Prop | Тип | Описание |
|---|---|---|
| `elementConfig` | `ConfigContainerChild?` | конфиг контейнера — в нём ищется ребёнок с `id: "bgImage"` |
| `renderElement` | `RenderElementFunction?` | рендер слота; вызывается как `renderElement({ id: "bgImage", wrap: false })` |

**Требование к хосту.** Ставится **первым** ребёнком корня контейнера, и корень обязан быть хостом слоя: `bgImageHostMixin` + проп `$hasBgImage`. У контейнеров на [[hooks|`useContainerRoot`]] / `useWrapperSize` признак приходит готовым в пропсах корня; те, что ставят `id`/`style` руками, берут его хуком [[hooks|`useBgImageHost`]].

**Как устроен слой (`ContainerBackgroundLayer`, пропсы `BgImageLayerProps`):** `position: absolute; inset: 0; z-index: -1; overflow: hidden; border-radius: inherit; pointer-events: none`, вложенная `img` — `object-fit: cover`. Отрицательный `z-index` ложится под содержимое хоста, но поверх его фона, только внутри собственного stacking-контекста (`isolation: isolate` в миксине) — без изоляции слой ушёл бы под фон ближайшего предка-контекста и пропал.

**`options.outflow` читает слой, а не хост.** Флаг приходит пропом `$outflow` и меняет `inset` на `-1.5rem -1.5rem 0` (`BG_IMAGE_OUTFLOW`): картинка вытекает по бокам и вверх, вниз — никогда, иначе она наползала бы на следующий контейнер колонки. Раскладка хоста при этом не меняется: слой абсолютный, содержимое остаётся в своих границах. `1.5rem` — ровно `padding` карточки контейнера (`ContainerWrapper`), поэтому картинка дотягивается до краёв колонки дашборда.

Парная опция `options.innerPadding` живёт на хосте, а не на слое: она приходит пропом `$innerPadding` и даёт корню `padding: 1rem` (`CONTAINER_INNER_PADDING`) — см. [[hooks|`useBgImageHost`]].

Наличие слота определяет [[utils|утилита]] `hasContainerBgImage`. Полное описание механики — в [[concepts#Универсальные слоты и фон контейнера|Основных понятиях]].

```tsx
<ContainerRoot {...root}>
  <ContainerBackground elementConfig={elementConfig} renderElement={renderElement} />
  <ExpandableTitle ... />
  <ContainerChildren ... />
</ContainerRoot>
```

---

## ContainerButton (internal)

**Назначение:** Кнопка действия контейнера с оформлением [[elements#ElementButton|ElementButton]] и стандартными [[concepts#Подстановки в строках конфига|подстановками строк конфига]]. Используется в [[containers#AddFeatureContainer|AddFeatureContainer]], [[containers#ExportPdfContainer|ExportPdfContainer]] и [[containers#VoteContainer|VoteContainer]], а также в [[containers#TaskContainer|TaskContainer]] (слот `button`). Лежит в `components/ContainerButton/index.tsx`; в публичном барреле `components/index.tsx` не экспортируется.

**Props:** `ElementButtonProps` (см. [[elements#ElementButton|ElementButton]]). Основные:

| Prop | Тип | Описание |
|---|---|---|
| `type` | `WidgetType?` | Виджет; по умолчанию `WidgetType.Dashboard` |
| `elementConfig` | `ElementButtonConfig?` | Конфиг дочерней кнопки: `id`, `type: "button"`, `value`, `options` |
| `attributes` | `ClientFeatureAttribute[]?` | Явные атрибуты для подстановок и Actions |
| `onClick` | `VoidFunction?` | Обработчик действия контейнера |
| `disabled` | `boolean?` | Блокировка кнопки на время операции или при невалидной форме |

Внутренний хук `hooks/useContainerButtonConfig.ts` вызывает [[utils#resolveElementStrings|resolveElementStrings]] с источниками [[hooks#useConfigStringSources|useConfigStringSources]]. Приоритет атрибутов: явно переданные `attributes` → атрибуты текущего Action-узла → атрибуты виджета. Поэтому `{name}` внутри записи DataSource подставляет имя записи, а не объекта карточки. Текст берётся из `value`, а при `null` или отсутствии значения — из `options.title`. Хук также используется кнопкой Task до вычисления текста и иконки по статусу.

`ContainerButtonView.tsx` рисует уже обработанную кнопку и применяется всеми четырьмя нативными контейнерами. Он использует общую утилиту `formatElementValue` для корневого `style`, `options.noMargin` и `options.withDivider`. Обёртка добавляется только при явном `style` / `noMargin` или `withDivider: true`; без этих настроек раскладка прежних слотов сохраняется. Task передаёт сюда свои текст, иконку, цвет и блокировку по статусу.

Далее применяется поведение [[elements#ElementButton|ElementButton]]: настроенные `elementConfig.actions` имеют приоритет над переданным `onClick`. Для штатного экспорта или голосования оставляйте Actions у кнопки незаданными.

```tsx
// Внутренний код библиотеки, внутри провайдера виджета
<ContainerButton
  type={type}
  elementConfig={{ id: "button", type: "button", value: "Скачать {name}", options: { icon: "download" } }}
  disabled={loading}
  onClick={onExport}
/>
```

---

## ContainerChildren

**Назначение:** Рендерит список дочерних элементов контейнера. Исключает универсальные слоты, которые контейнер читает по `id` сам (`NON_TRACK_SLOT_IDS` — `title`, `titleIcon`, `bgImage`), проверяет `hideIfEmptyDataSource`.

**Props (`ContainerChildrenProps`):**
| Prop | Описание |
|---|---|
| `type` | `WidgetType` |
| `items` | `ConfigContainerChild[]` |
| `elementConfig` | `ConfigContainerChild?` |
| `isColumn` | `boolean?` |
| `isMain` | `boolean?` |
| `renderElement` | `RenderElementFunction` |

При `isMain` оборачивает каждый item в `ContainerWrapper > DashboardWrapper`.

---

## Dashboard (главный)

**Назначение:** Корневой компонент виджета. Управляет отображением лоадера и рендерит `PagesContainer`.

**Props:** `{ type?: WidgetType, noBorders?: boolean }`

**Логика:**
- `useDataSourceLoading(type) || isDiffPage` → `<DashboardLoading />`
- Иначе → `<PagesContainer type={type} noBorders={noBorders} />`

```tsx
<Dashboard type={WidgetType.Dashboard} />
```

---

## DashboardCheckbox

**Назначение:** Стилизованный чекбокс для Dashboard. В режиме просмотра (без `onChange`) выводит локализованную метку «Да»/«Нет», в режиме редактирования — `CardCheckbox`.

**Props:**
| Prop | Тип |
|---|---|
| `title` | `ReactElement \| string` |
| `checked` | `boolean` |
| `onChange` | `VoidFunction?` |

---

## DashboardHeader

**Назначение:** Точка входа для шапки дашборда. Resolves тип шапки через `getDashboardHeader(currentPage.header.templateName)`.

**Props:** нет (данные из контекста)

```tsx
<DashboardHeader />
```

---

## DataSourceError

**Назначение:** Заглушка при ошибке загрузки датасорса (features === null).

**Props:** `DataSourceErrorProps` (`components/DataSourceError/types.ts`):

| Prop | Тип | Описание |
|---|---|---|
| `name` | `string` | Имя шаблона в тексте заглушки («Блок "…" не загружен») |
| `id` | `string?` | Идентификатор корня — тот же, что у рабочего контейнера |
| `data-id` | `string?` | `id` узла конфига |
| `data-templatename` | `string?` | `templateName` узла |
| `style` | `CSSProperties?` | Авторский `style` узла |

Тип — `Pick<WrapperRootProps, "id" | "data-id" | "data-templatename" | "style">` плюс `name`. Заглушка встаёт на место корня контейнера и несёт его идентификаторы, поэтому на месте вызова достаточно спреда `root` из [[hooks#useContainerRoot|useContainerRoot]]: из него берутся только идентификаторы и `style`, а размеры (`$sizeCss`) и фон корня не применяются. Так заглушку зовут `ChartContainer`, `DataSourceContainer`, `DataSourceProgressContainer`, `StructuredDataContainer` и `VoteContainer`.

```tsx
const { root } = useContainerRoot({ elementConfig });

if (dataSource && !dataSource.features) {
  return <DataSourceError name={elementConfig.templateName} {...root} />;
}
```

---

## DropdownResultOptions

**Назначение:** Значение в поле `Dropdown` из uilib-gl — передаётся в его проп `renderResultOptions`. Повторяет встроенную отрисовку uilib и добавляет к ней `prefix` опции. Встроенная показывает у выбранного значения только шрифтовую `icon`, поэтому иконка-картинка из `prefix` без этого компонента видна лишь в раскрытом списке. Используется в [[containers#FiltersContainer|`dropdown`-фильтре]], [[containers#EditContainer|EditDropdown]] и [[elements#ElementControl|ElementControl]] вместе с [[utils#withOptionIcons|утилитой]] `withOptionIcons`.

**Props (`DropdownResultOptionsProps`):**
- `items: IJSXOption[]` — выбранные опции, то, что Dropdown передаёт в `renderResultOptions`. Пустой список — `Placeholder` с `placeholder`. Опция без `value` тоже рисуется плейсхолдером, а при пустом `placeholder` — своим `text`
- `placeholder?: string` — текст пустого поля

Несколько выбранных опций выводятся через запятую: `prefix`, затем шрифтовая `icon` в `DropdownOptionIcon`, затем `text`.

```tsx
const renderResultOptions = useCallback(
  (items: IJSXOption[]) => <DropdownResultOptions items={items} placeholder={placeholder} />,
  [placeholder],
);

<Dropdown options={withOptionIcons(options, icon)} renderResultOptions={renderResultOptions} />
```

---

## ExpandableTitle

**Назначение:** Заголовок с возможностью раскрытия/сворачивания контейнера. Рендерит `TitleContainer`.

**Props:** `ExpandableTitleProps` (elementConfig, type, renderElement)

Ищет дочерний элемент `id === "title"`. Если не найден — не рендерится. Не рендерится и тогда, когда нет ни текста заголовка (`value` / `attributeName`), ни иконки `titleIcon`, ни управляющих элементов (`expandable`, `downloadById` у заголовка, шаблон `Layers`). Управляет `expandContainer` через `TitleContainer`.

---

## FeatureCardButtons

**Назначение:** Кнопка закрытия карточки объекта: `IconButton` с иконкой `close`, вызывает `closeFeatureCard` из контекста виджета `FeatureCard`.

**Props:** нет.

---

## FeatureCardHeader

**Назначение:** Точка входа для шапки FeatureCard. Resolves тип через `getFeatureCardHeader(currentPage.header.templateName)`.

```tsx
<FeatureCardHeader />
```

---

## FeatureCardTitle

**Назначение:** Заголовок и описание в шапке FeatureCard. Заголовок разрешается из пропса `title`, иначе из значения `titleAttribute` (источник или layer definition), иначе `feature.id`.

**Props (`FeatureCardTitleProps`):**

| Prop | Тип | Описание |
|---|---|---|
| `title` | `string` | Заголовок объекта |
| `description` | `string` | Описание; для видимого поля при пустом значении используется `layerInfo.configuration.alias`, затем `name` |
| `titleConfig` | `ConfigContainerChild?` | Конфиг авторского слота `title` со стилем и видимостью |
| `descriptionConfig` | `ConfigContainerChild?` | Конфиг авторского слота `description` со стилем и видимостью |
| `multilineTitle` | `boolean?` | Заголовок до двух строк вместо одной (`HEADER_MULTILINE_TEXT_LINES` / `HEADER_TEXT_LINES` → проп `$lines`) |
| `multilineDescription` | `boolean?` | Описание до двух строк вместо одной |

Шапки `FeatureCardBackgroundHeader` и `FeatureCardSlideshowHeader` передают сюда одноимённые опции шапки (см. [[headers#Иконка объекта, раскладка и строки текста|Шапки]]). У скалярного содержимого `style` соответствующего конфига применяется к существующей обёртке поля. У React-элемента стиль уже находится на его собственном корне. `visibility: false` скрывает обёртку поля и не включает fallback-текст; правила разрешаются механизмом [[conditional-formatting|условного форматирования]].

---

## HiddenTitleItems

**Назначение:** Отображает выбранные фильтры в свёрнутом состоянии контейнера (под заголовком) в виде чипов с кнопкой сброса.

**Props (`ContainerProps & { filter? }`):** `{ elementConfig, config, type, renderElement, filter?: string }`

**Подпись чипа:** массив — через запятую (`valueType: "range"` — через ` - `), даты форматируются. У `number` — значение с единицами `unitsLabel`, у `boolean` — «Да» / «Нет» (ключи `yes` / `no` неймспейса `dashboard`) с префиксом `label:`, если подпись задана (см. [[utils#scalarFilterValue|scalarFilterValue]]). `0` и `false` считаются выбранным значением и дают чип.

**Сброс:** крестик пишет в фильтр `""`, а с пропом `filter` и `valueType: "array"` убирает значение из массива. Текстовому фильтру он дополнительно ставит `keepEmpty: true` — пустая строка уйдёт в параметры запроса (см. [[concepts#Фильтры|Фильтры]]).

**Когда не рисуется:** контейнер развёрнут, ничего не выбрано или ещё не пришёл `relatedDataSource` какого-либо из фильтров. Фильтры без `relatedDataSource` показ не задерживают.

---

## Loading

### ContainerLoading

**Назначение:** Скелетон-лоадер для контейнеров данных.

**Props:** `{ style?: CSSProperties }`. Стиль применяется к существующему корневому `Flex`.

### ChartLoading

**Назначение:** Скелетон-лоадер для чартов.

### DashboardLoading

**Назначение:** Полноэкранный лоадер при смене страницы и пока не пришёл ни один источник данных. В корневом `Dashboard` условие задаёт [[hooks#useDataSourceLoading|useDataSourceLoading]]. Общий `WidgetModalHost` использует этот же компонент с отдельным гейтом `ModalDataContext.isLoading`: данные страницы не управляют заглушкой окна.

---

## LogTerminal

**Назначение:** Терминал (xterm.js) для вывода лога выполнения Python-задачи. Общий `TaskExecutionHost` открывает лог по `runId`; [[containers#TaskContainer|TaskContainer]] выводит кнопку для каждого независимого запуска. Поддерживает инкрементальную дозапись строкового лога, вывод JSON-результата и Ctrl+C для копирования выделения.

**Props (`TaskLogTerminalProps`):**
| Prop | Тип |
|---|---|
| `log` | `string \| Record<string, any>?` |
| `className` | `string?` |
| `styles` | `CSSProperties?` |
| `terminalOptions` | `ITerminalOptions & ITerminalInitOnlyOptions?` |

---

## OptionIcon

**Назначение:** Иконка-картинка опции выпадающего списка по адресу. SVG (адрес на `.svg` или файл каталога `/sp/resources/file/…`, см. [[utils#isIconKind · isSvgIconUrl · resolveIconValue|isSvgIconUrl]]) рисуется инлайном через `SvgImage` и перекрашивается в цвет иконок темы (`theme.palette.icon`). Растровый файл загружается с токеном через [[hooks#useFetchImageWithAuth|хук]] `useFetchImageWithAuth` и выводится картинкой как есть; пока она не загружена, компонент ничего не рендерит. Сторона иконки — `OPTION_ICON_SIZE` (16 px), как у шрифтовой иконки опции. Обёртка — строчный flex, чтобы в поле иконка стояла в одной строке с текстом значения.

Напрямую обычно не используется: его создаёт [[utils#getOptionIcon|утилита]] `getOptionIcon` и кладёт в `prefix` опции, когда значение иконки — не имя иконки шрифта.

**Props (`OptionIconProps`):** `url: string` — готовый адрес картинки, уже после `getResourceUrl`.

```tsx
<OptionIcon url={getResourceUrl("icons/building.svg")} />
```

---

## Pagination

**Назначение:** Кнопки «Назад» / «Вперёд» для навигации между страницами дашборда.

**Props:** `{ type?: WidgetType }`

Использует `useWidgetContext` (nextPage, prevPage) и `useWidgetConfig` (pages.length).

```tsx
<Pagination type={WidgetType.Dashboard} />
```

---

## ResizeHandle

**Назначение:** Ручка перетаскивания границы. Общая для [[containers#Режим сетки (grid)|сетки]] дашборда и колонок таблицы [[elements|ElementTable]]: жест один и тот же, и выглядеть он обязан одинаково. Сам жест — [[hooks|хук]] `useResizeDrag`.

**Props:**
| Prop | Тип | Описание |
|---|---|---|
| `$axis` | `ResizeAxis` — `"row" \| "column"` | Ось: колонка тянется по горизонтали, строка — по вертикали |
| `ref` | `(element: HTMLElement \| null) => void` | `setHandle` из `useResizeDrag` |
| `data-dragging` | `boolean` | Жест идёт: ползунок подсвечен, пока мышь не отпущена |

Ручка абсолютная и целиком лежит в зазоре, поэтому включение режима редактирования не сдвигает раскладку ни на пиксель. Сам ползунок (`::after`) появляется только при наведении и во время перетаскивания, цвет — `palette.primary`; в покое раскладка выглядит как обычно. Ширину зазора берёт из переменной `--grid-gap`: у сетки её объявляет тело сетки, у таблицы зазора нет вовсе и зона захвата сжимается до одного захода на содержимое с каждой стороны.

Модуль экспортирует ещё два имени:

| Имя | Значение |
|---|---|
| `HANDLE_BLEED_PX` | `3` — заход зоны захвата на содержимое с каждой стороны границы. Без него попасть курсором ровно в границу невозможно: у таблицы её толщина один пиксель, а у сетки зазора может не быть вовсе |
| `RESIZE_HANDLE_ATTR` | `"data-grid-handle"` — маркер ручки, компонент ставит его сам. По нему сетка отличает нажатие на границе от нажатия на ячейке (`NO_CELL_DRAG_SELECTOR`), иначе ручка колонки внутри ячейки сетки начинала бы перетаскивание всей ячейки |

```tsx
<ResizeHandle ref={setHandle} $axis="column" data-dragging={dragging} onClick={stopPropagation} />
```

---

## StackBar

**Назначение:** Горизонтальный стек-бар чарт. Альтернатива `PieChart` для отображения долей.

**Props:**
| Prop | Тип |
|---|---|
| `data` | `ChartDataProps[]` |
| `onItemClick` | `((item: FilterItem) => void)?` — общий обработчик Actions/фильтрации |
| `filterName` | `string` |
| `type` | `WidgetType` |
| `alias` | `ConfigContainerChild?` |
| `options` | `ConfigOptions` |
| `renderTooltip` | функция |
| `renderElement` | `RenderElementFunction` |
| `fill` | `boolean?` — полоса заполняет доступную высоту |

**Поведение:** при `onItemClick` передаёт ему исходный item; без него сохраняет фильтрацию по `filterName`. Использует `rawName`, а синтетическая запись «Другое» не получает обработчик.

---

## SvgImage

**Назначение:** Загружает и отображает SVG-файл с заменой цвета через `currentColor`.

**Props:**
| Prop | Тип |
|---|---|
| `url` | `string` |
| `width` | `number?` |
| `height` | `number?` |
| `fontColor` | `string?` |
| `...rest` | `HTMLAttributes<HTMLDivElement>` — DOM-обработчики, `role`, `tabIndex` и прочие атрибуты корня |

```tsx
<SvgImage url="/sp/resources/file/icon.svg" width={24} fontColor="#333" />
```

---

## TextTrim

**Назначение:** Обрезает текст — по числу строк (`maxLines`) либо по числу символов (`maxLength`). При `expandable` показывает кнопку «Подробнее»/«Свернуть», иначе полный текст в тултипе. Поддерживает перенос строк через `lineBreak` и режим переноса слов `wordBreak`.

**Props (`TextTrimProps`):**
| Prop | Тип |
|---|---|
| `maxLength` | `number?` |
| `maxLines` | `number?` |
| `expandable` | `boolean?` |
| `lineBreak` | `string?` |
| `wordBreak` | `ConfigTextDisplayOptions["wordBreak"]?` |
| `children` | `string \| number?` |

**Два режима обрезки:**

- `maxLines` **перебивает** `maxLength`: текст уходит во внутренний `TextTrimLineClamp` с CSS line-clamp. Тултип с полным текстом показывается **только при реальном переполнении** (`scrollHeight > clientHeight`), которое отслеживается `ResizeObserver` — у поместившегося текста тултипа нет.
- `maxLength` (без `maxLines`) обрезает по символам с многоточием; полный текст уходит в тултип либо раскрывается кнопкой `LegendToggler` при `expandable`.

```tsx
<TextTrim maxLength={20}>{longTitle}</TextTrim>
<TextTrim maxLines={2} wordBreak="break-word">{description}</TextTrim>
```

---

## Связанные разделы

[[hooks|Хуки]] | [[containers|Контейнеры]] | [[elements|Элементы]] | [[headers|Шапки]] | [[types|Типы]]
