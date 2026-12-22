# Опции

## Обзор

`ConfigOptions` — общий словарь конфигурационных опций для всех контейнеров, элементов и шапок Dashboard. Исторически это был один плоский интерфейс с 100+ полями. После рефакторинга типизации интерфейс разбит на **15 доменных миксинов**:

```ts
interface ConfigOptions
  extends
    ConfigLayoutOptions,
    ConfigTypographyOptions,
    ConfigExpandableOptions,
    ConfigDataSourceBindingOptions,
    ConfigChartOptions,
    ConfigButtonOptions,
    ConfigControlsGroupOptions,
    ConfigVisualOptions,
    ConfigTextDisplayOptions,
    ConfigCollectionOptions,
    ConfigMapLayerOptions,
    ConfigEditOptions,
    ConfigVoteOptions,
    ConfigTimerOptions,
    ConfigMiscOptions {}
```

> `ConfigEntityRefOptions` — шестнадцатый миксин — в `extends` **не входит**: это документирующий «highlight»-интерфейс, чьи поля (`chartId`, `modalId`, `tabId`, ...) уже продублированы в других миксинах (`ConfigChartOptions`, `ConfigEditOptions`, `ConfigMapLayerOptions`, `ConfigMiscOptions`, `ConfigDataSourceBindingOptions`). Он подсвечивает entity-ref природу этих полей — см. раздел ниже.

Каждый компонент использует только часть полей. В `componentTypes.ts` для каждого компонента определён `<Name>Options = Pick<ConfigOptions, ...>` — список фактически читаемых полей. Это даёт:

- **Прозрачность контракта** — по типу `<Name>Options` сразу видно, какие опции компонент реально читает.
- **Безопасность** — при изменении конфига TS подскажет, если опция не поддерживается компонентом.
- **Документируемость** — в `[[types|сводной таблице]]` `[[types#Per-component типы|Per-component типы]]` перечислены Pick для каждого компонента.

Поля, помеченные ⚠️ **entity-ref**, концептуально принадлежат [[types#Branded types|branded keyspaces]] (`ChartId`, `ModalId`, `LayerName`, ...) — даже если в типе сейчас обычная строка.

---

## ConfigLayoutOptions

Размеры, раскладка, отступы.

| Поле | Тип | Описание |
|---|---|---|
| `width` | `CssSize` | Ширина корневой обёртки. Число — px, строка — любое CSS-значение; `"100%"` включает fill-режим (контейнер занимает ячейку целиком). Значение в `fr` (`"2fr"`) — доля трека сетки: её применяет родитель, самому узлу достаётся fill |
| `height` | `CssSize` | Высота корневой обёртки. `"100%"` — заполнить ячейку родителя. Значение в `fr` — доля трека сетки, как у `width` |
| `overflow` | `"visible" \| "hidden" \| "scroll" \| "auto"` | CSS `overflow` корневой обёртки. Не задана — браузерный `visible`: контент крупнее бокса вытекает на соседние слоты. Значения кроме `visible` обрезают и абсолютных потомков — у `FiltersContainer` это открытый список фильтра |
| `padding` | `number` | Внутренние отступы |
| `innerPadding` | `boolean` | Фиксированный внутренний отступ `1rem` по всем краям корня контейнера (`CONTAINER_INNER_PADDING`). Пара к слоту `bgImage`: без отступа содержимое прилипает к краям картинки. От `padding` отличается тем, что не требует числа и не участвует в расчёте размеров обёртки (`getWrapperSizeStyle`). Гейт **не** привязан к наличию фона — отступ работает и без него. Читается [[hooks\|`useBgImageHost`]] / [[hooks\|`useWrapperSize`]] напрямую из `options` |
| `outflow` | `boolean` | Слой фонового изображения (`bgImage`) вытекает за края контейнера на `1.5rem` (`BG_IMAGE_OUTFLOW`) — по бокам и **вверх**, вниз никогда: там начинается следующий контейнер колонки. Раскладку не меняет — слой абсолютный, содержимое остаётся в своих границах. Без слота `bgImage` не делает ничего; обрезается любым предком с `overflow` кроме `visible`, включая собственный `options.overflow`. Читает сам слой ([[components\|`ContainerBackground`]]), а не хост |
| `radius` | `number` | Радиус (для PieChart — относительно контейнера; для кнопок — `border-radius`, px) |
| `cornerRadius` | `number` | Закругление углов столбцов BarChart |
| `column` | `boolean` | Вертикальная раскладка детей (один в столбик). У `ElementLegend` — направление записей: `false` в ряд, `true` столбиком |
| `compact` | `boolean` | Компактный вид элемента. У [[elements#ElementUploader\|`ElementUploader`]] — зона загрузки в одну строку высотой `2rem` и строки файлов вместо карточки одиночного файла. У [[containers#TimerContainer\|`Timer`]] — строка «подпись слева, время в плашке справа» вместо крупного блока. У фильтра `rangeNumber` — оба значения в одном поле «от - до» без шкалы (шкалу по наведению возвращает `sliderOnHover`) |
| `grid` | `boolean` | Переключает `ContainersGroup` в режим CSS-сетки: дети — строки (`GridRow`), дети строк — ячейки, вложенность не ограничена. См. [[containers#Режим сетки (grid)\|Режим сетки]] |
| `editMode` | `boolean` | Разрешение править содержимое контейнера. У `ContainersGroup` с `grid` — раскладку мышью (ресайз границ, выделение, контекстное меню; читается только у внешнего узла). У `StructuredData` — таблицу (ячейки, добавление и удаление строк, «Отменить»/«Сохранить»); не задан — только чтение. **Не путать** с пропом `editMode` провайдеров — тот про редактирование атрибутов объекта (в контейнерах `isEditing`) |
| `saveToLayer` | `boolean` | Только `StructuredData`: писать правку в слой источника через features-API. По умолчанию `false` — «Сохранить» пишет только в фильтр; в фильтр результат уходит всегда. Работает лишь с `editMode` и источником со слоем (`layerName`); от неё же зависят ограничения схемы слоя. Игнорируется, если сохранение задано actions с `event: "save"`: в слой тогда пишет шаг [[actions#Девять действий\|`saveToLayer`]]. См. [[containers#StructuredDataContainer\|StructuredData]] |
| `autoHeight` | `boolean` | Сетка растёт под содержимое: `height` становится минимумом (`min-height`), треки — `minmax(auto, Nfr)`, внутренний скролл трека снимается. Читается у **каждого** узла (сетка, `GridRow`, вложенная сетка) и вверх не поднимается. См. [[containers#Рост под содержимое (autoHeight)\|Рост под содержимое]] |
| `fixedHeight` | `boolean` | Высотой сетки распоряжается внешняя раскладка: у корневой строки не рендерится ручка нижней границы, и высоту нельзя утянуть мышью. Нужен сеткам, растянутым на бокс панели фиксированного экрана или дока. Читается только у **корневого** узла сетки в `editMode`; у вложенных ручки высоты нет и так |
| `twoColumns` | `boolean` | Двухколоночная раскладка (Chart-легенда / fallback ChartContainer) |
| `legendInline` | `boolean` | В [[containers#ChartContainer\|ChartContainer]] ставит легенду справа от подписи горизонтальной оси. Требует заданной подписи и выключенного `twoColumns` |
| `fill` | `boolean` | Вписать график `ChartContainer` в контейнер: по ширине всегда, по высоте — при заданной `height` (аналог `object-fit: contain`) |
| `align` | `"left" \| "center" \| "right" \| "stretch"` | Выравнивание текста/блоков; для плиток (`DataSource` + `RoundedBackground`) — положение плиток в ряду/столбце. У `ChartContainer` с легендой сбоку (`twoColumns`) — положение пары «график + легенда» в строке (по умолчанию `center`); `stretch` растягивает слот графика на свободное место, см. [[containers#ChartContainer\|ChartContainer]] |
| `columns` | `number` | Число плиток в строке ряда плиточного контейнера (включает grid-режим) |
| `gap` | `number` | Отступ **между плитками**, px. Читает `DataSourceContainer`. Дефолт `8` (в ряду без `columns` — `0.5rem`). В сетке (`grid`) — зазор между треками: у сетки между строками, у `GridRow` между ячейками, дефолт `0`. В `ControlsGroup` — между элементами ряда, дефолт `4`; у `Tabs` — `0` (кнопки склеены) |
| `innerGap` | `number` | Отступ **между элементами внутри плитки** (иконка ↔ значение ↔ подпись, значение ↔ единицы), px. Читает `RoundedBackgroundContainer`. Не задан — исторические значения (`0.25rem` над подписью и до единиц в строку, `0.5rem` в режиме `big` между блоком иконки и значением; под иконкой и под значением у единиц зазора нет) |
| `alignItems` | `"flex-start" \| "center" \| "flex-end" \| "stretch" \| "baseline"` | Выравнивание детей по поперечной оси. В ряду по умолчанию `center` |
| `fit` | `"cover" \| "contain" \| "fill" \| "none" \| "scale-down"` | CSS `object-fit` изображения элемента `image` |
| `center` | `boolean` | Центрирование контента |
| `innerTemplateStyle` | `CSSProperties` | Кастомные CSS-стили внутреннего шаблона (`OneColumn`, `TwoColumn`, `Progress`, `RoundedBackground`) |
| `withPadding` | `boolean` | Дополнительный внутренний padding (шапки FeatureCard) |
| `withDivider` | `boolean` | Показывать разделитель |
| `bottomBlur` | `boolean` | Эффект размытия снизу (`FeatureCardBackgroundHeader`) |
| `noMargin` | `boolean` | Убрать внешний margin |
| `maxTextWidth` | `number` | Максимальная ширина текста в px |
| `barWidth` | `number` | Ширина столбца BarChart |
| `barHeight` | `number` | Высота StackBar. У [[containers#VoteContainer\|Vote]] — высота полосок с количеством голосов в px (по умолчанию 8, скругление — половина высоты) |

**Используется в:** `ElementButton` (`radius`), `ElementChart`, `ElementLegend` (`column`), `ElementMarkdown` (`noMargin`), `ElementImage`, `ElementSvg`, `ElementControl`, `ElementTable`, `ElementUploader` (`compact`), `TimerContainer` (`compact`), `ChartContainer`, `ChartLegendChild` (`center`), `ContainersGroupContainer` (`grid`, `editMode`, `autoHeight`, `fixedHeight`, `gap`), `DataSourceContainer`, `DataSourceInnerContainer`, `FiltersContainer` (`padding`), `FilterChild` (`compact` — у `rangeNumber`; `width`, `height`, `align`, `padding`, `radius`; `maxTextWidth` — у `chips`; `barWidth`, `barHeight` — у `barChart`), `GridRowContainer` (`gap`, `alignItems`, `autoHeight`), `OneColumnContainer`, `PagesContainer`, `ProgressContainer`, `RoundedBackgroundContainer`, `StructuredDataContainer` (`editMode`, `saveToLayer`), `ControlsGroupContainer` и `TabsContainer` (`gap`, `width`, `height`, `overflow`; у детей — `width` и `withDivider`, `ControlsGroupItemOptions`), `TaskContainer`, `TitleContainer` (`align`), `TwoColumnContainer`, `VoteContainer` (`barHeight`), `FeatureCardBackgroundHeader`, `FeatureCardDefaultHeader`, `FeatureCardSlideshowHeader`. Остальные контейнеры берут `width`, `height`, `overflow` через `ContainerBoxOptions` — см. [[containers#Размерная модель обёртки (ContainerBoxOptions)|размерную модель]].

`innerPadding` и `outflow` — **любой** контейнер: ни один `<Name>Options` их не Pick'ает, значения читают хук хоста и слой фона (см. врезку про пайплайн в [[options#ConfigMiscOptions|ConfigMiscOptions]]).

---

## ConfigTypographyOptions

Типографика и цвета.

| Поле | Тип | Описание |
|---|---|---|
| `fontSize` | `string` | CSS-длина (`"14px"`, `"0.875rem"`, `"larger"`) — см. `FontSizeToken` |
| `fontColor` | `string` | Цвет текста (CSS) |
| `bgColor` | `string` | Цвет фона. В плитке (`RoundedBackground`) — сплошная заливка, перебивающая тонированный фон от цвета иконки/текста, см. [[containers#RoundedBackgroundContainer\|приоритет цвета фона плитки]] |
| `backgroundColor` | `string` | Альтернативное имя для bgColor |
| `primaryColor` | `string` | Основной акцентный цвет |
| `defaultColor` | `string` | Цвет по умолчанию (PieChart-секторов и т.п.) |
| `noBg` | `boolean` | Отключить фон |
| `colors` | `string[]` | Палитра `Progress` и диаграмм. У `bubble` цвет обозначает категорию, у `calendar` — диапазон дневных сумм. Цвет серии `radar` задаёт `axis.color` |
| `colorAttribute` | `string` | Имя атрибута, из которого брать цвет |
| `statusColors` | `Record<RemoteTaskStatus, string>` | Цвета по статусам задачи |
| `typography` | `MarkdownTypography` | Пер-тег типографика markdown-виджета: `{ h1..h6, p, li, code }` → `{ fontSize, lineHeight, fontWeight, marginTop, marginBottom }`. Отсутствующий тег или свойство — дефолт `MarkdownWrapper`. См. [[types#Типографика markdown\|Типографика markdown]] |

**Используется в:** `ElementChart`, `ElementChips`, `ElementIcon`, `ElementLegend`, `ElementMarkdown` (`typography`), `ElementSvg`, `DividerContainer`, `FiltersContainer`, `FilterChild` (`fontColor`, `backgroundColor`, `colors`, `colorAttribute` — у `chips`; `colors`, `colorAttribute`, `primaryColor`, `defaultColor` — у `barChart`), `ProgressContainer`, `RoundedBackgroundContainer`, `TaskContainer`, `FeatureCardBackgroundHeader`, `FeatureCardSlideshowHeader`.

---

## ConfigExpandableOptions

Поведение «раскрытия» (свернуть/развернуть).

| Поле | Тип | Описание |
|---|---|---|
| `expandable` | `boolean` | Возможность сворачивать/разворачивать содержимое |
| `expanded` | `boolean` | Начальное состояние (раскрыто/свёрнуто) |
| `expandLength` | `number` | Длина текста, после которой показывается кнопка «показать ещё» (Markdown) |

**Используется в:** `ElementCamera`, `ElementChart`, `ElementMarkdown`, `ElementSlideshow`, `AttachmentContainer`, `CameraContainer`, `ContainersGroupContainer`, `DataSourceContainer`, `DataSourceProgressContainer`, `EditGroupContainer`, `FiltersContainer`, `LayersContainer`, `SlideshowContainer`, `StructuredDataContainer`, `UploadContainer`, `VoteContainer`.

---

## ConfigDataSourceBindingOptions

Связи с источниками данных.

| Поле | Тип | Описание |
|---|---|---|
| `attributesDescription` | `ConfigAttributeDescription[]` | Схема структурированных данных [[containers#StructuredDataContainer\|StructuredDataContainer]]. С источником — переопределение его схемы (состав, `alias`, `stringFormat`, `isEditable`, раскладка и вид колонки `width`/`resizable`/`multiline`/`colorPicker`/`style`/`subType`, настройки загрузки вложений `parentResourceId`/`fileExtensions`, список значений колонки `variants`/`relatedDataSource`/`attributeValue`/`attributeAlias` и его контрол `control`, скрытое поле `hidden` и значение новой строки `defaultValue`; типы — от источника), без источника — единственная схема и обязательна |
| `relatedDataSource` | `string` | ⚠️ entity-ref на `[[concepts#Источники данных\|ConfigDataSource]]` (см. `[[types#Branded types\|DataSourceName]]`) |
| `relatedDataSources` | `ConfigRelatedDataSource[]` | Источники графика. Для `bubble` и `calendar` используется только первая запись. Координаты пузырей задаёт её поле [[types#ConfigBubble\|bubble]]. Имя серии — `alias`, настройки её оси — вложенный `axis` ([[types#ConfigAxis\|`ConfigAxis`]]) |
| `relatedAttributes` | `ConfigRelatedAttribute[]` | Атрибуты из связанных слоёв (join) |
| `relatedResources` | `ConfigRelatedResource[]` | Связанные Python-ресурсы (TaskContainer) |
| `responseFilters` | `Record<string, string>` | Маппинг `имя фильтра → имя свойства` первой записи ответа задачи; значение допускает `%field`. Контракт — [[containers#TaskContainer\|TaskContainer]] |
| `hideIfEmptyDataSource` | `string` | Скрыть контейнер, если указанный источник пуст |

**Используется в:** `ElementChart`, `ElementControl`, `ElementLegend`, `ElementSlideshow`, `AttachmentContainer`, `DataSourceContainer`, `DataSourceInnerContainer`, `DataSourceProgressContainer`, `EditAttachmentContainer`, `FilterChild` (`relatedDataSource` — справочник значений фильтра), `StructuredDataContainer` (`attributesDescription`, `relatedDataSource`), `TaskContainer`.

---

## ConfigChartOptions

Опции графиков.

| Поле | Тип | Описание |
|---|---|---|
| `chartType` | `"bar" \| "line" \| "pie" \| "stack" \| "horizontalBar" \| "radar" \| "bubble" \| "calendar"` | Тип диаграммы. Настройки источников и примеры см. в [[elements#ElementChart\|ElementChart]] |
| `barLayout` | `"grouped" \| "stacked"` | Расположение серий вертикального `bar`. По умолчанию рядом, при `"stacked"` — стопкой |
| `lineStacked` | `boolean` | Накопление серий и заливка областей для `line`. По умолчанию выключено |
| `chartId` | `string` | В легенде указывает на `id` элемента диаграммы среди потомков текущего контейнера. Для слота `Chart` задайте `"chart"`. См. [[elements#ElementLegend\|ElementLegend]] |
| `markers` | `BarChartMarker[] \| string` | Маркеры на BarChart |
| `showLabels` | `boolean` | У `bar` показывает шкалу значений, если не задано `axis.values.hide`. По умолчанию шкала скрыта |
| `showMarkers` | `number` | Сколько маркеров показать |
| `showTotal` | `boolean` | Показывать итог. У `horizontalBar` управляет видимостью суммы справа от строки |
| `totalWord` | `string` | Слово для итога (например, «Всего») |
| `totalAttribute` | `string` | Имя атрибута для подсчёта итога |
| `dotSnapping` | `boolean` | Привязка к ближайшей точке обычной линии. При нескольких сериях или `lineStacked: true` с осью значений привязка к категории X включена всегда |
| `drawMinMax` | `boolean` | Рисовать min/max-маркеры |
| `angle` | `number` | Угол поворота подписей оси (BarChart) |
| `axis` | [[types#ConfigChartAxisOptions\|ConfigChartAxisOptions]] | Подписи и видимость шкал категорий (`categories`) и значений (`values`), общая сетка (`grid`). Поддерживается у `line`, `bar`, `horizontalBar` и `bubble`. Примеры см. в [[elements#Настройка осей и сетки\|ElementChart]] |

**Используется в:** `ElementChart`, `ElementLegend`, `DataSourceProgressContainer`, `FilterChild` (`markers`, `drawMinMax` — у `barChart`).

---

## ConfigButtonOptions

Внешний вид кнопки — `IconButton` из `@evergis/uilib-gl`. Скругление вручную — `radius` (px) из [[#ConfigLayoutOptions|ConfigLayoutOptions]], иконка — `icon` из [[#ConfigVisualOptions|ConfigVisualOptions]].

| Поле | Тип | Описание |
|---|---|---|
| `variant` | `IconButtonVariant` | Заливка и обводка: `"solid"` \| `"soft"` \| `"outline"` \| `"ghost"`. По умолчанию `"solid"` |
| `bgColor` | `string` | Цвет кнопки — произвольный CSS-цвет; перекрывает флаги цвета. У `solid` — заливка, у `soft` — подложка, у `outline` — рамка и заливка при наведении, у `ghost` — текст и подложка наведения. Оттенки наведения и нажатия вычисляются. Прежнее имя `color` не поддерживается |
| `fontColor` | `string` | Цвет текста и иконки во всех состояниях, кроме недоступного |
| `primary` | `boolean` | Флаг цвета. Приоритет флагов: `primary` → `secondary` → `error` → `violet`. Если не задан ни `bgColor`, ни один флаг — кнопка `primary`; нейтральная — явным `primary: false` |
| `secondary` | `boolean` | Флаг цвета |
| `error` | `boolean` | Флаг цвета |
| `violet` | `boolean` | Флаг цвета |
| `size` | `IconButtonSize` | `"small"` \| `"medium"` \| `"large"` \| `"xlarge"` — высота 24 / 32 / 40 / 48. По умолчанию `"medium"` |
| `shape` | `IconButtonShape` | `"square"` — скругление по размеру, `"round"` — пилюля/круг |
| `iconRight` | `boolean` | Иконка справа от текста |
| `iconTop` | `boolean` | Иконка над текстом, текст по центру с переносом по словам, шеврон — под текстом; перекрывает `iconRight` |
| `disabled` | `boolean` | Кнопка недоступна: клик и actions не срабатывают |

**Используется в:** `ElementButton` (`ElementButtonOptions = ConfigButtonOptions & Pick<ConfigOptions, "icon" | "radius" | "title" | "noMargin" | "withDivider" | "width">`; `width` — ширина кнопки, `CssSize`), кнопки [[containers#ControlsGroupContainer|ControlsGroupContainer]] и вкладки [[containers#TabsContainer|TabsContainer]] (`size` — ещё и как размер группы), а через `ElementButton` — дочерние кнопки [[containers#AddFeatureContainer|AddFeatureContainer]], слот `button` у [[containers#ExportPdfContainer|ExportPdfContainer]] / [[containers#TaskContainer|TaskContainer]] и слоты `submitButton` / `createButton` / `saveButton` / `deleteButton` у [[containers#VoteContainer|VoteContainer]]. Текст задаётся в `value` дочернего элемента или в `options.title`, если `value` отсутствует или равен `null`; опции оформления принадлежат кнопке, а не контейнеру.

---

## ConfigControlsGroupOptions

Группа контролов (`ControlsGroup`, `Tabs`) и её дети. Наборы вида — тип `ConfigButtonLook` (`ConfigButtonOptions` + `icon` + `radius`, px), те же поля, что у самой кнопки.

| Поле | Тип | Описание |
|---|---|---|
| `joinRadius` | `number` | Скругление углов на стыке соседних кнопок, px (при `gap: 0`) |
| `background` | `boolean` | Серая подложка группы; ненажатые кнопки без фона |
| `underline` | `boolean` | Текстовые вкладки: линия снизу у нажатой, серая при наведении |
| `iconSize` | `number` | Размер иконок всех кнопок группы, px |
| `stretch` | `boolean` | Группа на всю ширину, кнопки делят её поровну |
| `button` | `ConfigButtonLook` | Набор «обычная» для всех кнопок группы |
| `activeButton` | `ConfigButtonLook` | Набор «нажатая» для нажатых кнопок группы |
| `active` | `ConfigButtonLook` | У кнопки группы: свой набор «нажатая» |
| `grow` | `boolean` | У ребёнка группы: забрать свободное место строки |

**Используется в:** [[containers#ControlsGroupContainer|ControlsGroupContainer]], [[containers#TabsContainer|TabsContainer]] (`ControlsGroupContainerOptions`, `ControlsGroupItemOptions`, `ControlsGroupButtonOptions`).

---

## ConfigVisualOptions

Иконки и изображения.

| Поле | Тип | Описание |
|---|---|---|
| `icon` | `IconTypesKeys` | Имя иконки из дизайн-системы |
| `iconAttribute` | `string` | Имя атрибута, из которого брать иконку |
| `image` | `string` | URL изображения |
| `resourceId` | `string` | Id файлового ресурса с картинкой — разворачивается в `/sp/resources/file/<id>` |
| `overlay` | `string` | Наложение поверх изображения (CSS gradient, цвет) |
| `onlyIcon` | `boolean` | Показывать только иконку (без текста) |
| `bigIcon` | `boolean` | Большой размер иконки. В плитке (`RoundedBackground`) — водяной знак `3rem` в правом верхнем углу, прозрачность `0.12` |
| `bigFeatureIcon` | `boolean` | Шапка карточки объекта: иконка объекта (слот `featureIcon`) 72px вместо 42px. См. [[headers#Иконка объекта, раскладка и строки текста\|Шапки]] |
| `big` | `boolean` | Большой размер компонента |
| `tagView` | `boolean` | Отображать в виде «тэга» |

**Используется в:** `ElementButton` (`icon`, в том числе дочерние кнопки AddFeature, ExportPdf и Vote), `ElementImage` (`resourceId`), `ElementModal`, `ElementTooltip` (`icon`, по умолчанию `question`), `ElementUploader`, `FilterChild` (`icon`, `iconAttribute` — у `dropdown` и `chips`), `RoundedBackgroundContainer`, `TaskContainer`, `FeatureCardBackgroundHeader`, `FeatureCardDefaultHeader`, `FeatureCardSlideshowHeader`. У ExportPdf нет собственной опции `icon`: задавайте её в `options` элемента слота `button`.

---

## ConfigTextDisplayOptions

Текст и заголовки.

| Поле | Тип | Описание |
|---|---|---|
| `title` | `string` | Заголовок |
| `label` | `string` | Подпись (label инпута) |
| `placeholder` | `string` | Плейсхолдер инпута |
| `hideTitle` | `boolean` | Скрыть заголовок |
| `simple` | `boolean` | Упрощённый вариант (Title/Link без обвязки) |
| `maxLength` | `number` | Максимальная длина текста до обрезки |
| `maxLines` | `number` | Обрезка по числу строк (CSS line-clamp) вместо обрезки по символам. Читает [[components\|`TextTrim`]]: при заданном `maxLines` он игнорирует `maxLength` и показывает тултип с полным текстом только при реальном переполнении. В плитке (`RoundedBackground`) применяется к подписи; дефолт для плиточного ряда с `columns` — `2` |
| `wordBreak` | `"break-word" \| "break-all"` | Стратегия переноса длинного текста |
| `separator` | `string` | Разделитель элементов (Chips) |
| `lineBreak` | `string` | Кастомный перевод строки |
| `multilineTitle` | `boolean` | Шапка карточки объекта: заголовок до двух строк вместо одной, дальше многоточие |
| `multilineDescription` | `boolean` | Шапка карточки объекта: подзаголовок до двух строк вместо одной, дальше многоточие |
| `multiline` | `boolean` | Слот `variantText` контейнера [[containers#VoteContainer\|Vote]]: текст варианта переносится целиком вместо одной строки с многоточием |

**Используется в:** `ElementButton`, `ElementChips`, `ElementControl`, `ElementLink`, `ElementUploader`, `FilterChild`, `ProgressContainer`, `RoundedBackgroundContainer`, `TaskContainer`, `TitleContainer`, `VoteContainer` (`multiline` слота `variantText`), `FeatureCardDefaultHeader`, `FeatureCardBackgroundHeader`, `FeatureCardSlideshowHeader` (`multilineTitle`, `multilineDescription`). У дочерних кнопок AddFeature, ExportPdf, Vote и Task подпись задаётся в `value` или в `options.title`, если `value` отсутствует или равен `null`.

---

## ConfigCollectionOptions

Списки и коллекции.

| Поле | Тип | Описание |
|---|---|---|
| `shownItems` | `number` | Сколько элементов показывать сразу |
| `otherItems` | `number` | Лимит «остальных» в развёрнутом списке |
| `orderByValue` | `boolean` | Сортировать по значению |
| `orderByTitle` | `boolean` | Сортировать по заголовку |
| `sort` | `boolean` | Разрешить сортировку представления кликом по заголовку колонки. Сортировка локальная — только вид |
| `viewMode` | `"grid" \| "list"` | Режим отображения коллекции |
| `hideEmpty` | `boolean` | Скрывать пустые элементы |
| `limit` | `number` | Лимит на количество элементов |

**Используется в:** `ElementChart` (`shownItems` ограничивает легенду категорий, `otherItems` сворачивает хвост исходных данных в «Другое». В режиме серий, у `bubble` и `calendar` оба ограничения отключены), `AttachmentContainer`, `ChartContainer` (`hideEmpty`), `DataSourceContainer` (`shownItems`, `otherItems`), `DataSourceProgressContainer` (`shownItems`, `otherItems`), `EditAttachmentContainer`, `FilterChild` (`shownItems` — у `checkbox`), `OneColumnContainer` (`hideEmpty`), `RoundedBackgroundContainer` (`hideEmpty`), `TwoColumnContainer` (`hideEmpty`), `ElementTable` (`sort`).

---

## ConfigMapLayerOptions

Карта и слои.

| Поле | Тип | Описание |
|---|---|---|
| `layerName` | `string` | ⚠️ entity-ref на `[[concepts#Слои\|ConfigLayer]]` (см. `[[types#Branded types\|LayerName]]`) |
| `layerNames` | `string[]` | ⚠️ entity-ref на несколько слоёв |
| `geometryType` | `OgcGeometryType \| EditGeometryType` | Тип геометрии (Point/Polygon/LineString/...) |
| `defaultAttributes` | `Record<string, unknown>` | Начальные редактируемые атрибуты новой фичи для кнопки AddFeature. Константы без подстановок; перекрывают дефолты, включая `0`, `false`, пустую строку и `null` |
| `baseMapName` | `string` | Имя базовой карты |
| `baseMapSettings` | `Record<string, BaseMapSettings>` | Настройки базовых карт (opacity, showBuildings) |
| `expandedLayers` | `boolean` | Раскрытое состояние дерева слоёв |
| `customFeatureSelect` | `CustomFeatureSelect` | Кастомные стили выделения объекта на карте |
| `pitch` | `number` | Угол наклона карты |
| `bearing` | `number` | Поворот карты |
| `srid` | `string` | SRID проекции |
| `maxZoomTo` | `number` | Максимальный зум при `zoomTo` |
| `position` | `PositionDc` | Координаты центра |
| `resolution` | `number` | Разрешение |

**Используется в:** `AddFeatureButtonChild` (`layerName`, `geometryType`, `defaultAttributes` задаются отдельно для каждой кнопки [[containers#AddFeatureContainer|AddFeatureContainer]]), `LayersContainer` (`layerNames`). Для AddFeature имя слоя обязательно, а тип геометрии по умолчанию берётся из метаданных слоя.

---

## ConfigEditOptions

Контролы редактирования и фильтрации.

| Поле | Тип | Описание |
|---|---|---|
| `control` | `ConfigControl` | Описание одного контрола (тип, атрибут, параметры) |
| `controls` | `ConfigControl[]` | Несколько контролов (Edit-группы, чек-боксы) |
| `filterName` | `string` | ⚠️ entity-ref на `[[concepts#Фильтры\|ConfigFilter]]` (см. `[[types#Branded types\|FilterName]]`) |
| `searchFilterName` | `string` | ⚠️ entity-ref на поисковый фильтр |
| `variants` | `IOption[] \| ChipOption[]` | Список вариантов для Chips/Dropdown |
| `multiSelect` | `boolean` | Множественный выбор |
| `withTime` | `boolean` | Включить выбор времени (EditDate) |
| `step` | `number` | Шаг ползунка и кнопок (фильтры `rangeNumber` и `number`, контрол `EditNumber`) |
| `minValue` | `number \| Date` | Минимум диапазона (`rangeNumber`, `rangeDate`) или значения (`number`) |
| `maxValue` | `number \| Date` | Максимум диапазона (`rangeNumber`, `rangeDate`) или значения (`number`) |
| `view` | `NumberFilterView` | Вид фильтра `number`: `"input"` (по умолчанию), `"slider"`, `"stepper"`, `"inputSlider"` (поле с тонкой шкалой на границе) — см. [[containers#FiltersContainer\|FiltersContainer]] |
| `unitsLabel` | `string` | Подпись единиц фильтра `number`: `%`, `тенге` |
| `handleShape` | `"circle" \| "rect"` | Форма ползунков шкалы фильтров `rangeNumber` и `number` (`slider`, `inputSlider`); по умолчанию круг, у тонкой шкалы — прямоугольник |
| `trackView` | `"solid" \| "segments"` | Вид шкалы тех же фильтров: сплошная линия или отрезки по `segmentStep` |
| `segmentStep` | `number` | Размер отрезка шкалы в единицах значения при `trackView: "segments"`, по умолчанию `step`; кратен `step`, слишком мелкие отрезки укрупняются |
| `sliderOnHover` | `boolean` | Тонкая шкала на нижней границе поля только при наведении и фокусе: `rangeNumber` с `compact`, `number` с `inputSlider` |
| `presets` | `number[]` | Быстрая подстановка фильтра `number` с `inputSlider`: кнопки с готовыми значениями под полем |
| `noEmptyOption` | `boolean` | Запретить пустой выбор |
| `fileExtensions` | `string` | Допустимые расширения файлов (например, `".pdf,.png"`) |
| `editOnly` | `boolean` | Оставить таблице ([[elements#ElementTable\|`table`]]) только правку существующих строк: кнопки «Добавить» и колонки удаления не будет. Поверх `editMode` контейнера. Опция объявлена у представления, а читает её [[containers#StructuredDataContainer\|контейнер]] — кнопка добавления его |

**Используется в:** `ElementChips` (`variants`), `ElementControl` (`control`), `ElementUploader` (`fileExtensions`, `multiSelect`), `ElementSlideshow` (`controls`), `AttachmentContainer` (`controls`), `EditGroupContainer`, `EditBooleanContainer`, `EditStringContainer`, `EditTextContainer`, `EditNumberContainer`, `EditDropdownContainer`, `EditChipsContainer`, `EditCheckboxContainer`, `EditDateContainer` (`withTime`, `controls`), `EditAttachmentContainer` (`controls`, `fileExtensions`), `FilterChild` (`view`, `unitsLabel` и `presets` — только фильтр `number`; `handleShape`, `trackView`, `segmentStep`, `sliderOnHover` — `rangeNumber` и `number`), `DataSourceInnerContainer` (`filterName` — фильтр, который пишет клик по записи), `DataSourceProgressContainer` (`maxValue`), `ProgressContainer` (`maxValue`), `ElementTable` (`editOnly`), `StructuredDataContainer` (`filterName`).

---

## ConfigVoteOptions

Слои-таблицы и цвет полосок контейнера [[containers#VoteContainer|Vote]]. Все четыре слоя обязательны — без любого из них контейнер отдаёт ошибку блока.

| Поле | Тип | Описание |
|---|---|---|
| `categoryDataSource` | `string` | Слой-справочник категорий: `id`, `name` |
| `questionDataSource` | `string` | Слой голосований: `text`, `category_id`, `user_name`, `multi_select`, `allow_custom`; голосование опознаётся по ключу записи слоя (например, `gid`), колонка `id` не нужна. На запись |
| `variantDataSource` | `string` | Слой вариантов ответа: `question_id`, `text`; вариант опознаётся по ключу записи слоя, колонка `id` не нужна. На запись |
| `answerDataSource` | `string` | Слой ответов: `id`, `question_id`, `user_name`, `variant_id`. На запись |
| `barColor` | `string` | Цвет заполнения полосок с количеством голосов. По умолчанию жёлтый `#f9c236`; подложка полоски — из темы (`palette.elementDark`) |

> [!warning] Это имена СЛОЁВ, а не источников данных страницы
> Несмотря на суффикс `DataSource`, контейнер обращается к ним через `api.layers.*` напрямую, мимо механики [[concepts#Источники данных|источников данных]]: имя из `dataSources` страницы он не найдёт. Схема полей захардкожена в контейнере (`VOTE_FIELDS`) и конфигом не переопределяется.

Имя атрибута объекта с `question_id` в этот миксин **не входит**: оно живёт свойством `attributeName` самого узла конфига, а не в `options`.

**Используется в:** `VoteContainer`.

---

## ConfigTimerOptions

Дата окончания и пороги контейнера [[containers#TimerContainer|Timer]]. Все три поля — строки конфига с [[concepts#Подстановки в строках конфига|подстановками]], поэтому значения берутся и литералом, и из атрибутов, фильтров и источников.

| Поле | Тип | Описание |
|---|---|---|
| `targetDate` | `string` | Момент окончания: ISO-дата (`"2026-11-20T18:00"`) или подстановка (`"{vote_end}"`). Без часового пояса — местное время браузера |
| `warningBefore` | `string \| number` | За сколько до окончания время становится оранжевым: `"ЧЧ:ММ:СС"` (часы могут быть больше 24) или число секунд |
| `dangerBefore` | `string \| number` | За сколько до окончания время становится красным; формат тот же. Истёкший таймер красный и без этой опции |

Вид (крупный блок или строка) переключает `compact` из [[#ConfigLayoutOptions]].

**Используется в:** `TimerContainer`.

---

## ConfigEntityRefOptions

Ссылки на сущности по id/name. **Дублирует** поля из других миксинов — этот миксин подсвечивает их «entity-ref» природу.

| Поле | Тип | Branded keyspace |
|---|---|---|
| `chartId` | `string` | `[[types#Branded types\|ChartId]]` |
| `modalId` | `string` | `[[types#Branded types\|ModalId]]` |
| `tabId` | `string` | `[[types#Branded types\|TabId]]` |
| `filterName` | `string` | `[[types#Branded types\|FilterName]]` |
| `searchFilterName` | `string` | `[[types#Branded types\|FilterName]]` |
| `layerName` | `string` | `[[types#Branded types\|LayerName]]` |
| `layerNames` | `string[]` | `[[types#Branded types\|LayerName]]` |
| `relatedDataSource` | `string` | `[[types#Branded types\|DataSourceName]]` |
| `parentResourceId` | `string` | `[[types#Branded types\|ResourceId]]` |
| `downloadById` | `string` | `[[types#Branded types\|ResourceId]]` |

При написании нового кода для entity-id рекомендуется использовать конструкторы из `branded.ts` (`asChartId`, `asLayerName`, ...) — см. `[[types|Типы]]`.

---

## ConfigMiscOptions

Поля без явного домена, обычно широкого назначения.

| Поле | Тип | Описание |
|---|---|---|
| `innerTemplateName` | `ContainerTemplate` | **Обязателен для `DataSource`/`DataSourceProgress`** (входит в их `<Name>Options`, но как необязательное поле — типы пропуск не ловят). Шаблон рендеринга каждой записи источника: читается пайплайном ([[containers\|`getRenderElement`]]) и конвертируется в проп `innerComponent` через `getContainerComponent`. Без него записи не рендерятся |
| `themeName` | `"light" \| "dark"` | Принудительная тема для шапки |
| `url` | `string` | URL: ссылка по клику на лого в `DashboardDefaultHeader`; адрес картинки в `ElementImage` (через `getResourceUrl`: `http…` как есть, остальное — `/sp/resources/file/<url>`) |
| `inlineUnits` | `boolean` | Показывать единицы измерения inline |
| `noUnits` | `boolean` | Не показывать единицы измерения |
| `attributes` | `string[]` | Список атрибутов для отображения |
| `useProjectHiddenAttributes` | `boolean` | Учитывать `hiddenAttributes` проекта (PUBGL-658) |
| `innerValue` | `boolean` | Показывать значение внутри Progress |
| `groupTooltip` | `boolean` | Группировать tooltip |
| `wrap` | `boolean` | Переносить содержимое |
| `modalId`, `tabId`, `downloadById`, `parentResourceId` | `string` | Дубликаты entity-ref для удобства Pick |
| `useNotifications` | `boolean` | Показывать прогресс-уведомления о выполнении задачи (`TaskContainer`) |
| `notifications` | [[types#Типы источника данных\|`ConfigNotifications`]] (`"all" \| "my" \| string[]`) | Задаётся **только в `options` корня** конфигурации дашборда. Чьи изменения применяются по серверным уведомлениям (фильтр по `senderName`): изменения проекта + значение по умолчанию для `ConfigLayer.notifications` и `ConfigDataSource.notifications`. Не задано — `"all"`. См. [[concepts#Фильтр уведомлений по автору — notifications\|Основные понятия]] |

**Используется в:** `DataSourceContainer`, `DataSourceProgressContainer` (`innerTemplateName` — значение потребляет пайплайн рендера, а не пропсы контейнера), `DashboardDefaultHeader` (`url`), `ElementImage` (`url`), `PageChild` (`tabId` — связь страницы с вкладкой), `EditGroupContainer`, `OneColumnContainer`, `TwoColumnContainer` (`attributes`, `useProjectHiddenAttributes`), `ProgressContainer` (`innerValue`), `RoundedBackgroundContainer` (`inlineUnits`), `TitleContainer` (`downloadById`), `ElementModal` (`modalId`), `ElementUploader` (`parentResourceId`), `EditAttachmentContainer` (`parentResourceId`), `TaskContainer` (`useNotifications`), `FeatureCardBackgroundHeader`, `FeatureCardDefaultHeader`, `FeatureCardSlideshowHeader` (`themeName`). `notifications` не Pick'ается ни одним компонентом: его читает клиентская обвязка подписок (client-new: `useNotificationsFilter` → `resolveNotifications`) из `options` корня.

> [!note] Опции, потребляемые пайплайном рендера
> Часть полей читается **пайплайном рендера** напрямую из `options`, а не пропсами компонента — их «Используется в» определяется по фактическому чтению в коде, а не по тому, чей `<Name>Options` их Pick'ает. Ключевой пример — **`innerTemplateName`**: его читает [[containers|`getRenderElement`]] и конвертирует в `innerComponent` (`getContainerComponent`) для `DataSourceContainer`/`DataSourceProgressContainer`; сам контейнер этой опции в пропсах не видит, хотя она и перечислена в его `<Name>Options`. Не считай такие поля неиспользуемыми только потому, что компонент к ним не обращается.
>
> Тем же путём идут **`innerPadding`** и **`outflow`** из [[options#ConfigLayoutOptions|ConfigLayoutOptions]] — с той разницей, что их не Pick'ает **ни один** `<Name>Options`: `innerPadding` читает [[hooks|`useBgImageHost`]] (через него — `useWrapperSize`/`useContainerRoot`) и кладёт на корень пропом `$innerPadding`, `outflow` читает сам слой [[components|`ContainerBackground`]] пропом `$outflow`. Поэтому обе опции допустимы у любого контейнера, а не у перечисленного списка.

---

## Связанные разделы

[[types|Типы]] | [[concepts|Основные понятия]] | [[containers|Контейнеры]] | [[elements|Элементы]] | [[headers|Шапки]]

## Actions задаются вне options

Поле `actions` относится к узлу/странице/модалке, а не к оформлению `ConfigOptions`. В корне, странице и модалке оно содержит `ConfigActionDefinition[]`; на поддерживаемой визуальной поверхности — `ConfigActionInvocation[]`. Реестры и привязки имеют разные роли; контракты — [[types#Типы Actions|Типы Actions]], сценарии — [[actions|Actions]].

Настройки каждого действия лежат в **его собственном** `options`: например, `{ type: "openModal", options: { modalId: "details" } }`. Вложенное `options.parameters` у `runTask` / `openModal` — аргументы задачи / параметры окна; эти поля не добавляют новых миксинов `ConfigOptions`.
