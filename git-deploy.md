# Как залить приложение на GitHub и привязать к сайту

Эта инструкция — конкретные команды для двух ситуаций:

1. **У вас уже есть репозиторий сайта** на GitHub и вы хотите добавить туда приложение.
2. **Репозитория ещё нет** — создаём с нуля и привязываем к сайту.

Все команды выполняются в терминале на компьютере, где лежат файлы.
На Windows используйте Git Bash (ставится вместе с Git).

---

## Подготовка: установите Git и залогиньтесь

Проверьте, что Git установлен:
```bash
git --version
```
Если нет — скачайте с https://git-scm.com/downloads и установите.

Один раз представьтесь Git (это видно в истории коммитов):
```bash
git config --global user.name "Ваше Имя"
git config --global user.email "ваш@email.ru"
```

---

## Ситуация 1. У вас уже есть репозиторий сайта

Допустим, репозиторий называется `raidopert` и лежит на
`https://github.com/ВАШ-ЛОГИН/raidopert`.

### Шаг 1. Склонируйте репозиторий на компьютер (если ещё не клонировали)

```bash
git clone https://github.com/ВАШ-ЛОГИН/raidopert.git
cd raidopert
```

Если репозиторий уже клонирован ранее — просто перейдите в его папку и обновите:
```bash
cd raidopert
git pull
```

### Шаг 2. Скопируйте файлы приложения в репозиторий

Скопируйте в корень репозитория (или в папку `app/`, если хотите отделить):

- `ration-app.html` — обязательно (это само приложение)

По желанию (в папку `docs/` или корень — это документация, не обязательно на сайт):
- `supabase-schema.sql`
- `README.md`
- `deploy-guide.md`
- `site-app-section.html`

Например, если хотите всё в корне:
```bash
# предполагаем, что файлы лежат в ~/Downloads
cp ~/Downloads/ration-app.html .
cp ~/Downloads/supabase-schema.sql .
cp ~/Downloads/site-app-section.html .
cp ~/Downloads/README.md ./RATION-README.md   # чтобы не конфликтовал с README сайта
cp ~/Downloads/deploy-guide.md .
```

### Шаг 3. Вставьте блок раздела в страницу сайта

Если сайт на чистом HTML — откройте нужный файл (например `index.html`) в
редакторе и вставьте содержимое `site-app-section.html` в нужное место `<body>`.

Если сайт на статике с шаблонами (Hugo, Astro, 11ty) — вставьте как partial/block.

### Шаг 4. Закоммитьте и отправьте

```bash
git add ration-app.html site-app-section.html supabase-schema.sql deploy-guide.md RATION-README.md
git add -u   # если правили index.html — добавить изменения
git commit -m "Добавить приложение нутрициолога и раздел на сайт"
git push
```

GitHub спросит логин и пароль. Пароль — это **не** пароль от аккаунта GitHub, а
**Personal Access Token**. Как получить:

1. На GitHub: Settings → Developer settings → Personal access tokens →
   Tokens (classic) → Generate new token.
2. Поставьте галочку `repo` (полный доступ к репозиториям).
3. Срок — 90 дней (или No expiration, если не боитесь).
4. Скопируйте токен (вида `ghp_xxxxxxxx...`) — он показывается один раз.
5. При `git push` вставьте этот токен вместо пароля.

Чтобы не вводить каждый раз:
```bash
git config credential.helper store
git push   # введёте токен один раз, запомнится
```

### Шаг 5. Подключите автодеплой (если ещё не подключён)

**Vercel:**
1. https://vercel.com → New Project → Import Git Repository → выберите `raidopert`.
2. Vercel спросит домен — добавьте `raidopert.ru` (если ещё не добавлен).
3. Готово. Каждый `git push` автоматически публикует изменения на сайт.

**Netlify:** аналогично — https://app.netlify.com → Add new site → Import from Git.

**GitHub Pages** (бесплатно, но домен вида `user.github.io` или поддомен):
1. Settings → Pages → Source → Deploy from branch → `main` / root.
2. Файл будет на `https://ВАШ-ЛОГИН.github.io/raidopert/ration-app.html`.

---

## Ситуация 2. Репозитория ещё нет — создаём с нуля

### Шаг 1. Создайте репозиторий на GitHub

1. https://github.com/new
2. Repository name: `raidopert` (или любое).
3. **Private** (рекомендую) — чтобы код не видел никто лишний.
4. ☑ Add a README file (по желанию).
5. **Create repository**.

GitHub покажет команды — выполните те, что под заголовком
«…or push an existing repository from the command line».

### Шаг 2. Инициализируйте локальный репозиторий

В папке с файлами сайта (где лежит `index.html` или `ration-app.html`):

```bash
cd /путь/к/папке/сайта
git init
git branch -M main
git remote add origin https://github.com/ВАШ-ЛОГИН/raidopert.git
```

### Шаг 3. Добавьте все файлы и отправьте

```bash
git add .
git commit -m "Первый коммит: сайт + приложение нутрициолога"
git push -u origin main
```

При запросе пароля — используйте Personal Access Token (см. выше).

### Шаг 4. Подключите хостинг

- **Vercel** (рекомендую для статичного сайта): New Project → Import `raidopert` →
  Deploy. Привяжите домен `raidopert.ru` в Settings → Domains.
- **Netlify**: Add new site → Import from Git → выберите репозиторий.

Готово. Теперь `https://raidopert.ru/ration-app.html` доступен.

---

## Шаг 5 (общий). Проверка

1. Откройте `https://raidopert.ru/ration-app.html` — должно загрузиться приложение.
2. Откройте на телефоне, добавьте на главный экран (см. README.md).
3. Если подключён Supabase — зайдите как врач с десктопа, как клиент с телефона,
   проверьте что появились записи в `select * from kv limit 10;` в SQL Editor.

---

## Частые проблемы

**`git push` пишет `Permission denied (publickey)`**
→ Вы используете SSH, но ключ не настроен. Проще переключиться на HTTPS:
```bash
git remote set-url origin https://github.com/ВАШ-ЛОГИН/raidopert.git
git push
```

**`! [rejected] main -> main (fetch first)`**
→ На GitHub есть коммиты, которых нет у вас. Сначала:
```bash
git pull --rebase origin main
git push
```

**Vercel не подхватывает изменения**
→ Проверьте в Vercel: Settings → Git → Integration, что репозиторий подключён и
Production Branch = `main`. Иногда нужен Manual Redeploy в Deploys → ⋮ → Redeploy.

**Файл `ration-app.html` открывается как текст, а не страница**
→ Сервер отдаёт wrong Content-Type. На Nginx добавьте в `nginx.conf` в `types`:
```
types {
  text/html html htm;
  ...
}
```
Должно работать из коробки на Vercel/Netlify/Apache. На Nginx — обычно тоже.

**Supabase: `permission denied for table kv`**
→ Не выполнили `supabase-schema.sql` или RLS-политика не создалась. Перепроверьте
в SQL Editor, что команда `create policy "all_access" on kv for all using (true) with check (true);`
выполнена без ошибок.

---

## Минимальный чек-лист перед запуском

- [ ] `ration-app.html` лежит в корне репозитория и открывается по HTTPS
- [ ] `supabase-schema.sql` выполнен в Supabase без ошибок
- [ ] Project URL и anon public key скопированы
- [ ] (Опц.) ключи вшиты в `ration-app.html` — клиентам не нужно вводить
- [ ] Раздел «Приложение» добавлен на главную или отдельную страницу сайта
- [ ] На телефоне приложение добавляется на главный экран
- [ ] Врач может создать клиента, клиент видит меню, чат работает в обе стороны
