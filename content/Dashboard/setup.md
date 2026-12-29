# Подключение

## DashboardProvider (client-new)

Файл: `src/providers/DashboardProvider/index.tsx`

Клиентская обёртка над `DashboardProvider` из `@evergis/react` (импортируется под алиасом `BaseDashboardProvider`). Агрегирует Redux-состояние и результаты хуков, передаёт всё в базовый провайдер. Собственные пропсы — `config?: ConfigContainer` и `onContainerChange?`. Оба нужны превью редактора контейнеров: оно подставляет свой конфиг вместо страничного и само решает, куда сохранить правку контейнера. Без `config` правка уходит в проект (см. [[setup#Сохранение в client-new|Сохранение в client-new]]).

### Внутренние хуки

| Хук | Откуда | Что возвращает |
|---|---|---|
| `useProject()` | `src/hooks` | `projectInfo`, `updateProject` |
| `useDialog()` | `src/hooks` | `openDialog` — открытие диалога каталога ресурсов |
| `useEwktGeometry()` | `src/hooks` | EWKT геометрического фильтра для ключа контекста загрузки |
| `useDataSourceLoading(type, contextKey, inputsKey)` | `components/Dashboard/hooks` | `isDataLoading` — состояние текущих запросов своего виджета; ключи учитывают проект, страницу, геометрию и фильтры. Состояние хранит трекер `DATA_SOURCE_LOADING_TRACKERS[type]` (`utils/dataSourceLoadingTrackers`, по одному на Dashboard и FeatureCard; класс — `utils/dataSourceLoadingTracker`), хук читает его через `useSyncExternalStore`. Загрузчик регистрирует в трекере каждый запрос (`begin` → `finish`) через парный `useDataSourceLoadingTracker`; смена `contextKey` сбрасывает учёт прежних запросов, а их поздние `finish` игнорируются. Флаг истинен, пока есть запросы в полёте или ключи хука ещё не совпали с ключами загрузчика |
| `useExpandableContainers()` | `@evergis/react` | `expandedContainers`, `expandContainer` |
| `useSelectedTab()` | `components/Dashboard/hooks/useSelectTab` | `selectedTabId`, `setSelectedTabId` — выбор вкладки дашборда (слайс `dashboard`); смена страницы сбрасывает его в `null`, и новая страница начинает с первой вкладки |
| `useProjectModals()` | `components/Dashboard/hooks/useProjectModals` | `[openedModalIds, onModalToggle]` — открытые модалки в слайсе `dashboard` (`toggleProjectModal`); `onModalToggle` уходит в базовый провайдер |
| `useProjectDataSourceFilters()` | `components/Dashboard/hooks` | `[filters, changeFilters, getActionFilters]`: getter читает Redux синхронно, а `changeFilters` объединяет изменения с актуальным стором |
| `useDashboardsOpen()` | `components/Dashboard/hooks` | `actionsActive` — разрешены ли действия открытого дашборда |
| `useModalNotifications(config, pageIndex)` | `components/Dashboard/hooks` | `isModalNotificationAllowed(senderName, source, layerName)` — политика autoSync для источников модального окна; использует конфиг именно этого виджета |
| `useDashboardPages()` | `components/Dashboard/hooks` | `nextPage`, `prevPage`, `changePage` |
| `useDashboardLayers()` | `components/Dashboard/hooks` | `dashboardLayers`, `setDashboardLayer` |
| `useValidateDashboardConfig()` | `components/Dashboard/hooks` | side-effect: прогоняет активный конфиг через клиентский рантайм-валидатор `validateDashboardConfig` (`components/Dashboard/utils/validateDashboardConfig.ts`) — ловит пропуски `id`, неверные slot-id, фильтры без `filterName`, висячие ссылки, слот `bgImage` у `Divider`, `options.outflow` без этого слота (`orphan-option`), инварианты `ControlsGroup`/`Tabs` (`invalid-group-child`, `removed-option`, `duplicate-tab-id` — см. [[concepts#ID контейнеров и элементов\|Основные понятия]]) и ошибки [[actions\|Actions]] (`invalid-action`) и [[conditional-formatting\|условного форматирования]] (`invalid-conditional-formatting`). Источник берётся из стора (`content.dashboardConfiguration`), а не из пропа `config` провайдера; в production — no-op (см. [[authoring\|Правила генерации]]) |
| `useLayersListVisibility()` | `components/MainPanel/hooks` | `isVisible`, `toggleVisibility` |
| `useDashboardContainerChange()` | `components/Dashboard/hooks` | `onContainerChange` для страницы без своего `config`: подменяет узел в `dashboardConfiguration` и вызывает `updateProject` |

Колбэк `selectAttachmentsFromCatalog` открывает диалог `DIALOGS.RESOURCE_CATALOG` (`ResourceCatalogOptions`) и передаёт выбранные `CatalogResourceDc[]` через `onApply`.

### Redux-селекторы

| Селектор | Слайс |
|---|---|
| `getProjectPageIndex` | `dashboard` |
| `getProjectDataSources` | `dashboard` |
| `getProjectDataSourcesAreLoading` | `dashboard` |
| `getProjectGeometryFilter` | `project` |
| `getReferenceLayerInfos` | `dashboard` |

### Кастомные компоненты

Передаются в `BaseDashboardProvider` через `components`:
- `LayerItem` — элемент списка слоёв
- `ProjectPagesMenu` — меню переключения страниц
- `ProjectPanelMenu` — меню панели проекта

```tsx
<BaseDashboardProvider
  config={config}
  pageIndex={pageIndex}
  projectInfo={projectInfo}
  dataSources={dataSources}
  filters={filters}
  selectAttachmentsFromCatalog={selectAttachmentsFromCatalog}
  components={{ LayerItem, ProjectPagesMenu, ProjectPanelMenu }}
  ...
>
  {children}
</BaseDashboardProvider>
```

---

## BaseDashboardProvider (@evergis/react)

Файл: `contexts/DashboardContext/index.tsx`

`memo`-компонент создаёт `DashboardContext` из переданных props и подключает `WidgetModalsProvider`, `WidgetActionsProvider` и `WidgetModalHost`. В `ConfigContainer.children` используется базовый `ConfigContainerChild[]`; для авторинга с проверкой вариантов компонентов доступны `DashboardChild` и строгие типы (см. [[types#Дискриминированный union DashboardChild|типы]]).

### Props (`DashboardContextProps`)

| Prop | Тип | Описание |
|---|---|---|
| `config` | `ConfigContainer` | Конфигурация дашборда |
| `containerIds` | `string[]` | Список ID контейнеров |
| `projectInfo` | `ExtendedProjectInfoDc` | Информация о проекте |
| `updateProject` | `(info) => void` | Обновить проект |
| `pageIndex` | `number` | Текущий индекс страницы |
| `layerInfos` | `QueryLayerServiceInfoDc[]` | Информация о слоях |
| `dataSources` | `WidgetDataSource[]` | Загруженные источники данных |
| `geometryFilter` | `boolean` | Геометрический фильтр активен |
| `loading` | `boolean` | Идёт загрузка данных |
| `isDataLoading` | `boolean` | Флаг текущих запросов для [[conditional-formatting#Загрузка и область вычисления\|условного форматирования]]; не меняет поведение спиннеров. В client-new ожидание debounce страничного источника Dashboard не отслеживается как запрос |
| `editMode` | `boolean` | Режим редактирования **атрибутов объекта** (в контейнерах — `isEditing`). К раскладке отношения не имеет |
| `onContainerChange` | `(config: ConfigContainerChild) => void` | Контейнер изменил свой конфиг — см. раздел ниже |
| `onModalToggle` | `(modalId: string, isOpen: boolean, metadata?: { managed: boolean }) => void` | Событие открытия/закрытия. Общий modal host при открытии передаёт `{ managed: true }`; его источники загружает библиотека |
| `onModalContextChange` | `(modalId: string, snapshot: WidgetModalSnapshot \| null) => void` | Снимок открытия: `modalId`, `revision`, `context`; при закрытии — `null`. Тип описан в [[types#Типы Actions\|Типах]] |
| `isModalNotificationAllowed` | `(senderName: string \| undefined, source: ConfigDataSource, layerName: string) => boolean` | Допуск WebSocket-обновления модального источника; без обработчика допускаются все события наблюдаемых слоёв |
| `filters` | `SelectedFilters` | Активные фильтры |
| `getActionFilters` | `() => SelectedFilters` | Синхронный getter текущих фильтров для последовательных [[actions\|Actions]] |
| `getLayerExtentQuery` | `(layerName: string) => LayerExtentQuery` | Условия и параметры слоя для действия [[actions#Девять действий\|`zoomTo`]]; вызывается в момент шага и читается исполнителями и дашборда, и карточки. Без него экстент считается по всему слою. В client-new отдаёт `useLayerExtentQuery` через компонент `LayerExtentQueryBridge`: расчёту нужен контекст дашборда, а проп передаётся выше него |
| `actionContextKey` | `string` | При смене значения прекращаются цепочки и закрываются окна прежнего контекста |
| `actionsActive` | `boolean` | Разрешает запуск Actions; по умолчанию `true`. Изменение прекращает текущие цепочки и закрывает окна |
| `actionNavigation` | `ActionNavigationFactory` | Адаптер переходов; по умолчанию браузерная навигация. Контракт — [[types#Типы Actions\|Типы]] |
| `dashboardLayers` | `DashboardState["layers"]` | Состояние слоёв |
| `setDashboardLayer` | `(payload) => void` | Установить параметры слоя |
| `selectedTabId` | `string` | ID выбранной вкладки |
| `setSelectedTabId` | `(tab) => void` | Выбрать вкладку |
| `changeFilters` | `(filters, reset?) => void` | Изменить фильтры |
| `expandedContainers` | `Record<string, boolean>` | Раскрытые контейнеры |
| `expandContainer` | `(id, expanded?) => void` | Раскрыть/свернуть контейнер |
| `nextPage` | `(total) => void` | Перейти на следующую страницу |
| `prevPage` | `(total) => void` | Перейти на предыдущую страницу |
| `changePage` | `(index) => void` | Перейти на конкретную страницу |
| `visibleLayers` | `boolean` | Список слоёв видим |
| `toggleLayersVisibility` | `VoidFunction` | Переключить видимость слоёв |
| `selectAttachmentsFromCatalog` | `(onApply: (resources: CatalogResourceDc[]) => void) => void` | Выбор вложений из каталога ресурсов |
| `components` | `{ LayerItem?, ProjectPanelMenu?, ProjectPagesMenu? }` | Кастомные компоненты |

### Сохранение изменений раскладки

`onContainerChange` — единственная точка, через которую контейнер сообщает наружу новую версию собственного конфига. Сейчас его вызывает только [[containers#Редактирование раскладки (editMode)|сетка в режиме редактирования]]: после перетаскивания границы или операции над ячейками.

Внутрь дашборда колбэк уходит по цепочке «контекст → `useWidgetContext` → `PagesContainer` (у модального окна — `useModalContent`) → `getRenderElement({ onChange })` → проп `onChange` контейнера», поэтому сетка в теле модалки сохраняет правки так же, как на странице. Тот же проп есть у `FeatureCardProvider`.

Приходит **весь узел целиком** и уже с новым содержимым; его `id` лежит внутри, поэтому применяется точечной заменой. Узел исходный — взят из конфига виджета, а не из подготовленного к показу: `conditions` и строки с подстановками в нём целы, и сохранять его можно как есть.

```tsx
import { replaceObject } from "find-and";

<DashboardProvider
  config={config}
  onContainerChange={next => {
    const newProjectInfo = JSON.parse(JSON.stringify(projectInfo));

    newProjectInfo.content.dashboardConfiguration = replaceObject(
      newProjectInfo.content.dashboardConfiguration,
      { id: next.id },
      next,
    );

    updateProject(newProjectInfo);
  }}
  ...
/>
```

> [!info] Редактирование работает и без обработчика
> Сетка держит собственный черновик раскладки, поэтому без `onContainerChange` правки видны, но не сохраняются. Если хост кладёт результат обратно в конфиг, зацикливания не будет: контейнер узнаёт по ссылке конфиг, который сам же и отдал.

### Сохранение в client-new

| Где правят | Обработчик | Куда сохраняется |
|---|---|---|
| Страница и модальные окна дашборда | `useDashboardContainerChange` (`components/Dashboard/hooks`) | `content.dashboardConfiguration` проекта через `updateProject`. Без права на проект `updateProject` меняет только Redux — правка видна до перезагрузки |
| Превью редактора контейнеров | `onContainerChange` из `useDashboardConfigEdit` | Черновик `configEdit`, если узел в нём есть; сохраняется кнопкой редактора вместе с остальными правками. Узел вне `configEdit` (например, сетка в модальном окне страницы) не сохраняется |
| Карточка объекта | `useFeatureCardContainerChange` (`components/FeatureCard/hooks`) | `editConfiguration` слоя, пока правят атрибуты объекта, иначе `cardConfiguration` — тот же выбор, что у библиотеки. Слой обновляется сразу через `updateProjectLayer`; на сервер (`api.layers.updateQueryLayer`) правка уходит только у администратора или с правом configure на слой, ошибка возвращает слою прежнее состояние |

Узел подменяется утилитой `replaceDashboardNode` (`components/Dashboard/utils`): она обходит те же ветви, что `findDashboardNode` библиотеки (`children`, `modals`, `header`), и оставляет незатронутые ветки прежними ссылками. `replaceObject` из `find-and` здесь не подходит — он клонирует весь конфиг, и после каждой правки перерисовывался бы весь дашборд.

---

## FeatureCardProvider (@evergis/react)

Файл: `contexts/FeatureCardContext/index.tsx`

Провайдер контекста карточки объекта. Принимает данные выбранного feature и информацию слоя; подключает собственные области Actions и модальных окон для `WidgetType.FeatureCard`.

### Ключевые props (`FeatureCardContextSettings`)

| Prop | Тип | Описание |
|---|---|---|
| `config` | `ConfigContainer` | Конфиг карточки |
| `attributes` | `ClientFeatureAttribute[]` | Атрибуты объекта |
| `layerInfo` | `QueryLayerServiceInfoDc` | Информация о слое |
| `feature` | `SelectedFeature` | Выбранный объект |
| `pageIndex` | `number` | Текущая страница |
| `isRaster` | `boolean` | Карточка растрового объекта |
| `editMode` | `boolean` | Режим редактирования атрибутов объекта |
| `onContainerChange` | `(config: ConfigContainerChild) => void` | Контейнер изменил свой конфиг — см. [[setup#Сохранение изменений раскладки\|раздел выше]] |
| `onModalToggle` | `(modalId: string, isOpen: boolean, metadata?: { managed: boolean }) => void` | События модалки карточки. В client-new `useFeatureModals()` исключает управляемые библиотекой окна из клиентского загрузчика |
| `onModalContextChange` | `(modalId: string, snapshot: WidgetModalSnapshot \| null) => void` | Снимок контекста открытия; при закрытии — `null` |
| `isModalNotificationAllowed` | `(senderName: string \| undefined, source: ConfigDataSource, layerName: string) => boolean` | Политика autoSync по конфигу карточки и её текущей странице |
| `isFeatureEditable` | `boolean` | Можно ли редактировать объект |
| `hasCopyRights` | `boolean` | Есть ли права на копирование |
| `editOnly` | `boolean` | Режим «только редактирование» |
| `selectedTabId` | `string` | ID выбранной вкладки карточки. В client-new — свой ключ `feature.selectedTabId` (`useFeatureSelectedTab()`), независимый от вкладок дашборда; смена страницы карточки сбрасывает его |
| `setSelectedTabId` | `(id) => void` | Выбрать вкладку |
| `dataSources` | `WidgetDataSource[]` | Источники данных карточки |
| `loading` | `boolean` | Идёт загрузка данных |
| `isDataLoading` | `boolean` | Флаг текущих запросов для [[conditional-formatting#Загрузка и область вычисления\|условного форматирования]]; не меняет поведение спиннеров |
| `filters` | `SelectedFilters` | Активные фильтры |
| `getActionFilters` | `() => SelectedFilters` | Синхронный getter фильтров карточки |
| `actionContextKey` | `string` | Идентификатор слоя/объекта/страницы; отменяет продолжения прежнего контекста |
| `actionsActive` | `boolean` | Разрешены ли действия карточки; по умолчанию `true` |
| `actionNavigation` | `ActionNavigationFactory` | Адаптер переходов для Actions карточки |
| `controls` | `Record<string, EditAttributeValue>` | Значения edit-контролов |
| `changeControls` | `(controls) => void` | Обновить контролы |
| `changeFilters` | `(filters) => void` | Изменить фильтры |
| `closeFeatureCard` | `VoidFunction` | Закрыть карточку |
| `expandedContainers` | `Record<string, boolean>` | Раскрытые контейнеры |
| `expandContainer` | `(id, expanded?) => void` | Раскрыть/свернуть контейнер |
| `nextPage`, `prevPage`, `changePage` | функции | Навигация по страницам |

---

## GlobalProvider (@evergis/react)

Файл: `contexts/GlobalContext/index.tsx`

Глобальный контекст с данными, необходимыми всем компонентам: i18n, API, геометрия, текущий проект, тема. Внутри автоматически устанавливает `TaskExecutionProvider`: задачи Dashboard и FeatureCard получают независимые handles, общий журнал и уведомления. Смена страницы прекращает callback, но сервис продолжает наблюдать серверную задачу (см. [[actions|Actions]]).

### Props (`GlobalContextProps`)

| Prop | Тип | Описание |
|---|---|---|
| `t` | `i18n["t"]` | Функция перевода |
| `language` | `string` | Язык интерфейса |
| `ewktGeometry` | `string` | EWKT-геометрия геофильтра — область, нарисованная пользователем (`SRID=3857`) |
| `ewktExtent` | `string` | EWKT-экстент видимой области карты (`SRID=3857`) — плейсхолдер `%extent` |
| `zoomLevel` | `number` | Целый уровень зума карты — плейсхолдер `%zoom` |
| `projectName` | `string` | Системное имя открытого проекта — плейсхолдеры `%project` и `%project.name` |
| `projectAlias` | `string` | Алиас открытого проекта — плейсхолдер `%project.alias`, при пустом значении используется `projectName` |
| `userName` | `string` | Логин вошедшего пользователя — плейсхолдер `%user`. Анонимному посетителю (публичный аккаунт) не передаётся |
| `isPublic` | `boolean` | Необязательный признак публичного режима. При `true` шапка учитывает `publicCapabilities.pagination` |
| `themeName` | `ThemeName` | Тема (`Dark` / `Light`) |
| `api` | `Api` | Экземпляр API-клиента (`@evergis/api`) |
| `onCreateFeature` | `FeatureCreationHandler` | Необязательный обработчик запуска создания: `(options: FeatureCreationOptions) => void \| FeatureCreationSession \| Promise<void \| FeatureCreationSession>`. Подключает рисование и карточку приложения; сессия сообщает исход создания (см. [[#Подключение создания объектов]]) |
| `notification` | `{ add, update, close }` | API уведомлений (`INotificationItem`): прогресс и ошибки задач, остановка цепочек [[actions\|Actions]], заблокированные переходы, серверные [[hooks\|хуки]] `beforeSave`/`afterSave` |

```tsx
<GlobalProvider api={api} t={t} ewktGeometry={geometry} ewktExtent={extent} zoomLevel={zoom} themeName="Light">
  <DashboardProvider config={config} ...>
    ...
  </DashboardProvider>
</GlobalProvider>
```

### Подключение создания объектов

[[containers#AddFeatureContainer|AddFeatureContainer]], публичный [[hooks#useFeatureCreator|useFeatureCreator]] и действие [[actions#addFeature|`addFeature`]] передают запрос в `onCreateFeature`. Его параметры — [[types#Типы создания объектов|FeatureCreationOptions]]: обязательное имя слоя, необязательные тип геометрии и `defaultAttributes`.

```tsx
<GlobalProvider api={api} t={t} onCreateFeature={handleCreateFeature}>
  <DashboardProvider config={config} ...>
    ...
  </DashboardProvider>
</GlobalProvider>
```

`handleCreateFeature` — обработчик хоста. Он разрешает слой и тип геометрии, проверяет права до сброса текущего интерфейса, создаёт отдельный черновик, запускает рисование и открывает карточку. Слой без геометрии сразу открывает карточку. Значения `defaultAttributes` — редактируемые константы, которые перекрывают дефолты, в том числе `0`, `false`, пустую строку и `null`; при отмене пресеты очищаются.

Обработчик завершает запрос после запуска редактора. Запись в API происходит только по «Сохранить» через [[hooks#createLayerFeature|createLayerFeature]] с итоговыми атрибутами пользователя. Порядок `beforeSave`/`afterSave`, обновление карты и выделения остаются у хоста. Ошибка сохранения оставляет черновик для исправления или повторной попытки.

Чтобы цепочка [[actions#addFeature|`addFeature`]] шла дальше только после записи, обработчик возвращает [[types#Типы создания объектов|`FeatureCreationSession`]] и завершает её `completion` один раз: `saved` — объект записан (до `afterSave`, не дожидаясь его), `cancelled` — пользователь отменил или закрыл карточку, сбросил редактор, начал другое создание, сменил проект, а также когда запуск вытеснен ещё до включения рисования. Ошибка записи сессию не завершает. Хост, который возвращает `void`, остаётся совместимым: шаг `addFeature` считает создание завершённым сразу после старта.

В client-new сессией управляет `useFeatureCreationSession` (`src/hooks/map`): запуск ставит метку `creationId` в `geometryEditor`, уход редактора с этой метки без записи — отмена. Об успешной записи `useFeaturePersistence` карточки сообщает через `useFeatureCreationReport` — контекст `FeatureCreationReportContext` в `GlobalProvider`. Создание из списка слоёв тоже идёт через хост, поэтому вытесняет сессию действия.

Без `onCreateFeature` хук возвращает `isAvailable: false`, а нативные кнопки AddFeature недоступны. Уже настроенные Actions дочерних кнопок сохраняют собственное поведение и приоритет.

### Операции с объектом карточки

`FeatureCardEditProvider` (контекст `FeatureCardEditContext`, хук `useFeatureCardEdit`, пропсы — `FeatureCardEditActions` + `children`) отдаёт контейнерам карточки операции хоста с текущим объектом. Через них контейнер заменяет стандартный тулбар карточки — например, [[containers#VoteContainer|голосование]] со скрытыми `toolbar`/`editToolbar` в [[concepts#Карточка объекта|capabilities]].

| Поле | Тип | Описание |
|---|---|---|
| `editFeature` | `VoidFunction` | Перевести карточку в правку объекта |
| `saveFeature` | `(attributes?) => Promise<boolean>` | Сохранить объект, как «Сохранить» тулбара; `attributes` пишутся поверх полей правки. `true` — объект записан, `false` — нет (отказ `beforeSave`, ошибка; о ней хост сообщил сам) |
| `deleteFeature` | `() => Promise<boolean>` | Удалить объект из слоя и закрыть карточку |
| `saveDisabled` | `boolean` | Сохранить пока нельзя — например, геометрия ещё не нарисована |

Провайдер отдельный от `FeatureCardProvider`: операции живут в компоненте карточки, ниже него, — им самим нужен контекст карточки. Без провайдера все операции не заданы, и контейнеры работают без хоста.

В client-new провайдер оборачивает тело карточки (`components/FeatureCard/index.tsx`); операции собирает `useFeatureCardEditActions` из `useEditFeature` (`onEdit`, `onSave`) и `useDeleteFeature`. Тот же хук отдаёт тулбару `saveDisabled` и обработчик «Сохранить». `onSave` из `useFeaturePersistence` принимает дополнительные атрибуты и возвращает признак записи.

### Кто заполняет свойства карты (client-new)

Файл: `src/providers/GlobalProvider/index.tsx` — обёртка отрендерена внутри `MapProvider`, поэтому обоим хукам доступен `useMapContext()`.

| Проп | Хук | Что делает |
|---|---|---|
| `ewktGeometry` | `useEwktGeometry()` (`src/hooks/map`) | EWKT нарисованного выделения с буфером |
| `ewktExtent`, `zoomLevel` | `useMapView()` (`src/hooks/map`) | Снимок вида карты по событию `idle`; `getMapView` (`src/evergis/map`) клампит bounds по границам меркатора и конвертирует через `geometryToEwkt` |
| `projectName`, `projectAlias` | селектор `getProjectInfo` (слайс `project`) | `name` и `alias` открытого проекта |
| `userName` | `useSignedInUserName()` (`src/hooks/user`) | Логин из слайса `user`. Если логин пуст или равен `public`, хук возвращает `undefined` |
| `isPublic` | `useIsPublic()` (`src/hooks/user`) | `true`, если `isAuth` ложен или `username === "public"` |
| `notification` | слайс `notifications` | `add` / `update` / `close` диспатчат `addNotification` / `updateNotification` / `closeNotification` |
| `onCreateFeature` | `useFeatureCreationHost()` (`src/hooks/map`) | Обработчик хоста создания объекта; вторым полем хук отдаёт `reportFeatureCreated` для `FeatureCreationReportContext` |

Подписка идёт на `idle`, а не на `moveend`: последний ловит и синтетические события от `stop()` во время программного `flyTo` и отдавал бы промежуточные координаты интерполяции.

Перезапрос источников при смене вида карты делает `useMapViewRefetch` (`components/Dashboard/hooks`), отбирая источники через [[utils|`getMapViewDataSources`]]; пер-источниковую задержку `debounce` применяет `useDataSourceDebounce` — общая обёртка над загрузчиком, через которую проходят все триггеры перезапроса.

Слои карты берут `ewktExtent` и `zoomLevel` из этого же контекста — `useTempLayerConditions` и `useGetTempLayerParams` (`src/hooks/project`) вызывают `useGlobalContext()`, поэтому подписка на `idle` в приложении ровно одна. `useGetTempLayerParams` отдаёт функцию «фильтры → параметры слоёв страницы»: ей пользуются и `useTempLayerParams` (параметры при текущих фильтрах), и `useLayerExtentQuery` (шаг действия `zoomTo` видит фильтры раньше перерисовки). Подстановки из карточки объекта резолвит `createCardResolver` (`src/hooks/project/utils`).

---

## Главный компонент Dashboard (client-new)

Файл: `src/components/Dashboard/index.tsx`

Условный рендеринг по результату хука `useDashboardStatus()`:

- `!isOpen` → `null` (дашборд закрыт)
- `isEmpty` → `<DashboardSoon />` (у текущей страницы нет конфигурации)
- Иначе → `<DashboardWrapper>` с `<FiltersUpdatingOverlay />` (если `filtersUpdating` из слайса `dashboard`) + `<DashboardBase />` из `@evergis/react`

`useDashboardStatus` не только считает флаги (`useDashboardsOpen` + `isEmpty(currentPage)`), но и запускает загрузку: внутри он вызывает `useReferenceLayerInfos()` (метаданные слоёв страницы и открытых модалок) и `useProjectDataSources()` (источники данных страницы, вместе с подписками `autoSyncLayer` / `autoSyncLayers` через `useDataSourceSubscriptions` — см. [[concepts#Real-time обновления|Real-time обновления]]).

Какие именно источники уйдут в запрос, решает утилита `getUnloadedDataSources` (`components/Dashboard/utils`): источник считается загруженным, только если в сторе под его именем лежит **массив** `features` и сигнатура запроса совпадает с текущей. Сигнатура собирается из `DATA_SOURCE_REQUEST_FIELDS` (`ds`, `query`, `parameters`, `condition`, `layerName`, `limit`, `url`, `resourceId`, `fileName`, `methodName`). После ошибки в сторе остаётся `null` — такой источник запрашивается снова. Отдельный вход `outdatedNames` добивает случай, когда сигнатура та же, а значения фильтров уже другие (их мог сменить редактор контейнера, грузивший только свои источники). Этот набор собирает утилита `getOutdatedDataSourceNames(dataSources, loadedFilters, filters, configFilters)` (`components/Dashboard/utils`): `useProjectDataSources` помнит, под какими значениями фильтров загружен каждый источник (`loadedFilters`), и в набор попадают только те, чей запрос ссылается на разошедшиеся фильтры — проверка [[utils#selectUpdatingDataSources|утилитой selectUpdatingDataSources]] с `prev: { filters }`. Источники, от расхождения не зависящие, не перезапрашиваются; ещё ни разу не загруженный источник подхватывает проверка незагруженных.

**Правка источников в конфиге текущей страницы** (например, в редакторе) перезапрашивает только источники с изменившимся запросом, без сброса стора — иначе обнулялись бы соседние графики. Старый и новый наборы сравниваются утилитой `getQueryRelevantDataSources` (`components/Dashboard/utils`), которая выбрасывает из каждого источника секцию `attributes`: оверлей атрибутов (`alias`, `type`, `stringFormat`, `description`) на серверный запрос не влияет и рендерится прямо из конфига (`getDataSourceLayerInfo`), поэтому правка формата или подписи атрибута в сеть не ходит. Смена страницы этот механизм не задействует — там своя загрузка.

---

## Проверка конфигурации в client-new

`validateDashboardConfig` также вызывает адаптер `validateConditionalFormatting`, который импортирует общий валидатор `validateDashboardConditionalFormatting` из `@evergis/react`. Его диагностика получает клиентский код `invalid-conditional-formatting`, `ownerId` преобразуется в `parentId`. Проверяются правила корня, children, header и modals; опции, метаданные источников и значения override не обходятся как конфиговые узлы. Подробнее — [[conditional-formatting#Проверка конфигурации|проверка условий]].


**useValidateDashboardConfig** вызывается клиентским DashboardProvider и в dev-сборке проверяет реальный `projectInfo.content.dashboardConfiguration` через `validateDashboardConfig`; подменный `config` превью не проверяет. В production хук ничего не делает. Проверка слотов использует `src/components/Dashboard/utils/constants.ts` (`CONTAINER_SLOT_MAP`), а не реестр компонентов библиотеки; проблемы выводятся в консоль, рендер не блокируется.

Сам обход дерева в `validateDashboardConfig` сообщает:

- `missing-id` (`error`) — узел или модалка без непустого `id`;
- `unexpected-slot` (`error`) — `id` ребёнка не входит в slot-id родителя по `CONTAINER_SLOT_MAP` (у `DataSource`/`DataSourceProgress` — в slot-id внутреннего шаблона), а также слот `bgImage` у `Divider`. Универсальные слоты заголовка и `bgImage` (`UNIVERSAL_SLOT_IDS`) в эту проверку не попадают, как и вложенные контейнеры с `templateName` на префикс правила `nestedTemplatePrefix` (у `Vote` — `Edit*`-поля формы с любым `id`);
- `missing-inner-template` (`error`) — `DataSource`/`DataSourceProgress` без `options.innerTemplateName`; дети такого хоста на слоты не проверяются;
- `missing-filter-name` (`error`) — фильтр в `Filters` без `options.filterName`;
- `orphan-option` (`warning`) — `options.outflow` без слота `bgImage`;
- `dangling-ref` (`warning`) — `chartId`/`modalId`/`tabId`/`downloadById` (`NODE_REF_FIELDS`) не находят узел с таким `id`, а `filterName` фильтра — объявленный фильтр.

Отдельные наборы правил лежат рядом с `validateDashboardConfig` в `src/components/Dashboard/utils/`:

| Файл | Что проверяет | Коды |
|---|---|---|
| `validateControlsGroup` | Ряд `ControlsGroup` и вкладки `Tabs`: типы детей, `filterName`, старые опции, дубли id вкладок | `invalid-group-child`, `missing-filter-name`, `removed-option`, `duplicate-tab-id` |
| `validateButtonColor` | Снятая опция кнопки `color` (теперь `bgColor`) — у `type: "button"`, в её `active` и ветках `conditions`, в наборах `button`/`activeButton` у `ControlsGroup`/`Tabs`, у вкладок без `type` и слота `button` у `Task`. Ошибка: кнопка с `color` молча рисуется цветом по умолчанию | `removed-option` |
| `validateStructuredData` | Инварианты `StructuredData`: представление, схема, фильтр-приёмник, запись в слой, источники списков | `missing-view`, `missing-schema`, `duplicate-attribute`, `missing-filter-name`, `invalid-filter-value-type`, `save-to-layer-without-layer`, `unknown-list-source`, `orphan-option` |
| `validateStructuredDataLists` | Колонки со списком значений и многострочным вводом | `invalid-control`, `orphan-option` |
| `validateStructuredDataSaveChain` | Цепочка `event: "save"`: источник-слой у `saveToLayer`, запись в свой фильтр | `save-to-layer-without-layer`, `save-chain-skips-filter` |
| `validateVote` | Свойство `attributeName` и четыре слоя `Vote`; слот `timer` — контейнер `Timer` | `missing-vote-binding`, `missing-vote-source`, `invalid-vote-timer` |
| `validateTimer` | `Timer`: задана `targetDate`; литеральная дата читается, пороги `warningBefore`/`dangerBefore` — `"ЧЧ:ММ:СС"` или число секунд. Значения с подстановкой (`%`, `{`, `$`, `#`) не проверяются — они известны только в рантайме | `missing-timer-target`, `invalid-timer-value` |
| `validateFilterScale` | Дети `Filters` с типом `rangeNumber`/`number`: значения `handleShape`/`trackView`/`view` из допустимых, `segmentStep` — положительное число (иначе предупреждение — рантайм молча берёт умолчание), `presets` — массив чисел (иначе ошибка). Опции без своего режима: `segmentStep` без `trackView: "segments"`; вид шкалы там, где шкалы нет (`rangeNumber` с `compact` без `sliderOnHover`, `number` вне `slider`/`inputSlider`); `sliderOnHover` у `rangeNumber` без `compact`, у `number` вне `inputSlider`; `presets` вне `number` с `inputSlider`; `compact` у `number` | `invalid-filter-option`, `orphan-option` |
| `validateModalDataSources` | Источник модалки с именем, которое уже есть у страницы или корня: его перекрывает чужой, ленивой загрузки нет | `modal-datasource-shadowed` |
| `validateModalHeader` | `options.header.bgPosition` без слота `bgImage` у модалки | `orphan-option` |
| `validateCapabilities` | Секции `capabilities` и `publicCapabilities` корня: опечатка в имени или строка `"false"` ничего не отключают (см. [[concepts#Отключение функций проекта — `capabilities`\|capabilities]]). Для дашборда валидатор принимает `groupMenu` в `capabilities` (имена `AddGroup`, `Rename`, `Ungroup`, `Remove` из `GroupMenu`) и секцию `publicCapabilities` (только допустимые публичные флаги и пункты меню). Набор ключей зависит от цели `validateDashboardConfig(config, target)`: `"dashboard"` (по умолчанию) или `"featureCard"` | `invalid-capabilities` |
| `validateNotifications` | Значение `notifications` у корня, слоёв и источников: нераспознанное работает как `"all"` | `invalid-notifications` |
| `validateActions` | Адаптер [[utils#validateDashboardActions\|validateDashboardActions]] | `invalid-action` |
| `validateConditionalFormatting` | Адаптер `validateDashboardConditionalFormatting`, описан выше | `invalid-conditional-formatting` |
| `collectActionScopes` | Собирает реестры определений actions корня, страниц и модалок для проверки цепочек | — |

Для `ExportPdf` в карте записи нет: валидатор не проверяет фиксированный слот `button`. Библиотека ищет узел с `id: "button"` и `type: "button"`; без него кнопки экспорта нет. При авторинге сверяйте кнопку с [[authoring|Правилами генерации]] и [[containers|Контейнерами]].

---

## Ленивые источники модалок (client-new)

Этот клиентский путь обслуживает окна, которые вызывают `onModalToggle` без metadata `managed`. Штатный [[elements#ElementModal|ElementModal]] использует библиотечный modal host: см. [[setup#Подключение Actions|Подключение Actions]].

Источники из `config.modals[].dataSources` грузятся не со страницей, а при открытии окна. `useProjectModals` / `useFeatureModals` записывают в слайсы (`dashboard.openedModalIds` / `feature.openedModalIds`) только `isOpen && !metadata?.managed`. Поэтому библиотечное окно не запускает дополнительный запрос без контекста нажатой записи. Для остальных окон загрузчики `useProjectDataSources` / `useFeatureDataSources` работают через общие хуки из `components/Dashboard/hooks`:

| Хук | Что делает |
|---|---|
| `useModalDataSources(type)` | Наборы источников: `activeDataSources` (страница + открытые модалки — то, что грузится), `allDataSources` (страница + все модалки, из [[hooks#useConfigDataSources\|useConfigDataSources]]), `openedModalDataSources`, `closedModalNames`, `configWithModals` (`currentPage` с `allDataSources` — конфиг для [[hooks#useDataSources\|useDataSources]]) |
| `useModalAwareFetch(type, fetchData)` | Обёртка загрузчика для событий перезапроса (фильтры, `%extent`/`%zoom`, autoSync): источники **закрытых** модалок не грузятся, а **вытесняются из стора** |
| `useOpenedModalsFetch(type, fetchData, isBlocked?)` | При открытии модалки запрашивает её источники, которых нет в сторе (`getUnloadedDataSources`). Запрошенные имена помнит до закрытия — упавший запрос не зацикливается; `isBlocked` откладывает загрузку, пока карточка грузит объект |

Жизненный цикл данных модалки:

- **Открыта** — источники ведут себя как страничные: фильтры, движение карты, autoSync, `debounce`.
- **Закрыта** — данные остаются в сторе (повторное открытие мгновенное). Событие, которое перезапросило бы источник, вместо запроса удаляет его данные — при следующем открытии он окажется незагруженным и запросится с актуальными фильтрами и видом карты.
- **Смена страницы / контекста / объекта карточки** — стор сбрасывается целиком, модальный кэш вместе с ним. Размонтированная открытая модалка сама сообщает о закрытии.

Подписки autoSync (`useDataSourceSubscriptions`, `useFeatureDataSourceSubscriptions`) оформляются сразу на слои **всех** модалок: модалка, открытая позже, иначе осталась бы без подписки. Дашбордный хук при переходе на страницу дописывает недостающие слои её источников, оформленные подписки живут до смены проекта.

Клиентский валидатор ([[authoring|Правила генерации]]) предупреждает `modal-datasource-shadowed`, если имя источника модалки совпадает со страничным или корневым: такой источник перекрыт и грузится вместе со страницей.

---

## Наполнение текущей страницы (client-new)

Два хука дописывают сущности в конфиг текущей страницы из панелей каталога — оба ходят через `updateConfigPage` из [[hooks|`useWidgetPage`]] и подсвечивают счётчик новинок соответствующей панели (`useNewItemsUpdate`):

| Хук | Что добавляет | Особенности |
|---|---|---|
| `useAddCurrentPageDataSources()` | `(sourcesToAdd: ConfigDataSource[]) => void` — источники в `currentPage.dataSources` | дедупликации нет: вызывающая сторона отдаёт уже отобранное; счётчик панели `Data` |
| `useAddCurrentPageTasks()` | `(resources: CatalogResourceDc[]) => void` — задачи в `currentPage.tasks` | ресурсы каталога конвертируются `catalogResourceToConfigTask`; дубли отсекаются по `systemName` / `resourceId` уже добавленных задач, задачи без `name` отбрасываются; счётчик панели `Tools`. Пустой результат — выход без записи в конфиг |

---

## Связанные разделы

[[hooks|Хуки]] | [[components|Компоненты]] | [[requirements|Системные требования]] | [[architecture|Архитектура]] | [[types|Типы]]

## Подключение Actions

Базовые провайдеры библиотеки автоматически подключают [[actions|Actions]] и единый modal host, `GlobalProvider` — общий `TaskExecutionProvider`. Дополнительный ручной провайдер не нужен. `getActionFilters` должен синхронно читать фактический стор: после `setFilters` следующий шаг видит изменения до перерисовки React. Клиентские `useProjectDataSourceFilters` / `useFeatureDataSourceFilters` возвращают этот getter третьим элементом tuple, а запись объединяют с `getFilters()`, чтобы последовательные действия не теряли предыдущее обновление.

| Виджет client-new | `actionContextKey` | `actionsActive` |
|---|---|---|
| Dashboard | `${projectInfo?.name ?? ""}:${pageIndex}` | `useDashboardsOpen()` |
| FeatureCard | `${currentLayerName ?? editorLayerName ?? ""}:${feature?.id ?? ""}:${pageIndex}` | `!!feature` |

Модальные источники загружаются библиотекой в изолированном `ModalDataContext`. При открытии вызываются `onModalContextChange(id, snapshot)` и `onModalToggle(id, true, { managed: true })`, при закрытии — `onModalToggle(id, false)` и `onModalContextChange(id, null)`. Смена записи увеличивает `revision`, отменяет область прошлого открытия и защищает от поздних ответов. Данные живут в окне: повторное открытие загружает их заново; кэш прежнего клиентского пути на этот host не распространяется.

В отличие от страничного загрузчика Dashboard, локальный `isDataLoading` модального окна учитывает ожидание debounce его источников, а также загрузку виджета. Окно [[elements#ElementModal|ElementModal]] дополнительно следует видимости владельца через `ownerKey` / `ownerVisible`; изменение видимости не создаёт новую ревизию открытия и не вызывает событие закрытия. Правила — [[conditional-formatting#Скрытие и состояние|Скрытие и состояние]].

`isModalNotificationAllowed` заполняется `useModalNotifications(config, pageIndex)`. Дашборд передаёт `config` превью либо `projectInfo.content.dashboardConfiguration`, карточка — `layerInfo.configuration.cardConfiguration`. Явный аргумент `notificationsOverride` у `useNotificationsFilter` задаёт `config.options.notifications` и слои именно этой страницы: фильтрация уведомлений карточки не берёт настройки соседнего дашборда.

Клиентская обёртка `validateActions` вызывает публичный `validateDashboardActions` из `@evergis/react` и переводит диагностику в `ConfigIssue`: `code: "invalid-action"`, `parentId: issue.ownerId`, сохранённые `path`, `severity`, `message`. Её вызывает `validateDashboardConfig`; превью редактора также показывает ошибки Actions.

Параметры Python-ресурса собираются общими утилитами `@evergis/common`. Клиентские `SchemaResolver`, `buildDefaultForSchema`, `getPrimaryType`, `mergeHiddenFieldDefaults`, `orderPropertyKeys` в форме запуска инструмента переэкспортируют их оттуда; форма и [[actions|runTask]] используют одну обработку схемы и дефолтов.

Для тестовых хостов доступен `actionNavigation(reserve)` — фабрика `{open(url,target), dispose()}` вместо настоящей навигации; production использует браузер по умолчанию. [[actions|Полный контракт]].


## Подключение условного форматирования

Хост передаёт `isDataLoading` в DashboardProvider/FeatureCardProvider наряду с существующими loading-флагами. Флаг отражает текущие запросы, первичную загрузку и автообновление. В client-new ожидание debounce страничного источника Dashboard не отслеживается как запрос; внутри модального окна локальный флаг учитывает ожидание debounce его источников и загрузку виджета. Подавлять прежние спиннеры ради условий не требуется; подробности — [[conditional-formatting#Загрузка и область вычисления|Загрузка и область вычисления]].

Библиотечный `useConditionalConfig(type, node)` собирает источники через `useConfigStringSources` и разрешает оформление перед рендером. Для собственных render-поверхностей используйте его результат и `getConditionalVisibilityStyle` на существующих корнях; сохранение локального состояния при `visibility: false` не гарантируется. Authoring-конфиг остаётся исходным; временный render-результат не сохраняйте в проект. Схема и поведение — [[conditional-formatting|Условное форматирование]].
