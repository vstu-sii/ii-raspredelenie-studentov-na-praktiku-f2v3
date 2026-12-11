# PR с фиксом: битая ссылка README:9 (кириллическая «с» → c4-diagrams.md)

**Объект:** vstu-sii/bachelor-2025-team-berries, main @ ad93d49 (последний коммит 29.12.2025).
**Правка ровно одной строки.** Их код и прод не трогаем (этика ревью: только письменно + вежливый PR).

## Что и почему

`README.md:9` ссылается на `docs/с4-diagrams.md`, где «с» — **кириллическая** буква (U+0441, байты `0xD1 0x81` — проверено `grep -n 'c4' README.md | cat -A`). Файл на диске — `docs/c4-diagrams.md` (латиница, 0x63). Ссылка ведёт на несуществующий файл → 404. Это мелочь №1 из product-review.md; правим PR-ом.

## До / после

```diff
- - [C4 Diagrams](docs/с4-diagrams.md) — архитектурные диаграммы (Context, Container, Component).
+ - [C4 Diagrams](docs/c4-diagrams.md) — архитектурные диаграммы (Context, Container, Component).
```

## Команды (bash)

```bash
gh repo clone vstu-sii/bachelor-2025-team-berries
cd bachelor-2025-team-berries

git grep -n 'с4-diagrams' README.md        # строка 9, ссылка ещё битая?
git checkout -b fix/readme-c4-diagram-link

sed -i 's|docs/с4-diagrams\.md|docs/c4-diagrams.md|' README.md
git diff                                   # убедиться: меняется ровно одна строка
git grep -n 'docs/с4-diagrams'             # после правки — пусто

git commit -am "docs: fix broken link to c4-diagrams.md (Cyrillic char in filename)"
git push -u origin fix/readme-c4-diagram-link

gh pr create --base main --head fix/readme-c4-diagram-link \
  --title "docs: fix broken link to c4-diagrams.md in README" \
  --body-file <файл-с-текстом-PR.md>
# нет gh: push → GitHub → «Compare & pull request», текст ниже.
```

## Windows PowerShell (если делаем без bash/sed)

```powershell
gh repo clone vstu-sii/bachelor-2025-team-berries
cd bachelor-2025-team-berries
git checkout -b fix/readme-c4-diagram-link
(Get-Content README.md -Raw) -replace 'docs/с4-diagrams\.md', 'docs/c4-diagrams.md' | Set-Content README.md -NoNewline -Encoding UTF8
git diff
git commit -am "docs: fix broken link to c4-diagrams.md (Cyrillic char in filename)"
git push -u origin fix/readme-c4-diagram-link
```
После правки проверить в VS Code, что строка 9 — `docs/c4-diagrams.md` латиницей, и кодировка файла не поехала.

## Текст PR (вставить в описание)

```markdown
### Что
README.md:9 ссылается на `docs/с4-diagrams.md`, где «с» — кириллическая буква (U+0441).
Файл на диске — `docs/c4-diagrams.md` (латиница). Ссылка открывается в 404.

### Почему
Однобайтовая правка одной строки: возвращает кликабельность ссылки на архитектурные
диаграммы. Других изменений нет, код не затронут.

### Проверка
- `git diff` показывает ровно одну изменённую строку (9).
- `git grep 'docs/с4-diagrams'` после правки пуст.
- Ссылка ведёт на существующий `docs/c4-diagrams.md`.

Thanks for the project — nice docs set, just one typo in the link 🙂
```

## После отправки

1. Ссылку на их PR вписать в наш `pr-description.md` (чек-лист, пункт «PR с фиксом README»).
2. Ссылку продублировать в этом файле: **PR: <вставить-после-отправки>**.
3. Закрыть чекбокс, коммит в нашу ветку `lab7-product-vo-review`.
