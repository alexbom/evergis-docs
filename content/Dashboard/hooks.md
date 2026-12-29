# Хуки

## Обзор

Хуки расположены в `D:/projects/spcore_api/packages/react/src/components/Dashboard/hooks/`. Предоставляют бизнес-логику для компонентов Dashboard и FeatureCard.

Публичные экспорты — см. `hooks/index.ts`. Internal-хуки (`useEditControl`, `useRenderContainer`, `useRenderContainerItem`) используются внутренними контейнерами и не экспортируются наружу.

Общий API создания объектов находится в `packages/react/src/hooks/featureCreation/` и также экспортируется из `@evergis/react`: `useFeatureCreator`, сервис `createLayerFeature` и [[types#Типы создания объектов|типы запросов]].

Серверные хуки сохранения (`useFeatureSaveHooks`, `useBeforeSave`, `useAfterSave`, `useSavePrototypeBuilder`) реализуют механизм `beforeSave`/`afterSave` python-скриптов — концептуально описан в [[concepts#Серверные хуки сохранения (beforeSave / afterSave)|Основных понятиях]].

---

## useActionEffectChecker

**Назначение:** Проверка «действуют ли действия узла» для нажатого вида кнопок [[containers#ControlsGroupContainer|ControlsGroupContainer]] и [[containers#TabsContainer|TabsContainer]] (`actions/hooks/`, internal). Учитывает click-вызовы верхнего уровня `setFilters` и `selectTab`, ссылки разворачивает через реестры области, подстановки разрешает перед сравнением. Правила — [[actions#Нажатость кнопок группы|Actions]].

**Параметры:** `type: WidgetType`

**Возвращает:** стабильную функцию `(actions?: ConfigActionInvocation[], attributes?: ClientFeatureAttribute[]) => boolean` — её зовут в цикле по кнопкам. `true`, если есть хотя бы одно `setFilters`/`selectTab` и действуют все такие действия.

```ts
const isInEffect = useActionEffectChecker(type);
const pressed = isInEffect(item.pressedActions ?? item.actions);
```

---

## useAfterSave

**Назначение:** Фабрика fire-and-forget действия после успешного сохранения объекта в FeatureCard. Запускает python-скрипт (`afterSave`) через remote task; показывает уведомление о прогрессе/успехе/ошибке, но **не блокирует** сохранение и ничего не возвращает в поток сохранения.

**Параметры:**

| Параметр | Тип |
|---|---|
| `hook` | `ConfigRelatedResource \| undefined` — описание `afterSave`-скрипта из `editConfiguration.options` |
| `buildPrototype` | `(hook, input: SaveHookInput) => TaskPrototypeDto` — билдер прототипа задачи (из `useSavePrototypeBuilder`) |

**Возвращает:** `(input: SaveHookInput) => Promise<void>`

Если `hook` неактивен (нет `resourceId` и `fileName` — см. `isHookActive`) — действие пропускается. См. [[types|тип]] `ConfigRelatedResource`, `SaveHookInput`.

```ts
const runAfterSave = useAfterSave(options?.afterSave, buildPrototype);
await runAfterSave({ featureId, changedProperties });
```

---

## useAttachmentDownload

**Назначение:** Скачивание вложения по требованию — файл запрашивается в момент клика, а не заранее. Отдаётся кнопке «Скачать» просмотрщика `Preview` в [[containers#AttachmentContainer|`AttachmentContainer`]] и `EditAttachmentContainer`.

**Параметры:** `items: Attachment[]` — тот же список, что рисует контейнер (индекс приходит от `Preview`)

**Возвращает:** `(index: number) => void`

Свой файл лежит за авторизацией, поэтому ссылкой его не отдать: он тянется через `api.catalog.getFile` и сохраняется из памяти утилитой [[utils|`saveBlobAsFile`]]. Внешнее вложение (`isExternal`) просто открывается в новой вкладке — кросс-доменный атрибут `download` браузер всё равно игнорирует.

Повторный клик по тому же файлу во время загрузки игнорируется (`inFlightRef` по `item.link`). Ошибка запроса уходит в уведомление из [[setup|GlobalContext]] (`notification.add`, длительность `DOWNLOAD_ERROR_DURATION`), а не в тишину.

```ts
const downloadByIndex = useAttachmentDownload(items);

<Preview images={images} onDownload={(_image, index) => downloadByIndex(index)} ... />
```

---

## useAttachmentItems

**Назначение:** Извлечение списка вложений (`Attachment[]`) из атрибута объекта или связанного источника данных. Используется в `AttachmentContainer` и `EditAttachmentContainer`.

**Параметры:** объект

| Параметр | Тип |
|---|---|
| `type` | `WidgetType?` |
| `elementConfig` | `ConfigContainerChild?` |
| `valueOverride` | `unknown?` |

**Возвращает:** `UseAttachmentItemsResult` — `{ items: Attachment[], attributeName?: string, rawValue: unknown }`

Если `options.relatedDataSource` задан — берёт features из источника через `attachmentsFromFeatures(features, mapping)` (mapping в `controls[0]`). Иначе парсит сырое значение через `parseAttachments(rawValue)`.

```ts
const { items } = useAttachmentItems({ type, elementConfig });
```

---

## useAttachmentPreviewImages

**Назначение:** Превращает список `Attachment[]` в `IPreviewImage[]` для компонента `Preview` из `@evergis/uilib-gl`. Для изображений из защищённого хранилища загружает blob через `api.catalog.getFile`, кэширует `URL.createObjectURL`, отслеживает loading/error. Для внешних URL — отдаёт ссылку напрямую. Для не-изображений — иконку типа файла через `getFileTypeIcon`.

**Параметры:** объект

| Параметр | Тип |
|---|---|
| `items` | `Attachment[]` |
| `active` | `boolean` |

**Возвращает:** `IPreviewImage[]` — `{ src, fileName, hasError?, isLoading? }[]`

При размонтировании автоматически вызывает `URL.revokeObjectURL` для всех созданных blob URL.

---

## useAttachmentsView

**Назначение:** Вид списка вложений — плитка или строки, и сколько файлов из списка показано. Общий для [[containers#AttachmentContainer|контейнера вложений]] и колонки вложений таблицы: список у них один и тот же компонент, и считать видимое дважды незачем.

**Параметры:** объект `UseAttachmentsViewParams`
| Параметр | Тип | Описание |
|---|---|---|
| `items` | `Attachment[]` | Полный список файлов |
| `limit` | `number?` | Сколько показывать сразу. Не задан — показываются все |
| `initialViewMode` | `AttachmentViewMode?` | Вид при открытии, по умолчанию `"grid"` |

**Возвращает:** `AttachmentsView` — `{ visibleItems, hiddenCount, hasMore, showMore, setShowMore, viewMode, setViewMode }`

Предел приходит числом, а не опциями конфига: у контейнера он считается из `shownItems`/`otherItems` через [[utils|`getShownItemsLimit`]], а у колонки таблицы опций вида нет вовсе — там он зашит константой.

---

## useAutoCompleteControl

**Назначение:** Состояние автозаполнения для edit-контрола. Хранит текущее введённое значение и список опций; статические опции собираются из переданного списка значений, динамические — задаются через `setOptions`.

**Параметры:**

- `items` — `(string | number | boolean | null | undefined)[]?` — значения для статических опций (фильтруются по `Boolean`)

**Возвращает:**

| Поле | Тип |
|---|---|
| `value` | `string` |
| `setValue` | `(value: string) => void` |
| `onChange` | `(value: string) => void` |
| `options` | `IOption[]` — статические (если есть) либо динамические |
| `setOptions` | `(options: IOption[]) => void` |

```ts
const { value, options, onChange } = useAutoCompleteControl(variants);
```

---

## useBeforeSave

**Назначение:** Фабрика синхронной серверной проверки перед сохранением объекта в FeatureCard. Запускает python-скрипт (`beforeSave`) через remote task и **ждёт** его завершения: при `RemoteTaskStatus.Completed` resolves `true` (сохранение продолжается), иначе — `false` (сохранение должно быть отменено). Показывает уведомление о прогрессе/успехе/ошибке (текст ошибки берётся из `log` задачи).

**Параметры:**

| Параметр | Тип |
|---|---|
| `hook` | `ConfigRelatedResource \| undefined` — описание `beforeSave`-скрипта из `editConfiguration.options` |
| `buildPrototype` | `(hook, input: SaveHookInput) => TaskPrototypeDto` — билдер прототипа задачи (из `useSavePrototypeBuilder`) |

**Возвращает:** `(input: SaveHookInput) => Promise<boolean>` — `false` означает «проверка не пройдена, отменить save»

Если `hook` неактивен (нет `resourceId` и `fileName`) — возвращает `true` (проверка пропускается, сохранение не блокируется). См. [[concepts#Серверные хуки сохранения (beforeSave / afterSave)|Основные понятия]].

```ts
const runBeforeSave = useBeforeSave(options?.beforeSave, buildPrototype);

if (!(await runBeforeSave({ featureId, changedProperties }))) return; // save отменён
```

---

## useBgImageHost

**Назначение:** Пропсы хоста фонового слоя `bgImage` для корней, которые **не** берут пропсы из **useWrapperSize** — контейнеры, ставящие `id`/`style` руками (`Title`, `Icon`, `Tabs`, `AddFeature`, `ExportPdf`, `Progress`, `RoundedBackground`, `OneColumn`, `TwoColumn`, `DefaultAttributes`, `PagesContainer`, подтипы `Edit*`). Контейнеры на **useContainerRoot** / **useWrapperSize** этот хук не зовут напрямую: `useWrapperSize` вызывает его сам и кладёт результат в `root` — так признаки хоста считаются в одном месте.

**Параметры:**

| Параметр | Тип |
|---|---|
| `elementConfig` | `BgImageHostConfig?` = `Pick<ConfigContainerChild, "children" \| "options">` — узел конфига контейнера |

**Возвращает:** `BgImageHostProps` — `{ $hasBgImage: boolean; $innerPadding: boolean }`

| Проп | Источник | Что включает в `bgImageHostMixin` |
|---|---|---|
| `$hasBgImage` | среди `children` есть узел с `id: "bgImage"` ([[utils\|`hasContainerBgImage`]]) | `position: relative` + `isolation: isolate` |
| `$innerPadding` | `options.innerPadding` | `padding: 1rem` (`CONTAINER_INNER_PADDING`) под селектором `&&` |

Гейты **раздельные**. Для `$hasBgImage` это принципиально: `position: relative` меняет containing block для абсолютно позиционированных потомков (контролы слайдшоу, подписи прогресса), поэтому включается только там, где автор конфига действительно попросил фон. `$innerPadding` фоном не обусловлен — отступ содержимого нужен и без картинки; двойной селектор `&&` поднимает специфичность, чтобы перебить `padding` из `$sizeCss` и внутренних `defaults` контейнера, оставив авторский inline-`style` сильнее.

Третья опция фона, `options.outflow`, сюда **не** входит: вылет за края — свойство самой картинки, его читает слой [[components|`ContainerBackground`]] пропом `$outflow`, а не хост. Механика целиком — в [[concepts#Универсальные слоты и фон контейнера|Основных понятиях]].

```ts
const bgImageHost = useBgImageHost(elementConfig);

return (
  <TitleWrapper id={id} style={style} {...bgImageHost}>
    <ContainerBackground elementConfig={elementConfig} renderElement={renderElement} />
    ...
  </TitleWrapper>
);
```

---

## useChartChange

**Назначение:** Кастомизация визуального отображения чарта (цвета, ширина, маркеры). Использует `@evergis/charts` customize API.

**Параметры:**
| Параметр | Тип | Описание |
|---|---|---|
| `dataSources` | `ConfigDataSource[]` | Источники данных страницы |
| `chartId` | `string` | ID элемента чарта |
| `width` | `number \| string` | Ширина |
| `height` | `number` | Высота |
| `fontColor` | `string` | Цвет текста осей |
| `relatedAttributes` | `ConfigRelatedDataSource[]` | Связанные атрибуты |
| `defaultColor` | `string` | Цвет по умолчанию |
| `markers` | `BarChartMarker[] \| string` | Маркеры |
| `showMarkers` | `number` | Шаг показа маркеров |
| `decorateLegacySeries` | `boolean?` | По умолчанию `true`. В режиме серий `Chart` передаёт `false`, чтобы сохранить разрывы линий и заливку областей, рассчитанную для накопления |

**Возвращает:** `[customize, onChange]` — `customize` — функция кастомизации для передачи в чарт; `onChange(range)` — перерисовывает линию и заливку по выбранному диапазону (в процентах ширины)

Текст делений шкал хук **не форматирует**: это делает **useChartAxisTickFormat** ещё в генераторе оси (`tickFormat`), до того как d3 измерит ширину шкалы. В `customize` подписи делений осей Y только укорачиваются многоточием (`wrap`: текст длиннее 60px — 80px минус поля по 10px) и перекрашиваются в `fontColor`. От **useChartAxisAttributes** хук берёт только `strokeColors` — цвета линий и градиентной заливки по порядку серий (не задан — `defaultColor`).

---

## useChartAxisAttributes

**Назначение:** Оси значений линейного графика и атрибуты, по `stringFormat` которых форматируются деления — отдельно для левой и правой шкалы.

**Параметры:**
| Параметр | Тип | Описание |
|---|---|---|
| `dataSources` | `ConfigDataSource[]` | Источники данных страницы |
| `relatedAttributes` | `ConfigRelatedDataSource[]` | Связанные источники элемента `chart` |

**Возвращает:** `{ axes, strokeColors, leftAxisAttribute, rightAxisAttribute }`. Тип атрибута оси экспортируется как `ChartAxisAttribute` (тип `leftAxisAttribute`).

---

## useChartAxisTitles

Хук подготавливает подписи, видимость шкал и сетку для `line`, `bar`, `horizontalBar` и `bubble`. Настройки осей вычисляет [[utils#resolveChartAxes|resolveChartAxes]].

| Поле аргумента | Тип | Назначение |
|---|---|---|
| `options` | `ConfigOptions?` | Опции элемента `chart`. Тип графика определяется по `options.chartType` |
| `axes` | `ConfigRelatedDataSource[]` | Отображаемые серии значений. При `lineStacked: true` все серии относятся к левой стороне |
| `relatedAttributes` | `ConfigRelatedDataSource[]?` | Все источники, включая параметры `bubble`. По умолчанию `[]` |
| `isLineChart` | `boolean?` | Остался в типе аргумента. Хук не читает этот флаг |

**Результат**

| Поля | Назначение |
|---|---|
| `resolvedAxes` | Оси категорий и значений с учётом ориентации графика |
| `axisTitles.left`, `axisTitles.right` | Подписи вертикальных осей в формате `{ title, color? }`. Правая используется только у `line`. Если на стороне одна серия `line`, подпись может получить её цвет |
| `hasTopTitles`, `hasSideTitles`, `axisTitlesHeight` | Размещение подписей и высота верхней строки в пикселях. Без верхней строки высота равна нулю |
| `hideHorizontalAxis`, `hideVerticalAxis` | Видимость шкал X и Y после учёта ориентации. Значение `true` скрывает шкалу |
| `hideLeftAxis`, `hideRightAxis` | У `line` явно заданное `axis.values.hide` применяется к обеим сторонам. Иначе сторона скрыта, если у неё нет серий или все они скрывают шкалу |
| `showGrid` | Показывать сетку независимо от видимости шкал |

У `line` слева используется текст вертикальной оси из `resolvedAxes`. При его отсутствии хук берёт первую заполненную подпись левой серии. Справа всегда используется первая заполненная подпись правой серии.

```ts
const { axisTitles, hideHorizontalAxis, showGrid } = useChartAxisTitles({
  options,
  axes: displayAxes,
  relatedAttributes
});
```

---

## useChartAxisTickFormat

**Назначение:** Форматтеры делений левой и правой шкал линейного графика по `stringFormat` своего атрибута. Отдаются в `tickFormat` генератора оси, а не подменяют текст после отрисовки: d3 измеряет ширину шкалы по нарисованным подписям и по ней сдвигает поле графика.

**Параметры:**
| Параметр | Тип | Описание |
|---|---|---|
| `dataSources` | `ConfigDataSource[]` | Источники данных страницы |
| `relatedAttributes` | `ConfigRelatedDataSource[]` | Связанные источники элемента `chart` |

**Возвращает:** `{ formatLeftTick, formatRightTick }` — `(value: d3.NumberValue) => string`

---

## useChartData

**Назначение:** Получение и форматирование данных для чарта из источников данных или атрибутов объекта.

**Параметры:**
| Параметр | Тип |
|---|---|
| `element` | `ConfigContainerChild` — конфиг чарт-элемента |
| `type` | `WidgetType` |
| `seriesMode` | `boolean?` — сохраняет порядок категорий из источника и отключает сворачивание хвоста в «Другое» |

**Возвращает** `{ data, loading, relatedSeries }`. `data` имеет тип `ChartDataProps[]`, `loading` — `boolean`. `relatedSeries` содержит записи `{ config, layerInfo, items }` в порядке `relatedDataSources`, включая пустые серии. При построении по атрибутам объекта этот массив пуст.

`ChartDataProps`: `{ items, layerInfo, attributeName, attributeUnits, dataSourceName, color, axisSide }`

Для `bubble` и `calendar` хук берёт только `relatedDataSources[0]` независимо от `axis.type`. [[utils#getDataFromRelatedFeatures|getDataFromRelatedFeatures]] преобразует записи в точки или дни.

Для остальных типов хук берёт все оси значений (`axis.type` равен `"y"` или не задан). У `radar` для режима серий достаточно одной такой оси. `color` берётся через `resolveAxis(...).color`, `axisSide` — через `getAxisSide` (см. [[utils#isValueAxis · getAxisSide · isRightAxis · hasAxisConfig|утилиты осей]]). Сторона едет вместе с данными серии: серии без значений потом отсеиваются, и сопоставлять их с осями по индексу уже нельзя. У графика по атрибутам объекта (без `relatedDataSources`) `axisSide` всегда `"left"`.

Конфиг источника оси ищется через **useConfigDataSources** — поэтому график в модалке работает и с источником из `config.modals[].dataSources`.

При `loading: true` хук сохраняет предыдущее значение `data`. Когда все источники осей вернули массивы `features`, пустой результат очищает прежние данные. График и легенда строят общую шкалу категорий по `relatedSeries` через [[utils#buildChartSeriesModel|buildChartSeriesModel]].

```ts
const axes = getChartAxes(chartElement) ?? [];
const seriesMode = usesChartSeries(chartElement?.options, axes.length);
const { data, loading, relatedSeries } = useChartData({ element: chartElement, type, seriesMode });
```

---

## useConfigDataSources

**Назначение:** Конфиги источников, доступных контейнерам виджета. Вне модального окна объединяет `currentPage.dataSources` (страница + корень) и источники **всех** модалок (`config.modals[].dataSources`), удаляя дубли по имени с приоритетом страницы. Внутри окна своего `WidgetType` возвращает `ModalDataContext.configDataSources`: страница + собственные источники этого окна. Только для поиска конфига по имени — в конфиг страницы результат не пишется.

**Параметры:** `type?: WidgetType` (default `Dashboard`)

**Возвращает:** `ConfigDataSource[]`

Используется в **useChartData**, **useRelatedDataSourceAttributes**, `useTreeFilterData` и `TextFilter` (`searchDataSource`). Источники модалок — утилита [[utils#getModalsDataSources|getModalsDataSources]]; область и загрузка окна — [[setup#Подключение Actions|Подключение Actions]].

```ts
const configDataSources = useConfigDataSources(type);
const configDataSource = configDataSources.find(({ name }) => name === relatedDataSource);
```

---

## useContainerAttributes

**Назначение:** Подготовка списка атрибутов и фабрики рендера для `OneColumnContainer` и `TwoColumnContainer`. Учитывает `options.attributes` (явный список) или все доступные `attributes` контекста + фильтр `useProjectHiddenAttributes` (см. `useLayerHiddenAttributes`).

**Параметры:** `Pick<ContainerProps, "elementConfig" | "type" | "renderElement">`

**Возвращает:** `{ getRenderContainerItem, attributesToRender }`
- `getRenderContainerItem` — фабрика из `useRenderContainerItem`
- `attributesToRender` — `string[] | null` (null если `options.attributes` не задан)

---

## useConditionalConfig

**Назначение:** Разрешает [[conditional-formatting|условное форматирование]] визуального дерева до расчёта раскладки. Берёт источники через **useConfigStringSources**; пока `isDataLoading` установлен, вычисляет только правила, чьи данные уже получены, а остальным узлам оставляет базовое оформление. Правила применяются на границе виджета, поэтому записи источника получают уже разрешённое дерево.

**Параметры:** `type: WidgetType`, `node: Node` — узел или дерево конфига

**Возвращает:** `Node` — конфиг того же типа с выбранным оформлением и удалёнными `conditions`; исходное дерево не мутирует

```ts
const resolvedConfig = useConditionalConfig(type, elementConfig);
```

---

## useConditionalHeader

**Назначение:** Возвращает шапку текущей страницы после разрешения [[conditional-formatting|условного форматирования]] через **useConditionalConfig**.

**Параметры:** `type?: WidgetType` (default `Dashboard`). Generic `Header extends ConfigContainerHeader` по умолчанию равен `ConfigContainerHeader`.

**Возвращает:** `Header | undefined` — разрешённую шапку или `undefined`, если шапки нет

```ts
const header = useConditionalHeader(WidgetType.FeatureCard);
```

---

## useConditionalVisibility

**Назначение:** Проверяет видимость узла с учётом родительского `ConditionalVisibilityContext`. Возвращает `false`, если скрыт родитель или у самого узла `visibility: false`.

**Параметры:** `node?: unknown` — узел с уже разрешённым [[conditional-formatting|условным форматированием]]

**Возвращает:** `boolean`. Отсутствующий узел сам по себе видимость не отключает.

```ts
const isVisible = useConditionalVisibility(elementConfig);
```

---

## useContainerRoot

**Назначение:** Пропсы двух узлов контейнера с заголовком — корня (`ContainerRoot`) и тела. Надстройка над **useWrapperSize**: тот же расчёт размеров, но результат разложен на две части. Используется почти всеми контейнерами, у которых есть `ExpandableTitle`.

**Параметры:**

| Параметр | Тип |
|---|---|
| `elementConfig` | `ConfigContainerChild?` — узел конфига контейнера |
| `defaults` | `CSSObject?` — внутренние дефолты корневой обёртки. Ссылка должна быть стабильной (константа или `useMemo`) |

**Возвращает:** `ContainerRootParts` — `{ root, body }`
- `root` — `WrapperRootProps` из **useWrapperSize**: `id`, `data-id`, `data-templatename`, авторский `style`, `$sizeCss`, `$noMargin` плюс пропсы хоста фона `$hasBgImage` / `$innerPadding` (см. **useBgImageHost**)
- `body` — `{ [CONTAINER_BODY_ATTRIBUTE], $sizeCss }`: маркер `data-container-body` для поиска тела по DOM плюс `flex: 1 1 auto; min-height: 0` (`CONTAINER_BODY_FILL_STYLE`), если у корня получилась определённая высота

> [!info] Почему один корневой узел
> Контейнер обязан рендерить ОДИН корень: фрагмент из заголовка и тела в строке (`options.column: false`) становится **двумя** ячейками родительского flex-row, и доля из `options.width` достаётся только телу. Поэтому `id`, `data-templatename`, `style` и размеры живут на корне, а телу отдаётся лишь остаток высоты под заголовком.
>
> Гейт fill-высоты берётся по **результирующей** высоте (`root.$sizeCss.height`, а при её отсутствии — `minHeight`), а не по `options.height`: высоту задаёт ещё и авторский `style`, и внутренние `defaults` контейнера. Значение `auto` высотой не считается — делить нечего.
>
> `minHeight` учитывается наравне с `height` ради режима [[containers#Рост под содержимое (autoHeight)|`autoHeight`]]: там корень несёт только минимум, и без этого тело осталось бы без `flex: 1 1 auto` — схлопнулось бы по содержимому, а минимум корня до треков внутри не дошёл бы вовсе.

```ts
const { root, body } = useContainerRoot({ elementConfig });

return (
  <ContainerRoot {...root}>
    <ContainerBackground elementConfig={elementConfig} renderElement={renderElement} />
    <ExpandableTitle elementConfig={elementConfig} type={type} renderElement={renderElement} />
    <Container {...body} isColumn>...</Container>
  </ContainerRoot>
);
```

---

## useDashboardHeader

**Назначение:** Данные для шапки дашборда (заголовок, иконка, изображение, тема). Шапку получает через **useConditionalHeader**; условная видимость слота `image` учитывается отдельно.

**Параметры:** нет

**Возвращает:**
| Поле | Тип |
|---|---|
| `pageId` | `string` |
| `header` | `ConfigContainerHeader \| undefined` — шапка после разрешения условного форматирования |
| `image` | `string \| null` |
| `icon` | `ReactNode` |
| `title` | `ReactNode` |
| `url` | `string` |
| `tooltip` | `ReactNode` |
| `themeName` | `ThemeName` |
| `isPaginationVisible` | `boolean` — в публичном режиме берётся `publicCapabilities.pagination ?? capabilities.pagination`, в остальных случаях — `capabilities.pagination`. Только `false` скрывает список страниц и стрелки |
| `onClickLogo` | `VoidFunction` |

```ts
const { title, icon, onClickLogo } = useDashboardHeader();
```

---

## useDataSources

**Назначение:** Публичная обёртка над загрузчиком **useDataSourceRequests** и выбором источников, затронутых фильтрами. Поддерживает EQL-запросы, layer features, Python remote tasks, URL-эндпоинты.

**Параметры:**
| Параметр | Тип |
|---|---|
| `type` | `WidgetType?` — виджет, чей контекст читается (по умолчанию Dashboard) |
| `config` | `ConfigContainerChild` — конфиг страницы |
| `attributes` | `ClientFeatureAttribute[]?` |
| `filters` | `SelectedFilters` |
| `layerParams` | `Record<string, string>?` |
| `eqlParameters` | `QueryLayerServiceConfigurationDc["eqlParameters"]?` |
| `contextSources` | `ConfigStringSources?` — дополнительный контекст подстановок `taskResponse`, `event`, `parameters` для источников модального окна |

**Возвращает:**
| Поле | Описание |
|---|---|
| `getDataSourcePromises(ds, newFilters?, offset?)` | Загрузить один источник данных |
| `getUpdatingDataSources()` | Вернуть источники, затронутые изменившимися фильтрами |
| `getUpdatedDataSources(responses, current, other)` | Смерджить ответы в массив `FetchedDataSource` |

Для не-дашборда (карточки) хук читает фильтры ближайшего дашборда через `useDashboardFilterStore` и передаёт их резолверу для `$dashboard:`. `getUpdatingDataSources` учитывает три вида изменений:
- фильтры виджета;
- дефолты фильтров, пришедшие из `$dashboard:`, пока фильтр не выбран;
- фильтры дашборда.

Ссылки ищутся по токенам: `%name`, `$dashboard:name`, в том числе внутри строки. Расчёт — чистая [[utils|утилита]] `selectUpdatingDataSources`; хук хранит снимки прошлых значений и обновляет их, когда список не пуст. Сам перезапрос карточки на смену фильтра дашборда запускает client-new (`useFeatureDataSources`).

Датасорсы дашборда для `$dashboard:<датасорс>:<поле>` берутся из того же стора (`useDashboardFilterStore`), на самом дашборде — из датасорсов виджета.

Одинаковые запросы, оказавшиеся в полёте одновременно, схлопываются в один: сигнатура собирается из уже подставленных фильтрами параметров запроса, и второй вызов получает тот же промис вместо нового обращения к серверу. Это дедуп конкурентных дублей, а не кэш — как только промис завершился, запись снимается.

```ts
const { getDataSourcePromises, getUpdatingDataSources } = useDataSources({ type, config: currentPage, filters });
```

---

## useDataSourceRequests (internal)

**Назначение:** Выполняет запрос одного источника. Вынесен в `hooks/useDataSourceRequests.ts`, но не реэкспортируется из `hooks/index.ts`. Используется публичным **useDataSources** и загрузчиком модалок.

**Параметры:** объект `DataSourceRequestOptions` — та же таблица, что у **useDataSources**. `contextSources` дополняет обычные источники подстановок; фильтры, карта, проект и атрибуты задаются аргументами загрузчика.

**Возвращает:** async-функцию `(source: ConfigDataSource, newFilters?: SelectedFilters, offset = 0) => Promise<...>`.

Выбор канала: `resourceId` → Python remote task; `url` → POST JSON; без `layerName` → EQL-запрос вместе с описанием атрибутов; с `layerName` → `api.layers.getFeatures`. Одновременные запросы с одинаковой резолвленной сигнатурой используют один промис в пределах экземпляра хука. Завершённые ответы не кэшируются.

```ts
// Внутри библиотеки; хосты используют useDataSources.
const load = useDataSourceRequests({ type, config: currentPage, filters, contextSources });
const response = await load(source, undefined, 0);
```

---

## useDataSourceLoading

**Назначение:** Признак «данных страницы нет вообще» для полноэкранной заглушки `DashboardLoading`. Как только пришёл первый источник, страницу наполняют сами контейнеры, каждый со своим `ContainerLoading` / `ChartLoading`. У модального окна отдельный гейт загрузки.

**Параметры:** `type: WidgetType`

**Возвращает:** `boolean` — `!!currentPage?.dataSources?.length && !dataSources?.length && !!isLoading`

**Где используется:** корневой `Dashboard`. Опираться на «сырой» `isLoading` страницы из **useWidgetContext** для гейта целого поддерева нельзя: этот флаг взводится на любой рефетч и гасит уже отрисованный контент. У общего modal host собственный гейт: **useModalSources** отдаёт `isLoading && !loaded.length`, поэтому загрузка окна не зависит от занятости страницы.

---

## useDiffPage

**Назначение:** Определяет, изменилась ли страница (используется для показа лоадера при переходе).

**Параметры:** `type: WidgetType`

**Возвращает:** `boolean` — `true` если переход на другую страницу ещё не завершён

---

## useEditControl

**Назначение:** Логика для edit-контролов. Находит контрол по `targetAttributeName`, равному атрибуту поля: `attributeName` ребёнка `{ id: "value" }`, если он есть, иначе `attributeName` самого узла. Без атрибута поля берёт первый контрол. Разрешает текущее значение (из `controls` или `attributes`, с фоллбэком на `defaultValue`), собирает список вариантов (из `variants` контрола или features связанного источника) и обработчик изменения. При наличии `defaultValue` и отсутствии значения проставляет его в `controls`. Internal-хук (не экспортируется).

**Параметры:**
| Параметр | Тип |
|---|---|
| `type` | `WidgetType` |
| `elementConfig` | `ConfigContainerChild` |

**Возвращает:** `{ control, value, dataSource, items, itemIcons, onChange }`
- `control` — найденный `ConfigControl | undefined`
- `value` — текущее значение атрибута (с учётом `defaultValue`)
- `dataSource` — связанный источник данных контрола
- `items` — `string[]` варианты значений
- `itemIcons` — сырые иконки вариантов, по индексу совпадают с `items`: `icon` из `variants` или атрибут `iconAttribute` записей источника
- `onChange` — `(value: EditAttributeValue) => void`

---

## useEditGroupAttributes

**Назначение:** Фильтрация атрибутов и контролов для `EditGroupContainer`. Исключает `idAttribute` слоя и (если `useProjectHiddenAttributes`) скрытые атрибуты проекта.

**Параметры:** `Pick<ContainerProps, "elementConfig" | "type">`

**Возвращает:** `{ filteredAttributes, filteredControls }`
- `filteredAttributes` — `ClientFeatureAttribute[]` без `idAttribute` и скрытых
- `filteredControls` — `ConfigControl[] | undefined` без контролов, чьи `targetAttributeName` входят в `hiddenAttributes`

---

## useEqualTileWidth

**Назначение:** Уравнивает ширину плиток ряда [[containers#DataSourceContainer|`DataSourceContainer`]] по самой широкой и ограничивает её шириной ячейки grid. Результат контейнер отдаёт в CSS-переменную `--tile-width`, которую читает каждая плитка.

**Параметры:** объект
| Поле | Тип | Описание |
|---|---|---|
| `enabled` | `boolean` | Замер включён. `false` для «Растянуть», «В столбец» и конфигов без `columns` — тогда возвращается `undefined`, и ширину задаёт grid-ячейка |
| `itemsCount` | `number` | Число записей источника: смена состава запускает перезамер |
| `columns` | `number` | Плиток в ряду — делитель доступной ширины |
| `gap` | `number` | Отступ между плитками, px |

**Возвращает:** `[ref: RefObject<HTMLDivElement>, width: number | undefined]` — ref вешается на контейнер ряда.

Натуральная ширина снимается временным inline `width: max-content` (снимает уже применённое ограничение, поэтому замер устойчив к динамике данных и не зацикливает `ResizeObserver`). Итог ограничен `(clientWidth − gap × (columns − 1)) / columns`: плитка задаёт ширину в px и в grid не сжимается вместе с треком, поэтому без ограничения плитки наезжали друг на друга — см. [[containers#DataSourceContainer|примечание про grid-режим]]. Перезамер идёт по `ResizeObserver` на контейнере.

```ts
const [tilesRef, tileWidth] = useEqualTileWidth({
  enabled: !column && !!columns && !stretch,
  itemsCount: dataSource?.features?.length ?? 0,
  columns: columns ?? 1,
  gap: gap ?? DEFAULT_TILE_GAP,
});
```

---

## useExpandableContainers

**Назначение:** Управление состоянием раскрытых/свёрнутых контейнеров.

**Параметры:** нет

**Возвращает:** `[expandedContainers: Record<string, boolean>, expandContainer: (id: string, expanded?: boolean) => void]`

```ts
const [expandedContainers, expandContainer] = useExpandableContainers();
```

---

## useExportPdf

**Назначение:** Экспорт DOM-элемента в PDF через `jsPDF` + `html2canvas`. Пагинирует по высоте дочерних элементов.

**Параметры:**
| Параметр | Тип | Default |
|---|---|---|
| `id` | `string` | — |
| `margin` | `number` | `20` |

**Возвращает:** `{ loading: boolean, onExport: VoidFunction }`

Имя файла: `yyyy-MM-dd_HH:mm:ss.pdf`

```ts
const { loading, onExport } = useExportPdf(getRootElementId(type));
```

---

## useFeatureCreator

**Назначение:** Публичный запуск создания объекта через `GlobalProvider.onCreateFeature`. Используется [[containers#AddFeatureContainer|AddFeatureContainer]] и может вызываться другими компонентами. Передаёт запрос хосту; рисование, карточка и явное сохранение находятся в приложении. Действие [[actions#addFeature|`addFeature`]] этим хуком не пользуется: оно вызывает хост напрямую, без общей блокировки повторного запуска.

**Параметры:** нет.

**Возвращает:** `FeatureCreator`:

| Поле | Тип | Описание |
|---|---|---|
| `startCreation` | `(options) => Promise<FeatureCreationSession \| void>` | Принимает `{ layerName, geometryType?, defaultAttributes? }`. Пресеты передаются копией, без подстановок. Завершается после включения рисования и отдаёт сессию хоста как есть: её `completion` сообщает, сохранён объект или нет |
| `isAvailable` | `boolean` | В глобальном контексте есть обработчик `onCreateFeature` |
| `isStarting` | `boolean` | Хост ещё обрабатывает запрос запуска. Это состояние запуска, а не сохранения карточки |

Повторный запуск во время ожидающего запроса блокируется: пока хост не включил рисование, любой вызов получает то же обещание, независимо от слоя. Ошибки запуска передаются вызывающему коду для отображения. Проверка доступности конкретного слоя, прав и совместимости геометрии — обязанность хоста. Контракт и подключение — в [[setup#Подключение создания объектов|Подключении]].

```tsx
const { startCreation, isAvailable, isStarting } = useFeatureCreator();

// Из обработчика кнопки; ошибки запуска обрабатывает вызывающий компонент.
await startCreation({
  layerName: "buildings",
  geometryType: OgcGeometryType.Polygon,
  defaultAttributes: { category: "residential", floors: 0, approved: false, note: null },
});
```

### createLayerFeature

Публичный сервис сохранения нового объекта, вызываемый после подтверждения карточки. Сигнатура: `createLayerFeature(api: FeatureCreationApi, options: CreateLayerFeatureOptions): Promise<LayerUpdateInfoDc>`.

| Поле `options` | Тип | Описание |
|---|---|---|
| `layerName` | `string` | Целевой слой |
| `properties` | `Record<string, unknown>` | Итоговые атрибуты после редактирования |
| `geometryType` | `OgcGeometryType \| EditGeometryType \| null` | Обязательный, уже разрешённый тип геометрии слоя; `null` и `OgcGeometryType.Unknown` означают слой без геометрии |
| `coordinates` | `FeatureCreationCoordinates` | Необязательные координаты GeoJSON в WGS84; для пространственного типа обязательны |

Сервис подготавливает обычную или multi-геометрию с `srId: 4326`, вызывает `api.layers.createFeatures` и возвращает результат API, включая `createdIds`. Для непространственного слоя геометрия в запрос не включается. Ошибки подготовки или API передаются вызывающему коду. Сервис не открывает карточку и не выполняет серверные save-хуки: их порядок остаётся у вызывающего сценария (`beforeSave` → создание → `afterSave`).

```ts
const result = await createLayerFeature(api, {
  layerName: "places",
  properties: { name: "Новый объект", approved: false },
  geometryType: OgcGeometryType.Point,
  coordinates: [37.62, 55.75],
});
```

---

## useFeatureSaveHooks

**Назначение:** Orchestrator-хук серверных `beforeSave` / `afterSave` python-скриптов. Читает их описание из `layerInfo.configuration.editConfiguration.options` (тип [[types|EditConfigurationOptions]]) текущего слоя FeatureCard и собирает готовые к вызову функции через **useBeforeSave** / **useAfterSave** и билдер из **useSavePrototypeBuilder**.

Активируется только если в [[setup|GlobalProvider]] переданы `api`, `notification`, `t`, а приложение обёрнуто в `<ServerNotificationsProvider>` (SignalR-подписка на прогресс задачи).

**Параметры:** нет

**Возвращает:**

| Поле | Тип | Описание |
|---|---|---|
| `runBeforeSave` | `(input: SaveHookInput) => Promise<boolean>` | Проверка перед сохранением; `false` → отменить save |
| `runAfterSave` | `(input: SaveHookInput) => Promise<void>` | Действие после успешного save (fire-and-forget) |

Вспомогательные функции и константы — в `useFeatureSaveHooks.utils.ts`: `isHookActive(hook)` (хук активен при наличии `resourceId` или `fileName`), `createSaveNotificationId()` (уникальный id уведомления), `SAVE_HOOK_RESULT_DURATION` (4000 мс — длительность показа результата).

```ts
const { runBeforeSave, runAfterSave } = useFeatureSaveHooks();

const onSave = async (input: SaveHookInput) => {
  if (!(await runBeforeSave(input))) return;
  await save();
  runAfterSave(input);
};
```

---

## useFetchImageWithAuth

**Назначение:** Готовый `src` для картинки. Свой файл тянется fetch'ем с токеном и отдаётся blob-адресом, чужой возвращается как есть.

**Параметры:** `url: string | null`

**Возвращает:** `string | null` — blob-адрес для своего файла, исходный URL для чужого, `null` при неудаче

Чужой адрес (проверка — [[utils|`isCrossOriginUrl`]]) намеренно не фетчится: тег `img` грузит кросс-доменную картинку без всякого CORS, а `fetch` — только если сторонний сервер отдал `Access-Control-Allow-Origin`. Заодно картинка остаётся в HTTP-кеше браузера, которого blob-адрес лишён. Так же поступает **useAttachmentPreviewImages**: внешней ссылке отдаёт `src: item.link`.

```ts
const blobUrl = useFetchImageWithAuth(imageUrl);
```

---

## useFetchWithAuth

**Назначение:** Generic хук загрузки данных с авторизацией.

**Параметры:**
| Параметр | Тип |
|---|---|
| `url` | `string \| null` |
| `transform` | `(response: Response) => Promise<T \| null>` |
| `cleanup` | `((data: T) => void)?` |

**Возвращает:** `T | null`

Токен (`STORAGE_TOKEN_KEY` из localStorage) уходит **только на свой origin** — гейт [[utils|`isCrossOriginUrl`]]. Чужому серверу он не нужен и вреден: кастомный заголовок переводит кросс-доменный запрос в preflight-режим, а ответ на `OPTIONS` без `Access-Control-Allow-Headers` роняет весь fetch. Параллельные вызовы для одного URL отсекаются флагом загрузки; `cleanup` вызывается при смене значения и на размонтировании (для blob-адресов — `URL.revokeObjectURL`).

```ts
const data = useFetchWithAuth<MyType>(url, resp => resp.json(), () => {});
```

---

## useGetConfigLayer

**Назначение:** Возвращает геттер `ConfigLayer` из слоёв текущей страницы (через **useWidgetPage**) по имени слоя.

**Параметры:** нет

**Возвращает:** `(layerName: string) => ConfigLayer | undefined`

```ts
const getConfigLayer = useGetConfigLayer();
const layer = getConfigLayer("myLayer");
```

---

## Хуки сетки (`grid/hooks`)

Внутренние хуки [[containers#Режим сетки (grid)|сетки контейнеров]]. Наружу из пакета не экспортируются — используются только компонентами `grid/`.

| Хук | Назначение |
|---|---|
| `useGridDraft({ node, type, onChange })` | Локальный черновик раскладки. Возвращает `draft`, `applyAction`, `commitResize`, `commitHeight`. Черновиков два, каждая операция применяется к обоим: `draft` строится по подготовленному к показу `node` (сработавшие `conditions` и подстановки уже вписаны), а в `onChange` уходит та же правка **исходного** узла из конфига виджета (`findDashboardNode(config, node.id)`, без исходника — сам `node`), чтобы хост не сохранил результат вычисления вместо правил. Правки применяются сразу; конфиг, вернувшийся сверху, узнаётся по ссылке и не сбрасывает черновик. Подробнее — [[containers#Режим сетки (grid)\|Контейнеры]] |
| `useGridSelection()` | Выделение ячеек: `selectedIds`, `selectCell(id, additive)`, `clearSelection`. Shift добавляет и убирает, повторный клик по единственной выделенной ячейке снимает выделение, `Escape` снимает всё |
| `useGridResize({ axis, index, sizes, getGrid, onCommit })` | Перетаскивание границы пары треков. Во время жеста раскладка меняется инлайн-стилем без ре-рендера; `onCommit` вызывается один раз на отпускание мыши. Сам жест — общий **useResizeDrag**, поэтому возвращается его `ResizeDrag`: callback-ref `setHandle` и флаг `dragging` |
| `useGridHeightResize({ sizes, autoHeight, getGrid, onCommit })` | Перетаскивание **нижней** границы сетки, за которой соседнего трека уже нет: последняя строка растёт вместе с самой сеткой. В `onCommit` уходит и новая `options.height` корня (в пикселях — исходную единицу автора при таком жесте не восстановить), и пересчитанные доли всех строк, иначе верхние строки разъехались бы пропорционально новой высоте. С `autoHeight` результат означает минимум: корню пишется `min-height`, трекам — `minmax(auto, Npx)`, иначе под курсором сетка садилась бы на заданные пиксели и снова раздувалась содержимым после отпускания. Тот же `ResizeDrag` (`setHandle`, `dragging`) |
| `useGridCellSwap({ draft, applyAction })` | Перетаскивание ячейки на место другой. Один экземпляр на сессию: жест начинается в одной ячейке, а заканчивается в другой, возможно из другой строки или вложенной сетки. Источник и цель размечаются атрибутами прямо в DOM, без ре-рендера; правка уходит одна — на отпускание над валидной целью. Возвращает `beginDrag(cellId, event)` и `consumeDragClick()` |
| `useGridMenuOptions()` | Пункты контекстного меню (`IOption[]`) с переводами и вычисленными `disabled` |

Состояние сессии раздаёт контекст `GridEditContext` (`useGridEdit()`); его создаёт только внешний grid-узел с `options.editMode`. Значение контекста — `GridEditSessionValue` (см. [[types#Публичная поверхность сетки|Типы]]).

Пиксельные размеры треков читает `readTrackPixels(grid, axis)` — из computed `grid-template-*`, а не из прямоугольников ячеек: у отрисованного грида браузер отдаёт уже разрешённые used values в пикселях и без зазоров.

Рендер содержимого сессия строит сама — через **useRenderElement**, замкнутый на черновик: `renderElement` из пропсов для этого не годится, он замкнут на исходный узел и не найдёт ячейки, созданные `split`/`add`. Хост со своим реестром содержимого подменяет это фабрикой `createRenderElement` — см. [[containers#Интеграционный API для хостов|Интеграционный API для хостов]].

---

## useGlobalContext

**Назначение:** Доступ к `GlobalContext` (api, t, ewktGeometry, ewktExtent, zoomLevel, themeName, language, projectName, projectAlias, userName, isPublic, notification).

**Параметры:** нет

**Возвращает:** `{ t, language, themeName, api, ewktGeometry, ewktExtent, zoomLevel, projectName, projectAlias, userName, isPublic, notification }` — поля `GlobalContext`, `t` всегда определён. `isPublic` указывает на публичный режим просмотра и используется в **useDashboardHeader**. `userName` — логин для подстановки `%user` (у анонима `undefined`)

Если хост не передал свой `t` (так в Storybook), хук отдаёт запасной переводчик: он возвращает `defaultValue` (или ключ) и сам подставляет переменные `{{name}}` из опций вызова (`interpolateTranslation`), как это сделал бы i18next.

```ts
const { api, t, ewktGeometry, ewktExtent, zoomLevel } = useGlobalContext();
```

---

## useHeaderRender

**Назначение:** Создаёт функцию `renderElement` для шапок (header) дашборда / FeatureCard. Аналог [[utils#getRenderElement|getRenderElement]] для `ConfigContainerHeader`. Предварительно разрешает [[conditional-formatting|условное форматирование]] шапки через **useConditionalConfig** и передаёт источники **useConfigStringSources** в фабрику рендера.

**Параметры:** `elementConfig: ConfigContainerHeader`, `type?: WidgetType` (default `Dashboard`)

**Возвращает:** `RenderElementFunction`

```ts
const renderElement = useHeaderRender(header);
// renderElement({ id: "title", wrap: false })
```

---

## useHideIfEmptyDataSource

**Назначение:** Возвращает функцию проверки — нужно ли скрыть элемент при пустом источнике данных.

**Параметры:** `type?: WidgetType` (default `Dashboard`)

**Возвращает:** `(dataSourceName: string) => boolean` — `false`, если имя пустое

```ts
const checkIfEmpty = useHideIfEmptyDataSource(type);
if (checkIfEmpty(item.options?.hideIfEmptyDataSource)) return null;
```

---

## useProjectDashboardInit

**Назначение:** Инициализация конфигурации дашборда проекта: если у проекта нет `content.dashboardConfiguration`, записывает в него конфиг по умолчанию (заголовок — `alias` или `name` проекта) через `updateProject`. Используется в клиентской части `client-new`.

**Параметры:** нет

**Возвращает:** `() => void` — функция инициализации; ничего не делает, если проекта нет или конфигурация уже задана

---

## useRelatedDataSourceAttributes

**Назначение:** Получение атрибутов объекта из источника данных (для контейнеров типа DataSource, RoundedBackground).

**Параметры:**
| Параметр | Тип |
|---|---|
| `type` | `WidgetType` (default `Dashboard`) |
| `elementConfig` | `ConfigContainerChild` |
| `dataSources` | `FetchedDataSource[]` |
| `feature` | `FeatureDc?` |

**Возвращает:** `{ attributes: ClientFeatureAttribute[], layerInfo: QueryLayerServiceInfoDc, dataSource?: FetchedDataSource, configDataSource?: ConfigDataSource }`

`configDataSource` ищется через **useConfigDataSources** — включая источники модалок.

---

## useRenderContainer

**Назначение:** Internal-хук для контейнеров `OneColumnContainer` и `TwoColumnContainer`. Объединяет `useContainerAttributes` и `useRenderContainerItem`; поддерживает переопределение `templateName` по атрибуту через `getDisplayTemplateNameFromAttribute`.

**Параметры:**
| Параметр | Тип |
|---|---|
| `elementConfig`, `type`, `renderElement` | из `ContainerProps` |
| `renderBody` | `(item, attribute?) => ReactNode` — функция отрисовки тела |

**Возвращает:** `{ renderContainer(attribute?), attributesToRender }`

Если у атрибута есть override-templateName — рендерится соответствующий `<OverrideContainer>` через `getContainerComponent`; иначе вызывается `renderBody(item, attribute)`.

---

## useRenderContainerItem

**Назначение:** Фабрика для рендеринга одного элемента контейнера (OneColumn / TwoColumn). Internal-хук. Возвращает `getRenderContainerItem`.

**Параметры:** `type: WidgetType`, `renderElement: RenderElementFunction`

**Возвращает:** функция `(elementConfig, attributeName?) => { id, value, hideEmpty, style, hasIcon, hasUnits, render }`

Дочернему элементу со slot-id `icon` тип и значение подставляются из настроек атрибута в слое (`attributesConfiguration.attributes[].icon`) через [[utils|`getAttributeIconElement`]]: `Icon` → [[elements#ElementIcon|ElementIcon]] с `iconName`, `PNG` → [[elements#ElementImage|ElementImage]], `SVG` → [[elements#ElementSvg|ElementSvg]] с `resourceId || url`. Собственный `attributeName` у такого элемента сбрасывается.

---

## useRenderElement

**Назначение:** Хук, возвращающий `renderElement` функцию для рендеринга дочерних элементов по `id`. Собирает контекст (config, layerInfo, attributes, табы, страница) из **useWidgetContext** / **useWidgetConfig** / **useWidgetPage**, разрешает [[conditional-formatting|условное форматирование]] узла через **useConditionalConfig** и передаёт результат вместе с источниками **useConfigStringSources** в [[utils#getRenderElement|getRenderElement]].

**Параметры:** `type?: WidgetType` (default `Dashboard`), `elementConfig: ConfigContainerChild`

**Возвращает:** `RenderElementFunction`

> [!info] Зачем нужен, если `renderElement` и так приходит пропом
> Проп замкнут на тот узел, который был при его создании. Если компонент рендерит **изменённое** дерево — как сессия редактирования [[containers#Режим сетки (grid)|сетки]] со своим черновиком, — узлы, созданные split/merge/add, в старом замыкании не найдутся. Тогда `renderElement` пересоздают от актуального узла этим хуком; вся вложенность ниже подхватывается сама, потому что `getRenderElement` рекурсивно строит новый `renderElement` от каждого найденного узла.

---

## useResizeBox

**Назначение:** Измеряет фактические ширину и высоту DOM-элемента (`ResizeObserver`, content-box) и обновляет их на любой ресайз. Нужен «резиновым» графикам: d3 требует пиксельные числа, а не CSS `100%`, а для вписывания (`fill`) — обе оси сразу. См. [[containers#Как работает fill|`fill` контейнера Chart]].

**Параметры** — `enabled: boolean` включает наблюдение, `childSelector?: string` выбирает потомка внутри `ref`. Без селектора измеряется сам элемент. Горизонтальная диаграмма передаёт селектор шкалы X, чтобы выбрать компактный вид подписей по её фактической ширине.

**Возвращает:** `[ref: RefObject<HTMLDivElement>, box: ResizeBox]`, где `ResizeBox` — `{ width?: number, height?: number }`; пустой объект, пока элемент не измерен (ссылка на пустой бокс стабильна)

```ts
const [chartRef, { width, height }] = useResizeBox(fill);

return <ChartFillMeasure ref={chartRef}>{chartBody}</ChartFillMeasure>;
```

---

## useResizeDrag

**Назначение:** Общий жест перетаскивания границы: подписка на ручку, снимок на нажатии, предпросмотр прямо в DOM на движении, запись результата на отпускании. Один и тот же для границ ячеек [[containers#Режим сетки (grid)|сетки]] и для ширины колонок таблицы [[elements|ElementTable]] — различаются они только тем, что меряют и куда пишут. Клик, которым закончился жест, хук съедает: мышь отпускают уже за пределами ручки, и без этого перетаскивание границы заканчивалось бы сортировкой колонки или сменой выделения в сетке.

**Параметры:** объект
| Параметр | Тип | Описание |
|---|---|---|
| `onStart` | `(event: MouseEvent) => TState \| null` | Снимок на нажатии: всё, от чего считается жест. `null` — жест не начинается (тянуть нечего). Снимок берётся один раз именно здесь: пересчёт на каждом шаге уже по применённым размерам копит округление и уводит границу от курсора |
| `onMove` | `(state: TState, event: MouseEvent) => void` | Шаг жеста. Рисует предпросмотр прямо в DOM — состояние на каждое движение не трогается, ре-рендера нет |
| `onEnd` | `(state: TState, event: MouseEvent) => void` | Конец жеста: снять предпросмотр и записать результат один раз |

**Возвращает:** `ResizeDrag`
| Поле | Описание |
|---|---|
| `setHandle` | Callback-ref для ручки: `useDragAndDropEffect` из `@evergis/uilib-gl` принимает элемент, а не ref |
| `dragging` | Жест идёт. Ручка отдаёт флаг в `data-dragging`, по которому подсвечивается ползунок |

Мышь ведут по документу, а не по самой ручке, поэтому отпускание за пределами окна тоже завершает жест. Ручка — styled-компонент [[components|ResizeHandle]]; на хуке построены **useGridResize**, **useGridHeightResize** (см. «Хуки сетки») и `useColumnResize` таблицы.

```ts
const { setHandle, dragging } = useResizeDrag<DragState>({ onStart, onMove, onEnd });

return <ResizeHandle ref={setHandle} $axis="column" data-dragging={dragging} />;
```

---

## useSavePrototypeBuilder

**Назначение:** Билдер `TaskPrototypeDto` для запуска `beforeSave`/`afterSave` python-скрипта. Собирает параметры скрипта из контекста FeatureCard и Dashboard: подставляет фильтры/геометрию в `hook.parameters` через [[utils|утилиту]] `applyQueryFilters`, добавляет служебные `projectName`, `layerName`, `featureId`, объект `edit` (изменённые атрибуты + геометрия) и, при активном геометрическом фильтре карты, `selectionGeometry`. Используется внутри **useFeatureSaveHooks**.

**Параметры:** нет

**Возвращает:** `(hook: ConfigRelatedResource, input: SaveHookInput) => TaskPrototypeDto`

Структура собираемого payload (`scriptParameters`):

| Поле | Источник | Условие |
|---|---|---|
| `projectName` | `projectInfo.name` (Dashboard) | всегда |
| `layerName` | `layerInfo.name` (FeatureCard) | всегда |
| `featureId` | `input.featureId` | всегда (`null` при создании) |
| `selectionGeometry` | `ewktGeometry` из [[setup\|GlobalContext]] | только если геом-фильтр карты активен |
| `edit.attributes` | `input.changedProperties` | всегда |
| `edit.featureGeometry` | `geometryToEwkt(input.changedGeometry)` | только если геометрия объекта менялась |
| `...resolvedParameters` | `applyQueryFilters(hook.parameters, ...)` | подстановка фильтров/геометрии |

Прототип содержит один `pythonService`-subtask (`method: "pythonrunner/run"`) с `resourceId`/`fileName`/`methodName` из `hook` и собранными `parameters`. Полное описание того, что python-скрипт получает на входе, — [[concepts#Дата-контракт python-скрипта|дата-контракт]] в Основных понятиях.

```ts
const buildPrototype = useSavePrototypeBuilder();
const prototype = buildPrototype(hook, { featureId, changedProperties, changedGeometry });
```

---

## useShownOtherItems

**Назначение:** Управление пагинацией списков (shownItems / otherItems).

**Параметры:** `options: ConfigOptions`

**Возвращает:** `{ sliceItems(data), checkIsSliced(data), showMore, onShowMore }`

---

## useTabTargets

**Назначение:** Выбор вкладки у её владельца — открытого окна или самого виджета (`actions/hooks/`, internal). Владельца ищет [[utils#resolveTabTarget (internal)|resolveTabTarget]]: сначала открытые окна, потом страница и шапка. Открытые окна читаются синхронным снимком менеджера модалок, поэтому `selectTab` в callback после `openModal` видит новое окно. Его используют исполнитель действия `selectTab` и **useActionEffectChecker**.

**Параметры:** `type: WidgetType`

**Возвращает:** `TabTargets` — `getSelectedTabId(tabId)` (текущий выбор у владельца вкладки; `undefined`, если вкладка нигде не объявлена) и `selectTab(tabId)` (`false`, если владельца нет).

```ts
const tabs = useTabTargets(type);

tabs.selectTab("tab_docs");
```

---

## useUpdateDataSource

**Назначение:** Перезагрузка данных одного источника (например, после изменения записи или для пагинации). Использует **useDataSources** под капотом.

**Параметры:** объект
| Параметр | Тип |
|---|---|
| `dataSource` | `ConfigDataSource` |
| `config` | `ConfigContainerChild` |
| `filters` | `SelectedFilters` |
| `attributes` | `ClientFeatureAttribute[]?` |
| `layerParams` | `Record<string, string>?` |
| `eqlParameters` | `QueryLayerServiceConfigurationDc["eqlParameters"]?` |

**Возвращает:** `(newFilters: SelectedFilters, offset?: number) => Promise<{ items, totalCount }>`

```ts
const updateDataSource = useUpdateDataSource({ dataSource, config, filters });
const { items, totalCount } = await updateDataSource(newFilters, offset);
```

---

## useWidgetConfig

**Назначение:** Доступ к конфигурации виджета и списку страниц. Приоритет: явный `config` провайдера → конфиг редактирования при `isEditing` → конфиг Dashboard/FeatureCard. При `containerIds` собирает выбранные визуальные узлы в первую страницу, используя [[utils#findDashboardNode|findDashboardNode]].

**Параметры:** `type?: WidgetType` (default `Dashboard`)

**Возвращает:** `{ config: ConfigContainer, pages: ConfigContainerChild[] }`. Поле `header` отдельно не возвращается — шапка находится в конфиге страницы.

```ts
const { config, pages } = useWidgetConfig(type);
```

---

## useWidgetContext

**Назначение:** Единая точка доступа к состоянию виджета. Агрегирует `DashboardContext` или `FeatureCardContext` в зависимости от `type`.

**Параметры:** `type?: WidgetType` (default `Dashboard`)

**Возвращает:** объединённый объект контекста. Оба контекста читаются независимо от `type`: вне соответствующего провайдера его поля приходят `undefined`.

| Откуда | Поля |
|---|---|
| Выбираются по `type` | `config`, `isEditing`, `isLoading`, `isDataLoading`, `pageIndex` (по умолчанию `1`), `filters`, `changeFilters`, `dataSources`, `expandContainer`, `expandedContainers`, `selectedTabId`, `setSelectedTabId`, `widgetSelectedTabId`, `setWidgetSelectedTabId`, `nextPage`, `prevPage`, `changePage`, `onContainerChange`, `onModalToggle`, `onModalContextChange`, `isModalNotificationAllowed`, `actionContextKey`, `actionsActive` |
| `DashboardContext` | `toggleLayersVisibility`, `visibleLayers`, `projectInfo`, `layerInfos`, `updateProject`, `dashboardLayers`, `setDashboardLayer`, `geometryFilter`, `containerIds`, `components`, `selectAttachmentsFromCatalog`, `getLayerExtentQuery` |
| `FeatureCardContext` | `layerInfo`, `attributes`, `feature`, `closeFeatureCard`, `controls`, `changeControls` |

В модальном окне своего `WidgetType` поля `dataSources`, `isLoading` и `selectedTabId`/`setSelectedTabId` берутся из `ModalDataContext` (у окна свой выбор вкладки; пустой выбор окна не подменяется вкладкой страницы); `filters`, навигация и остальные данные остаются от виджета. `isDataLoading` учитывает и загрузку окна. Выбор вкладки самого виджета без подмены окном — `widgetSelectedTabId` / `setWidgetSelectedTabId`. Контекст нажатой записи и ответа задачи собирает **useConfigStringSources**.

```ts
const { dataSources, filters, attributes } = useWidgetContext(type);
```

---

## useWidgetFilters

**Назначение:** Логика применения фильтра к чарту — форматирование цвета, проверка активности, обработчик клика по элементу.

**Параметры:** `type: WidgetType`, `filterName: string`, `items?: FilterItem[]`

**Возвращает:** `{ filters, formatFilterColor, hasAnyFilter, isFiltered, onFilter }`
- `filters` — текущие выбранные фильтры
- `formatFilterColor` — `(name, color, defaultColor?) => string`
- `hasAnyFilter` — `boolean`, есть ли активное значение фильтра
- `isFiltered` — `(name: string) => boolean`
- `onFilter` — `(name: string) => void`

---

## useWidgetPage

**Назначение:** Доступ к текущей странице и навигации.

**Параметры:** `type?: WidgetType` (default `Dashboard`)

**Возвращает:**
| Поле | Описание |
|---|---|
| `pageIndex` | `number` |
| `currentPage` | `ConfigContainerChild` (merged dataSources + filters) |
| `changePage(index)` | Перейти на страницу |
| `updateConfigPage(data)` | Обновить конфиг страницы |
| `addConfigPage()` | Добавить страницу |
| `deleteConfigPage(index)` | Удалить страницу |
| `updateConfigLayer(name, data)` | Обновить слой страницы |
| `updateConfigLayers(layers)` | Обновить все слои |

```ts
const { pageIndex, currentPage } = useWidgetPage(type);
```

У не-дашборда (карточки) `currentPage.filters` приходят с разрезолвленными дефолтами `defaultValue: "$dashboard:…"`: пока фильтр не выбран, его дефолт следует за фильтром дашборда. Страница дашборда отдаётся как есть: редактор пишет её `currentPage` обратно в конфиг.

---

## useConfigStringSources

**Назначение:** Источники подстановок строк конфига для виджета: фильтры виджета (`%`), фильтры дашборда (`$dashboard:`), атрибуты объекта, датасорсы левой панели, вид карты, проект и контекст [[actions|Actions]]. См. [[concepts#Подстановки в строках конфига|Основные понятия]].

**Параметры:** `type: WidgetType`

**Возвращает:** `ConfigStringSources`. Передаётся в `getRenderElement({ configStringSources })`, который резолвит `value` / `defaultValue` / подписи каждого узла. Атрибуты строки `DataSource` подменяют атрибуты карточки; в модалке `ActionContext` задаёт атрибуты записи открытия и `layerInfo`, а также `taskResponse` (`#field`), `event` (`$event`) и `parameters` (`$params`).

`isDataLoading` остаётся `true`, пока виджет загружается или хотя бы один источник текущей страницы ещё отсутствует в `dataSources`. Для FeatureCard дополнительно учитывает загрузку и отсутствующие источники текущей страницы Dashboard. Пока флаг установлен, **useConditionalConfig** вычисляет только правила, все данные которых уже получены, а для остальных оставляет базовое оформление. Так ветка не выбирается по ещё не загруженным данным, а при перезапросе оформление не сбрасывается — см. [[conditional-formatting#Загрузка и область вычисления|Загрузку и область вычисления]].

```ts
const sources = useConfigStringSources(type);
const title = resolveConfigString("Показатели за $dashboard:year год", sources);
```

---

## useDashboardFilterStore

**Назначение:** Стор фильтров ближайшего дашборда (`{ selectedFilters, configFilters, dataSources }`) для `$dashboard:`. Для `type = Dashboard` возвращает `undefined`: там `$dashboard:name` равен `%name`.

**Параметры:** `type: WidgetType`

**Возвращает:** `ConfigFilterStore | undefined`

---

## useWrapperSize

**Назначение:** Собирает пропсы корневой обёртки контейнера: идентификаторы для внешних селекторов, авторский `style` из конфига и css-объект размеров из `options.width` / `options.height` / `options.overflow` (см. [[containers#Размерная модель обёртки (ContainerBoxOptions)|размерную модель]]). Вызывается почти всеми контейнерами вместо ручной сборки стилей.

**Параметры:**

| Параметр | Тип |
|---|---|
| `elementConfig` | `ConfigContainerChild?` — узел конфига контейнера |
| `defaults` | `CSSObject?` — внутренние дефолты обёртки (отступы, собственная высота). Ссылка должна быть стабильной — константа или `useMemo` |

**Возвращает:** `WrapperRootProps` — `{ id, "data-id", "data-templatename", style, $sizeCss, $noMargin, $hasBgImage, $innerPadding }`

Размеры уходят styled-пропом `$sizeCss` (класс), а не inline-стилем, поэтому перебиваются снаружи обычной специфичностью (`#id`, `[data-templatename]`) — без `!important`. Авторский `style` остаётся inline: у него приоритет по замыслу автора конфига. При `visibility: false` хук добавляет поверх него `display: "none"`; сам `conditions` здесь не вычисляет, поэтому принимает уже разрешённый узел от **useConditionalConfig**. Ширина по умолчанию — `FILL_SIZE` (`"100%"`), поэтому контейнер занимает всю ширину ячейки, пока `options.width` не задан явно. Вычисление делегируется [[utils|утилите]] `getWrapperSizeStyle`.

`data-id` и `$noMargin` раньше жили на внешней обёртке `ElementValueWrapper`; она вешала их на второй узел поверх этого корня, дублируя стили, и для контейнеров из `ROOT_OWNING_TEMPLATES` больше не создаётся.

Пропсы хоста фонового слоя (`$hasBgImage`, `$innerPadding`) подмешиваются здесь вызовом **useBgImageHost**, а не в каждом контейнере: корень и так получает пропсы одним спредом, поэтому фон и внутренний отступ включаются без единой дополнительной строки на месте вызова. Корни, собираемые вручную, зовут **useBgImageHost** сами.

`heightAsMin` приходит из `options.autoHeight` и переводит высоту в `min-height` — узел не опускается ниже неё, но перерастает под содержимое.

```ts
const root = useWrapperSize({ elementConfig });

return <ChartContainerWrapper {...root}>...</ChartContainerWrapper>;
```

---

## Связанные разделы

[[components|Компоненты]] | [[utils|Утилиты]] | [[concepts|Основные понятия]] | [[setup|Подключение]] | [[types|Типы]]

## Хуки Actions

Публичные хуки реэкспортируются из `actions/index.ts` и контекстов; они используют область своего `WidgetType`. Контракт цепочек — [[actions|Actions]].

### useActionBindings

**Назначение:** Связывает click-вызовы узла конфига с исполнителем и контекстом конкретной записи.

**Параметры (`ActionBindingOptions`):**

| Поле | Тип | Назначение |
|---|---|---|
| `type` | `WidgetType?` | По умолчанию `Dashboard` |
| `elementConfig` | `ConfigContainerChild?` | Узел с массивом вызовов `actions` |
| `attributes` | `ClientFeatureAttribute[]?` | Атрибуты для `{name}` |
| `eventData` | `ActionEventData?` | Дополнительные данные события |
| `sourceKey` | `string?` | Путь источника внутри области; ID переиспользуемого действия его не заменяет |
| `disabled` | `boolean?` | Запрет запуска; наследуется также от `ActionNodeProvider` |

**Возвращает (`ActionBindingResult`):** `hasActions`, `trigger(data?, attributes?)`, `onClick`, `onKeyDown`, `role`, `tabIndex`. Ключ запуска объединяет область, путь, ID узла и записи. DOM-обработчики останавливают всплытие; Enter/Space запускают действия у ненативных кнопок. В disabled-области обработчики блокируют всплытие, но `hasActions` равен `false`.

```tsx
const binding = useActionBindings({ type, elementConfig, attributes });
return <div role={binding.role} tabIndex={binding.tabIndex}
  onClick={binding.onClick} onKeyDown={binding.onKeyDown}>{title}</div>;
```

### useWidgetActions / useActionContext / useActionScope

**Назначение:** Доступ к исполнителю, снимку данных открытия и реестрам ближайшей области.

**Параметры:** `type: WidgetType`.

**Возвращает:** `useWidgetActions` — `{ start(actions, scopes, context, sourceKey, scopeSignal?, handlers?) }`, `start` возвращает `Promise<ActionRunResult> | undefined` (`undefined` — виджет неактивен или область закрыта), `handlers` — шаги, которые исполняет запустивший цепочку узел; `useActionContext` — `ActionExecutionContext | undefined`; `useActionScope` — `ActionScopeValue` (`{ scopes, key, signal? }`) или `undefined`. `scopes` располагаются от внешнего реестра к внутреннему. Исполнитель хук берёт из `WidgetActionsContext` (`Partial<Record<WidgetType, WidgetActionsValue>>`), область — из `ActionScopeContext`.

Узел, на котором стоят actions, описывает `ActionNodeValue` (`path`, `recordId?`, `event?`, `attributes?`, `disabled?`). Его задаёт `ActionNodeProvider` — [[utils#getRenderElement|getRenderElement]] оборачивает им контейнеры, вложенный провайдер дописывает свой `path` к родительскому и наследует остальные поля, — а читает `useActionNode()`.

```ts
const context = useActionContext(type);
const scope = useActionScope(type);
const runtime = useWidgetActions(type);
```

### useChartActions (internal)

**Назначение:** Запускает действие или применяет фильтр при клике по сегменту, пузырю, дню календаря или записи легенды категорий.

**Параметры** — `type: WidgetType`, `chart: ConfigContainerChild`, `items: FilterItem[]`, `options?: ChartActionOptions`. С `surface: "category"` имя фильтра передаёт вызывающий хук через `options.filterName`. В остальных случаях [[utils#getChartFilterName|getChartFilterName]] берёт имя фильтра первой оси значений. Для `bubble` и `calendar` указывайте `filterName` в первой записи и оставляйте `axis.type` пустым либо задайте `"y"`.

**Возвращает** результат **useWidgetFilters** и поля `hasActions`, `clickable`, `onItemClick(item)`. Привязку задаёт `chart.actions ?? ChartActionsContext.actions`. Пустой массив у элемента отключает наследование. У `line` клики обрабатываются только с `surface: "category"`. Обработчик пропускает `syntheticOther`, передаёт исходное имя в фильтр и отображаемую подпись в `displayName` события.

```ts
const { clickable, onItemClick } = useChartActions(type, chart, items);
```

### useChartCategoryActions (internal)

Обрабатывает клик по категории для `radar`, `horizontalBar`, многосерийных `bar` и `line`, а также для `lineStacked`. Принимает `type: WidgetType`, `chart: ConfigContainerChild` и `model: ChartSeriesModel | null`. По индексу категории находит исходную запись для действия или фильтра. Правила выбора записи описаны в [[actions#Поверхности клика и совместимость|Actions]].

Возвращает `clickable`, `onCategoryClick`, `hasAnyFilter` и `isFiltered`. Когда у категорий нет доступного действия или фильтра, `onCategoryClick` равен `undefined`.

```ts
const { onCategoryClick } = useChartCategoryActions(type, chart, model);
```

### useWidgetModals

**Назначение:** Доступ к общему менеджеру окон Dashboard или FeatureCard.

**Параметры:** `type: WidgetType`.

**Возвращает:** `WidgetModalManager | undefined`: `openedModals`, `openModal(modalId, context, scopes, parameters?)`, `closeModal(modalId)`. Открытие неизвестного ID выдаёт ошибку; повторное открытие увеличивает ревизию одного окна.

```ts
const modals = useWidgetModals(type);
modals?.closeModal("details");
```

### useModalSources / useModalAutoSync (internal)

**Назначение:** Изолированная загрузка источников открытой модалки и подписки её слоёв. Находятся в `actions/modals/hooks/`, публично не реэкспортируются.

**Параметры:** `useModalSources(type, entry: WidgetModalEntry, modal?: ConfigModal)`; `useModalAutoSync(type, sources: ConfigDataSource[])`.

**Возвращает:** первый — `ModalDataOverlay` (`type`, `dataSources`, `configDataSources`, `isLoading`), второй — счётчик ревизии autoSync. Отслеживаемые слои источников `useModalAutoSync` берёт из [[utils#getDataSourceAutoSyncLayers|getDataSourceAutoSyncLayers]] — `autoSyncLayer` и `autoSyncLayers` вместе. Ключ запроса свой у каждого источника окна: ID/ревизия открытия, резолвленные параметры и условия источника, параметры слоя и ревизия autoSync. Перезапрашивается только источник, чей ключ изменился, — смена фильтра не трогает источники окна, которые на него не ссылаются. Пересборка конфига с тем же содержимым (новые ссылки на `modal.dataSources`, например после сохранения позиции карты) запросов не вызывает. Учитываются `debounce` и сигнал отмены; ответ применяется, только пока его запрос остаётся последним для своего источника. Страничные источники с тем же именем перекрывают модальные. Пример подключения — [[setup#Подключение Actions|Подключение Actions]].

### useTaskExecution / useOptionalTaskExecution

**Назначение:** Общий сервис Python-задач внутри `GlobalProvider`; выполняется независимо от жизни страницы.

**Параметры:** нет.

**Возвращает:** `{ runTask, entries, openLog, closeLog, dismissTask, logRunId }`. `runTask(request: PythonExecutionRequest)` возвращает `PythonExecutionHandle`: `runId`, `completion`, `stop`, `getSnapshot`, `subscribe`. `completion` означает финальный ответ; при ошибке или остановке промис отклоняется. **useTaskExecution** без провайдера выдаёт ошибку, **useOptionalTaskExecution** возвращает `null`.

```ts
const { runTask, openLog } = useTaskExecution();
const execution = runTask({ taskName: "calculate", tasks: currentPage.tasks, parameters: { limit: 100 } });
openLog(execution.runId);
const response = await execution.completion;
```

### usePythonTask

**Назначение:** Совместимая фасадная обёртка общего сервиса для [[containers#TaskContainer|TaskContainer]] и других потребителей.

**Параметры:** нет; `runTask(request: PythonExecutionRequest)` принимает параметры запуска.

**Возвращает:** агрегированный snapshot (`taskId`, `status`, `log`, `error`, `loading`, `result` и др.), `runTask`, `stopTask`, `openLog`, `closeLog`, `isLogDialogOpen`, `executions`, `openExecutionLog`. `runTask` возвращает промис ответа, каждый запуск получает независимый handle; `stopTask` останавливает все handles данного экземпляра. По умолчанию фасад выключает уведомления, Actions включают их явно.

```ts
const { runTask, executions, openExecutionLog } = usePythonTask();
await runTask({ resourceId, parameters: { limit: 100 }, useNotifications: true });
```
