# Утилиты

## Обзор

Утилиты расположены в `D:/projects/spcore_api/packages/react/src/components/Dashboard/utils/`. Чистые функции для обработки, преобразования и проверки данных.

---

## Получение данных

### fetchQueryDescription

`(api: Api, { ds?, query?, parameters? }) => Promise<EqlDataSource["attributes"]>`

Запрашивает описание атрибутов EQL-запроса (`api.eql.getQueryDescription`) — им закрывается отсутствие слоя у EQL- и python-источников (см. [[concepts#Настройка атрибутов источника — секция attributes|секцию `attributes`]]).

Результат кэшируется по паре `ds` + `query` (без `parameters` — на состав атрибутов они не влияют) на `QUERY_DESCRIPTION_CACHE_TTL` = 60 000 мс: одна и та же страница обычно тянет описание для нескольких контейнеров разом. Кэшируется **промис**, поэтому параллельные вызовы делят один запрос; упавший запрос из кэша удаляется, чтобы следующий вызов попробовал снова.

---

### getAttributeByName

`(attributeName: string | string[], attributes?: ClientFeatureAttribute[]) => ClientFeatureAttribute | null | undefined`

Поиск атрибута по имени. Возвращает `null` для массива имён или пустого `attributeName`.

```ts
const attr = getAttributeByName("name", attributes);
```

---

### getAttributeConfigurationByName

`(attributes?: AttributesConfigurationDc["attributes"], name?: string) => AttributeConfigurationDc | undefined`

Находит конфигурацию атрибута по имени. `AttributesConfigurationDc["attributes"]` объявлен массивом, но часть источников отдаёт атрибуты объектом-мапой (нормализация в `useDataSources`), поэтому поддерживаются **обе формы** — массив ищется `find`, мапа читается по ключу.

---

### getAttributeIconElement

`(icon?: AttributeIconDc) => Pick<ConfigContainerChild, "type" | "value">`

Определяет, каким элементом рендерить иконку атрибута из настроек слоя: `Icon` → `icon` (значение — `iconName`, имя из библиотеки EverGIS), `PNG` → `image`, `SVG` → `svg` (значение — `resourceId || url`). Для `Unknown` и отсутствующего типа возвращает `type: undefined` — элемент не рендерится. Маппинг типов лежит в `constants.ts` (`ATTRIBUTE_ICON_ELEMENT_TYPES`). Используется в [[hooks#useRenderContainerItem|useRenderContainerItem]] для slot-id `icon`.

---

### getAttributeIconUrl

`({ attributeName, layerInfo }) => string | null`

Достаёт адрес картинки из **настроек** атрибута слоя: `attributesConfiguration.attributes[].icon` → `resourceId || url`. Обслуживает поле `attributeIcon` у [[elements#ElementSvg|ElementSvg]]; [[elements#ElementImage|ElementImage]] этот источник не использует. Форма `icon.iconName` (иконка из библиотеки EverGIS) не поддерживается — это не файл. Построена на `getAttributesConfiguration` + `getAttributeConfigurationByName`.

---

### getAttributesConfiguration

`(layer?: QueryLayerServiceInfoDc) => AttributesConfigurationDc`

Извлекает `attributesConfiguration` из конфига слоя с fallback на значения по умолчанию (`idAttribute`, `geometryAttribute`). Источники без слоя (EQL, python) резолвятся в `layerInfo` без поля `name` и не проходят `isLayerService`, поэтому дополнительно принимается любой объект с готовой конфигурацией атрибутов.

---

### getAttributeValue

`(element: ConfigContainerChild, attributes: ClientFeatureAttribute[]) => ReactNode | string`

Извлекает значение атрибута элемента для отображения. Boolean-атрибут → [[components|компонент]] `DashboardCheckbox`; массив `attributeName` → конкатенация значений через `separator`; объект → `JSON.stringify`; при заданном `options.maxLength` оборачивает в [[components|`TextTrim`]]. Используется в `getElementValue` для `type === "attributeValue"`.

---

### getButtonSlot (internal)

**Назначение:** Поиск дочерней кнопки по фиксированному slot-id. Используется в [[containers#ExportPdfContainer|ExportPdfContainer]] (`button`) и [[containers#VoteContainer|VoteContainer]] (`submitButton`, `createButton`, `saveButton`, `editButton`, `deleteButton`; слот, скрытый условием, Vote отбрасывает). Файл `utils/getButtonSlot.ts` не реэкспортируется через `utils/index.ts`.

`(children: ConfigContainerChild[] | undefined, id: string) => ElementButtonConfig | undefined`

Возвращает первый узел, у которого одновременно совпадают `id` и явный `type: "button"`. При отсутствии детей, совпадения или нужного типа возвращает `undefined`: встроенная кнопка взамен не создаётся.

```ts
const buttonConfig = getButtonSlot(elementConfig?.children, "button");
// { id: "button", type: "text" } не является слотом кнопки
```

---

### getChartAxes

`(chartElement: ConfigContainerChild) => ConfigRelatedDataSource[]`

Возвращает оси значений из `elementConfig.options.relatedDataSources` — записи, у которых `axis.type` равен `"y"` либо не задан вовсе (фильтр `isValueAxis`).

---

### resolveChartAxes

Сводит [[types#ConfigChartAxisOptions|настройки графика]] и параметры источников в `ResolvedChartAxes`. Результат используют [[hooks#useChartAxisTitles|useChartAxisTitles]] и [[containers#ChartContainer|ChartContainer]], чтобы выбрать подписи и шкалы для текущей ориентации диаграммы.

| Поле аргумента | Тип | Назначение |
|---|---|---|
| `options` | `ConfigOptions?` | Опции элемента `chart` |
| `axes` | `ConfigRelatedDataSource[]` | Оси значений из **getChartAxes**. Если источников нет, передайте `[]` |
| `relatedAttributes` | `ConfigRelatedDataSource[]?` | Полный список источников. У `bubble` первая запись содержит прежние подписи координат. По умолчанию `[]` |

**Результат.** `categories` и `values` содержат по одному `ResolvedAxis` с флагом `hide` и необязательной подписью `title` (`text`, `align`, `position`). `horizontal` и `vertical` указывают на эти же оси в порядке X и Y. У `horizontalBar` горизонтальной становится `values`. Поле `verticalTitlePosition` задаёт размещение вертикальной подписи, `grid` — видимость сетки. Флаг `hasAxes` вычисляет **isAxesChartType**.

```ts
const resolved = resolveChartAxes({
  options: chartElement.options,
  axes: getChartAxes(chartElement) ?? [],
  relatedAttributes: chartElement.options?.relatedDataSources
});

const horizontalTitle = resolved.horizontal.title?.text;
```

**Совместимость с сохранёнными конфигами**

| Настройка | Если новое поле пропущено |
|---|---|
| `line`, `categories.title.text` и `align` | Текст и выравнивание читаются из `axis.x.title` и `axis.x.align` по отдельности |
| `line`, `values.title.text` | Первая заполненная подпись левой серии из `relatedDataSources[].axis.title`. Правую подпись выбирает [[hooks#useChartAxisTitles\|useChartAxisTitles]] |
| `bubble`, `categories.title.text` и `values.title.text` | Используются `bubble.xTitle` и `bubble.yTitle` первой записи. Имена колонок на осях не выводятся |
| `values.title.position` | Сначала `axis.titlePosition`, затем `"top"` у `bubble` или `"side"` у остальных. Для вертикальной оси категорий у `horizontalBar` действует `categories.title.position` с умолчанием `"side"` |
| `values.hide` | У `bar` берётся `!options?.showLabels`. У `line` общий флаг истинен при наличии серий, если все они скрывают шкалу. Для сторон графика хук вычисляет отдельные флаги. У `horizontalBar` и `bubble` шкала видна |
| `grid` | У `bubble` включена, у обоих видов столбцов выключена. У `line` зависит от `axis.hide` серий, см. [[elements#Оси линейного графика\|правила для двух шкал]] |

При явном `title.text: ""` утилита возвращает ось без подписи. Для `line` при отрисовке хук дополнительно проверяет подписи серий. Чтобы полностью убрать подпись слева, очистите также `axis.title` у левых серий.

### isAxesChartType

`(chartType?: ChartType) => boolean`

Возвращает `true` для `"line"`, `"bar"`, `"horizontalBar"`, `"bubble"` и `undefined` (по умолчанию рисуются столбцы). Для `"pie"`, `"stack"`, `"radar"` и `"calendar"` возвращает `false`.

```ts
const hasAxes = isAxesChartType(chartElement.options?.chartType);
```

---

### resolveAxis

`(source?: Partial<ConfigRelatedDataSource>) => ConfigAxis`

Настройки оси источника. Читает `axis`, а при его отсутствии собирает объект из устаревших плоских полей `chartAxis` / `axisColor` / `hideAxis` — слой совместимости для конфигов, созданных до переезда на [[types#ConfigAxis|`ConfigAxis`]]. Заданный `axis` приоритетнее плоских полей.

В dev-сборке каждый источник со старой формой один раз пишет предупреждение в консоль: без такого маркера момент «легаси закончилось» не наступает и временный слой становится постоянным.

**resolveAxis** читает параметры отдельного источника. Общие настройки элемента `chart` обрабатывает **resolveChartAxes**.

---

### isValueAxis · getAxisSide · isRightAxis · hasAxisConfig

`chartAxis.ts` — чтение оси с умолчаниями поверх `resolveAxis`, чтобы «нет поля» везде значило одно и то же.

| Функция | Сигнатура | Умолчание / смысл |
|---|---|---|
| `isValueAxis` | `(source) => boolean` | нет `axis.type` → `"y"`, то есть ось значений |
| `getAxisSide` | `(source) => ConfigAxisSide` | нет `axis.side` → `"left"` |
| `isRightAxis` | `(source) => boolean` | `getAxisSide(...) === "right"` |
| `hasAxisConfig` | `(source) => boolean` | запись описывает ось чарта, а не источник фильтра (у фильтра осей нет — `BarChartFilter` собирает `relatedConfig` вручную). Смотрит и на устаревший `chartAxis` |

---

### getChartFilterName

`(relatedDataSources: ConfigRelatedDataSource[]) => string`

Возвращает `filterName` первой Y-оси чарта.

---

### getChartMarkers

`(items: FilterItem[], markers: BarChartMarker[] | string, dataSources: FetchedDataSource[]) => BarChartMarker[]`

Если `markers` — строка → имя датасорса, загружает маркеры из него. Иначе использует массив маркеров. Вычисляет `value` как индекс в `items`.

---

### getConfigFilter

`(filterName: string, configFilters: ConfigFilter[]) => ConfigFilter`

Поиск конфигурации фильтра по имени.

---

### getContainerComponent

`(innerTemplateName: string) => FC<ContainerProps> | null`

Resolves контейнер из реестра — через `getContainerComponents()` (реестр строится лениво, см. [[types#Типизированные реестры|Типы]]). Если ключ не найден — возвращает `default` (ContainersGroupContainer). Если `innerTemplateName` пустой — `null`. Так `options.innerTemplateName` [[containers|контейнеров]] `DataSource`/`DataSourceProgress` превращается в проп `innerComponent` (шаблон рендеринга каждой записи источника); пустое значение → `null` → записи не рендерятся.

---

### isRootOwningContainer

`(templateName?: string) => boolean`

Контейнер этого шаблона сам держит `id`, `data-templatename`, авторский `style` и `$sizeCss` на своём единственном корне — внешняя обёртка `ElementValueWrapper` ему не нужна (иначе в DOM появится второй узел-близнец с теми же атрибутами). Проверяет принадлежность к набору [[types#ROOT_OWNING_TEMPLATES — контейнеры со своим корнем|`ROOT_OWNING_TEMPLATES`]]; результат уходит флагом `hasOwnRoot` в **formatElementValue**.

Неизвестный шаблон (`templateName` не найден в реестре) считается владельцем корня: он резолвится в реестровый `default` — `ContainersGroupContainer`, а тот корнем владеет. Пустой `templateName` — `false`. Живёт рядом с **getContainerComponent** ровно ради этого правила.

---

### getControlTemplateName

`(type?: ConfigControl["type"]) => ContainerTemplate`

Маппинг типа контрола на `ContainerTemplate`: `chips` → `EditChips`, `checkbox` → `EditCheckbox`, `string` → `EditString`, `text` → `EditText`, иначе → `EditDropdown`. Файл `utils/getControlTemplateName.ts` не реэкспортируется через `utils/index.ts`.

---

### getDashboardHeader

`(templateName: HeaderTemplate) => FC<ContainerProps>`

Возвращает компонент шапки дашборда по `HeaderTemplate`. Поддерживает только `Default`.

---

### getDataFromAttributes

`(t, config, attributes?) => (PieChartData & Partial<FilterItem>)[]`

Формирует данные для PieChart из дочерних элементов конфига и атрибутов объекта. Поддерживает сортировку по значению и группировку «других» элементов. Сохраняет `rawName` (имя атрибута) и `eventData` (`recordId`, `index`, `attribute`, `rawValue`) для [[actions|Actions]]. Суммарная запись «Другое» помечается `syntheticOther: true` и не запускает действия.

---

### getDataFromRelatedFeatures

`({ t, config, filters, relatedConfig, dataSource, layerInfo, preserveCategoryOrder? }) => FilterItem[] | null`

Формирует данные для чарта из features датасорса. Сортировка (`orderByValue` / `orderByTitle`), обрезка по `otherItems` с элементом «Другое» (сумма хвоста), форматирование подписей через `formatAttributeValue`. Для типов, кроме `bubble` и `calendar`, палитра растягивается под число элементов только у источника с осью (`axis` / `chartAxis`, см. **resolveAxis**); цвет из `attributeColor` строки приоритетнее палитры.

При `preserveCategoryOrder: true` строки остаются в порядке источника. `orderByValue`, `orderByTitle` и `otherItems` пропускаются. Так [[hooks#useChartData|useChartData]] передаёт все исходные категории для совмещения серий.

Для `bubble` и `calendar` сортировка и обрезка отключены независимо от `preserveCategoryOrder`. После подготовки строк вызывается **getBubbleItems** или **getCalendarItems**. Обе функции определяют цвет по `options.colors` или собственной палитре.

Границы элемента `min` / `max` берутся из строки по `attributeMin` / `attributeMax` фильтра `relatedConfig.filterName` — каждая независимо. Фильтр указан, но в `filters` его нет → пустой массив.

Перед группировкой каждая исходная запись содержит `rawName` и `eventData`: исходный `feature`, `index`, стабильный `recordId` (`feature.id` → `properties.gid` → JSON свойств), `dataSourceName`, `series`, `rawName`, `rawValue`. Форматирование `name` не меняет ключ фильтра. Суммарный хвост «Другое» имеет `syntheticOther: true`; обычная запись с такой подписью сохраняет обработчик [[actions|Actions]].

---

### getBubbleItems

`(items: FilterItem[], source: ConfigRelatedDataSource, colors: string[]) => BubbleItem[]`

Читает координаты и размер из `eventData.feature.properties`. Без `source.bubble` возвращает пустой массив. Сохраняет каждую подходящую строку и добавляет `xValue`, `yValue` и `sizeValue`. Точки с одним `rawName` получают один цвет. Пример источника см. в [[elements#Пузырьковая диаграмма|ElementChart]].

```ts
const points = getBubbleItems(items, source, ["#2563eb", "#d97706"]);
```

### getCalendarItems

`(items: FilterItem[], colors?: string[]) => CalendarDay[]`

Группирует записи по дню и суммирует конечные числа, включая числовые строки. Для ISO-строки берёт дату до времени без пересчёта часового пояса. Например, `2026-05-05T23:30:00-03:00` остаётся 5 мая. Для `Date` и числовой метки в миллисекундах берёт дату UTC. Некорректные даты пропускает.

Возвращает непрерывный ряд дней от минимальной даты до максимальной. Дни без чисел получают `value: null`. Для остальных дней строит до пяти цветовых диапазонов. Максимум получает последний цвет, оставшиеся значения группируются по квантилям. Равные суммы попадают в один диапазон.

```ts
const days = getCalendarItems(items);
```

### getCalendarLegend

`(days: CalendarDay[], language: string, emptyLabel: string) => PieChartDisplayedData`

Первой возвращает запись для дней без данных. Затем перечисляет диапазоны по возрастанию нижней границы и форматирует числа для выбранного языка. Если границы равны, подпись содержит одно число.

```ts
const legend = getCalendarLegend(days, "ru", "Нет данных");
```

Эти три функции подключаются напрямую из соответствующих файлов в `utils/`. Через `utils/index.ts` они не экспортируются.

---

### usesChartSeries

`(options: ConfigOptions | undefined, seriesCount: number) => boolean`

Включает общую модель категорий для `radar`, `horizontalBar` и `line` с `lineStacked: true` при наличии хотя бы одной оси значений. Для обычных `line` и `bar` нужны две такие оси. Считаются записи конфигурации, даже если источник ещё загружается. Пример вызова приведён в [[hooks#useChartData|useChartData]].

### buildChartSeriesModel

`(input: readonly ChartSeriesInput[], defaultColor: string) => ChartSeriesModel`

Обе утилиты находятся в `utils/chartSeriesModel.ts`. `buildChartSeriesModel` объединяет категории по `rawName` (при его отсутствии — по строковому `name`) в порядке первого появления. Для повторного ключа внутри серии берётся первая запись. Синтетическое «Другое» пропускается.

`categories` хранит ключ, подпись и записи по сериям. В `series` значения выровнены по индексам категорий. Числа и конечные числовые строки становятся числами, а пропуск, пустая строка или нечисловое значение дают `null`. Имя серии берётся из `alias` или `attributeName`, цвет — из настроек оси или `defaultColor`.

```ts
const model = buildChartSeriesModel(relatedSeries, theme.palette.primary);
```

### getDataSource

`(dataSourceName: string, dataSources: WidgetDataSource[]) => WidgetDataSource`

Поиск загруженного датасорса по имени.

---

### getDataSourceAutoSyncLayers

`(dataSource: ConfigDataSource) => string[]`

Слои, за изменением объектов которых следит источник, без повторов (см. [[concepts#Real-time обновления|Real-time обновления]]). Свой слой (`layerName`) попадает в список по флагу `autoSyncLayer`, чужие — из `autoSyncLayers`. Оба поля складываются у источника любого вида.

Единая точка правды для подписок дашборда (`useDataSourceSubscriptions`, client-new), карточки объекта (`useFeatureDataSourceSubscriptions`, client-new) и модалок (**useModalAutoSync**).

```ts
getDataSourceAutoSyncLayers({
  name: "buildings",
  layerName: "buildings_layer",
  autoSyncLayer: true,
  autoSyncLayers: ["apartments_layer", "buildings_layer"],
});
// → ["buildings_layer", "apartments_layer"]
```

---

### getDataSourceFilterValue

`({ filterName, filterProp, attributeAlias, dataSource, selectedFilters }) => SelectedFilter["value"]`

Получает значение поля `filterProp` из feature датасорса, соответствующего текущему значению фильтра.

---

### getDataSourceLayerInfo

`({ layerInfos, configDataSource, fetchedDataSource }) => QueryLayerServiceInfoDc | null`

Резолвит `layerInfo` источника данных и накладывает поверх атрибуты из его конфига (см. [[concepts#Настройка атрибутов источника — секция attributes|секцию `attributes`]]). База — реальный слой по `layerName`, а если слоя нет (EQL, python) — атрибуты из ответа; наложение делегируется **mergeAttributeConfigurations**.

Возвращает `null`, когда нет ни слоя, ни атрибутов: потребители отличают по этому «источник без описания атрибутов» от загруженного, и non-null сломал бы их loading/empty-state. Синтетическому `layerInfo` намеренно **не задаётся `name`** — по нему ищут скрытые атрибуты слоя и рендерят элемент `layerName`, имя источника дало бы ложные срабатывания. Если накладывать нечего, возвращается исходный объект слоя (идентичность сохраняется ради мемоизации).

---

### mergeAttributeConfigurations

`(base?: AttributesConfigurationDc["attributes"], overlay?: ConfigDataSourceAttribute[]) => AttributesConfigurationDc["attributes"]`

Накладывает атрибуты из конфига источника поверх атрибутов слоя или ответа EQL. `stringFormat` мержится **по полям** — в конфиге задают только переопределяемое, остальное (в т.ч. критичный для форматирования `type`) наследуется от базы. Если формата нет ни у одной из сторон — возвращается `undefined`, а не `{}`: пустой объект truthy и прошёл бы гейты `attribute?.stringFormat`, прогнав значение через форматирование чисел. Атрибут, которого нет ни у слоя, ни в ответе, добавляется с `isDisplayed: true` — иначе его отфильтрует `getFeatureAttributes`.

---

### getDefaultConfig

`({ title, defaultTitle, items, baseMapName, position, resolution, srid }) => ConfigContainer`

Создаёт полную конфигурацию дашборда по умолчанию с одной страницей и слоями из `items`.

---

### getElementValue

`({ type, config, elementConfig, renderElement, layerInfo, attributes, element, getDefaultContainer? }) => RenderElementValue`

Центральный диспетчер рендера элемента по полю `type`. Text/attribute-рендеры обрабатываются напрямую: `text` → `value`; `attributeAlias` → alias атрибута (с `TextTrim`); `attributeValue` → делегирует `getAttributeValue`; `attributeUnits` → `stringFormat.unitsLabel`; `attributeDescription` → описание атрибута из конфига слоя; `layerName` → `layerInfo.name`. Иначе ищет компонент в `elements/registry.ts` (`elementComponents[type]`) и рендерит его; при отсутствии — `getDefaultContainer()`. Используется внутри `getRenderElement`.

---

### getFeatureAttributes

`(feature, layer?, dataSource?) => ClientFeatureAttribute[]`

Преобразует `FeatureDc` + `QueryLayerServiceInfoDc` в массив `ClientFeatureAttribute` с alias, type, value, readOnly, stringFormat и т.д.

---

### getFeatureCardHeader

`(templateName: HeaderTemplate) => FC<ContainerProps>`

Возвращает компонент [[headers|шапки]] FeatureCard по `HeaderTemplate`: `Slideshow` → `FeatureCardSlideshowHeader`, `Background` → `FeatureCardBackgroundHeader`, `Default` (и fallback) → `FeatureCardDefaultHeader`. Парный к `getDashboardHeader`; используется в [[components|компоненте]] `FeatureCardHeader`.

---

### getFilterComponent

`(filterType: FilterType) => FC`

Возвращает React-компонент фильтра: `checkbox` → `CheckboxFilter`, `rangeNumber` → `RangeNumberFilter`, `barChart` → `BarChartFilter`, `rangeDate` → `RangeDateFilter`, `text` → `TextFilter`, `chips` → `ChipsFilter`, `tree` → `TreeFilter`, `number` → `NumberFilter`, `boolean` → `BooleanFilter`, `dropdown` → `DropdownFilter` (default).

---

### getFilterSelectedItems

`(filterItems, filters, cardFilters) => ConfigContainerChild[]`

Фильтрует items фильтра, оставляя только те, для которых выбрано значение. Массив считается выбранным, если он не пуст; скаляр — если не пуст по **isEmptyValue**, поэтому `0` и `false` фильтров `number` / `boolean` — выбранные значения. `defaultValue` учитывается, только пока значения нет вовсе (`undefined`): очищенный фильтр (`""`) выбранным не считается.

---

### getFilterValue

`<T>({ selectedFilters, configFilters, filterName, newValue? }) => T | T[]`

Вычисляет новое значение фильтра при клике. Учитывает `valueType` (`single` / `range` / `array`), toggles значение в массиве.

---

### getFormattedAttributes

`(t, data, attributes, config) => ClientFeatureAttribute[]`

Добавляет к атрибутам «Другое» если `otherItems < data.length`.

---

### getImageUrl

`({ elementConfig, attributes }) => string | null`

Резолвит адрес картинки [[elements#ElementImage|ElementImage]] — первый непустой источник выигрывает: `options.resourceId` → `options.url` → `value` → `attributeName`. Читается **значение** атрибута объекта, настройки атрибута в слое не задействованы. Все источники проходят через `getResourceUrl`; из значения атрибута берётся первый адрес до `;`. Для атрибута с `subType === Attachments` возвращает `null` — вложения грузятся отдельным каналом в `useElementImage`.

---

### getOptionIcon

`(iconValue: unknown) => Pick<IJSXOption, "icon" | "prefix">`

Иконка опции Dropdown из значения конфига или атрибута. Значение приводится через `resolveIconValue`: имя иконки шрифта уходит в `icon`, адрес или идентификатор ресурса рисуется [[components#OptionIcon|компонентом]] `OptionIcon` в `prefix`. `OptionIcon` рисует SVG инлайном с перекраской в цвет иконок темы, растровый файл тянет с токеном (`useFetchImageWithAuth`). Пустое или нестроковое значение — `{}`.

### withOptionIcons

`(options, fallbackIcon?) => options`

Разворачивает сырое поле `icon` каждой опции через `getOptionIcon`. Опция без своей иконки получает `fallbackIcon`, кроме пустой опции-плейсхолдера (`isEmptyValue(value)`). Используется в [[containers#FiltersContainer|`dropdown`-фильтре]], [[containers#EditContainer|EditDropdown]] и [[elements#ElementControl|ElementControl]]. Иконку у выбранного значения в поле рисует [[components#DropdownResultOptions|компонент]] `DropdownResultOptions` (проп `renderResultOptions` у Dropdown): встроенная отрисовка uilib показывает только шрифтовую `icon` и не показывает `prefix`.

### isIconKind · isSvgIconUrl · resolveIconValue

`isIconKind(value)` — значение есть имя иконки из `iconTypes` uilib-gl. `isSvgIconUrl(url)` — адрес ведёт на SVG или файл каталога (`/sp/resources/file/…`), то есть картинку можно перекрасить. `resolveIconValue(value)` — имя иконки шрифта возвращает как есть, адрес и идентификатор ресурса — через `getResourceUrl`, пустое или нестроковое значение — `undefined`. Через него же иконки разворачивает [[containers#FiltersContainer|фильтр-чипсы]]: без этой развилки имя иконки шрифта превращалось бы в путь к несуществующему файлу.

---

### getLayerInfo

`(layer?: QueryLayerServiceInfoDc) => QueryLayerServiceInfoDc`

Нормализует объект `QueryLayerServiceInfoDc`: заполняет `configuration`, `layerDefinition`, `idAttribute`, `geometryAttribute`, `proxy` и т.д.

---

### isProxyService

`(value?: unknown) => value is ProxyServiceInfoDc`

Проверяет, что объект является сервисом слоя и содержит `sourceType`. Type guard для нормализации прокси-сервиса в **getProxyService**; публично экспортируется вместе с **getLayerInfo**.

```ts
if (isProxyService(layer)) {
  const sourceUrl = layer.sourceUrl;
}
```

---

### getProxyService

`(layer?: QueryLayerServiceInfoDc) => ProxyServiceInfo`

Возвращает описание прокси: `layers`, `sourceUrl`, `sourceType`, `legend.layers`. Отсутствующие массивы заменяет на `[]`, строки — на `""`; для обычного слоя или отсутствующего входа возвращает те же пустые значения. Используется в **getLayerInfo**.

```ts
const proxy = getProxyService(layer);
```

---

### getLayerInfoAttribute

`(layerInfo?: QueryLayerServiceInfoDc, name?: string) => AttributeConfigurationDc | undefined`

Достаёт конфигурацию атрибута по имени прямо из `layerInfo`, снимая повторяющийся каст конфигурации. Тонкая обёртка над **getAttributeConfigurationByName**.

---

### getLayerInfoFromDataSources

`(layerInfos, dataSources, relatedDataSource) => QueryLayerServiceInfoDc | undefined`

Находит `layerInfo` по имени слоя из датасорса `relatedDataSource`.

---

### getPagesFromConfig

`(config: ConfigContainer) => ConfigContainerChild[]`

Возвращает список страниц: `config.children[0].children`.

---

### getPagesFromProjectInfo

`(projectInfo: ExtendedProjectInfoDc) => ConfigContainerChild[]`

`getPagesFromConfig(projectInfo.content.dashboardConfiguration)`.

---

### getPageFilters

`(config: ConfigContainer, pageIndex: number) => ConfigFilter[]`

Фильтры страницы `pageIndex` (с 1) вместе с общими фильтрами конфига (`config.filters`); общие перекрывают одноимённые фильтры страницы. На ней строится `currentPage.filters` в [[hooks|хуке]] `useWidgetPage` и стор фильтров дашборда в `useDashboardFilterStore`.

---

### getProjectValue

`({ prop?, projectName?, projectAlias? }) => string | undefined`

Значение системной подстановки текущего проекта (см. [[concepts#Текущий проект|Основные понятия]]). Голый `%project` и `%project.name` дают системное имя, `%project.alias` — алиас с фолбэком на имя. Чужое свойство возвращает `undefined`, чтобы плейсхолдер остался нетронутым. Используется и в **applyQueryFilters**, и в **formatDataSourceCondition**, а в client-new — утилитой `resolveSystemParam` (`src/hooks/project/utils`) для параметров слоя.

---

### getRelatedAttribute

`(layerInfo, sourceAttributeName, relatedLayerName) => ConfigRelatedAttribute | undefined`

Находит связанный атрибут из конфига карточки слоя (`cardConfiguration`).

---

### getRenderElement

`(props: GetRenderElementProps) => RenderElementFunction`

Фабрика функции `renderElement({ id?, index?, wrap? })` для рендера дочерних элементов контейнера. Находит ребёнка по `id` через **findDashboardNode** или по `index`; резолвит ссылки `containerId` на визуальный узел конфига; рекурсивно строит вложенный `renderElement`; делегирует значение `getElementValue`; скрывает пустые элементы (`isHiddenEmptyValue`) и форматирует результат через `formatElementValue`. Контейнеры оборачиваются в `ActionNodeProvider`, который передаёт путь и атрибуты для [[actions|Actions]]. Ключевая утилита registry-рендера — см. [[architecture#Поток данных|Поток данных]]. Парный хук — [[hooks|`useRenderElement`]].

**Условное оформление и видимость.** До рендера разрешает [[conditional-formatting|условное форматирование]] конфига и текущего узла; при `configStringSources.isDataLoading` вычисляет только правила, чьи данные уже получены, остальные узлы сохраняют базовое оформление. Разрешение идёт через internal-утилиту `resolveRenderingConditionalConfig` (`utils/`, публично не реэкспортируется): разрешённые конфиги она помечает в `WeakSet`, поэтому подготовленный конфиг хоста переиспользуется потомками, в том числе каждой записью DataSource, и правила не вычисляются повторно. Результат, являющийся React-элементом, получает `ConditionalVisibilityProvider`, чтобы потомки учитывали скрытого родителя. При `wrap: false` авторский `element.style` и условный `display: "none"` передаются в `getElementValue` через проп `style` для существующего корня компонента. Дополнительная `span` не создаётся; скрытый контейнер без обёртки и скрытые примитивные значения возвращают `null`.

**Подстановки в строках узла.** С пропом `configStringSources` (источники от [[hooks|хука]] `useConfigStringSources`) каждый найденный узел проходит через **resolveElementStrings**: `value`, `defaultValue`, `options.label`, `options.placeholder`, `options.title` получают подставленные значения `%filter`, `$dashboard:`, `{attr}`, `%project` и т.д. (см. [[concepts#Подстановки в строках конфига|Основные понятия]]). Атрибуты рендера (строки `DataSource`) перекрывают атрибуты виджета. Проп пробрасывается во вложенные `renderElement`. Без него строки выводятся как есть.

```ts
const configStringSources = useConfigStringSources(type);
const renderElement = getRenderElement({ type, config, elementConfig, attributes, configStringSources });
```

---

### resolveElementStrings

**Назначение:** Подставляет значения в текстовые поля узла конфига. Экспортируется из `utils/configString`; используется в **getRenderElement** и [[components#ContainerButton (internal)|ContainerButton]].

`(element: ConfigContainerChild | undefined, sources?: ConfigStringSources) => ConfigContainerChild | undefined`

Обрабатывает `value`, `defaultValue`, `options.label`, `options.placeholder`, `options.title` через `resolveConfigString` (см. [[concepts#Подстановки в строках конфига|подстановки]]). Имена атрибутов, слотов и источников данных не изменяет. Без узла или источников, а также когда подстановки ничего не изменили, возвращает исходный объект. При изменениях создаёт копию узла и при необходимости — его `options`; исходный конфиг не мутирует.

```ts
const resolved = resolveElementStrings(
  { id: "button", type: "button", value: "Скачать %project" },
  { projectName: "Москва" },
);
// resolved?.value === "Скачать Москва"
```

---

### getResourceUrl

`(url?: string) => string`

Если адрес уже готов — начинается со схемы (`http:`, `https:`, `data:` и т.п.) или с `/` — возвращает как есть. Иначе считает его идентификатором ресурса и добавляет префикс `/sp/resources/file/`. Пустая строка при `!url`.

---

### getRootElementId

`(type?: WidgetType) => string`

`"${type}-root"` — id корневого элемента для экспорта в PDF.

---

### getSelectedFilterValue

`(filterName, selectedFilters, defaultValue) => SelectedFilter["value"]`

Возвращает текущее значение фильтра (или `defaultValue`). Нормализует single-value в массив при `Array.isArray(defaultValue)`.

---

### getSlideshowImages

`({ element, attribute }) => string[]`

Возвращает массив URL изображений: из `element.value`, `attribute.value.split(separator)` или `element.defaultValue`.

---

### getSvgUrl

`({ elementConfig, layerInfo, attributes }) => string | null`

Получает URL SVG — первый непустой источник выигрывает: `attributeIcon` (иконка из настроек атрибута слоя, через `getAttributeIconUrl`) → `attributeName` (значение атрибута, через `getAttributeByName`) → `value`. Применяет `getResourceUrl`.

---

### getTabIds

`(nodes: readonly ConfigContainerChild[] | undefined) => string[]`

Id всех вкладок поддерева: дети каждого контейнера `Tabs` на любой глубине. По нему [[containers#TabsContainer|TabsContainer]] решает, известна ли выбранная вкладка виджету, а **resolveTabTarget** — где вкладка объявлена.

```ts
const tabIds = getTabIds(config.children); // ["tab_info", "tab_docs"]
```

---

### getTemplateNameFromAttribute

`(attribute: ClientFeatureAttribute) => ContainerTemplate`

Маппинг `AttributeType` на `ContainerTemplate` для Edit-контейнеров: атрибут с `subType === StringSubType.Attachments` → `EditAttachment` (проверяется первым); далее по `AttributeType`: `Boolean` → `EditBoolean`, `Int32/Int64/Double` → `EditNumber`, `DateTime` → `EditDate`, иначе → `EditString`.

---

### getDisplayTemplateNameFromAttribute

`(attribute?: ClientFeatureAttribute) => ContainerTemplate | null`

Для display-режима (не edit): возвращает специальный `ContainerTemplate` для атрибута, если он требует особого рендера (`subType === StringSubType.Attachments` → `ContainerTemplate.Attachment`), иначе `null`. Используется в [[hooks|хуке]] `useRenderContainer` для переопределения template дочернего контейнера в `OneColumn`/`TwoColumn`.

---

### getThemeByName

`(themeName: ThemeName) => DefaultTheme`

Возвращает объект темы для `ThemeProvider`: `ThemeName.Dark` → `darkTheme`, любое другое значение → `defaultTheme`. Используется в шапках `FeatureCard*Header` для принудительной темы шапки независимо от глобальной.

---

### getTotalFromAttributes

`(children, attributes) => number | string`

Суммирует числовые значения атрибутов из `attributes` по `attributeName` в дочерних. Возвращает `.toFixed(0)`.

---

### getTotalFromRelatedFeatures

`(data: FilterItem[]) => number | string`

Суммирует `value` из массива `FilterItem`. Возвращает `.toFixed(0)`.

---

## Форматирование

### formatChartRelatedValue

`(t, value, layerInfo, relatedAttributes) => string | number`

Форматирует значение чарта с учётом типа атрибута Y-оси через `formatAttributeValue`.

---

### formatConditionValue

`({ value, attributeType, defaultValue, checkQuotes?, isSetParams? }) => string`

Форматирует значение фильтра для вставки в EQL-условие. Оборачивает строки в кавычки, форматирует массивы как `[v1,v2,v3]`, даты как `#'...'`. `boolean` уходит как `true` / `false` без кавычек, пустое значение (**isEmptyValue**) — пустой строкой.

---

### formatDataSourceCondition

`({ condition?, configFilters?, filters, dataSources?, dashboard?, attributes?, geometry?, extent?, zoomLevel?, projectName?, projectAlias?, layerParams?, eqlParameters?, contextSources? }) => string | string[]`

Подстановки в EQL-условие — обёртка над общим резолвером строк конфига (см. [[concepts#Подстановки в строках конфига|Основные понятия]]) в режиме «условие». Ведущие `$(params)` секции форматируются отдельно (даты без `#'…'`), остаток — по секциям `AND`. Заменяет все вхождения `%name[.min|.max|.lN|.prop]`, `$dashboard:name[...]`, `$dashboard:dataSource:field`, `{attributeName}`, `$card`, `%geometry`, `%extent`, `%zoom`, `%project[.name|.alias]`; eql-параметры слоя подставляются по имени.

- `dataSources` — для `%name.prop` через `relatedDataSource`.
- `dashboard` (`{ selectedFilters, configFilters, dataSources }`) — стор для `$dashboard:`. Не задан — `$dashboard:` читает `filters` / `configFilters`.
- Системные значения имеют приоритет над одноимённым фильтром. `%extent`, `%geometry`, `%project` уходят в кавычках, `%zoom` — числом.
- Фильтр подставляется, только если он есть в `configFilters`. Пустое значение оставляет плейсхолдер.

`applyVarsToCondition` — то же для отдельной секции или массива секций без разбора `$(params)`.

`contextSources?: ConfigStringSources` добавляет `taskResponse`, `event`, `parameters` открытия модалки для `#field`, `$event`, `$params`. Остальные источники подстановок задаются явными аргументами. Массив `condition` форматируется поэлементно; отсутствующее условие даёт `""`. Выполнение EQL остаётся серверным — условия callback [[actions|Actions]] вычисляет отдельный evaluator.

---

### configString

Общий резолвер строк конфига (`utils/configString`):

| Функция | Назначение |
|---|---|
| `tokenizeConfigString(value)` | разбор строки на литералы и токены |
| `resolveConfigToken(token, sources, mode)` | сырое значение токена; `mode`: `"value"` / `"condition"` |
| `resolveQueryParameter(value, sources)` | значение параметра запроса. Строка из одного токена уходит сырым значением с типом; пустой или незнакомый фильтр не уходит (`undefined`), как и очищенный (`""` без `keepEmpty`, признак `omitFromQuery` у `ResolvedConfigToken`); незнакомое `{имя}` остаётся литералом (JSON, шаблон сервиса). Токены внутри строки интерполируются текстом |
| `resolveConfigString(value, sources)` | строка UI: целиком — значение с типом, внутри текста — массив через `", "`, пустое — `""` |
| `formatConditionString(condition, sources, eql?)` | условие слоя |
| `resolveElementStrings(element, sources)` | `value`, `defaultValue`, `options.label/placeholder/title` узла; без подстановок — тот же объект |
| `resolveFilterDefaults(configFilters, dashboard)` | `defaultValue: "$dashboard:…"` фильтров виджета |
| `referencesFilters({ value, widgetNames, dashboardNames, hasDashboardStore })` | ссылается ли строка на изменившиеся фильтры — для перезапроса |
| `isDashboardReference(value)` | строка содержит `$dashboard:` |
| `getFilterTokenValue({ name, prop, store, mode })` | значение токена фильтра из стора: `.min` / `.max`, `.lN`, `.prop`, дефолт |
| `formatConditionSection(section, sources, options?)` | одна секция условия (без разбора `$(params)`) |
| `getSingleToken(segments)` | токен, если строка целиком — один токен (значение уходит с типом) |
| `joinConfigSegments(segments, formatToken)` | склейка сегментов: токен заменяется своим форматом, незнакомый остаётся как написан |
| `getDashboardStore(sources)` | стор фильтров и датасорсов дашборда; вне дашборда — стор своего виджета |

Общая грамматика использует `CONFIG_TOKEN_REGEXP` и добавленные в `tokenizeConfigString` префиксы [[actions|Actions]]. Виды токенов: `filter` (`%name[.prop]`, `$dashboard:name[.prop]` — поле `scope`), `dataSource` (`$dashboard:<датасорс>:<поле>`), `card` (`$card:<слой>:<поле>`), `attribute` (`{name}`), `action` (`#field`, `$event[.path]`, `$params[.path]`). У `action` поле `scope` равно `"result"`, `"event"` или `"parameters"`, поле `path` задаёт путь свойства. Незнакомый токен (`known: false`) остаётся в строке как написан.

`ConfigStringSources`: `widget` (`%`), `dashboard` (`$dashboard:` — фильтры и датасорсы дашборда), `attributes`, `layerInfo`, `geometry`, `extent`, `zoomLevel`, `projectName`, `projectAlias`, `taskResponse`, `event`, `parameters`. Для виджета их собирает [[hooks#useConfigStringSources|хук useConfigStringSources]]. Новые префиксы экранируются обратной косой чертой; фрагмент URL `/report#section` остаётся литералом. Одиночный токен сохраняет тип, интерполяция зависит от режима резолвера.

**Типы** (`utils/configString/types.ts`, экспортируются из `utils`): `ConfigToken` — union `ConfigFilterToken` (`kind: "filter"`, `scope: ConfigFilterScope` = `"widget"` | `"dashboard"`, `name`, `prop?`, `raw`) | `ConfigDataSourceToken` | `ConfigCardToken` | `ConfigAttributeToken` | `ConfigActionToken`; `ConfigStringSegment` — литерал или токен (результат `tokenizeConfigString`); `ConfigTokenMode` — `"value"` | `"condition"`; `ConfigSystemFormat` — `"quoted"` | `"number"`, как системное значение вставляется в условие; `ResolvedConfigToken` — результат `resolveConfigToken`. `ConditionEqlParams` (`eqlParameters?`, `layerParams?`) — EQL-параметры слоя для `formatConditionString` и `formatConditionSection`. Префиксы — константы `FILTER_PREFIX` (`%`), `PROVIDER_PREFIX` (`$`) и enum `ProviderPrefix` (`card`, `dashboard`).

---

### applyTreeFilterToCondition

`(condition: string, name: string, value: TreeFilterValue, isSingle?: boolean) => string`

Подставляет в EQL-условие плейсхолдеры уровней иерархического фильтра «tree» — `%name.l{N}` — значениями id соответствующего уровня (формат `[id1,id2,...]` для оператора `IN`). Уровни, отсутствующие в значении (или пустые), не подставляются — плейсхолдер остаётся нетронутым. Форматирование значений уровня делегирует **formatConditionValue**.

Type-guards самого значения живут в соседнем модуле — **filterValueKind** (см. ниже).

---

### filterValueKind

Два type-guard'а для объектных значений фильтра. Угадывать вид значения по форме нельзя: `tree` и `features` оба объекты — поэтому дискриминатором служит `ConfigFilter.valueType` (см. [[concepts|Основные понятия]], «Фильтры»).

| Функция | Сигнатура и назначение |
|---|---|
| `isFeaturesFilterValue` | `(value?) => value is FeaturesFilterValue` — значение `valueType: "features"` (строки контейнера [[containers\|`StructuredData`]]). Форма самодостаточна (`type: "FeatureCollection"` + массив `features`), поэтому конфиг для проверки не нужен |
| `isTreeFilterValue` | `(value?, configFilter?) => value is TreeFilterValue` — объектное значение иерархического фильтра «уровень → массив id». Решают два значения `valueType`: `"tree"` → да, `"features"` → нет |

Фолбэк `isTreeFilterValue` (когда `valueType` не задан) намеренно узкий — все ключи вида `l{N}`, все значения массивы. Он нужен существующим конфигам: у tree-фильтров там `valueType` либо отсутствует, либо объявлен как `"array"` (значение при этом всё равно объектное), и трактовать такой фильтр как не-tree значило бы сломать их. Пустой объект — это tree с пустым выбором, а не «неизвестное значение». `Date` отсекается явно.

---

### scalarFilterValue

Преобразования значения одиночных фильтров `number` и `boolean` между стором фильтров и контролом. Используют `NumberFilter` и `BooleanFilter` ([[containers#FiltersContainer|FiltersContainer]]) и чипы [[components#HiddenTitleItems|HiddenTitleItems]].

| Функция | Сигнатура и назначение |
|---|---|
| `toNumberFilterValue` | `(value: unknown) => number \| null` — значение фильтра `number` для контрола. Пустое и неразбираемое — `null`, а не `0` |
| `toBooleanFilterValue` | `(value: unknown) => boolean` — значение фильтра `boolean` для контрола: истина только для `true` и строки `"true"` (дефолт из `$dashboard:` может прийти строкой) |
| `clampNumberFilterValue` | `(value: number, min = -Infinity, max = Infinity) => number` — притягивает значение к границам |
| `formatNumberFilterValue` | `(value: unknown, unitsLabel?: string) => string` — подпись значения: с `unitsLabel` через пробел, без него `String(value)` |

```ts
toNumberFilterValue("15");            // 15
toNumberFilterValue("");              // null
toBooleanFilterValue("true");         // true
clampNumberFilterValue(120, 0, 100);  // 100
formatNumberFilterValue(15, "%");     // "15 %"
```

---

### getMapViewDataSources

`(dataSources?: ConfigDataSource[]) => ConfigDataSource[]`

Источники, чей запрос зависит от текущего вида карты: в `parameters` или `condition` встречаются `%extent` / `%zoom` — строкой целиком или внутри строки (`"bbox=%extent"`). При движении карты перезапрашивают только их — иначе каждый пан дёргал бы все запросы страницы. Строки разбирает тот же токенизатор, что и резолвер подстановок (**configString**): `%zoomLevel`, `%extent_id` и `%zoom.min` в выборку не попадают.

Потребитель — клиентский [[hooks|хук]] `useMapViewRefetch` (client-new).

---

### getModalsDataSources

`(config?: ConfigContainer, modalIds?: string[]) => ConfigDataSource[]`

Источники модалок конфига (`config.modals[].dataSources`) без дублей по имени — выигрывает первый. Без `modalIds` — источники всех модалок, иначе только перечисленных. Внутри [[hooks#useConfigDataSources|useConfigDataSources]] (все модалки) и клиентского `useModalDataSources` (открытые модалки — см. [[setup#Ленивые источники модалок (client-new)|Подключение]]).

```ts
const openedModalDataSources = getModalsDataSources(config, openedModalIds);
```

---

### toConditionsArray

`(value?: string | string[]) => string[]`

Приводит `condition` источника (строка либо массив строк) к массиву для единообразного обхода.

---

### formatElementValue

**Назначение:** Форматирует значение элемента для отображения (с учётом `stringFormat`, типа атрибута), подставляет `defaultValue` для пустого значения и применяет оформление обёртки.

**Параметры:** объект

| Параметр | Тип | Назначение |
|---|---|---|
| `t` | `i18n["t"]` | Перевод при форматировании значения атрибута |
| `value` | `RenderElementValue` | Значение для отображения |
| `elementConfig` | `ConfigContainerChild` | Тип, атрибут, значение по умолчанию, опции и стиль элемента |
| `attributes` | `ClientFeatureAttribute[]` | Атрибуты текущего объекта |
| `wrap` | `boolean?` | Создавать обёртку значения; **getRenderElement** передаёт `true` по умолчанию |
| `hasOwnRoot` | `boolean?` | Контейнер сам владеет единственным корнем с идентификаторами и стилем |

**Возвращает:** `ReactNode | string`. При `wrap: false` возвращает значение без дополнительной `span`; если узел скрыт, для значения, не являющегося React-элементом, а также для типов `attributeAlias` / `attributeValue` возвращает `null`. Стили компонентного значения уже переданы его корню фабрикой **getRenderElement**. При `wrap: true` применяет авторский `style` и условный `display: "none"` к `ElementValueWrapper` или чипу `tagView`; контейнер с `hasOwnRoot` не дублирует обёрткой, кроме режима `tagView`. Опция `withDivider` добавляет разделитель только в режиме с обёрткой.

```ts
const content = formatElementValue({ t, value, elementConfig, attributes, wrap: false });
```

---

## Создание

### createConfigLayer

`(layerName: string) => ConfigLayer`

Создаёт видимый слой с включённой выборкой объектов (`isVisible: true`, `selectable: true`), полной непрозрачностью (`opacity: 1`) и выключенным приближением при фильтрации (`filterZoomTo: false`).

---

### createConfigPage

`(props?: CreateConfigPageProps) => ConfigContainerChild`

Создаёт новую страницу с ID `page_${n}`, пустыми `children/layers/dataSources/filters/tasks`, дефолтными `position`, `resolution`, `baseMapName`.

---

### createNewPageId

`(pages: ConfigContainerChild[]) => number`

Вычисляет следующий свободный ID страницы (max существующего + 1).

---

## Размеры и стили

### getWrapperSizeStyle

`({ style, width, height, overflow, defaults, defaultWidth, heightAsMin }: WrapperSizeParams) => CSSObject | undefined`

Собирает CSS-объект корневой обёртки контейнера: внутренние дефолты плюс размеры из `options` (см. [[containers#Размерная модель обёртки (ContainerBoxOptions)|размерную модель]]). Результат уходит в styled-проп, а не в inline-style, поэтому перебивается снаружи обычной специфичностью — без `!important`. Опции перекрывают одноимённые поля авторского `style`.

Размер `"100%"` включает **fill-режим**: контейнер занимает ячейку целиком, для чего снимаются конфликтующие внутренние дефолты обёртки (`width`/`minWidth`/`maxWidth`/`marginLeft`/`marginRight` по горизонтали, `height`/`minHeight`/`maxHeight`/`marginTop`/`marginBottom` по вертикали), а контент лишается возможности её распирать (`min-width`/`min-height: 0`). Для fill-высоты добавляется `flex: 1 1 auto` — в колонке контейнер забирает остаток ячейки под заголовком, а не переполняет её на его высоту. `overflow` уходит в CSS как есть и ничем не подменяется.

`heightAsMin` (приходит из [[options#ConfigLayoutOptions|`options.autoHeight`]]) переводит высоту в `min-height`: узел не опускается ниже неё, но перерастает под содержимое. Парного `min-height: 0` в fill-режиме при этом нет — он немедленно погасил бы сам минимум, ради которого режим и включают.

Рядом экспортируются константа `FILL_SIZE` (`"100%"`), предикат `isFillSize(size)` и предикат `isFrSize(size)` — распознаёт долю трека сетки (`"2fr"`, `"1.5fr"`). Доля на самом узле трактуется как fill: применяет её родитель, собирая `grid-template-*` (см. **buildGridTemplate**). Парный хук — [[hooks|`useWrapperSize`]] (он передаёт `defaultWidth: FILL_SIZE`, поэтому контейнеры по умолчанию занимают всю ширину ячейки, а элементы — нет).

---

### toCssSize

`(size?: CssSize) => string | undefined`

Приводит размер из конфига к CSS-значению: число → пиксели (`"12px"`), строка → как есть. Нужен там, где значение подставляется в CSS-строку (`width: ${...}`) — в отличие от inline-style и css-объекта styled-components, которые добавляют `px` к числам сами.

Рядом — `toPxNumber(size)`: пиксельное число для API, которым нужен именно `number` (геометрия графиков). Относительные значения (`"100%"`, `"10rem"`) числом не выражаются и дают `undefined`, чтобы вызывающий код взял свой дефолт.

---

## Проверки

### checkEqualOrIncludes

`<T>(arrayOrSingle: T | T[], value: T) => boolean`

`Array.includes` если массив, иначе `===`.

---

### checkIsLoading

`(dataSources, config, filters) => boolean`

Проверяет, загружаются ли источники данных для фильтров контейнера: `true`, если у ребёнка с `options.filterName` в конфиге фильтра задан `relatedDataSource`, а такого источника ещё нет в `dataSources`. Фильтры без `relatedDataSource` (в том числе `number` и `boolean`) загрузки не ждут.

---

### hasContainerBgImage

`(elementConfig?: Pick<ConfigContainerChild, "children">) => boolean`

Есть ли у узла конфига слот фонового изображения — ребёнок с `id: "bgImage"` (`BG_IMAGE_SLOT_ID`).

Слой фона рисуется **только** по этому признаку: без узла `bgImage` в конфиге пустой абсолютно позиционированный `div` в DOM не появляется вовсе. Тот же признак поднимает корень контейнера в хост слоя (`$hasBgImage` → `bgImageHostMixin`). Потребители — [[components|`ContainerBackground`]], [[hooks|`useWrapperSize`]] и [[hooks|`useBgImageHost`]]. Механика целиком — в [[concepts#Универсальные слоты и фон контейнера|Основных понятиях]].

---

### isCrossOriginUrl

`(url?: string | null) => boolean`

Ведёт ли адрес на **чужой** origin — сервер, который ничего не знает ни про наш токен, ни про наши заголовки. Относительный адрес (`/sp/resources/file/<id>`) всегда свой; абсолютный сравнивается с `location.origin`, поэтому `https://<наш хост>/sp/...` тоже считается своим.

Проверка не сводится к `^https?://`, как флаг `isExternal` у вложений: там достаточно отличить ссылку от файла каталога, а здесь решается, отправлять ли `Authorization`. Разобрать адрес не удалось — считаем его своим, пусть с ним разбирается обычный путь загрузки. Потребители — [[hooks|`useFetchWithAuth`]] и [[hooks|`useFetchImageWithAuth`]].

---

### isEmptyElementValue

`(value?: unknown) => boolean`

`value === "" || value === null || value === undefined`

---

### isEmptyValue

Аналог `isEmptyElementValue`.

---

### isHiddenEmptyValue

`({ value, children, hideEmpty, renderElement }) => boolean`

Проверяет, нужно ли скрыть элемент (`hideEmpty: true`) при пустом значении. Учитывает дочерний `id: "value"`.

---

### isNotValidSelectedTab

`(tabId: string, selectedTabId: string) => boolean`

Возвращает `true` если `selectedTabId` не входит в `tabId` (поддерживает массив).

---

### isVisibleContainer

`(id, expandable, expanded, expandedContainers) => boolean`

Если не expandable → всегда `true`. Иначе смотрит в `expandedContainers[id]`, fallback на `expanded`.

---

## Операции с источниками данных

### selectUpdatingDataSources

`({ configDataSources?, filters?, configFilters?, dashboard?, prev }) => ConfigDataSource[] | undefined`

Какие источники перезапросить после изменения фильтров. Чистая функция, ядро `getUpdatingDataSources` [[hooks|хука]] `useDataSources` (хук хранит снимки `prev` и обновляет их, когда список не пуст).

| Параметр | Описание |
|---|---|
| `configDataSources` | источники конфига |
| `filters` / `configFilters` | выбранные фильтры виджета и их конфиг |
| `dashboard` | стор фильтров дашборда (`{ selectedFilters, configFilters, dataSources }`) — только у карточки |
| `prev` | снимок прошлого расчёта `UpdatingDataSourcesSnapshot`: `{ filters?, configFilters?, dashboardFilters? }` |

Изменением считаются: смена выбранного фильтра виджета (**getChangedFilterNames**), смена дефолта невыбранного фильтра (**getChangedDefaultNames** — дефолт из `$dashboard:`), смена фильтра дашборда. Источник попадает в список, если его `parameters` или `condition` ссылаются на изменившийся фильтр — `%name` или `$dashboard:name`, целиком, со свойством или внутри строки (**referencesFilters**). Вид источника роли не играет: слой, python и внешний url без ссылки на фильтр не перезапрашиваются — `query`, `url`, `resourceId` уходят на сервер как есть и от фильтров не зависят. Нечего перезапрашивать — `undefined`.

```ts
const updating = selectUpdatingDataSources({ configDataSources, filters, configFilters, dashboard, prev });
```

---

### getChangedFilterNames / getChangedDefaultNames

- `getChangedFilterNames(filters, prevFilters, configFilters?) => string[]` — имена фильтров, чьё выбранное значение изменилось. Скаляры сравниваются как есть, массивы поэлементно, объектные значения (tree, features) — по JSON.
- `getChangedDefaultNames(configFilters, prevConfigFilters, filters) => string[]` — имена невыбранных фильтров, чей `defaultValue` изменился. Для потребителей это то же, что смена значения. Без прошлого снимка — пустой список.

---

### addDataSource

`(config, pageIndex, query, additional) => ConfigContainer["children"]`

Добавляет EQL-датасорс на страницу. Автоматически присваивает `name: "datasource_N"`.

---

### addDataSources

`(config, pageIndex, layerNames) => ConfigContainer["children"]`

Добавляет layer-датасорсы для массива `layerNames`.

---

### applyQueryFilters

`({ parameters, filters, selectedFilters?, dashboard?, geometry?, extent?, zoomLevel?, projectName?, projectAlias?, attributes?, layerInfo?, dataSources, contextSources? }) => Record<string, unknown>`

Резолвит значения `parameters` (EQL-параметров или параметров python-скрипта) — обёртка над резолвером строк конфига (см. [[concepts#Подстановки в строках конфига|Основные понятия]]) в режиме «параметры»:

- `%filterName` → значение фильтра; поддерживает `.min`, `.max`, `.lN`, `.property`, а также системные `%geometry`, `%extent` (строка EWKT) и `%zoom` (**число**);
- `%project`, `%project.name`, `%project.alias` → имя и алиас открытого проекта (см. [[concepts#Текущий проект|Основные понятия]]);
- `$dashboard:filterName[.prop]` → фильтр дашборда; `$dashboard:dataSource:fieldName` → поле первой строки датасорса дашборда (по имени, затем по `layerName`). Стор — `dashboard`; не задан — фильтры и датасорсы самого виджета;
- `$card:layerName:fieldName` → значение атрибута текущего объекта FeatureCard (из `attributes`, если `layerInfo.name === layerName`);
- `{attributeName}` → подстановка/интерполяция значений атрибутов объекта.

Строка-токен целиком уходит значением с типом. Пустой или незнакомый фильтр не отправляется. Токены внутри строки интерполируются текстом. Незнакомый `{name}` и строка на `$` без известного префикса уходят литералом.

Используется в источниках данных, а также билдером [[hooks|хука]] `useSavePrototypeBuilder` для сборки параметров `beforeSave`/`afterSave` скриптов.

`contextSources` передаёт данные открытия модального окна: `#field`, `$event`, `$params`. `parameters` имеет тип `Record<string, unknown>`; функция резолвит каждое верхнеуровневое значение и пропускает `undefined`. Рекурсивный обход вложенных объектов и массивов параметров Actions выполняет **resolveActionParameters**.

---

### getUpdatedDataSources (internal)

`(responses: DataSourcePromise[], currentDataSources: ConfigDataSource[], otherDataSources: FetchedDataSource[]) => FetchedDataSource[]`

Нормализует результаты `Promise.allSettled` и объединяет их с остальными источниками. Отдельный файл `utils/getUpdatedDataSources.ts` не реэкспортируется из `utils/index.ts`, но функция доступна в результате [[hooks#useDataSources|useDataSources]].

`features` или `items` успешного ответа становятся записями источника; EQL/URL получают порядковые ID и одинаковые `attributes`/`properties`. Ошибка даёт `features: null`, `attributes: null`. Описание атрибутов принимается массивом либо объектом `имя → настройки`; для Python без описания оно выводится из свойств первой записи (`Float` для чисел, иначе `String`).

```ts
const { getUpdatedDataSources } = useDataSources({ type, config: currentPage, filters });
const responses = await Promise.allSettled(requests);
const sources = getUpdatedDataSources(responses, requestedSources, otherSources);
```

---

### eqlParametersToPayload

`(parameters: ConfigDataSource["parameters"]) => Record<string, any>`

Преобразует EQL-параметры (`{ key: { default: value } }`) в плоский объект.

---

### removeDataSource

`(config, name, pageIndex) => ConfigContainer`

Удаляет датасорс по имени из конфига страницы и глобального конфига.

---

### updateDataSource

`(config, name, pageIndex, data) => ConfigContainer`

Обновляет поля датасорса (`Partial<Omit<ConfigDataSource, "name">>`) в конфиге страницы.

---

## Утилиты AttachmentContainer

Локальные в `containers/AttachmentContainer/utils/`:

### parseAttachments

`(rawValue: unknown) => Attachment[]`

Парсит сырое значение атрибута (строка, массив, JSON) в массив `Attachment` (`{ link, name, mimeType, date?, isExternal }`). Массив возвращает как есть, строку разбирает как JSON, остальное и ошибку разбора — `[]`.

---

### attachmentsFromFeatures

`(features?: FeatureDc[], mapping?: { attributeLink?, attributeName?, attributeMime?, attributeDate? }) => Attachment[]`

Извлекает вложения из features связанного источника данных согласно маппингу полей. Умолчания имён полей: `link`, `name`, `mimeType`, `date`. Feature без значения в поле ссылки пропускается; `name` без значения заменяется ссылкой; `isExternal` — ссылка начинается с `http://` или `https://`.

---

### getFileType

`(mimeType?: string, fileName?: string) => FileType`

Определяет `FileType` (`XLSX`, `PDF`, `CSV`, `PNG`, ...) из MIME-типа или расширения файла.

---

### getFileTypeIcon

`(fileType?: FileType) => string`

Возвращает URL иконки-заглушки по типу файла (для preview, когда сам файл не загружен или не является изображением). Для неизвестного типа и `undefined` — общая иконка файла.

---

### getMimeTypeFromUrl

`(url: string) => string`

Определяет MIME-тип по расширению файла в URL (с отбрасыванием query/hash). Возвращает пустую строку, если расширение неизвестно или отсутствует. Рядом экспортируется `getFileNameFromUrl(url)` — извлекает имя файла из URL (через `new URL`, с fallback на последний сегмент пути).

---

### saveBlobAsFile

`(blob: Blob, fileName: string) => void`

Отдаёт браузеру уже загруженный файл под именем `fileName`: создаёт object URL, кликает по скрытой ссылке с атрибутом `download` и убирает её из DOM. Нужна вложениям за авторизацией — их не отдать простой ссылкой, файл приходит через `api.catalog.getFile` (см. [[hooks|`useAttachmentDownload`]]).

Адрес отзывается не сразу, а через секунду: часть браузеров дочитывает поток уже после клика, и мгновенный `revokeObjectURL` обрывает сохранение.

---

## Утилиты сетки (grid)

Утилиты [[containers#Режим сетки (grid)|режима сетки]]. Часть отдаётся наружу через `grid/index.ts` — только листовые модули (`gridTracks`, `gridTree`, `createGridNodeId`): баррель `utils` оттуда не тянут, иначе цикл `getRenderElement → registry → контейнеры → grid` уронит инициализацию в TDZ. Операции раскладки (`gridOperations`) и DOM-чтение остаются внутренними. Типы и константы — [[types#Публичная поверхность сетки|Типы]].

### Треки (`gridTracks`)

| Функция | Сигнатура и назначение |
|---|---|
| `getLayoutChildren` | `(node?) => ConfigContainerChild[]` — дети, которые реально становятся треками: универсальные слоты (`NON_TRACK_SLOT_IDS` — `title`, `titleIcon`, `bgImage`) исключаются. `ContainerChildren` их не рендерит, и в `grid-template-*` их быть не должно — иначе треков окажется больше, чем ячеек, и раскладка съедет |
| `getTrackSizeKey` | `(axis) => "height" \| "width"` — в какой опции лежит доля трека: у строки — высота, у ячейки — ширина |
| `parseFrValue` | `(size?) => number` — доля числом. Значения не в `fr` (px, проценты, `auto`) сеткой не поддерживаются и считаются за `1fr`: смешение фиксированных и резиновых треков сломало бы инвариант ресайза «сумма долей пары неизменна» |
| `hasOwnHeight` | `(node?) => boolean` — задана ли узлу собственная высота (`options.height` или `style.height`). Узел без неё растягивается на высоту трека; заданную высоту трек не перебивает |
| `getTrackSizes` | `(children, axis) => number[]` — доли всех треков одного родителя в порядке следования |
| `roundFr` / `toFrSize` | `(value: number) => number` / `=> string` — округление до трёх знаков и сборка `"1.5fr"`. Без округления в конфиг попадают хвосты вида `1.0000000000000002fr` |
| `buildTrackTemplate` | `(sizes: string[], autoMin?) => string` — значение `grid-template-*` из готовых размеров. `minmax(0, X)` вместо голого размера: у голого трека неявный минимум `auto`, и широкий контент (таблица, график) распирает его изнутри, ломая пропорции. `autoMin` возвращает этот минимум — ровно то, ради чего включают `autoHeight` |
| `buildGridTemplate` | `(children, axis, autoHeight?) => string` — то же по долям детей. `autoHeight` отпускает минимум только у **строк**: ширину растить нечем, а `auto`-минимум колонки просто сломал бы пропорции |

### Дерево (`gridTree`)

| Функция | Сигнатура и назначение |
|---|---|
| `isGridNode` | `(node?) => boolean` — узел-сетка: `ContainersGroup` с `options.grid` |
| `setLayoutChildren` | `(node, children) => ConfigContainerChild` — подменяет «раскладочных» детей, сохраняя универсальные слоты заголовка и фона (кладутся первыми — их порядок относительно тела ни на что не влияет: тело их отфильтровывает, а `ExpandableTitle` и `ContainerBackground` ищут по `id`) |
| `mapNodeById` | `(node, id, mapper) => ConfigContainerChild` — иммутабельно применяет `mapper` к узлу с заданным `id` где угодно в поддереве; `null` из маппера удаляет узел. Незатронутые ветки возвращаются по прежней ссылке, поэтому `memo`-контейнеры не перерисовываются. Пустой `id` — no-op: иначе `undefined === undefined` совпало бы с корнем и правка ушла бы не туда |
| `containsNodeId` / `replaceNodesByIds` | Поиск id в поддереве и пакетная замена узлов |
| `findCellContext` | `(grid, cellId) => GridCellContext \| null` — ищет ячейку по всему дереву сеток, включая вложенные; возвращает ближайший к ней контекст (`grid`, `row`, `rows`, `cells`, `rowIndex`, `cellIndex`) |
| `getTrackSize` / `withTrackSize` | Прочитать и задать долю трека узла |
| `getAverageTrackSize` | `(tracks, axis) => number` — средняя доля: база для вновь добавляемого трека, чтобы он не выбивался из масштаба |
| `removeTracks` | `(tracks, indexes, axis) => ConfigContainerChild[]` — убирает треки, отдавая их доли соседу слева (у первого — соседу справа). Без передачи доли `fr` перенормируются сами, и вместе с удалённым треком визуально сместятся все остальные границы |
| `createGridCell` / `createGridRow` | `(factory, ...) => ConfigContainerChild` — пустая ячейка (`ContainersGroup` с `width`) и строка (`GridRow` с `height`, по умолчанию с одной пустой ячейкой) |

### Идентификаторы (`createGridNodeId`)

| Функция | Сигнатура и назначение |
|---|---|
| `collectConfigIds` | `(source: unknown, acc?) => Set<string>` — все `id` в поддереве конфига. Обходит объект целиком, включая метаданные, и поэтому резервирует также ID Actions при генерации сетки. Сам рендер ищет только визуальные узлы через **findDashboardNode**; дубликаты ID визуальных узлов по-прежнему недопустимы |
| `createGridIdFactory` | `(usedIds: Set<string>) => GridIdFactory` — фабрика уникальных id со сквозной нумерацией (`gridRow_1`, `gridCell_1`). Счётчик общий на страницу: сеток на ней может быть несколько, и локальные счётчики выдали бы им одинаковые id |

### Операции и DOM (внутренние)

| Модуль | Содержимое |
|---|---|
| `gridOperations` | `normalizeGrid`, `deleteCells`, `canMergeCells` / `mergeCells`, `canSwapCells` / `swapCells`, `getGridMenuState`, `applyGridAction` — применение [[types#Публичная поверхность сетки\|`GridEditAction`]] к черновику. Семантика операций — [[containers#Редактирование раскладки (editMode)\|Редактирование раскладки]] |
| `gridResizeOperations` | Пересчёт долей пары треков и высоты корня по итогу жеста |
| `readTrackPixels` | `(grid, axis) => number[]` — пиксельные размеры треков из computed `grid-template-*`, а не из прямоугольников ячеек: у отрисованного грида браузер отдаёт уже разрешённые used values, без зазоров |
| `readCellAtPoint` | Ячейка под курсором по маркеру `data-grid-cell` — цель перетаскивания |

---

## Прочие

### pieChartTooltipFromAttributes

`(t, data: PieChartData[], attributes: FeatureAttribute[]) => string`

Форматирует строку тултипа PieChart из атрибутов объекта.

---

### pieChartTooltipFromRelatedFeatures

`(t, data: PieChartData[], relatedAttributes, layerInfo) => string`

Форматирует строку тултипа PieChart из features связанного источника данных (аналог `pieChartTooltipFromAttributes` для related-features-сценария).

---

### roundTotalSum

`(value: number, fractionDigits?: number) => string | number`

`>= 1 000 000` → `"1.0M"`, `>= 10 000` → `"10.0K"`, иначе число без изменений; `0`/пустое значение → `""`. Число знаков после запятой — `fractionDigits`, по умолчанию `COMPACT_FRACTION_DIGITS` (`1`). Лежит не в `Dashboard/utils/`, а в общем `packages/react/src/utils/` — используется компонентом [[components|`Chart`]] для итога в центре PieChart и форматтером `formatAttributeValue` (там `fractionDigits` приходит из `stringFormat.rounding`).

---

### getShownItemsLimit

`(options: ConfigOptions) => number | undefined`

Сколько элементов списка показывать сразу. Заданы обе опции — выигрывает меньшая, не задана ни одна — предела нет. Отдельно от `sliceShownOtherItems` он нужен тем, кто режет список сам: [[hooks#useAttachmentsView|`useAttachmentsView`]] принимает предел числом, потому что у колонки вложений опций конфига нет.

---

### sliceShownOtherItems

`<T>(data: T, options: ConfigOptions, showMore?: boolean) => T`

Обрезает массив по `getShownItemsLimit(options)` если `!showMore`.

---

### tooltipNameFromAttributes

`(name: string, attributes: ClientFeatureAttribute[]) => string`

Возвращает `attribute.alias || name`.

---

### tooltipValueFromAttributes

`(t, value, name?, attributes?) => number | string | ReactNode`

Форматирует значение тултипа через `formatAttributeValue`.

---

### tooltipValueFromRelatedFeatures

`(t, value, relatedAttributes, layerInfo) => number | string | ReactNode`

Делегирует `formatChartRelatedValue`.

---

### toRenderableValue

`(value: unknown) => ReactNode`

Возвращает безопасное для рендера в React значение. Если на вход пришёл не-примитивный объект (массив или plain-object), не являющийся React-элементом, — возвращает пустую строку, чтобы избежать runtime-ошибки «Objects are not valid as a React child». React-элементы и примитивы проходят без изменений. Нужно там, где слот получает сырое значение атрибута, которое может быть структурированным payload (например, атрибут с `subType: Attachments`, чьё значение — `Attachment[]`).

---

### findDashboardNode

`(root: unknown, id: string | undefined) => ConfigContainerChild | undefined`

Ищет первое совпадение `id` только в ветвях `children`, `header`, `modals`. Массивы обходятся в исходном порядке; повторно посещённые объекты пропускаются. `actions`, `parameters`, данные записей и прочие метаданные не обходятся, поэтому совпавший `action.id` не подменяет визуальный узел.

```ts
const chart = findDashboardNode(config, "chart_sales");
```

---

## Связанные разделы

[[hooks|Хуки]] | [[concepts|Основные понятия]] | [[containers|Контейнеры]] | [[elements|Элементы]] | [[types|Типы]]

## Утилиты Actions

Публичные функции экспортируются из `actions/index.ts` и доступны из `@evergis/react` — в том числе `validateDashboardActions` и базовые типы определений, вызовов, callback и диагностики. Грамматика и сценарии — [[actions|Actions]].

### resolveTabTarget (internal)

`({ tabId, openedModals, modals, widgetNodes }) => TabTarget | null`

Владелец вкладки для действия `selectTab` (`actions/utils/`): сначала открытые окна (последнее открытое первым; конфиг окна берётся из `modals`), затем `widgetNodes` — страница и шапка виджета. Вкладка только в закрытом окне или нигде — `null`.

```ts
const target = resolveTabTarget({ tabId: "tab_docs", openedModals, modals, widgetNodes });
// { kind: "modal", modalId: "details" } | { kind: "widget" } | null
```

### isSetFiltersInEffect (internal)

`(filters: SelectedFilters, current: SelectedFilters | undefined, configFilters: ConfigFilter[] | undefined) => boolean`

«Действует» ли `setFilters` (`actions/utils/`): каждый фильтр действия уже равен эффективному значению — выбранному, а без выбора — `defaultValue` фильтра страницы (`getEffectiveFilterValue` рядом). `min`/`max` сравниваются, только если они есть в действии. Пустой набор фильтров — `false`. Используется нажатостью кнопок групп и `toggle`.

### getClearedFilters (internal)

`(filters: SelectedFilters, current: SelectedFilters | undefined, configFilters: ConfigFilter[] | undefined) => SelectedFilters`

Явно пустые значения для фильтров действия — снятие выбора `setFilters` с `toggle: true` (`actions/utils/`): `""`, а у массивного фильтра `[]`. `null` не используется: `getSelectedFilterValue` подставил бы вместо него `defaultValue`.

```ts
getClearedFilters({ view_mode: { value: "map" } }, current, configFilters); // { view_mode: { value: "" } }
```

### resolveActionInvocation

`(invocation: ConfigActionInvocation, scopes: ActionScopes) => ResolvedAction`

Inline-вызов нормализуется с `event: "click"` по умолчанию. Ссылка ищется от последнего scope к первому; локальное определение заменяет дальнее целиком. `options` объединяются через **mergeActionParameters**; наличие поля `callback` у ссылки заменяет callback определения, поля `onError` — `onError` определения. Неизвестный ID выдаёт ошибку.

```ts
const action = resolveActionInvocation({ id: "calculate", options: { parameters: { limit: 200 } } }, scopes);
```

### mergeActionParameters

`(base: unknown, override: unknown) => unknown`

Рекурсивно объединяет объекты без изменения входов; массив override заменяет исходный, `null` сохраняется. Служебные ключи `__proto__`, `constructor`, `prototype` исключаются. Используется также при сборке параметров Python-ресурса.

```ts
const options = mergeActionParameters({ parameters: { limit: 100, mode: "fast" } }, { parameters: { limit: 200 } });
// { parameters: { limit: 200, mode: "fast" } }
```

### resolveActionParameters

`(value: unknown, context: ActionExecutionContext) => unknown`

Рекурсивно обходит объекты и массивы, резолвит строковые листья через общий `configString`. Одиночный токен сохраняет тип; токен внутри текста становится строкой. Неизвестный одиночный токен даёт `undefined`, отсутствующий токен в интерполяции — пустой текст.

```ts
const parameters = resolveActionParameters({ limit: "%limit", object_id: "{gid}", result: "#price" }, context);
```

### parseActionCondition / evaluateActionCondition

**Сигнатуры:** `parseActionCondition(expression: string) => ConditionNode`; `evaluateActionCondition(expression: string, context: ActionExecutionContext) => boolean`.

Первая строит AST и выдаёт ошибку синтаксиса. Вторая вычисляет ограниченное подмножество JavaScript по данным контекста без `eval`; ошибка, отсутствующее значение или несовместимые типы дают `false`. Операторы `==`/`!=` не преобразуют типы. Точная грамматика — [[actions#Callback и условия|Callback и условия]].

```ts
const matched = evaluateActionCondition("#price > %price", context);
```

### createActionRuntime / executeActionSequence

**Параметры:** `createActionRuntime(options: ActionRuntimeOptions)`; `executeActionSequence(request: ActionRunRequest, options: ActionRuntimeOptions, control: ActionExecutionControl)`.

**Возвращает:** фабрика — `ActionRuntime` (`start`, `cancel`, `cancelAll`); исполнитель — `Promise<ActionExecutionContext>`. `start(request)` возвращает handle с `completion`, `cancel`, `signal`, `runId`, `sourceKey`, `scopes`. `completion` разрешается результатом со статусом `completed` / `cancelled` / `failed`; ошибка хранится в результате `failed`.

Callback выполняется до следующего вызова массива. Повторный запуск отменяет только прежнюю цепочку с тем же `sourceKey`; контекст клика и реестры фиксируются, живые фильтры читает `getSources`. Циклы допустимы, исполнитель периодически отдаёт управление браузеру. `handlers` запроса передаются в `control` по ссылке, без клонирования.

Сбой шага (разрешение ссылки, `options` после подстановок, исполнение) уходит в `onError` этого шага: в контекст добавляется `event.error`, очередь заменяется веткой `onError`, остаток цепочки не выполняется, а в конце исполнитель бросает `ActionHandledError` — итог `failed`, общее уведомление провайдер не показывает. Отмена (`signal.aborted`, ошибка с `cancelled: true`) в `onError` не попадает. Карта условий без совпадения и без `else` ошибку не обрабатывает. Подробнее — [[actions#Обработка ошибок шага (onError)|Actions]].

```ts
const runtime = createActionRuntime({ execute, getSources });
const run = runtime.start({ sourceKey: "sales/row/1", actions, scopes, context });
const result = await run.completion;
```

### getEventInvocations / getInvocationEvent

`getEventInvocations(actions: unknown, scopes: ActionScopes, event: ActionEvent) => ConfigActionInvocation[]`; `getInvocationEvent(invocation, scopes) => ActionEvent`.

Вызовы узла, которые запускает событие: событие берётся у вызова, иначе у определения, иначе `"click"`; неразрешимая ссылка сравнивается по своему `event`. Смотрит только верхний уровень массива. Используется привязкой кликов (`"click"`), контейнером StructuredData (`"save"`) и валидаторами.

```ts
const saveActions = getEventInvocations(elementConfig?.actions, scopes, "save");
```

### collectActionSteps

`(invocations: readonly ConfigActionInvocation[], scopes: ActionScopes) => ResolvedAction[]`

Все шаги цепочки: сами вызовы, их `callback` и `onError` со всеми ветками карты условий, включая `else`. Ссылки разворачиваются, неразрешимые пропускаются; каждый объект-вызов обходится один раз, поэтому циклы конечны. Нужна, чтобы узнать, есть ли в save-цепочке `saveToLayer` (ограничения схемы StructuredData, проверки валидатора).

```ts
const writesToLayer = collectActionSteps(saveActions, scopes).some(({ type }) => type === "saveToLayer");
```

### validateDashboardActions

`(config: unknown) => ActionValidationIssue[]`

Проверяет реестры root/page/modal отдельно от визуальных вызовов: структуру, дубли ID внутри scope, разрешение ссылок, параметры семи действий (`runTask`, `setFilters`, `openUrl`, `openModal`, `selectTab`, `saveToLayer`, `showNotification`), `callback` и `onError` и их синтаксис, ссылки на задачи/модалки. Размещение: `saveEventPlacement` — `event: "save"` не у StructuredData или внутри `callback`/`onError` (error), у StructuredData без `editMode` (warning); `saveToLayerPlacement` — `saveToLayer` вне save-цепочки (error). Клиентский валидатор дополнительно проверяет save-цепочку StructuredData: `saveToLayer` без источника-слоя (`save-to-layer-without-layer`), цепочку без источника, не пишущую `filterName` (`save-chain-skips-filter`, warning), и игнорируемую `options.saveToLayer` (`orphan-option`). Циклы ссылок допустимы. Диагностика содержит `path`, `code`, `message`, `ownerId?`, `severity: "error" | "warning"`; не-объект даёт пустой список. Включение в клиентский валидатор — [[setup#Подключение Actions|Подключение Actions]].

```ts
const issues = validateDashboardActions(config);
const errors = issues.filter(({ severity }) => severity === "error");
```
