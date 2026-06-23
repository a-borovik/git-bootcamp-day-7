# Домашнее задание — день 7: remotes, git-платформы, self-hosting

В этом ДЗ вы разберётесь, **куда уходит push**: создадите репозиторий на GitHub и три зеркала на GitLab, GitFlic и GitVerse, добавите несколько remote к одной локальной копии и сравните платформы в `LAB.md`. В заданиях со звездочкой — bare на VM, Gitea и GitLab CE через Vagrant.

## Цели

- Уверенно работать с `git remote`, `push`, `fetch`, `pull`.
- Пройти регистрацию и первый push на четырёх git-платформах.
- (⭐) Понять bare без UI, лёгкий self-hosted (Gitea) и тяжёлый (GitLab CE).

## Подготовка к работе

1. Git ≥ 2.30, SSH-ключ Ed25519 (день 2), Conventional Commits (день 3).
2. Прочитаны лекционные примеры:
   - `lection-examples/day7/remotes-basics/`
   - `lection-examples/day7/git-platforms/`
   - `lection-examples/day7/bare-and-ssh-locally/`
3. Создан пустой публичный репозиторий **`git-bootcamp-day-7`** на **GitHub** (без README — заполните локально).
4. Аккаунты на [GitLab](https://gitlab.com), [GitFlic](https://gitflic.ru), [GitVerse](https://gitverse.ru) — зарегистрируйтесь по ходу базовой задачи.

## Что нужно сдать

- Ссылка на **`git-bootcamp-day-7` на GitHub** в **чат дня**.
- `LAB.md` в корне GitHub-репо (шаблон — `LAB.template.md`).
- Каталог `screenshots/` со скриншотами по заданию.

## Состав задач

### Базовая часть

- [`tasks/01-platforms-tour/`](./tasks/01-platforms-tour/) — четыре платформы, три зеркала, таблица сравнения.

### Со звездочкой

- [`tasks/star-1-bare-headless/`](./tasks/star-1-bare-headless/) — bare на VM без UI.
- [`tasks/star-2-gitea/`](./tasks/star-2-gitea/) — self-hosted Gitea (~1 ГБ RAM).
- [`tasks/star-3-gitlab-self-hosted/`](./tasks/star-3-gitlab-self-hosted/) — GitLab CE (~4 ГБ RAM).

Не влияют на зачет. Рекомендуемый порядок: ⭐1 → ⭐2 → ⭐3.

## Примечание

- В **базовой** задаче рядом лежит `SOLUTION.md` — открывайте только если застряли.
- В **задачах со звездочкой** готового `SOLUTION.md` в репозитории курса нет; общие подсказки — в [`hints.md`](./hints.md).
- Для ⭐1–⭐3 нужны VirtualBox и Vagrant — см. [`tasks/star-1-bare-headless/setup-vbox-vagrant.md`](./tasks/star-1-bare-headless/setup-vbox-vagrant.md).

## Чек-лист самопроверки

- [ ] На GitHub: `main`, feature-ветка, annotated тег, ≥ 3 файла в корне, все коммиты студента в формате CC.
- [ ] Remote `gitlab`, `gitflic`, `gitverse` добавлены; `origin` — GitHub.
- [ ] Зеркала на GitLab, GitFlic, GitVerse содержат тот же `main` (ветка и тег — рекомендуются).
- [ ] `LAB.md`: 4 ссылки на репо, 9 скриншотов зеркал, таблица сравнения, блок команд.
- [ ] В коммитах и LAB нет приватного SSH-ключа.
- [ ] (⭐) Разделы ⭐1–⭐3 в LAB при выполнении звёздочек.

---

Вопросы по курсу — в чате потока.
