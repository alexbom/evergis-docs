# Системные требования

## @evergis/react

Хуки:
`useWidgetPage`, `useWidgetContext`, `useWidgetConfig`, `useWidgetFilters`, `useGlobalContext`, `useDataSources`, `useDataSourceLoading`, `useChartData`, `useChartChange`, `useChartAxisAttributes`, `useChartAxisTickFormat`, `useChartAxisTitles`, `useDashboardHeader`, `useUpdateDataSource`, `useExportPdf`, `useFetchWithAuth`, `useFetchImageWithAuth`, `useGetConfigLayer`, `useHeaderRender`, `useHideIfEmptyDataSource`, `useRelatedDataSourceAttributes`, `useRenderElement`, `useShownOtherItems`, `useExpandableContainers`, `useAutoCompleteControl`, `useDiffPage`, `useProjectDashboardInit`, `useServerNotificationsContext`, `useAttachmentItems`, `useAttachmentPreviewImages`, `useContainerAttributes`, `useContainerRoot`, `useEditGroupAttributes`, `useEqualTileWidth`, `useFeatureSaveHooks`, `useBeforeSave`, `useAfterSave`, `useSavePrototypeBuilder`, `useResizeBox`, `useWrapperSize`, `useBgImageHost`, `useResizeDrag`, `useConfigDataSources`, `useConfigStringSources`, `useDashboardFilterStore`, `useAttachmentDownload`, `useAttachmentsView`, `useActionBindings`, `useWidgetActions`, `useActionContext`, `useActionScope`, `useActionNode`, `useWidgetModals`, `useTaskExecution`, `useOptionalTaskExecution`, `usePythonTask`

[[conditional-formatting|Условное форматирование]]: публичные хуки `useConditionalConfig`, `useConditionalHeader`, `useConditionalVisibility` разрешают визуальное дерево, шапку текущей страницы и видимость с учётом родителя. Контракты — [[hooks|Хуки]].

Internal-хуки `useEditControl`, `useRenderContainer`, `useRenderContainerItem`, `useDataSourceRequests`, `useChartActions`, `useModalSources`, `useModalAutoSync` используются внутри библиотеки и не реэкспортируются публичными баррелями. Контракты — [[hooks|Хуки]].

Компоненты и провайдеры:
`Dashboard`, `DashboardProvider` (BaseDashboardProvider), `FeatureCardProvider`, `FeatureCardEditProvider` (+ `FeatureCardEditContext`, `useFeatureCardEdit`, тип `FeatureCardEditActions`), `GlobalProvider`, `ContainerBackground`, `ContainerWrapper`, `ConfigContainer`, `ContainerTemplate`, `HeaderTemplate`, `WidgetType`

Константы и дефолты:
`DEFAULT_DASHBOARD_CONFIG`, `DEFAULT_PAGES_CONFIG`, `CONFIG_PAGES_ID`, `CONFIG_PAGE_ID`, `TITLE_SLOT_IDS`, `BG_IMAGE_SLOT_ID`, `NON_TRACK_SLOT_IDS`, `ROOT_OWNING_TEMPLATES`, `BASE_CONTAINER_STYLE`, `CONTAINER_BODY_ATTRIBUTE`, `CONTAINERS_GROUP_DEFAULTS`

Типы и branded keyspaces (см. [[types|Типы]]):
`DashboardChild`, `StrictDashboardChild`, `StrictConfigContainerChild`, `DashboardHeaderConfig`, `ContainerComponentRegistry`, `ElementComponentRegistry`, `Brand`, `ContainerId`, `ChartId`, `ModalId`, `TabId`, `FilterName`, `LayerName`, `AttributeName`, `DataSourceName`, `ResourceId`, `ConfigNotifications` (фильтр уведомлений по автору). Конструкторы: `asContainerId`, `asChartId`, `asModalId`, `asTabId`, `asFilterName`, `asLayerName`, `asAttributeName`, `asDataSourceName`, `asResourceId`.

Публичная поверхность сетки (`grid/index.ts`, см. [[types#Публичная поверхность сетки|Типы]]):
типы `GridAxis`, `GridInsertSide`, `GridSplitDirection`, `GridEditAction`, `GridMenuState`, `GridMenuPosition`, `GridEditSessionValue`, `GridCellContext`, `GridIdFactory`; константы `MIN_TRACK_PX`, `MAX_TRACKS`, `DEFAULT_GRID_GAP`, `GRID_CELL_ATTR`, `GRID_ROW_ID_PREFIX`, `GRID_CELL_ID_PREFIX`, ...; утилиты `getLayoutChildren`, `getTrackSizes`, `buildGridTemplate`, `isGridNode`, `findCellContext`, `createGridCell`, `createGridRow`, `collectConfigIds`, `createGridIdFactory`.

Утилиты:
`formatDataSourceCondition`, `applyTreeFilterToCondition`, `applyQueryFilters`, `fetchQueryDescription`, `getContainerComponent`, `isRootOwningContainer`, `getRenderElement`, `getFilterComponent`, `getDashboardHeader`, `getFeatureCardHeader`, `getDataSourceLayerInfo`, `mergeAttributeConfigurations`, `getWrapperSizeStyle`, `hasContainerBgImage`, `isTreeFilterValue`, `isFeaturesFilterValue`, `isFillSize`, `isFrSize`, `toCssSize`, `toRenderableValue`, `isVisibleContainer`, `checkEqualOrIncludes`, `createConfigPage`, `createConfigLayer`

Для графиков с осями пакет экспортирует [[utils#resolveChartAxes|resolveChartAxes]] и [[utils#isAxesChartType|isAxesChartType]], типы `ResolvedAxis` и `ResolvedChartAxes`. Настройки осей описаны в [[types#ConfigChartAxisOptions|ConfigChartAxisOptions]], `ConfigSingleAxisOptions` и `ConfigAxisTitle`.

Импорты клиентской части сверх перечисленных:
`DashboardWrapper`, `DashboardPlaceholderWrap`, `DashboardPlaceholder`, `DashboardsProps`, `DashboardLayerPayload`, `SelectedFilters`, `DataSourcePromise`, `FetchedDataSource`, `ConfigFilter`, `ActionScopes`, `ConfigActionScope`, `ResolvedAction`, `GetLayerExtentQuery`, `getPagesFromConfig`, `getPagesFromProjectInfo`, `getLayerInfo`, `getDataSourceAutoSyncLayers`, `getMapViewDataSources`, `getModalsDataSources`, `selectUpdatingDataSources`, `collectActionSteps`, `getEventInvocations`, `validateDashboardActions`, `validateDashboardConditionalFormatting`

## @evergis/api

`Api`, `ArchiveTimelineItemDc`, `AttributeConfigurationDc`, `AttributeConfigurationType`, `AttributeIconDc`, `AttributeIconType`, `AttributeType`, `AttributesConfigurationDc`, `CatalogResourceDc`, `EqlRequestDc`, `ExtendedProjectInfoDc`, `FeatureDc`, `OgcGeometryType`, `PagedFeaturesListDc`, `PositionDc`, `ProxyServiceInfoDc`, `QueryLayerServiceConfigurationDc`, `QueryLayerServiceInfoDc`, `RemoteTaskStatus`, `STORAGE_TOKEN_KEY`, `StringAttributeConfigurationDc`, `StringSubType`, `TaskPrototypeDto`

## @evergis/uilib-gl

Контролы и ввод: `AutoComplete`, `Checkbox`, `ColorPicker`, `DatePicker`, `Dropdown`, `DropdownField`, `Input`, `NumberInput`, `NumberSlider`, `NumberRangeSlider`, `Radio`, `RadioGroup`, `RangeNumberInput`, `Slider`, `SliderHandleShape`, `SliderTrackView`, `Switch`, `Textarea`, `TreeDropdown`, `TreeId`, `TreeItemProps`, `MultiSelectContainer`, `ComplexOptionText`, `PartialLoadData`, `useAsyncAutocomplete`.

Кнопки и действия: `ActionsGroup`, `ControlsGroup`, `resolveControlsGroupOptions`, `FlatButton`, `IconButton`, `IIconButtonProps`, `IconButtonVariant`, `IconButtonSize`, `IconButtonShape`, `IconButtonButton`, `IconButtonInnerChild`, `IconToggle`, `IconToggleButton`, `RaisedButton`, `Menu`, `Popover`, `Popup`.

Раскладка и типографика: `Blank`, `Chip`, `Description`, `Divider`, `DropdownOptionIcon`, `Flex`, `FlexSpan`, `H2`, `Icon`, `IconTypesKeys`, `LegendToggler`, `Placeholder`, `Tooltip`, `Dialog`, `DialogActions`, `DialogContent`, `DialogTitle`.

Загрузка и файлы: `CircularProgress`, `LinearProgress`, `Preview`, `IPreviewImage`, `Uploader`, `UploaderItemArea`, `UploaderItemProps`, `UploaderTitleWrapper`.

Тема и утилиты: `ITheme`, `ThemeProvider`, `defaultTheme`, `darkTheme`, `shadows`, `transition`, `getLocale`, `dateFormat`, `iconTypes`, `IOption`, `IJSXOption`, `INotificationItem`, `DraggableTreeContainer`, `useDragAndDropEffect`.

## @evergis/charts

`BarChart`, `BarChartProps`, `BarChartColors`, `BarChartData`, `BarChartMarker`, `BarChartMarshalledGroup`, `BarChartMergedData`, `HorizontalBarChart`, `HorizontalBarChartProps`, `LineChart`, `LineChartData`, `LineChartProps`, `PieChart`, `PieChartData`, `BubbleChart`, `BubbleChartProps`, `RadarChart`, `RadarChartProps`, `bubbleChartClassNames`, `radarChartclassNames`, `barChartClassNames`, `horizontalBarChartClassNames`, `lineChartClassNames`

## @evergis/color

`Color` — разбор строки цвета (`hex`, `rgb`, `rgba`) и проверка её валидности. Нужен колонке цвета таблицы [[containers|StructuredDataContainer]] (`colorPicker` у атрибута): значение остаётся обычной строкой, и что она значит цвет, говорит только схема. Оттуда же собран `colorToHex` (`utils/color`), которым выбранный палитрой цвет уходит в черновик — `#rrggbb`, а при неполной непрозрачности `#rrggbbaa`.

## Redux

Слайс `dashboard`:
- `getProjectDataSources`, `setProjectDataSources`, `mergeProjectDataSources`
- `getProjectDataSourcesAreLoading`, `setProjectDataSourcesAreLoading`
- `getProjectDataSourceFilters`, `setProjectDataSourceFilters`, `getFiltersUpdating`
- `getProjectPageIndex`, `setProjectPageIndex`, `nextProjectPageIndex`, `prevProjectPageIndex`
- `getProjectSelectedTabId`, `setProjectSelectedTabId`
- `getProjectOpenedModalIds`, `toggleProjectModal`
- `getDashboardLayers`, `setDashboardLayer`
- `getReferenceLayerInfos`, `mergeReferenceLayerInfos`

Слайс `feature`:
- `getFeatureDataSources`, `setFeatureDataSources`, `getFeatureOpenedModalIds`

Слайс `project`:
- `getProjectGeometryFilter`, `getProjectInfo`

## Прочие зависимости

| Пакет | Использование |
|---|---|
| `lodash` | `isEmpty`, `isEqual`, `isNil`, `reduce` |
| `i18next` | `i18n["t"]` — переводы, namespace `dashboard` |
| `styled-components` | Стилизация всех компонентов (`useTheme`, `ThemeProvider`) |
| `react-dom` | `createPortal` выводит подсказки `radar`, `bubble` и `calendar` в `document.body` |
| `react-markdown` | `ElementMarkdown` — рендеринг Markdown |
| `rehype-raw`, `rehype-sanitize`, `remark-gfm` | Плагины для `react-markdown` |
| `find-and` | Не нужен ни библиотеке, ни клиентскому Dashboard: узлы ищет [[utils#findDashboardNode\|findDashboardNode]], подменяет `replaceDashboardNode`. `replaceObject` фигурирует только в примере хоста для `onContainerChange` ([[setup#Сохранение изменений раскладки\|Подключение]]) |
| `react-redux`, `react-i18next` | Только client-new: селекторы и `dispatch` в хуках Dashboard, `useTranslation` в `DashboardSoon` |
| `@evergis/common` | Утилиты: `isObject`, `isNumeric`, `formatAttributeValue`, `formatDate`, `getDate`, `transparentizeColor`, `adjustColor`, `stretchPalette`, `roundTotalSum`, `geometryToEwkt`, `isLayerService`. Типы: `FeatureAttributeValue`, `ThemeName`, `ProjectInfo`, `DateFormat`, `RawDateType`, `EditGeometryType`, `AttributeFormatConfiguration`, `ClientStyle`, `SelectedFeature` и др. |
| `jspdf`, `html2canvas` | `useExportPdf` — экспорт в PDF |
| `@turf/turf` | `bbox` в `hasFeatureExtent` — есть ли у объекта геометрия с координатами (действие [[actions#Девять действий\|`zoomTo`]]) |
| `d3` | `FEATURE_CARD_DEFAULT_COLORS` (`d3.schemeAccent`) для цветовой палитры карточки |
| `maplibre-gl` | Типы `CircleLayerSpecification`, `FillLayerSpecification`, `LineLayerSpecification` для `CustomFeatureSelect` |
| `@xterm/xterm`, `@xterm/addon-fit` | `LogTerminal` — вывод лога Python-задачи в `TaskContainer` |
| `geojson` | Типы `Geometry`, `FeatureCollection` — `SaveHookInput.changedGeometry` и значение фильтра `valueType: "features"` |
| `date-fns` | Проверка ISO-дат в [[utils#getCalendarItems\|getCalendarItems]], форматирование дат для таймлайна `ElementCamera` и имени PDF-файла в `useExportPdf` |
| `uuid` | Клиентские id строк таблицы `StructuredDataContainer` и id уведомления об ошибке скачивания вложения ([[hooks\|`useAttachmentDownload`]]) |

Браузерные API: `ResizeObserver` — [[hooks\|`useResizeBox`]] (измерение ячейки для `fill`-режима графика).

## Связанные разделы

[[setup|Подключение]] | [[architecture|Архитектура]] | [[types|Типы]]

## Actions

Actions используют существующие React, API, SignalR и уведомления; отдельный серверный модуль Actions и библиотека исполнения JavaScript не нужны. `runTask` поддерживает ресурсы с `taskResourceSubType: "PythonTask"` независимо от `taskType`, а также прежние `taskType: "pythonService"` или `"PythonTask"`. Необязательные строки `fileName` и `methodName` задаются в `ConfigTask` и переопределяются `runTask.options`. Чтение схемы сохраняется; ответ 400 `Python importMethod is required` допускает запуск только при наличии обоих полей из действия/запроса или задачи страницы. Тогда доступны только явно переданные аргументы задачи и запуска; схема и `userConfiguration` не используются. Подробности — [[actions#Девять действий|runTask]].

Условия callback вычисляются локально; EQL источников продолжает исполняться сервером. Новая вкладка подчиняется правилам пользовательского жеста браузера; при блокировке отображается ссылка. [[actions|Ограничения и проверка]].

Публичные entry points:

| Импорт | Назначение |
|---|---|
| `@evergis/react` | Штатные провайдеры, хуки и типы Actions/задач/модалок, проверка Actions (`validateDashboardActions`), проверка условий (`validateDashboardConditionalFormatting`) и типы `ConfigConditions`, `ConfigConditionalOverride`, `ConditionalFormattingValidationIssue` для JSON-конфигов; см. [[conditional-formatting\|Условное форматирование]] |
| `@evergis/common` | `SchemaResolver`, `buildDefaultForSchema`, `getPrimaryType`, `mergeHiddenFieldDefaults`, `orderPropertyKeys` и типы схемы; общий код формы и исполнения задачи |

Нужны `GlobalProvider` с `api` для задач и Dashboard/FeatureCard-провайдер для областей Actions и модалок. Уведомления подключаются через `GlobalProvider.notification`, политика autoSync модального окна — через `isModalNotificationAllowed` хоста. Подключение client-new описано только в [[setup|Подключении]].
