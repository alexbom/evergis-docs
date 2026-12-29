# Типы

## Обзор

Типизация Dashboard построена в три слоя:

1. **Per-component типы** (`componentTypes.ts`) — для каждого контейнера, элемента и шапки определены три связанные сущности: `<Name>Options` (Pick от `ConfigOptions`), `<Name>Config` (наследник `ConfigContainerChild`/`ConfigContainer`/`ConfigContainerHeader` с литеральным дискриминатором), `<Name>Props` (наследник `ContainerProps`).
2. **Branded keyspaces** (`branded.ts`) — TS-only бренды на строку (`ChartId`, `ModalId`, `LayerName`, ...) для защиты от перепутывания entity-id.
3. **Типизированные реестры** (`ContainerComponentRegistry`, `ElementComponentRegistry`) — `as const satisfies` контракт между ключом (`ContainerTemplate` / `ConfigElementType`) и React-компонентом с правильными props.

Доменная группировка опций — в [[options|Опциях]].

---

## Branded types

Branded type — это строка с уникальным «брендом» на этапе компиляции:

```ts
declare const brand: unique symbol;
export type Brand<T, B extends string> = T & { readonly [brand]: B };
```

Идея: на этапе компиляции `ChartId` и `ModalId` несовместимы (`findChart(modalId)` даёт TS-ошибку), а в runtime — обычные строки (JSON, Redux, fetch — всё работает без обёрток).

### Таблица типов

| Тип | Базовый | Конструктор | Keyspace |
|---|---|---|---|
| `ContainerId` | `Brand<string, "ContainerId">` | `asContainerId(value)` | `ConfigContainer.id` |
| `ChartId` | `ContainerId & Brand<..., "ChartId">` | `asChartId(value)` | Подтип ContainerId — id `ChartContainer` |
| `ModalId` | `ContainerId & Brand<..., "ModalId">` | `asModalId(value)` | Подтип ContainerId — id `ConfigModal` |
| `TabId` | `ContainerId & Brand<..., "TabId">` | `asTabId(value)` | Подтип ContainerId — id вкладки в `TabsContainer` |
| `FilterName` | `Brand<string, "FilterName">` | `asFilterName(value)` | Имя `ConfigFilter` |
| `LayerName` | `Brand<string, "LayerName">` | `asLayerName(value)` | Имя слоя в ГИС |
| `AttributeName` | `Brand<string, "AttributeName">` | `asAttributeName(value)` | Имя атрибута объекта |
| `DataSourceName` | `Brand<string, "DataSourceName">` | `asDataSourceName(value)` | Имя `ConfigDataSource` |
| `ResourceId` | `Brand<string, "ResourceId">` | `asResourceId(value)` | Id Python-ресурса |

### Иерархия `ContainerId`

`ChartId`, `ModalId`, `TabId` — подтипы `ContainerId`. Это отражает реальность: все они хранятся в одном runtime-keyspace (`ConfigContainer.id`), но логически принадлежат разным сущностям. Подтипы позволяют функции, ожидающей просто `ContainerId`, принимать любой из них; функция, ожидающая конкретно `ChartId`, отвергает `ModalId`.

`FilterName`, `LayerName`, `AttributeName`, `DataSourceName`, `ResourceId` — независимые keyspaces (живут в своих неймспейсах, не в `id`).

### Пример

```ts
import { asChartId, asModalId, ChartId } from "@evergis/react";

const chartId = asChartId("revenue_chart");
const modalId = asModalId("details_modal");

function findChart(id: ChartId) { /* ... */ }

findChart(chartId);          // ✓
findChart("revenue_chart");  // ❌ TS error — string не подставится в ChartId
findChart(modalId);          // ❌ TS error — ModalId ≠ ChartId
```

### Slot-id — НЕ branded

Slot-id обязателен у каждого элемента — без него контейнер не разместит элемент в нужное место (см. [[concepts#ID контейнеров и элементов|семантику id]]).

Литеральные slot-id (`"alias"`, `"chart"`, `"legend"`, `"title"`, `"value"`, `"units"`, ...) — это не entity-id, а ключи фиксированного набора. Они сужаются через literal `id` в parent-specific child-типах (см. `ChartAliasChild`, `ChartChartChild`, `ChartLegendChild`, `TaskButtonChild` в `componentTypes.ts`).

Универсальные slot-id клиентского валидатора — `title`, `titleIcon` и `bgImage` (см. [[containers#Универсальные слоты|Контейнеры]]). В библиотеке `TITLE_SLOT_IDS` содержит **`title`, `icon`, `titleIcon`**, `BG_IMAGE_SLOT_ID` равен `bgImage`, а их объединение `NON_TRACK_SLOT_IDS` исключает все четыре узла из общего рендера тела и треков сетки. Размещение `icon` определяется конкретным шаблоном, который рендерит слот явно; клиентский валидатор проверяет его по набору слотов этого шаблона.

---

## Дискриминированный union `DashboardChild`

`DashboardChild` — union из 54 ветвей: 16 `Element<Name>Config` и 38 `<Name>ContainerConfig` (у `Divider` ветвь — `DividerContainerElementConfig`: имя `DividerContainerConfig` занято типом корневого `config`, из которого `Divider` читает цвет). Каждая ветвь сужена литералом:

- **элементы** — поле `type` (`"button"`, `"camera"`, `"chart"`, ...);
- **контейнеры** — поле `templateName` (`"AddFeature"`, `"Attachment"`, `"Chart"`, ...).

Оба поля помечены опциональными (`?`) — это **мягкая совместимость** с legacy-конфигами, где дискриминатор может отсутствовать. При наличии литерала TS сужает union до соответствующей ветви и проверяет поле `options` на соответствие `<Name>Options`.

### Ветви (элементы)

| Config | `type` |
|---|---|
| `ElementButtonConfig` | `"button"` |
| `ElementCameraConfig` | `"camera"` |
| `ElementChartConfig` | `"chart"` |
| `ElementChipsConfig` | `"tags"` (исторически — не `"chips"`) |
| `ElementControlConfig` | `"control"` |
| `ElementIconConfig` | `"icon"` |
| `ElementImageConfig` | `"image"` |
| `ElementLegendConfig` | `"legend"` |
| `ElementLinkConfig` | `"link"` |
| `ElementMarkdownConfig` | `"markdown"` |
| `ElementModalConfig` | `"modal"` |
| `ElementSlideshowConfig` | `"slideshow"` |
| `ElementSvgConfig` | `"svg"` |
| `ElementTableConfig` | `"table"` |
| `ElementTooltipConfig` | `"tooltip"` |
| `ElementUploaderConfig` | `"uploader"` |

### Ветви (контейнеры)

| Config | `templateName` |
|---|---|
| `AddFeatureContainerConfig` | `ContainerTemplate.AddFeature` |
| `AttachmentContainerConfig` | `ContainerTemplate.Attachment` |
| `CameraContainerConfig` | `ContainerTemplate.Camera` |
| `ChartContainerConfig` | `ContainerTemplate.Chart` |
| `ContainersGroupContainerConfig` | `ContainerTemplate.ContainersGroup` |
| `GridRowContainerConfig` | `ContainerTemplate.GridRow` |
| `DataSourceContainerConfig` | `ContainerTemplate.DataSource` |
| `DataSourceProgressContainerConfig` | `ContainerTemplate.DataSourceProgress` |
| `DefaultAttributesContainerConfig` | `ContainerTemplate.DefaultAttributes` |
| `DividerContainerElementConfig` | `ContainerTemplate.Divider` |
| `EditContainerConfig` | `ContainerTemplate.Edit` |
| `EditGroupContainerConfig` | `ContainerTemplate.EditGroup` |
| `EditBooleanContainerConfig` | `ContainerTemplate.EditBoolean` |
| `EditStringContainerConfig` | `ContainerTemplate.EditString` |
| `EditTextContainerConfig` | `ContainerTemplate.EditText` |
| `EditNumberContainerConfig` | `ContainerTemplate.EditNumber` |
| `EditDropdownContainerConfig` | `ContainerTemplate.EditDropdown` |
| `EditChipsContainerConfig` | `ContainerTemplate.EditChips` |
| `EditCheckboxContainerConfig` | `ContainerTemplate.EditCheckbox` |
| `EditDateContainerConfig` | `ContainerTemplate.EditDate` |
| `EditAttachmentContainerConfig` | `ContainerTemplate.EditAttachment` |
| `ExportPdfContainerConfig` | `ContainerTemplate.ExportPdf` |
| `FiltersContainerConfig` | `ContainerTemplate.Filters` |
| `IconContainerConfig` | `ContainerTemplate.Icon` |
| `ImageContainerConfig` | `ContainerTemplate.Image` |
| `LayersContainerConfig` | `ContainerTemplate.Layers` |
| `OneColumnContainerConfig` | `ContainerTemplate.OneColumn` |
| `ProgressContainerConfig` | `ContainerTemplate.Progress` |
| `RoundedBackgroundContainerConfig` | `ContainerTemplate.RoundedBackground` |
| `SlideshowContainerConfig` | `ContainerTemplate.Slideshow` |
| `StructuredDataContainerConfig` | `ContainerTemplate.StructuredData` |
| `TabsContainerConfig` | `ContainerTemplate.Tabs` |
| `TaskContainerConfig` | `ContainerTemplate.Task` |
| `TimerContainerConfig` | `ContainerTemplate.Timer` |
| `TitleContainerConfig` | `ContainerTemplate.Title` |
| `TwoColumnContainerConfig` | `ContainerTemplate.TwoColumn` |
| `UploadContainerConfig` | `ContainerTemplate.Upload` |
| `VoteContainerConfig` | `ContainerTemplate.Vote` |

> [!note] Шаблоны вне union
> `Pages` и `ControlsGroup` есть в реестре и в `ContainerTemplateToProps`, но ветвей в `DashboardChild` (а значит, и в `StrictDashboardChild`) у них нет: по `templateName: "ControlsGroup"` TS union не сужает. Узел тулбара в TS-коде типизируй напрямую — `ControlsGroupContainerConfig`.

### Union шапок: `DashboardHeaderConfig`

```ts
type DashboardHeaderConfig =
  | DashboardDefaultHeaderConfig
  | FeatureCardBackgroundHeaderConfig
  | FeatureCardDefaultHeaderConfig
  | FeatureCardSlideshowHeaderConfig;
```

`HeaderTemplate.Default` сразу матчится двумя ветвями (`DashboardDefaultHeaderConfig` и `FeatureCardDefaultHeaderConfig`) — конкретная выбирается на уровне виджета (`WidgetType.Dashboard` vs `WidgetType.FeatureCard`).

### Строгие authoring-типы

Базовый `ConfigContainerChild.id` — **опционален** (`id?`) ради legacy-совместимости с рантайм-парсером, поэтому TS **не ловит** пропуск `id`. Для авторинга новых конфигов и примеров в документации есть два строгих типа, делающих пропуск `id` ошибкой компиляции:

| Тип | Что требует | Когда использовать |
|---|---|---|
| `StrictConfigContainerChild` | `id` обязателен **рекурсивно** — у узла и всех потомков в `children` | Авторинг дерева конфига целиком; `ts-check` ловит пропуск `id` на любой глубине |
| `StrictDashboardChild` | `DashboardChild & { id: string }` — сохраняет сужение дискриминированного union (проверка `options` по `type`/`templateName`) + требует `id` на верхнем узле | Авторинг одного контейнера/элемента, когда важна проверка опций |

```ts
const child: StrictConfigContainerChild = {
  id: "chart_floors",          // ← без id — ошибка компиляции
  templateName: ContainerTemplate.Chart,
  children: [{ id: "chart", type: "chart" }],
};
```

Оба экспортируются из `@evergis/react`. Для JSON-конфигов (где типы не работают) пропуск `id` закрывает рантайм-валидатор `validateDashboardConfig` и скилл `dashboard-container-gen` — см. [[authoring|Правила генерации]].

---

## Per-component типы

Для каждого компонента из реестра определены `<Name>Options`, `<Name>Config`, `<Name>Props`. Сводная таблица — какие поля `ConfigOptions` (см. [[options|Опции]]) использует каждый компонент.

### Общие миксины размеров

Два размерных набора не перечисляются в каждом `Pick`, а подмешиваются к `<Name>Options` целиком:

| Миксин | Поля | Кто подмешивает | Зачем |
|---|---|---|---|
| `ContainerBoxOptions` | `width`, `height`, `overflow` (все — `Pick<ConfigOptions, ...>`) | контейнеры, проходящие через `getWrapperSizeStyle`: `Attachment`, `Camera`, `Chart`, `ContainersGroup`, `ControlsGroup`, `DataSource`, `DataSourceProgress`, `Filters`, `GridRow`, `Image`, `Layers`, `OneColumn`, `Slideshow`, `StructuredData`, `Tabs`, `Task`, `Timer`, `TwoColumn`, `Upload`, `Vote` | размерная модель корневой обёртки — единая для всех контейнеров; следующее размерное свойство добавляется в одном месте |
| `NumericSizeOptions` | `width?: number`, `height?: number` | `ElementChart`, `ElementSvg`, `ElementControl` (только `width`) | размеры, которые обязаны остаться **числом в пикселях**: значение уходит в вычисления геометрии графика или в HTML-атрибут, где `"100%"` не работает |

`ContainerBoxOptions` даёт `CssSize` (число = px, строка = любое CSS-значение); `"100%"` включает fill-режим обёртки (см. [[utils|`getWrapperSizeStyle`]]). `NumericSizeOptions`, наоборот, сужает те же имена до `number` — поэтому у `ElementChart` в таблице ниже `width`/`height` числовые, а у `ChartContainer` — `CssSize`.

### Элементы

> Колонка `<Name>Options` — это **только** поля внутри JSON-ключа `options`. Корневые поля элемента (`id`, `type`, `value`, `attributeName`, `style`, `relatedDataSource` и т.п.) лежат на верхнем уровне `ConfigContainerChild` — подробности по каждому элементу см. в [[elements]].

| Component | `type` | `<Name>Options` (Pick полей) |
|---|---|---|
| `ElementButton` | `"button"` | [[options#ConfigButtonOptions\|ConfigButtonOptions]] (`variant`, `bgColor`, `fontColor`, `primary`, `secondary`, `error`, `violet`, `size`, `shape`, `iconRight`, `iconTop`, `disabled`) + `icon`, `radius`, `title`, `noMargin`, `withDivider`, `width` |
| `ElementCamera` | `"camera"` | `expandable`, `expanded` |
| `ElementChart` | `"chart"` | `markers`, `showLabels`, `showMarkers`, `showTotal`, `totalWord`, `totalAttribute`, `expandable`, `expanded`, `chartType`, `barLayout`, `lineStacked`, `relatedDataSources`, `defaultColor`, `dotSnapping`, `height`, `radius`, `padding`, `fontColor`, `angle`, `barWidth`, `cornerRadius`, `shownItems`, `otherItems`, `axis`, `width` |
| `ElementChips` | `"tags"` | `separator`, `bgColor`, `fontColor`, `fontSize`, `colorAttribute`, `variants` |
| `ElementControl` | `"control"` | `relatedDataSource`, `label`, `width`, `control`, `placeholder` |
| `ElementIcon` | `"icon"` | `fontSize`, `fontColor` |
| `ElementImage` | `"image"` | `width`, `height`, `fit`, `resourceId`, `url` |
| `ElementLegend` | `"legend"` | `twoColumns`, `chartId`, `relatedDataSources`, `fontSize`, `column` |
| `ElementLink` | `"link"` | `simple`, `title` |
| `ElementMarkdown` | `"markdown"` | `expandLength`, `noMargin`, `typography` |
| `ElementModal` | `"modal"` | `modalId`, `icon` |
| `ElementSlideshow` | `"slideshow"` | `expandable`, `expanded`, `relatedDataSource`, `controls` |
| `ElementSvg` | `"svg"` | `width`, `height`, `fontColor` |
| `ElementTable` | `"table"` | `sort`, `editOnly`, `width`, `height` |
| `ElementTooltip` | `"tooltip"` | `icon` |
| `ElementUploader` | `"uploader"` | `fileExtensions`, `multiSelect`, `compact`, `parentResourceId`, `icon`, `title`, `filterName` |

### Контейнеры

| Component | `templateName` | `<Name>Options` (Pick полей) |
|---|---|---|
| `AddFeatureContainer` | `AddFeature` | — (опции у `AddFeatureButtonChild`: `ElementButtonOptions` + `layerName`, `geometryType`, `defaultAttributes`; текст — `value` или `options.title`) |
| `AttachmentContainer` | `Attachment` | `expandable`, `expanded`, `viewMode`, `shownItems`, `otherItems`, `relatedDataSource`, `controls` + `ContainerBoxOptions` |
| `CameraContainer` | `Camera` | `expandable`, `expanded` + `ContainerBoxOptions` |
| `ChartContainer` | `Chart` | `twoColumns`, `legendInline`, `hideEmpty`, `fill`, `align` + `ContainerBoxOptions` (+ дети: `ChartAliasChild`, `ChartChartChild`, `ChartLegendChild`, `ChartTitleChild`, `ChartTitleIconChild`) |
| `ContainersGroupContainer` | `ContainersGroup` | `column`, `expandable`, `expanded`, `alignItems`, `grid`, `editMode`, `fixedHeight`, `autoHeight`, `gap` + `ContainerBoxOptions` |
| `GridRowContainer` | `GridRow` | `gap`, `alignItems`, `autoHeight` + `ContainerBoxOptions` |
| `DataSourceContainer` | `DataSource` | `column`, `relatedDataSource`, `innerTemplateName`, `expandable`, `expanded`, `columns`, `gap`, `innerGap`, `align`, `shownItems`, `otherItems` + `ContainerBoxOptions` |
| `DataSourceInnerContainer` | — | `relatedDataSource`, `filterName`, `column` |
| `DataSourceProgressContainer` | `DataSourceProgress` | `maxValue`, `showTotal`, `relatedDataSource`, `innerTemplateName`, `expandable`, `expanded`, `shownItems`, `otherItems` + `ContainerBoxOptions` |
| `DefaultAttributesContainer` | `DefaultAttributes` | — |
| `DividerContainer` | `Divider` | `bgColor` (из глобального `config.options`; проп `config` — `DividerContainerConfig`, узел — `DividerContainerElementConfig` без своих опций) |
| `EditContainer` | `Edit` | — |
| `EditGroupContainer` | `EditGroup` | `controls`, `useProjectHiddenAttributes`, `expandable`, `expanded` |
| `EditBooleanContainer` | `EditBoolean` | `controls` |
| `EditStringContainer` | `EditString` | `controls` |
| `EditTextContainer` | `EditText` | `controls` |
| `EditNumberContainer` | `EditNumber` | `controls` |
| `EditDropdownContainer` | `EditDropdown` | `controls` |
| `EditChipsContainer` | `EditChips` | `controls` |
| `EditCheckboxContainer` | `EditCheckbox` | `controls` |
| `EditDateContainer` | `EditDate` | `withTime`, `controls` |
| `EditAttachmentContainer` | `EditAttachment` | `parentResourceId`, `fileExtensions`, `viewMode`, `shownItems`, `otherItems`, `relatedDataSource`, `controls` |
| `ExportPdfContainer` | `ExportPdf` | — (кнопка — обязательный слот `button`, `ElementButtonConfig`; без слота кнопки нет) |
| `FiltersContainer` | `Filters` | `padding`, `bgColor`, `fontColor`, `fontSize`, `expandable`, `expanded` + `ContainerBoxOptions` (+ `FilterChildOptions` — см. [[containers#FiltersContainer\|полный список]]) |
| `IconContainer` | `Icon` | — |
| `ImageContainer` | `Image` | `ContainerBoxOptions` (собственных полей нет) |
| `LayersContainer` | `Layers` | `layerNames`, `expandable`, `expanded` + `ContainerBoxOptions` |
| `OneColumnContainer` | `OneColumn` | `attributes`, `useProjectHiddenAttributes`, `hideEmpty`, `innerTemplateStyle` + `ContainerBoxOptions` |
| `PagesContainer` | `Pages` | `column`, `width` (+ `PageChild.options.tabId` связывает страницу с табом). Проп `config` — `PagesContainerConfig`; ветви в union `DashboardChild` нет |
| `ProgressContainer` | `Progress` | `bgColor`, `innerTemplateStyle`, `maxValue`, `hideTitle`, `innerValue`, `colors`, `colorAttribute` |
| `RoundedBackgroundContainer` | `RoundedBackground` | `maxLength`, `maxLines`, `wordBreak`, `center`, `fontColor`, `bgColor`, `innerTemplateStyle`, `inlineUnits`, `big`, `bigIcon`, `hideEmpty`, `colorAttribute`, `align`, `columns`, `gap`, `innerGap` |
| `SlideshowContainer` | `Slideshow` | `expandable`, `expanded` + `ContainerBoxOptions` |
| `StructuredDataContainer` | `StructuredData` | `attributesDescription`, `relatedDataSource`, `filterName`, `editMode`, `saveToLayer`, `expandable`, `expanded` + `ContainerBoxOptions` (+ дети: `StructuredDataTableChild` (`id: "data"`, `type: "table"`, опции — `ElementTableOptions`), `StructuredDataAliasChild`, `StructuredDataTitleChild`, `StructuredDataTitleIconChild`) |
| `ControlsGroupContainer` | `ControlsGroup` | `size`, `gap`, `joinRadius`, `background`, `underline`, `iconSize`, `stretch`, `button`, `activeButton` + `ContainerBoxOptions` (дети — `ControlsGroupContainerChild`: `ControlsGroupButtonChild` / `ControlsGroupFilterChild` (`type`: `ControlsGroupFilterType` = `dropdown`/`text`/`chips`/`checkbox`) / `ControlsGroupUploaderChild`; опции ребёнка — свои плюс `ControlsGroupItemOptions` (`grow`, `withDivider`, `width`): `ControlsGroupButtonOptions` = `ElementButtonOptions` + `active`, `ControlsGroupFilterOptions` = `FilterChildOptions`, `ControlsGroupUploaderOptions` = `ElementUploaderOptions`) |
| `TabsContainer` | `Tabs` | `TabsContainerOptions` = `ControlsGroupContainerOptions` (+ `TabChild`: `type?: "button"`, `options` — `TabOptions` = `ControlsGroupButtonOptions`, `actions`) |
| `TaskContainer` | `Task` | `title`, `relatedResources`, `center`, `icon`, `statusColors`, `responseFilters`, `useNotifications` + `ContainerBoxOptions` (дети — `TaskContainerChild`: слот `button` + `title`/`titleIcon`) |
| `TimerContainer` | `Timer` | `targetDate`, `warningBefore`, `dangerBefore`, `compact` + `ContainerBoxOptions` |
| `TitleContainer` | `Title` | `simple`, `downloadById`, `align` |
| `TwoColumnContainer` | `TwoColumn` | `attributes`, `useProjectHiddenAttributes`, `hideEmpty`, `innerTemplateStyle` + `ContainerBoxOptions` |
| `UploadContainer` | `Upload` | `expandable`, `expanded` + `ContainerBoxOptions` |
| `VoteContainer` | `Vote` | `categoryDataSource`, `questionDataSource`, `variantDataSource`, `answerDataSource`, `barHeight`, `barColor`, `expandable`, `expanded` + `ContainerBoxOptions` (+ на узле: `attributeName` — атрибут объекта с `question_id`) |

### Шапки

| Component | `templateName` | `<Name>Options` (Pick полей) |
|---|---|---|
| `DashboardDefaultHeader` | `Default` (в `WidgetType.Dashboard`) | `url` |
| `FeatureCardBackgroundHeader` | `Background` | `fontColor`, `bgColor`, `height`, `overlay`, `bigIcon`, `withPadding`, `bottomBlur`, `themeName`, `column`, `bigFeatureIcon`, `multilineTitle`, `multilineDescription` |
| `FeatureCardDefaultHeader` | `Default` (в `WidgetType.FeatureCard`) | `themeName`, `withPadding`, `column`, `height`, `overlay`, `bigFeatureIcon`, `multilineTitle`, `multilineDescription` |
| `FeatureCardSlideshowHeader` | `Slideshow` | `height`, `fontColor`, `withPadding`, `themeName`, `column`, `overlay`, `bigFeatureIcon`, `multilineTitle`, `multilineDescription` |

---

## Типизированные реестры

`ContainerComponentRegistry` и `ElementComponentRegistry` — `as const satisfies` контракт между ключами и React-компонентами.

```ts
export type ContainerTemplateToProps = {
  [ContainerTemplate.AddFeature]: AddFeatureContainerProps;
  [ContainerTemplate.Attachment]: AttachmentContainerProps;
  [ContainerTemplate.Chart]: ChartContainerProps;
  // ... все 40 ключей
};

export type ContainerComponentRegistry = {
  [K in keyof ContainerTemplateToProps]: import("react").FC<ContainerTemplateToProps[K]>;
} & { default: import("react").FC<ContainersGroupContainerProps> };
```

`containers/registry.ts` использует `as const satisfies ContainerComponentRegistry`, но собирает объект **лениво** — через функцию с кэшем, а не константой на инициализации модуля:

```ts
const createContainerComponents = () =>
  ({
    [ContainerTemplate.Chart]: ChartContainer,
    [ContainerTemplate.DataSource]: DataSourceContainer,
    // ...
    default: ContainersGroupContainer,
  }) as const satisfies ContainerComponentRegistry;

let cachedContainerComponents = null;

export const getContainerComponents = () => {
  if (!cachedContainerComponents) {
    cachedContainerComponents = createContainerComponents();
  }

  return cachedContainerComponents;
};
```

> [!warning] Почему лениво — циклический импорт
> Контейнеры импортируют баррели `../../components` и `../../utils`, а баррель utils через `getContainerComponent` тянет реестр обратно — получается цикл. Константа на этапе инициализации модуля читала бы `const` из ещё выполняющихся модулей контейнеров и падала с TDZ («Cannot access 'AddFeatureContainer' before initialization»): rollup спасает переупорядочиванием модулей, webpack — нет. К первому рендеру все модули уже инициализированы, поэтому чтение внутри функции безопасно; результат кэшируется и объект строится один раз. Потребители обращаются к реестру только через [[utils|`getContainerComponent`]] / `getContainerComponents()`, а не к экспортированной константе.

TypeScript на этапе компиляции проверяет, что каждый компонент в реестре действительно принимает props, соответствующие `<Name>Props` своего ключа. Если кто-то добавит новый `ContainerTemplate`, но забудет зарегистрировать компонент — компиляция упадёт.

Реестр элементов (`elements/registry.ts`) цикла не образует и остаётся обычной константой `elementComponents`.

Аналогично `ElementComponentRegistry`:

```ts
export type ElementTypeToProps = {
  control: ElementControlProps;
  chart: ElementChartProps;
  // ...
};

export type ElementComponentRegistry = {
  [K in keyof ElementTypeToProps]: import("react").FC<ElementTypeToProps[K]>;
};
```

### Как добавить новый контейнер

1. Описать `<Name>Options`, `<Name>Config`, `<Name>Props` в `componentTypes.ts`.
2. Добавить ветвь в `DashboardChild` union.
3. Добавить ключ в `ContainerTemplate` enum (`types.ts`).
4. Добавить запись в `ContainerTemplateToProps` (`componentTypes.ts`).
5. Зарегистрировать компонент в `containers/registry.ts` — TS-компилятор подскажет, если что-то пропущено.

> [!note] Значения `ContainerTemplate` без компонента
> `Pagination`, `Attribute` и `TwoColumnsInner` есть в enum, но не зарегистрированы в реестре и нигде не используются. `getContainerComponent` отдаст для них реестровый `default` (`ContainersGroupContainer`), поэтому в конфигах их не применяют.

### Особый случай: `Progress` и `RoundedBackground`

Эти контейнеры исторически принимают `InnerContainerProps` (из `DataSourceInnerContainer/types.ts`), а не свои `<Name>Props`. Регистрация работает за счёт контравариантности `FC<P>`: `FC<InnerContainerProps>` совместим с `FC<<Name>Props>`, пока `<Name>Props` ⊆ `InnerContainerProps`. В `registry.ts` применяется явный каст:

```ts
const ProgressContainerTyped = ProgressContainer as unknown as FC<ProgressContainerProps>;
const RoundedBackgroundContainerTyped =
  RoundedBackgroundContainer as unknown as FC<RoundedBackgroundContainerProps>;
```

### `ROOT_OWNING_TEMPLATES` — контейнеры со своим корнем

Рядом с реестром лежит `ROOT_OWNING_TEMPLATES: ReadonlySet<string>` — перечень шаблонов, чей компонент держит `id`, `data-templatename`, авторский `style` и `$sizeCss` на **единственном** собственном корне (через [[hooks|`useContainerRoot`]] / [[hooks|`useWrapperSize`]]). Такому контейнеру внешняя обёртка `ElementValueWrapper` не нужна: она добавляла бы в DOM второй узел с теми же атрибутами и стилями.

Читает набор [[utils#isRootOwningContainer|`isRootOwningContainer`]], а результат уходит флагом `hasOwnRoot` в [[utils#formatElementValue|`formatElementValue`]]. Неизвестный шаблон считается владельцем корня: он резолвится в реестровый `default` (= `ContainersGroupContainer`), а тот корнем владеет.

Сейчас в наборе: `ContainersGroup`, `ControlsGroup`, `GridRow`, `Attachment`, `Camera`, `Chart`, `DataSource`, `DataSourceProgress`, `Edit`, `Filters`, `Image`, `Layers`, `Slideshow`, `StructuredData`, `Tabs`, `Task`, `Timer`, `Upload`, `Vote`.

Остальных там нет намеренно: `DefaultAttributes`, `EditGroup` и `OneColumn`/`TwoColumn` в режиме `attributesToRender` возвращают **несколько** корней, а `Title`, `Icon`, `Divider`, `AddFeature`, `ExportPdf`, `Progress`, `RoundedBackground` ставят `id`/`style` руками — для них обёртка остаётся единственным одиночным узлом. Переводишь очередной контейнер на `useContainerRoot` — добавь его в набор.

---

## Пропсы корня контейнера

Корневая обёртка контейнера типизирована `ContainerRootProps` (`Dashboard/styled.ts`) — её собирают [[hooks|`useWrapperSize`]] и [[hooks|`useContainerRoot`]] (там тип называется `WrapperRootProps`).

Общий контракт рендера `ContainerProps` также содержит `style?: CSSProperties`: при `wrap: false` [[utils#getRenderElement|getRenderElement]] передаёт авторский стиль узла и условный `display: "none"` существующему корню элемента. Это позволяет сохранить оформление без дополнительной обёртки значения.

| Поле | Тип | Назначение |
|---|---|---|
| `id` / `data-id` | `string?` | идентификатор узла и его дубль для внешних селекторов |
| `data-templatename` | `string?` | шаблон контейнера — точка зацепки для внешних стилей |
| `style` | `CSSProperties?` | авторский `style` из конфига, остаётся inline; при `visibility: false` поверх него добавляется `display: "none"` |
| `$sizeCss` | `CSSObject?` | размеры из `options` — уходят классом, а не inline, поэтому перебиваются без `!important` |
| `$noMargin` | `boolean?` | снять базовый отступ обёртки |
| `$hasBgImage` | `boolean?` | узел несёт слот `bgImage` — корень становится хостом фонового слоя |
| `$innerPadding` | `boolean?` | `options.innerPadding` — фиксированный внутренний отступ `1rem` на корне, чтобы содержимое не липло к краям фона |

Оба `$`-пропа приходят из отдельного мини-интерфейса `BgImageHostProps` (`components/ContainerBackground/styled.ts`), который `ContainerRootProps` расширяет:

```ts
interface BgImageHostProps {
  $hasBgImage?: boolean;
  $innerPadding?: boolean;
}

/** Пропсы самого слоя — в отличие от хоста, `options.outflow` читает только он. */
interface BgImageLayerProps {
  $outflow?: boolean;
}
```

Вместе с ними идёт `bgImageHostMixin`. Гейты в нём **раздельные**: `$hasBgImage` включает `position: relative` + `isolation: isolate`, `$innerPadding` — `padding: 1rem` (`CONTAINER_INNER_PADDING`) под селектором `&&`, чтобы перебить `padding` из `$sizeCss` и внутренних `defaults` контейнера, оставив авторский inline-`style` сильнее. Отступ намеренно не привязан к наличию фона — он нужен и без картинки. Модуль намеренно листовой: его импортирует `Dashboard/styled.ts`, и обратная зависимость замкнула бы цикл, уронив миксин в TDZ на инициализации.

Сам слой рендерит [[components|`ContainerBackground`]] с пропсами `ContainerBackgroundProps = Pick<ContainerProps, "elementConfig" | "renderElement">`, а styled-узел слоя (`ContainerBackgroundLayer`) типизирован `BgImageLayerProps`: `$outflow` растягивает его отрицательным `inset` на `1.5rem` (`BG_IMAGE_OUTFLOW`) по бокам и вверх. Признак наличия слота считает [[utils|`hasContainerBgImage`]]; корни, которые не берут пропсы из `useWrapperSize`, получают пропсы хоста хуком [[hooks|`useBgImageHost`]] (его вход — `BgImageHostConfig = Pick<ConfigContainerChild, "children" | "options">`).

---

## Per-feature локальные типы

Некоторые контейнеры и элементы имеют свои `types.ts` и `constants.ts` рядом с компонентом — для типов, специфичных только для них.

| Файл | Содержимое |
|---|---|
| `containers/ChartContainer/types.ts` | `ChartProps`, `ChartDataProps` (данные и сторона шкалы), `UseChartDataProps` (`element`, `type`, `seriesMode?`) |
| `utils/chartSeriesTypes.ts` | `ChartSeriesInput` — конфиг, метаданные слоя и записи одной оси. `ChartSeriesModel` объединяет `ChartCategory[]` (ключи и исходные записи) и `ChartSeries[]` (имя, цвет, сторона оси, значения по категориям). См. [[utils#buildChartSeriesModel\|buildChartSeriesModel]] |
| `containers/DataSourceInnerContainer/types.ts` | `InnerContainerProps` — `ContainerProps + feature?: FeatureDc` |
| `containers/FiltersContainer/types.ts` | `FilterOption` (`text`, `value`, `min`, `max`, `icon?` — сырое значение атрибута-иконки: имя иконки, адрес или идентификатор ресурса), `WidgetFilterProps` (`type`, `filter`, `config`) |
| `containers/FiltersContainer/constants.ts` | константы для рендера фильтров |
| `containers/AttachmentContainer/types.ts` | `FileType` enum (`XLSX`, `PDF`, `CSV`, ... — 16 типов), `IMAGE_FILE_TYPES`, `AttachmentViewMode`, `Attachment` |
| `containers/AttachmentContainer/constants.ts` | MIME-типы, лимиты, расширения |
| `containers/StructuredDataContainer/types.ts` | `DraftRowState` (`"pristine" \| "created" \| "updated" \| "deleted"`), `DraftRow` (`key`, `featureId?`, `properties`, `state`), `StructuredDataAttribute` — атрибут схемы после слияния `attributesDescription` с атрибутами источника (`hidden` и `defaultValue` — только из конфига; плюс `control` и `listOptions` — они есть только у схемы **представления**, см. [[containers#StructuredDataContainer\|Контейнеры]]), `StructuredDataContextValue` (`elementConfig?`, `widgetType?`, `schema`, `rows`, `loading`, `canEdit`, `locked` — идёт сохранение через actions, ячейки только на чтение, `canDelete`, `onCellChange`, `onRowDelete`) |
| `containers/StructuredDataContainer/constants.ts` | `STRUCTURED_DATA_VIEW_SLOT` (`"data"`), типы атрибутов по группам, `DEFAULT_ATTRIBUTE_TYPE`, `DEFAULT_ATTRIBUTE_CONTROL` (`"dropdown"` — контрол колонки со списком, когда `control` не задан), `LIST_ATTRIBUTE_CONTROLS` (`dropdown`, `chips` — без списка значений не действуют), `SAVE_ERROR_DURATION`, `STRUCTURED_DATA_SAVE_EVENT` (`"save"` — событие actions, заменяющее стандартную запись) |
| `containers/DataSourceContainer/constants.ts` | константы раскладки плиток источника |
| `containers/TaskContainer/types.ts` | `TaskButtonProps` (`title`, `icon?`, `status`, `statusColors?`, `isWaiting`, `isDisabled`, `onClick`) — пропсы кнопки запуска; `TaskSlotButtonProps` — то же + `type?`, `buttonConfig: TaskButtonChild` для кнопки из слота `button` |
| `elements/ElementButton/constants.ts` | `ELEMENT_BUTTON_APPEARANCE_KEYS` — опции внешнего вида, переводящие кнопку-ссылку на `IconButton`; `ELEMENT_BUTTON_COLOR_FLAGS`; `DEFAULT_ELEMENT_BUTTON_VARIANT` (`"solid"`) |
| `containers/VoteContainer/types.ts` | `VoteScreen` (`"loading" \| "create" \| "edit" \| "voting" \| "voted" \| "unauthenticated"`; `edit` — форма правки голосования в карточке, переведённой в правку объекта), сущности БД `VoteCategory` / `VoteQuestion` (с `multiSelect` и `allowCustom` — пункт «Другое») / `VoteVariant` / `VoteVariantResult`, форма `VoteFormValues` (с `allowCustom`) + `VoteFormVariant`, `VoteDataSources` — `Required<Pick<VoteContainerOptions, ...четыре слоя>>` (только имена таблиц, без размеров и заголовка), пропсы экранов `VoteCreateFormProps` (+ `fields` — отрисованные вложенные `Edit*`-поля, `saveDisabled`) / `VoteResultsProps` (`onSubmit(variantIds, customText?)`, `onEdit`, `onDelete`) / `VoteScreenProps`; `VoteButtonSlotId` — `submitButton` / `createButton` / `saveButton` / `editButton` / `deleteButton`, `VoteButtonConfigs` — опциональные конфиги этих кнопок (только видимые по условию), `VoteButtonProps` — тип виджета, конфиги кнопок и `hasActionButtons` (в конфиге есть слот `editButton`, даже скрытый: «Редактировать» / «Удалить» стоят парой под голосованием); `VoteVariantView` (`barHeight`, `barColor`, `multiline`, `textStyle`, `amountStyle`) — вид строк вариантов из опций и слотов `variantText` / `variantAmount`, `VoteVariantViewProps`, `VoteVariantItemProps` — пропсы строки варианта (`hideBar` — без числа и полоски, пункт «Другое» на экране голосования); `VoteTimerProps` (`timer`) — отрисованный слот `timer` или `null`, если слота нет или дата окончания пуста |
| `containers/VoteContainer/constants.ts` | имена атрибутов таблиц голосования `VOTE_FIELDS` (включая `allow_custom` вопроса и `custom_text` ответа) и лимиты формы; slot-id `VOTE_VARIANT_TEXT_SLOT_ID` / `VOTE_VARIANT_AMOUNT_SLOT_ID` / `VOTE_TIMER_SLOT_ID` / `VOTE_EDIT_BUTTON_SLOT_ID` / `VOTE_DELETE_BUTTON_SLOT_ID`; `VOTE_CUSTOM_VARIANT_ID` (`"__custom"`) — id строки «Другое», которой нет в таблице вариантов (свой ответ хранится с пустым `variant_id`); умолчания по макету `VOTE_BAR_HEIGHT` (8), `VOTE_BAR_COLOR` (`#f9c236`), `VOTE_ACCEPTED_COLOR` (`#93c93b`), `VOTE_QUESTION_MIN_HEIGHT` (64), `VOTE_CUSTOM_ANSWER_MIN_HEIGHT` (64) |
| `containers/TimerContainer/types.ts` | `TimerStatus` (`"normal" \| "warning" \| "danger"`), `TimerStatusColors` (`color`, `background`), `TimerTimes` — дата окончания и пороги в мс после подстановок (`targetTime`, `warningMs`, `dangerMs`; `null` — не задано или не читается) |
| `containers/TimerContainer/constants.ts` | `TIMER_PLACEHOLDER` (`"--:--:--"`), `TIMER_ALIAS_SLOT_ID`, `TIMER_TICK_OFFSET_MS` — запас после границы секунды, регулярки порога (`ЧЧ:ММ:СС` и число секунд), `TIMER_STATUS_COLORS` — цвета оранжевого и красного состояний по макету |
| `elements/ElementTable/types.ts` | `SortDirection`, `TableSort` (одна колонка за раз, `null` — исходный порядок), `CellMode` (`"idle" \| "focused" \| "editing"`), `TableCellProps`, `TableHeadRowProps`, `TableColumnResizerProps`, `AttachmentsCellState` — состояние колонки вложений целиком (список, вид поп-апа, галерея, загрузка, удаление) и `AttachmentsCellPopupProps` |
| `elements/ElementTable/constants.ts` | геометрия ячейки и шапки, `ATTACHMENTS_INLINE_LIMIT` / `ATTACHMENTS_SHOWN_ITEMS` / `ATTACHMENTS_VIEW_MODE`, `EMPTY_LIST_OPTION` (`{ text: "—", value: "" }` — пустой пункт списка, снимающий значение) |
| `headers/constants.ts` | `FEATURE_ICON_SLOT_ID` (`"featureIcon"`), `FEATURE_ICON_SIZE` (42) / `FEATURE_ICON_BIG_SIZE` (72, при `bigFeatureIcon`) — размер иконки объекта в px, `HEADER_TEXT_LINES` (1) / `HEADER_MULTILINE_TEXT_LINES` (2, при `multilineTitle` / `multilineDescription`) — см. [[headers#Иконка объекта, раскладка и строки текста\|Шапки]] |
| `elements/ElementCamera/types.ts` | `SmallPreviewProps` (`images`, `totalCount`, `currentIndex`), `CameraAttributeProps` |
| `elements/ElementSlideshow/types.ts` | `DashboardSlideshowProps` — Pick от `ElementSlideshowProps` |
| `src/contexts/FillContext/index.ts` | `FillContextValue` (`fill`, `fitHeight`) — контекст вписывания графика; `ChartContainer` кладёт в него `options.fill`, `Chart` читает через `useContext` (опции контейнера до элемента `chart` иначе не доходят) |
| `contexts/ChartPlotContext/index.ts` | `ChartPlotInsets` (`left`, `right`, `width`) и `ChartPlotContextValue` (`reportPlotInsets`). По этим размерам [[containers#ChartContainer\|ChartContainer]] выравнивает строку с подписью горизонтальной оси |
| `hooks/useChartAxisTitles.ts` | `ChartAxisTitle` (`title`, `color?`) — подпись одной стороны. Цвет серии доступен у `line`, если на стороне одна серия |
| `utils/resolveChartAxes.ts` | `ResolvedAxis` и `ResolvedChartAxes` — результат [[utils#resolveChartAxes\|resolveChartAxes]] с учётом типа диаграммы и настроек источников |
| `components/Chart/types.ts` | `ChartContainerProps` — размеры, состояние загрузки, стиль и события обёртки. `ChartDimensionsProps` содержит опции, число категорий и элементов, результат [[hooks#useChartAxisTitles\|useChartAxisTitles]]. `ChartViewProps` объединяет пропсы графика с результатами хуков раскладки и представления. `MultiBarModel` хранит данные столбцов, цвета и итоги по категориям |
| `components/ContainerBackground/types.ts` | `ContainerBackgroundProps` — `Pick<ContainerProps, "elementConfig" \| "renderElement">` |
| `components/DataSourceError/types.ts` | `DataSourceErrorProps` — `name` плюс `Pick<WrapperRootProps, "id" \| "data-id" \| "data-templatename" \| "style">`: заглушка несёт идентификаторы корня контейнера |
| `components/ContainerBackground/styled.ts` | `BgImageHostProps` (`$hasBgImage`, `$innerPadding`), слой `ContainerBackgroundLayer`, миксин `bgImageHostMixin` |
| `grid/types.ts` | Типы сетки: `GridAxis` (`"row"` \| `"column"`), `GridEditAction` (union операций `delete`/`merge`/`split`/`swap`/`addRow`/`addCell`), `GridMenuState`, `GridMenuPosition`, `GridEditSessionValue` — значение контекста сессии редактирования |

---

## Колбэк изменения конфига

`ContainerProps` содержит опциональный `onChange?: (config: ConfigContainerChild) => void` — контейнер сообщает наружу новую версию собственного узла. Сейчас источник один: [[containers#Редактирование раскладки (editMode)|сетка в режиме редактирования]].

Путь колбэка: проп `onContainerChange` у `DashboardProvider` / `FeatureCardProvider` → контекст → `useWidgetContext` → `PagesContainer` (страница) и `useModalContent` (тело и слоты модального окна) кладут его в `getRenderElement({ onChange })` → движок передаёт каждому контейнеру пропом `onChange`. Поскольку `GetRenderElementProps extends Omit<ContainerProps, "renderElement">`, поле появилось в параметрах `getRenderElement` автоматически.

Идентификатор узла лежит внутри payload (`next.id`), поэтому хосту достаточно `replaceObject(config, { id: next.id }, next)` из `find-and`.

---

## Публичная поверхность сетки

Модуль `grid/` отдаётся наружу через `grid/index.ts` — только листовые модули: типы, константы, утилиты треков и дерева, фабрика id. Компоненты и сессия редактирования из пакета **не экспортируются**: вход в сетку один — [[containers#Режим сетки (grid)|`ContainersGroup` с `options.grid`]]. Баррель `utils` оттуда не тянут — иначе цикл `getRenderElement → registry → контейнеры → grid` уронил бы инициализацию в TDZ.

### Хостовые пропсы `ContainerProps`

Помимо `onChange` (см. раздел выше) сетка читает два пропа, предназначенных хосту с собственным реестром содержимого:

| Проп | Тип |
|---|---|
| `createRenderElement` | `(node: ConfigContainerChild) => RenderElementFunction` — фабрика рендера по черновику сессии; без неё сессия строит рендер штатным реестром |
| `onGridSelectionChange` | `(cellIds: string[]) => void` — зеркало выделения ячеек наружу |

Подробности — [[containers#Интеграционный API для хостов|Контейнеры]].

### Типы `grid/types.ts`

| Тип | Значение |
|---|---|
| `GridAxis` | `"row" \| "column"` — ось раскладки треков. `"row"`: треками управляет grid-узел, треки — строки (`grid-template-rows`, доля в `options.height`). `"column"`: треками управляет строка, треки — ячейки (`grid-template-columns`, доля в `options.width`) |
| `GridInsertSide` | `"before" \| "after"` — куда вставлять новый трек относительно опорного |
| `GridSplitDirection` | `"vertical" \| "horizontal"` — как встанут половинки после деления ячейки (расположение результата, а не линия разреза) |
| `GridEditAction` | Union операций: `{ type: "delete"; cellIds }`, `{ type: "merge"; cellIds }`, `{ type: "split"; cellId; direction }`, `{ type: "swap"; sourceId; targetId }`, `{ type: "addRow"; cellId; side }`, `{ type: "addCell"; cellId; side }` |
| `GridMenuPosition` | `{ x, y }` — координаты курсора для контекстного меню |
| `GridMenuState` | `{ canMerge, canSplit, canAdd }` — что доступно при текущем выделении |
| `GridEditSessionValue` | Значение контекста сессии: `draft`, `selectedIds`, `selectCell`, `clearSelection`, `beginCellDrag`, `consumeDragClick`, `commitResize`, `commitHeight`, `applyAction`, `openMenu`, `menuState` |
| `GridCellContext` | (`utils/gridTree`) окружение ячейки в дереве: её строка и позиция в ней |
| `GridIdFactory` | (`utils/createGridNodeId`) `{ createRowId, createCellId }` — генератор id создаваемых узлов |

### Константы `grid/constants.ts`

| Константа | Значение | Назначение |
|---|---|---|
| `MIN_TRACK_PX` | `40` | Верхняя граница минимального размера трека при ресайзе |
| `MIN_TRACK_RATIO` | `0.25` | Минимальная доля трека в тесной паре — чтобы граница не запиралась намертво |
| `DEFAULT_GRID_GAP` | `0` | Зазор между треками по умолчанию: сетка бесшовная |
| `DRAG_THRESHOLD_PX` | `4` | Сдвиг курсора, после которого нажатие считается перетаскиванием ячейки |
| `MAX_TRACKS` | `12` | Потолок на число треков у одного родителя — страховка от бесконечного `split` |
| `DEFAULT_TRACK_FR` | `1` | Доля нового трека, если среднее посчитать не из чего |
| `FR_PRECISION` | `1000` | Знаменатель округления долей — три знака после запятой |
| `GRID_FILL_DEFAULTS` / `GRID_AUTO_FILL_DEFAULTS` | `height: 100%` / `min-height: 100%` | Дефолты корня сетки и строки; второй — для режима `autoHeight` |
| `GRID_CELL_ATTR` | `data-grid-cell` | Маркер ячейки в DOM: по нему ищется цель перетаскивания под курсором. Маркер ручки (`RESIZE_HANDLE_ATTR`) и её заход на содержимое (`HANDLE_BLEED_PX`) живут у общего компонента ручки — см. [[components\|ResizeHandle]] |
| `GRID_DRAG_SOURCE_ATTR`, `GRID_DROP_TARGET_ATTR`, `GRID_DRAGGING_ATTR` | `data-grid-*` | Разметка идущего жеста — атрибутами, а не пропсами: цель меняется десятки раз за жест |
| `NO_CELL_DRAG_SELECTOR` | селектор | Что перетаскиванием ячейки не считается: ручка, `input`, `textarea`, `select`, `contenteditable` |
| `GRID_ROW_ID_PREFIX`, `GRID_CELL_ID_PREFIX` | `gridRow_`, `gridCell_` | Префиксы id создаваемых узлов. Не начинаются с `"page"` — по `id.startsWith("page")` `ContainersGroupContainer` опознаёт корневой блок страницы |

---

## Типографика markdown

Опция `typography` (`ConfigTypographyOptions`, читает только `ElementMarkdown`) переопределяет размер/интервал/начертание/разрядку/регистр отдельных markdown-тегов:

```ts
type MarkdownTypographyTag = "h1" | "h2" | "h3" | "h4" | "h5" | "h6" | "p" | "li" | "code";

interface MarkdownTagTypography {
  fontSize?: FontSizeToken | string;
  lineHeight?: string;
  fontWeight?: number | string;
  /** Межбуквенный интервал (letter-spacing), например "-0.02em". */
  letterSpacing?: string;
  /** Регистр букв (text-transform). */
  textTransform?: "none" | "uppercase" | "lowercase" | "capitalize";
  /** Отступ снизу — расстояние до следующего блока. */
  marginBottom?: string;
  /** Отступ сверху — расстояние до предыдущего блока. */
  marginTop?: string;
}

type MarkdownTypography = Partial<Record<MarkdownTypographyTag, MarkdownTagTypography>>;
```

Отсутствующий тег или отдельное свойство берут дефолт `MarkdownWrapper` (`elements/ElementMarkdown/styled.ts`) — задавать нужно только переопределяемое.

---

## Типы источника данных

| Тип | Содержимое | Назначение |
|---|---|---|
| `ConfigDataSource` | `name`, `alias`, `attributes?`, `condition`, `ds`, `layerName`, `limit`, `offset`, `query`, `parameters`, `resourceId`, `fileName`, `methodName`, `url`, `type`, `autoSyncLayer`, `autoSyncLayers?`, `notifications?: ConfigNotifications`, `debounce?` | Описание запроса в конфиге страницы (см. [[concepts#Источники данных\|Основные понятия]]) |
| `ConfigDataSourceAttribute` | `attributeName`, `alias?`, `type?`, `description?`, `stringFormat?: AttributeFormatConfiguration` | Элемент `ConfigDataSource.attributes` — настройки атрибута источника, накладываемые поверх атрибутов слоя/ответа EQL. `stringFormat` мержится по полям, поэтому задаётся только переопределяемое |
| `ConfigAttributeDescription` | `attributeName`, `type?`, `subType?`, `alias?`, `description?`, `isEditable?`, `stringFormat?`, `width?`, `resizable?`, `multiline?`, `colorPicker?`, `style?`, `parentResourceId?`, `fileExtensions?`, `control?: ConfigAttributeControl`, `variants?: ChipOption[]`, `relatedDataSource?`, `attributeValue?`, `attributeAlias?`, `hidden?`, `defaultValue?: string \| number \| boolean` | Элемент `options.attributesDescription` — описание атрибута структуры [[containers#StructuredDataContainer\|StructuredDataContainer]]. Повторяет форму `AttributeConfigurationDc`, но со `stringFormat` пакета и полями раскладки, вида, загрузки вложений, списка значений, скрытости и значения новой строки, которых в серверном контракте нет |
| `ConfigAttributeControl` | `"dropdown" \| "chips" \| "textarea"` | Способ правки колонки: выбор из списка (`variants` либо справочник `relatedDataSource`) — выпадающий список (по умолчанию) или ряд кнопок, — либо многострочный ввод строки (`textarea`) |
| `ConfigNotifications` | `"all" \| "my" \| string[]` | Фильтр серверных уведомлений по автору изменения (`senderName`): `"all"` — любые (по умолчанию), `"my"` — только текущего пользователя, массив — только перечисленных (текущий пользователь неявно не добавляется, `"my"` внутри массива — обычное имя). Уведомление без автора (системная задача) применяется всегда. Поле с этим типом есть у `ConfigDataSource`, `ConfigLayer` и `ConfigMiscOptions` (`options` корня); приоритет — источник → слой → корень, см. [[concepts#Фильтр уведомлений по автору — notifications\|Основные понятия]] |
| `EqlDataSource` | `items: FeatureDc[]`, `attributes?` | Ответ EQL-запроса |
| `FetchedDataSource` / `WidgetDataSource` | `name`, `features`, `layerName?`, `attributes?` | Загруженный источник в состоянии виджета |

> Не путать `ConfigDataSource.attributes` (`ConfigDataSourceAttribute[]` — метаданные и формат атрибутов источника) с `options.attributes` (`string[]` — список имён атрибутов для отображения в `OneColumn`/`TwoColumn`).

---

## Типы осей графика

### ConfigBubble

Для [[elements#Пузырьковая диаграмма|пузырьковой диаграммы]] задайте `bubble` в первой записи `options.relatedDataSources`. В общем типе `ConfigRelatedDataSource` поле опционально. Без него график не покажет точки. Категорию задаёт `attributeTitle`, площадь — `attributeName` той же записи.

| Поле | Тип | Назначение |
|---|---|---|
| `xAttribute` | `string` | Поле с координатой X |
| `yAttribute` | `string` | Поле с координатой Y |
| `xTitle` | `string?` | Подпись X при отсутствии `axis.categories.title.text`. Без подписи имя `xAttribute` используется только в подсказке |
| `yTitle` | `string?` | Подпись Y при отсутствии `axis.values.title.text`. Без подписи имя `yAttribute` используется только в подсказке |
| `sizeTitle` | `string?` | Название показателя площади в легенде и подсказке. По умолчанию берётся `attributeName` |

### ConfigAxis

Настройки одной оси и привязанной к ней серии. Лежат в `ConfigRelatedDataSource.axis` — по одному объекту на источник.

```ts
interface ConfigAxis {
  type?: "x" | "y";              // роль источника, по умолчанию "y"
  side?: "left" | "right";       // сторона шкалы, по умолчанию "left"
  color?: string;                // цвет линии, заливки и метки в легенде
  title?: string;                // подпись оси; цвет — color серии (одна на стороне) или нейтральный
  hide?: boolean;                // скрытие шкалы серии при отсутствии общей настройки values.hide
}
```

Заменяет прежние плоские поля `ConfigRelatedDataSource`: `chartAxis` → `axis.type`, `axisColor` → `axis.color`, `hideAxis` → `axis.hide`.

> [!info] Старые конфиги работают через слой совместимости
> Плоские поля остались в типе как `@deprecated` и читаются утилитой [[utils#resolveAxis|`resolveAxis`]]: при отсутствии `axis` она собирает объект из них. Заданный `axis` приоритетнее — узел, который уже правили, не откатывается к старым значениям.
>
> Слой временный. Каждый источник со старой формой один раз сообщает о себе в консоль в dev-сборке — по этим сообщениям видно, когда легаси закончилось и слой можно снять. Редактор дашборда нормализует конфиг на входе, поэтому открытый и сохранённый контейнер переезжает на `axis` сам.

Отличие в умолчании: раньше источник **без** `chartAxis` из графика выпадал, теперь отсутствие `axis.type` означает `"y"`. Обратной дороги к «источник без оси игнорируется» нет.

`side` — не только про то, с какой стороны нарисованы значения: серия строится **по шкале своей стороны**, домены левой и правой считаются независимо. `alias` (имя серии в легенде) к оси не относится и остаётся снаружи `axis`.

### ConfigChartAxisOptions

Поле `options.axis` элемента `chart` управляет двумя осями и сеткой. Для новых конфигов используйте следующие поля.

```ts
type ConfigAxisAlign = "left" | "center" | "right";
type ConfigAxisTitlePosition = "side" | "top";

interface ConfigAxisTitle {
  text?: string;
  align?: ConfigAxisAlign;
  position?: ConfigAxisTitlePosition;
}

interface ConfigSingleAxisOptions {
  title?: ConfigAxisTitle;
  hide?: boolean;
}

interface ConfigChartAxisOptions {
  categories?: ConfigSingleAxisOptions;
  values?: ConfigSingleAxisOptions;
  grid?: boolean;
}
```

`categories` описывает ось категорий, `values` — ось значений. У `horizontalBar` категории идут по вертикали. У `line`, `bar` и `bubble` они соответствуют оси X. Для горизонтальной подписи применяется `align`, для вертикальной — `position`. Поле `hide` скрывает шкалу, сохраняя подпись. Видимость сетки задаётся отдельно через `grid`.

В полном типе сохранены устаревшие поля `x?: { title?: string; align?: ConfigAxisAlign }` и `titlePosition?: ConfigAxisTitlePosition`. Порядок чтения старых настроек описан в [[utils#resolveChartAxes|resolveChartAxes]]. Параметры отдельных серий по-прежнему хранятся в **ConfigAxis**.

Примеры см. в [[elements#Настройка осей и сетки|ElementChart]]. Размещение подписи оси X и легенды описано в [[containers#ChartContainer|ChartContainer]].

---

## Типы фильтров

| Тип | Содержимое | Назначение |
|---|---|---|
| `ConfigFilterValueType` | `"single" \| "range" \| "array" \| "tree" \| "features"` | Вид значения фильтра, объявленный в конфиге. Дискриминатор для type guard-ов |
| `TreeFilterValue` | `Record<"l{N}", Array<string \| number>>` | Значение иерархического фильтра: «уровень → массив id». Плейсхолдеры `%name.lN` |
| `FeaturesFilterValue` | `FeatureCollection<null, Record<string, FeatureAttributeValue>>` | Значение фильтра `"features"` — строки [[containers#StructuredDataContainer\|StructuredDataContainer]]. `geometry` всегда `null` |
| `SelectedFilter` | `value: string \| number \| boolean \| string[] \| number[] \| Date \| Date[] \| TreeFilterValue \| FeaturesFilterValue`, `min?`, `max?`, `keepEmpty?` | Выбранное значение фильтра в состоянии виджета; `min` / `max` — `string \| number \| Date`. `keepEmpty: true` ставит текстовый фильтр: его пустая строка уходит в параметры запроса (см. [[concepts#Фильтры\|Фильтры]]) |
| `ScalarFilterValue` | `SelectedFilter["value"]` без `TreeFilterValue` и `FeaturesFilterValue` | Значение скалярных/массивных фильтров |
| `FilterType` | `"checkbox" \| "rangeNumber" \| "rangeDate" \| "text" \| "dropdown" \| "barChart" \| "chips" \| "tree" \| "number" \| "boolean"` | Каким контролом рисуется фильтр: поле `type` ребёнка [[containers#FiltersContainer\|FiltersContainer]] |
| `NumberFilterView` | `"input" \| "slider" \| "stepper" \| "inputSlider"` | Вид фильтра `number` (опция `view`): поле ввода, ползунок, поле с кнопками «плюс/минус» или поле с тонкой шкалой на нижней границе и быстрой подстановкой `presets` |

**Куда подставляется значение.** `single`/`range`/`array` — и в `condition` источника, и в `parameters`. `tree` — в `condition` через `applyTreeFilterToCondition` (`%name.lN`) и в `parameters`. `features` — **только** в `parameters` (питон-таска, url-источник); в `condition` не попадает никогда: там значение прошло бы через `formatConditionValue` и выродилось в `[object Object]`.

**Как определяется вид значения.** По полю `valueType` конфига фильтра, а не по форме значения: `tree` и `features` оба объекты, и структурная догадка их не различает. Отсюда сигнатура `isTreeFilterValue(value, configFilter?)` — второй аргумент передают везде, где конфиг фильтра под рукой. Решают ровно два значения `valueType`: `"tree"` — это tree, `"features"` — точно не tree. Любое другое (`"array"`, не задано вовсе) уходит в структурный фолбэк: в существующих конфигах tree-фильтры объявлены как раз так, и трактовать их как не-tree значило бы их сломать. Фолбэк намеренно узкий: ключи вида `l{N}`, значения — массивы. `isFeaturesFilterValue(value)` конфига не требует: форма `FeatureCollection` самодостаточна.

> Объявляя фильтр-приёмник для `StructuredData`, обязательно ставь `valueType: "features"` — без него значение уйдёт в структурный фолбэк, а `condition` источника не получит гейта по конфигу. Валидатор конфига (`validateDashboardConfig`) проверяет это отдельно.

---

## Тип capabilities

`ConfigCapabilities` — поле `ConfigContainer.capabilities` корня конфигурации дашборда. Отключает функции проекта: скрывает только `false`. Назначение ключей, допустимые имена пунктов и конфигурация по умолчанию со всеми ключами — в [[concepts#Отключение функций проекта — `capabilities`|Основных понятиях]].

```ts
interface ConfigCapabilities {
  pagination?: boolean;                     // список страниц и стрелки в шапке
  pageEdit?: boolean;                       // добавление, удаление и свойства страниц
  layersList?: boolean;                     // секция «Слои» в панели проекта
  dataSourcesList?: boolean;                // секция «Источники данных» в панели проекта
  toolsList?: boolean;                      // секция «Инструменты» в панели проекта
  layerMenu?: Record<string, boolean>;      // пункты меню слоя
  groupMenu?: Record<string, boolean>;      // меню группы и кнопка создания группы
  projectMenu?: Record<string, boolean>;    // пункты меню проекта
  selectionMenu?: Record<string, boolean>;  // способы геометрической выборки
}
```

`ConfigPublicCapabilities` — поле `ConfigContainer.publicCapabilities` корня конфигурации дашборда. Отключает функции в публичном (неавторизованном) режиме; для не заданных ключей в качестве fallback используется `capabilities`. Скрывает только `false`.

```ts
interface ConfigPublicCapabilities
  extends Pick<
    ConfigCapabilities,
    "pagination" | "layersList" | "dataSourcesList" | "layerMenu" | "projectMenu" | "selectionMenu"
  > {
  basemap?: boolean;                        // выбор базовой карты
  zoom?: boolean;                           // масштаб
  legend?: boolean;                         // легенда и кнопка её переключения
  featureCard?: boolean;                    // карточка объекта
  language?: boolean;                       // переключатель языка в бургер-меню
  dataSourceMenu?: Record<string, boolean>; // openStats, showTable
}
```

Секции меню типизированы как `Record<string, boolean>`: имена пунктов — enum'ы хоста (client-new), пакет их не перечисляет. Допустимые имена проверяет валидатор конфига client-new.

`ConfigFeatureCardCapabilities` — та же секция в корне `cardConfiguration` слоя (карточка объекта). Поле `ConfigContainer.capabilities` типизировано пересечением `ConfigCapabilities & ConfigFeatureCardCapabilities`: корень дашборда и корень карточки — оба `ConfigContainer`. Назначение ключей — в [[concepts#Карточка объекта|Основных понятиях]].

```ts
interface ConfigCapabilityVisibility {
  show?: boolean;                               // скрывает только false
}

interface ConfigFeatureCardCapabilities {
  toolbar?: ConfigCapabilityVisibility;         // тулбар при просмотре
  editToolbar?: ConfigCapabilityVisibility;     // тулбар при редактировании («Сохранить», «Отмена»)
}
```

---

## Типы создания объектов

Экспортируются из `@evergis/react`, определены в `packages/react/src/hooks/featureCreation/types.ts`. Используются [[hooks#useFeatureCreator|useFeatureCreator]], [[hooks#createLayerFeature|createLayerFeature]] и `GlobalProvider.onCreateFeature`.

```ts
interface FeatureCreationOptions {
  layerName: string;
  geometryType?: OgcGeometryType | EditGeometryType;
  defaultAttributes?: Record<string, unknown>;
}

type FeatureCreationOutcome = "saved" | "cancelled";

interface FeatureCreationSession {
  completion: Promise<FeatureCreationOutcome>;
}

type FeatureCreationHandler = (
  options: FeatureCreationOptions
) => void | FeatureCreationSession | Promise<void | FeatureCreationSession>;

interface FeatureCreator {
  startCreation: (options: FeatureCreationOptions) => Promise<FeatureCreationSession | void>;
  isAvailable: boolean;
  isStarting: boolean;
}

type FeatureCreationCoordinates = PositionDc | PositionDc[] | PositionDc[][] | PositionDc[][][];

interface CreateLayerFeatureOptions {
  layerName: string;
  properties: Record<string, unknown>;
  geometryType: OgcGeometryType | EditGeometryType | null;
  coordinates?: FeatureCreationCoordinates;
}

interface FeatureCreationApi {
  layers: Pick<Api["layers"], "createFeatures">;
}
```

`FeatureCreationOptions` описывает запуск редактора: геометрию можно определить по слою, пресеты остаются редактируемыми. Он же — `options` действия [[actions#addFeature|`addFeature`]].

Обещание `FeatureCreationHandler` завершается, когда рисование включено, а не когда объект сохранён. Исход хост сообщает через `FeatureCreationSession.completion`, один раз: `saved` — объект записан в слой, `cancelled` — создание брошено или вытеснено новым запуском. Хост без сессии (`void`) допустим: исход неизвестен. Валидацию запуска до обращения к хосту (пустой `layerName`, нет `onCreateFeature`) выполняет `getFeatureCreationError(options, onCreateFeature, t)`, общая для `useFeatureCreator` и `addFeature`.

`CreateLayerFeatureOptions` описывает запись готового объекта: тип геометрии уже известен, атрибуты содержат правки пользователя. Для непространственного слоя используется `geometryType: null` или `OgcGeometryType.Unknown`. Сервис возвращает `Promise<LayerUpdateInfoDc>`.

---

## Типы серверных хуков сохранения

Типы для механизма `beforeSave`/`afterSave` (см. [[concepts#Серверные хуки сохранения (beforeSave / afterSave)|Основные понятия]] и [[hooks|хук]] `useFeatureSaveHooks`). Определены в `types.ts`.

| Тип | Содержимое | Назначение |
|---|---|---|
| `ConfigRelatedResource` | `resourceId`, `parameters`, `script?`, `fileName?`, `methodName?` | Описание серверного python-ресурса. Используется и в `TaskContainer.options.relatedResources`, и в save-хуках |
| `EditConfigurationOptions` | `beforeSave?: ConfigRelatedResource`, `afterSave?: ConfigRelatedResource` | Контейнер `editConfiguration.options` слоя |
| `SaveHookInput` | `featureId: number \| string \| null`, `changedProperties: Record<string, unknown>`, `changedGeometry?: Geometry` | Вход `runBeforeSave`/`runAfterSave`; `featureId === null` при создании нового объекта; `changedGeometry` — новая/отредактированная GeoJSON-геометрия (WGS84), опущена если геометрия не менялась |

```ts
interface EditConfigurationOptions {
  beforeSave?: ConfigRelatedResource; // синхронная валидация перед save
  afterSave?: ConfigRelatedResource;  // fire-and-forget после save
}

interface SaveHookInput {
  featureId: number | string | null;          // null при создании нового объекта
  changedProperties: Record<string, unknown>; // изменённые атрибуты
  changedGeometry?: Geometry;                  // GeoJSON-геометрия (WGS84); опущена если не менялась
}
```

Хук считает скрипт активным (`isHookActive`), если у `ConfigRelatedResource` задан `resourceId` или `fileName`. Имя ресурса типизируется branded-типом [[#Branded types|ResourceId]].

---

## CSS-токены

В `types.ts` определены литеральные шаблонные типы для CSS-значений:

```ts
type CssLength = `${number}rem` | `${number}px` | `${number}em` | `${number}%`;
type DesignToken = `var(--${string})`;
type FontSizeToken = CssLength | DesignToken | "larger" | "smaller";

type CssColor =
  | `#${string}`
  | `rgb(${string})` | `rgba(${string})`
  | `hsl(${string})` | `hsla(${string})`
  | `var(--${string})`
  | "transparent" | "currentColor" | "inherit";

type FileExtensions = `.${string}` | `.${string},${string}`;
```

Применяются как opt-in для нового кода. Существующий `ConfigOptions.fontSize` пока остаётся `string` ради совместимости с legacy-конфигами.

Рядом объявлены списки значений опций: `as const` делает список доступным в рантайме (например, для выпадающего списка редактора), а тип выводится из него.

| Список | Тип | Значения | Что описывает |
|---|---|---|---|
| `CHART_TYPES` | `ChartType` | `bar`, `line`, `pie`, `stack`, `horizontalBar`, `radar`, `bubble`, `calendar` | Тип диаграммы |
| `ALIGNMENTS` | `Alignment` | `left`, `center`, `right` | Выравнивание текста и блоков |
| `TILE_ALIGNMENTS` | `TileAlignment` | `left`, `center`, `right`, `stretch` | Выравнивание плиток `DataSource` + `RoundedBackground`: `stretch` растягивает плитки строки на всю ширину |
| `ALIGN_ITEMS` | `AlignItems` | `flex-start`, `center`, `flex-end`, `stretch`, `baseline` | CSS `align-items` детей контейнера |
| `OBJECT_FITS` | `ObjectFit` | `cover`, `contain`, `fill`, `none`, `scale-down` | CSS `object-fit` изображения |
| `OVERFLOWS` | `Overflow` | `visible`, `hidden`, `scroll`, `auto` | CSS `overflow` контейнера |
| `VIEW_MODES` | `ViewMode` | `grid`, `list` | Режим отображения коллекций |
| `MODAL_HEADER_BG_POSITIONS` | `ModalHeaderBgPosition` | `left`, `right`, `top`, `bottom` | Якорь картинки `bgImage` в шапке модалки |

---

## Связанные разделы

[[options|Опции]] | [[architecture|Архитектура]] | [[containers|Контейнеры]] | [[elements|Элементы]] | [[headers|Шапки]]

## Типы Actions

Публичные типы из `actions/types.ts`, `actions/runtime/types.ts`, `actions/context/bindingTypes.ts` и `actions/modals/types.ts` отделяют реестры от вызовов. Параметры дискриминированы по восьми `type`; сценарии — [[actions|Actions]].

### Определения и вызовы

| Тип | Контракт |
|---|---|
| `ActionEvent` | `"click" \| "save"`; `save` — галка «Сохранить» у StructuredData |
| `ActionType` | `"runTask" \| "setFilters" \| "openUrl" \| "openModal" \| "selectTab" \| "saveToLayer" \| "showNotification" \| "zoomTo" \| "addFeature"` |
| `ActionParameters` | `Record<string, unknown>` |
| `ActionOptionsMap` | `runTask`: `taskName`, `parameters?`, `fileName?: string`, `methodName?: string`; `setFilters`: `filters`, `toggle?: boolean`; `openUrl`: `url`, `target?`; `openModal`: `modalId`, `parameters?`; `selectTab`: `tabId`; `saveToLayer`: `Record<string, never>`; `showNotification`: `title?`, `description?`, `error?: boolean`, `duration?: number`; `zoomTo`: `layerName`, `featureId?: string \| number`; `addFeature`: [[#Типы создания объектов\|`FeatureCreationOptions`]] |
| `LayerExtentQuery` | `conditions?: string[]`, `parameters?: Record<string, unknown>` — условия и параметры слоя для `zoomTo` |
| `GetLayerExtentQuery` | `(layerName: string) => LayerExtentQuery`; читается в момент шага |
| `ActionErrorData` | `message: string`, `status?: string` — ошибка шага в его `onError` (`$event.error`) |
| `ChartActionOptions` | `surface?: "category"`, `filterName?: string` — параметры обработки клика по категории для [[hooks#useChartActions (internal)\|useChartActions]] |
| `TabTarget` | Владелец вкладки: `{ kind: "modal"; modalId }` \| `{ kind: "widget" }` |
| `TabTargets` | `getSelectedTabId(tabId)` — выбор у владельца вкладки; `selectTab(tabId)` — выбрать, `false`, если вкладка нигде не объявлена |
| `ConfigActionDefinition` | Обязательные `id`, `type`, `options`; необязательные `event`, `callback`, `onError` |
| `ConfigActionInline` | `type`, `options`, `event?`, `callback?`, `onError?`; `id?: never` |
| `ConfigActionReference` | `id`, `event?`, `options?: ActionParameters`, `callback?`, `onError?`; `type?: never` |
| `ConfigActionInvocation` | `ConfigActionInline \| ConfigActionReference` |
| `ConfigActionCallback` | Один вызов либо `{ [condition: string]: ConfigActionInvocation }`; `else` — необязательная запасная ветка |
| `ConfigActionScope` / `ActionScopes` | `readonly ConfigActionDefinition[]` / readonly-массив реестров от внешнего к внутреннему |
| `ResolvedAction` | Действие после разрешения ссылки: дискриминированные `type`/`options`, обязательный `event`, необязательные `id`, `callback`, `onError` |

`ConfigContainer.actions`, `ConfigModal.actions`, `PageChild.actions` содержат определения. У поддерживаемых `<Name>Config` массив `actions` содержит вызовы. Базовый `ConfigContainerChild.actions` допускает оба варианта, поэтому форму в конкретном месте JSON проверяет [[utils#validateDashboardActions|validateDashboardActions]]. `actions` находятся на узле, вне `options`.

```ts
const definition: ConfigActionDefinition = {
  id: "details", type: "openModal", options: { modalId: "details_modal" },
};
const reference: ConfigActionInvocation = { id: "details" };
const inline: ConfigActionInvocation = {
  type: "setFilters", options: { filters: { enabled: { value: true } } },
};
```

### Контекст и исполнение

| Тип | Поля |
|---|---|
| `ActionEventData` | `[key: string]: unknown`, `nodeId?`, `recordId?: string \| number`, `sourceKey?`, `error?: ActionErrorData` |
| `ActionExecutionContext` | `sources: ConfigStringSources`, `event?`, `parameters?`, `taskResponse?: unknown` |
| `ActionBindingOptions` | `type?`, `elementConfig?`, `attributes?`, `eventData?`, `sourceKey?`, `disabled?` |
| `ActionBindingResult` | `hasActions`, `trigger`, `onClick?`, `onKeyDown?`, `role?: "button"`, `tabIndex?` |
| `ActionCancelReason` | `"restart" \| "user" \| "lifecycle"` |
| `ActionStepHandlers` | `Partial<Record<"saveToLayer", () => Promise<void>>>` — шаги, которые исполняет запустивший цепочку узел (StructuredData) |
| `ActionExecutionControl` | `signal`, `runId`, `scopes`, `sourceKey`, `handlers?: ActionStepHandlers` |
| `ActionRunRequest` | `sourceKey`, `actions`, `scopes`, `context`, `handlers?` |
| `ActionRunHandle` | Контроль + `completion: Promise<ActionRunResult>`, `cancel(reason?)` |
| `ActionRunResult` | `status: "completed" \| "cancelled" \| "failed"`, `context`, `error?`. Ошибка, пойманная `onError`, — `failed` с `error: ActionHandledError` |
| `ActionHandledError` | `Error` с `handled: true` и `original` — исходной ошибкой шага; общее уведомление «Ошибка действия» на неё не показывается |
| `WidgetActionsValue` | `start(actions, scopes, context, sourceKey, scopeSignal?, handlers?)` → `Promise<ActionRunResult> \| undefined` (`undefined` — виджет неактивен или область закрыта) |
| `ActionNavigation` / `ActionNavigationFactory` | `{ open(url, target?), dispose() }` / `(reserve: boolean) => ActionNavigation` |
| `ActionValidationIssue` | `path`, `code`, `message`, `ownerId?`, `severity: "error" \| "warning"` |

`FilterItem` и `PieChartDisplayedData` дополнены `eventData?`, `rawName?`, `syntheticOther?`. Исходная запись и имя сохраняются для клика и фильтра, а суммарная запись «Другое» отличается от обычной одноимённой записи. Формирование — [[utils#getDataFromRelatedFeatures|getDataFromRelatedFeatures]], обработка — [[hooks#useChartActions (internal)|useChartActions]].

`ElementButtonProps`, `ElementImageProps`, `ElementLinkProps`, `ElementModalProps` принимают `attributes?: ClientFeatureAttribute[]`, чтобы повторяемый элемент использовал атрибуты строки, а не всего виджета.

### Модальные окна

| Тип | Контракт |
|---|---|
| `WidgetModalSnapshot` | `modalId: string`, `revision: number`, `context: ActionExecutionContext` |
| `WidgetModalEntry` | Snapshot + `scopes: ActionScopes`, `signal: AbortSignal`, `selectedTabId?` — выбранная вкладка окна |
| `WidgetModalManager` | `openedModals`, `openModal(modalId, context, scopes, parameters?)`, `closeModal(modalId)`, `setModalTab?(modalId, tabId)`, `getOpenedModals?()` — синхронный снимок открытых окон (callback после `openModal` видит окно до перерисовки) |
| `ModalDataOverlay` | `type: WidgetType`, `dataSources: WidgetDataSource[]`, `configDataSources: ConfigDataSource[]`, `isLoading: boolean`, `selectedTabId?`, `setSelectedTabId?` — выбор вкладки окна |

Snapshot передаётся хосту через `onModalContextChange`; entry живёт внутри менеджера окна. `ModalDataContext` меняет только источники и loading своего виджета; запись открытия берётся из `ActionContext`. Контракт интеграции — [[setup#Подключение Actions|Подключение Actions]].

### Python-задачи

| Тип | Контракт |
|---|---|
| `ConfigTask` | Запись задачи страницы; `fileName?: string`, `methodName?: string` задают файл и метод по умолчанию, `params?: Record<string, unknown>` — аргументы задачи |
| `PythonExecutionRequest` | `taskName?`, `tasks?: ConfigTask[]`, `resourceId?`, `parameters?: Record<string, unknown>`, `script?`, `fileName?`, `methodName?`, `title?`, `useNotifications?`, `statusColors?` |
| `PythonExecutionHandle` | `runId`, `completion: Promise<Record<string, unknown>>`, `getSnapshot`, `subscribe`, `stop` |
| `PythonExecutionSnapshot` | `taskId`, `status`, `log`, `lastMessage`, `error`, `loading`, `executionTime`, `result` |
| `TaskExecutionContextValue` | `runTask`, `entries`, `openLog`, `closeLog`, `dismissTask`, `logRunId` |

`fileName` и `methodName` выбираются независимо: поле запроса/`runTask.options` → поле `ConfigTask` → поле схемы ресурса. Они передаются отдельными полями параметров запуска, вне Python-аргументов. Условия запуска при недоступной схеме — [[actions#Девять действий|Actions]].

У Python-handle `completion` отклоняется при ошибке/остановке; у Action-handle он разрешается объектом `failed`/`cancelled`. Сервис и фасад — [[hooks#useTaskExecution / useOptionalTaskExecution|useTaskExecution]] и [[hooks#usePythonTask|usePythonTask]]. `ConfigTask.params` и `ConfigLayer.parameters` имеют тип `Record<string, unknown>`, `ConfigLayer.geometries` — `unknown[]`.


## Типы условного форматирования

`ConfigContainer`, `ConfigContainerChild`, `ConfigContainerHeader` и `ConfigModal` поддерживают `conditions?: ConfigConditions<Options>` и `visibility?: boolean`. `ConfigConditions` — объект выражений; специальный ключ `else` задаёт fallback. Значения имеют тип `ConfigConditionalOverride<Options>`: только рекурсивные `options`, `style` и булева `visibility`. `ConfigConditionalPartial<Value>` допускает частичные вложенные объекты и явный `null`, массивы заменяются целиком.

Per-component конфиги и union `DashboardChild` сужают `conditions` тем же `<Name>Options`, что и базовое поле options. Например, `ElementIconConfig.conditions` принимает только опции иконки; остальные ключи не проходят authoring-проверку. `ConfigStringSources.isDataLoading?: boolean` сообщает, что данные виджета ещё грузятся: пока флаг установлен, вычисляются только правила, чьи данные уже получены, остальные узлы сохраняют базовое оформление. Дополнительный `ModalDataOverlay.isDataLoading` включает локальную загрузку окна.

Чистые API `resolveConditionalFormatting`, `isConditionallyVisible`, `getConditionalVisibilityStyle` и `validateDashboardConditionalFormatting` экспортируются из библиотеки. Диагностика валидатора: `{ path: string; ownerId?: string; message: string; severity: "error" | "warning" }`. Формат, примеры и семантика — [[conditional-formatting|Условное форматирование]].
