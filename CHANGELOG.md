# Changelog

All notable changes to `dsh-branch-tree`. Format loosely follows [Keep a Changelog](https://keepachangelog.com/); versions follow semver.

## [1.3.1-ru.21] — 2026-12-26

### Fixed
- Счётчики в заголовках разделов «В архиве» и «Старые» сдвинуты левее и выровнены по столбцу времени, как число веток и многоточия.

## [1.3.1-ru.20] — 2026-12-26

### Fixed
- Кнопка «…» в заголовках рабочих областей («Рабочая область по умолчанию», CAD, DEV и т.п.) сдвинута левее и выровнена по столбцу времени так же, как число веток и кнопки действий у строк чатов.

## [1.3.1-ru.19] — 2026-12-26

### Fixed
- Кнопки действий при наведении («+» и «…») сдвинуты левее: правый край многоточия теперь выровнен по столбцу времени, как и число веток у свёрнутого родителя.

## [1.3.1-ru.18] — 2026-12-26

### Fixed
- При наведении на строку дерева теперь скрываются и бейдж числа веток, и точка активности — как и время; справа остаются только кнопки действий.

## [1.3.1-ru.17] — 2026-12-26

### Fixed
- Бейдж числа веток выровнен по правому краю времени с промежуточным сдвигом на 3 px, а не на 6 px: число и время визуально на одной вертикали, без перелёта.

## [1.3.1-ru.16] — 2026-12-26

### Fixed
- Число веток в строке свёрнутого родителя выровнено по правому краю с временем: цифры заканчиваются на той же вертикали, что и время у остальных чатов (учтён внутренний правый отступ бейджа).

## [1.3.1-ru.15] — 2026-12-26

### Fixed
- При наведении на строку дерева время последнего сообщения теперь скрывается, а не сдвигается влево под кнопками «+» и «…».
- Время последнего сообщения сдвинуто правее во всех разделах и заканчивается вплотную к правому слоту: в архиве — сразу перед стрелкой восстановления, в обычных строках — на той же вертикали, а точка статуса прижата к правому краю.

## [1.3.1-ru.14] — 2026-12-26

### Changed
- Время последнего сообщения теперь русское и компактное, без ведущих нулей: `0м`, `6м`, `2ч`, `23ч`, `1д`, `31д`. Всплывающее время при наведении мыши на свёрнутого родителя убрано; число веток остаётся на месте времени.
- Время во всех разделах — в дереве, «Старых» и архиве — заканчивается на одной вертикали. После времени оставлен общий правый слот: в обычных строках в нём маленькая точка активности, в «Старых» и архиве — кнопка архивации или восстановления.
- Индикатор активности стал меньше: точка 6px вместо 8px. В архиве время показывается без слова «назад», а стрелка восстановления закреплена справа от него.

## [1.3.1-ru.13] — 2026-12-26

### Changed
- У свёрнутого родителя с ветками при включённом переключателе «Число веток» в покое показывается число веток; при наведении мыши на строку число скрывается и в том же правом слоте показывается время последнего сообщения. Когда курсор уходит, снова видно число.
- Время при наведении — тот же компактный возраст, что и у раскрытой строки (для папки это активность её видимого поддерева). У раскрытых родителей и у обычных чатов без веток правый слот не изменился; у свёрнутого родителя без известного времени число остаётся и при наведении. Меню «Все диалоги» не менялось.
- Подсказка переключателя обновлена на трёх языках: она объясняет возврат времени при наведении на строку.

### Fixed
- Число веток и время больше не занимают место в строке одновременно: возраст свёрнутого родителя хранится как скрытая hover-подпись и показывается CSS-правилом `.dshbt-row:hover` только вместо счётчика.

## [1.3.1-ru.12] — 2026-12-26

### Changed
- У свёрнутого родителя с ветками число веток теперь занимает место времени последнего сообщения в правом слоте строки, а не выводится рядом с ним. Время больше не сдвигается влево: оно просто не показывается у такого родителя, пока включён переключатель «Число веток». У раскрытого родителя, у чатов без веток и у остальных строк время остаётся на прежнем месте.
- После разворачивания родителя число скрывается и возвращается время; после сворачивания число снова заменяет его. Выключение переключателя возвращает время у свёрнутых родителей и скрывает числа в меню «Все диалоги».
- Подсказка переключателя уточнена для трёх языков: число показывается вместо времени последнего сообщения только у свёрнутых чатов с ветками.

## [1.3.1-ru.11] — 2026-12-26

### Changed
- Число веток теперь показывается только у свёрнутых родителей — в дереве и в меню «Все диалоги». У развёрнутого родителя счётчик скрыт, потому что его ветки уже видны; после сворачивания число появляется снова. Чаты без веток счётчик не показывают. Переключатель «Число веток» по-прежнему включает и выключает его показ, ключ настройки не изменился.
- Подсказка переключателя уточняет, что число показывается только у свёрнутых чатов с ветками.

## [1.3.1-ru.10] — 2026-12-26

### Fixed
- Число веток теперь показывается у любого чата с ветками, включая родителя верхнего уровня. Раньше условие `depth > 0` скрывало счётчик у корневых папок — в том числе у свёрнутого родителя с тремя ветками. Сворачивание веток счётчик не скрывает; переключатель «Число веток» по-прежнему управляет его видимостью.
- В меню «Все диалоги» счётчик у раскрываемого чата теперь берётся из фактически отображаемых дочерних веток. Прежний код читал несуществующее поле `node.count`, поэтому там число не показывалось вовсе. При выключенном переключателе счётчики в меню также скрыты.

## [1.3.1-ru.9] — 2026-12-26

### Changed
- Кнопка «Новый чат» перенесена из нижнего футера наверх панели — сразу под поиск и над списком рабочих областей. В строке «Все диалоги» остались только меню рабочих областей и переключатель числа веток: дублирующая кнопка «+» убрана.
- Внутренняя метка сборки `v52` больше не показывается рядом с кнопкой. Она осталась служебной (ключ автоотключения `dsh.branch-tree.takeover`, диагностика при сбое рендера и пустом списке) и не является версией DSH или другого плагина.
- Переключатель «Показывать число веток» переименован в «Число веток»; всплывающая подсказка объясняет, что он показывает у папок и в меню «Все диалоги» число вложенных веток. Поведение и ключ хранения настройки не изменились.

## [1.3.1-ru.8] — 2026-12-26

### Added
- Компактный бейдж возраста последнего сообщения в каждой строке чата: `06m`, `43m`, `01h`, `02h`, `12h`, `23h`, `01d`, `07d`, `31d`. Учитываются `updatedAt`, `updated` и `lastActivityAt`; для папки с ветками — максимальная активность её видимого поддерева. Бейдж обновляется раз в минуту.
- Сворачиваемый раздел «Старые» прямо над «В архиве»: в него переносятся корневые чаты, у которых всё видимое поддерево не проявляло активности больше 31 дня. У старого корня есть отдельная кнопка ручной архивации всей ветки.

### Changed
- Старые чаты не архивируются автоматически; ручная архивация из раздела «Старые» использует тот же подтверждаемый Host-вызов, что и меню строки.

## [1.3.1-ru.7] — 2026-12-26

### Added
- Ручная сортировка чатов перетаскиванием в пределах одного списка: строку можно поставить выше или ниже соседа. Порядок сохраняется в `localStorage` и переживает обновление активности; в меню «…» появился сброс к сортировке по активности.
- Alt-перетаскивание для вложения: цель подсвечивается рамкой и бейджем «Вложить». Обычное перетаскивание показывает линию вставки и только меняет порядок.

### Changed
- Перетаскивание строки на другую строку теперь сортирует, а не вкладывает. Вложение — с зажатым Alt; перетаскивание на заголовок рабочего пространства по-прежнему переносит чат туда.

## [1.3.1-ru.6] — 2026-12-26

### Changed
- Верхние строки чатов (`depth = 0`) сдвинуты вправо: `paddingLeft = 12 + depth * 10` (12 / 22 / 32 / 42 px). Чат, ставший родительской папкой, больше не выглядит как заголовок рабочего пространства; вложенные ветки сохраняют шаг 10 px.

## [1.3.1-ru.5] — 2026-12-25

Русский форк `dsh-branch-tree-ru` (исходный `dsh-branch-tree` 1.3.1, автор оригинала Yige Bao / YB313, лицензия MIT).

### Added
- Русский интерфейс дерева: панели, поиск, контекстные меню, подсказки, уведомления, мастер «Ответвить ветку…», подписи рабочего пространства и его меню.
- Русские тексты сжатого наследования: промпт сжатия, заголовки расшифровки и `seed`-сообщение ветки (служебный маркер `<!-- dsh-branch-tree:seed ... -->` оставлен прежним).
- `locale/ru.json` и русская карточка плагина; русский язык используется как запасной.
- Служебная пустая сессия `_Default` показывается как «Начало» и всегда стоит первой строкой в своём списке.

### Changed
- Отступы строк дерева уменьшены: `paddingLeft` был `6 + (depth + 1) * 16` (22 / 38 / 54 px), теперь `4 + depth * 10` (4 / 14 / 24 / 34 px).
- Каталог вывода веток по умолчанию: `制图` → `Ветки` (только для новых веток, создаваемых самим деревом).
- Автоматическое имя рабочей области `default-workspace` показывается как «Рабочая область по умолчанию»; подписи действий с рабочим пространством сокращены до «В архив» и «Вернуть из архива».
- Пакет и загрузчик переименованы в `dsh-branch-tree-ru`, чтобы форк можно было установить рядом с оригиналом.

### Fixed
- Удалённые чаты больше не остаются в дереве призраками: строки сверяются с живым Host-списком сессий (`useSessions(s => s).ids`). Живые подветки удалённой промежуточной ветки поднимаются на уровень выше и не теряются; устаревшие записи удалённых веток и мастеров автоматически вычищаются из `localStorage`.

## [1.3.1] — 2026-11-03

### Changed
- **No session merging.** Dropped the merge-on-drop path entirely: dragging a row onto another row only re-parents it (and can create a sub-workspace folder). Two conversations are never concatenated, and the README now says so explicitly.
- README rewritten for the three inherit modes, the non-polluting summary path and the empty-fork guard; version, licence and author stated up front.
- `package.json`: full metadata (`homepage`, `bugs`, expanded `keywords`, `scripts.check`, `scripts.test`), `files` now ships README/CHANGELOG/LICENSE.

### Fixed
- Locale: removed the dead `modeCompress` / `modeCompressHint` keys left over from v50.
- Locale: strings that were still hard-coded in Chinese now go through `L()` — session fallback label, digest label in the created-branch note, workspace rename success/failure messages, “all conversations”, “no conversations yet”.

### Added
- `.github/workflows/smoke.yml`: `node --check client.js` + `node test/smoke.mjs` on every push and pull request.
- `CHANGELOG.md`, `PUBLISH.md` (release checklist).

## [1.3.0] — 2026-10-30

### Fixed
- **Summary mode never compressed.** The host remote session surface has no `wait()`, `prompt` only accepts `queue`/`steer`, and `fork` rejects `increaseTitle`; results arrive as `{ok, value}` envelopes. Added `unwrapResult`, `sessionCandidates`, `promptSession` and `waitForTurn` (falls back to streaming via `follow()` when `wait()` is absent).
- Summary mode used to fork at the full boundary **and** append a digest — strictly worse than a plain copy. It now forks an **empty** session (`atSeq: 0`) and posts the digest as a seed, and the digest is generated in a throwaway scratch session so the master's conversation is never polluted.
- Re-parenting a row did not re-render: the forest memo depended on `branches.length` / `masters.length`. It is now keyed on a `storeShape` signature.
- Freshly created blank sessions were auto-archived by the empty-session effect; they are now only hidden in render.
- Archive no longer hides a row when the host call failed, and no longer calls `unstow` (which destroyed branch entries). Unarchive keeps the local mark when the host refuses.
- Duplicate branch directory names get ` (2)`, ` (3)` suffixes instead of colliding.
- `copyText` was undefined; it now uses `writeClipboard` from `@deepseek-ai/dsh-client-ui-primitives`.
- The created-branch note mislabelled `opening` mode as `inherit`; mode labels are now correct for all three.

### Changed
- Panel subtitle (zh/en) describes the three modes instead of the old “turn 1 only” story.

## [1.2.3] — 2026-10-30

### Fixed
- Stale loaded copy: the profile symlink could point at an older checkout, so the UI showed two modes and a workspace rename pencil. The active checkout is now the single source of truth (`readlink -f` on `~/.dsh/profiles/desktop/node_modules/@local/dsh-branch-tree`).
- Repacked with a hand-written ustar writer: macOS `tar` injected `._*` AppleDouble entries that made the host reject `locale/._en.json`.

## [1.2.0] — 2026-10-30

### Added
- **Compressed inherit mode**: a resume-ready digest (任务目标 / 已确认的事实与约束 / 已完成 / 关键决策与理由 / 未决问题与下一步 / 重要锚点) generated by the model, posted into the branch as a seed message, with a mechanical-digest fallback (≤12k chars).
- Mode chooser in the branch draft (full / inherit / opening) with hints.
- Boundary detection ignores host-injected `user/message` blocks (runtime context, skill catalog), and `readForkBoundary` prefers the first `turn/end`.

## [1.1.x] — 2026-10-30

### Added
- First public cut: master-as-folder tree in the left workspace column, branch panel, drag-to-nest, per-branch task status, archive/unarchive, takeover flag with fallback to the native session list, smoke test (`test/smoke.mjs`).
