---
title: "Работа с OpenCode"
---

[Перейти на сайт](https://ru.hexlet.io)

# Работа с OpenCode

> Как установить OpenCode, выбрать модель и подключить агента к GitHub Actions.

OpenCode это агент для разработки на основе языковых моделей, который работает в терминале. На нём построены курсы по разработке с ИИ: агент читает код проекта, правит файлы, запускает команды и умеет отвечать на задачи в GitHub.

## Установка

Скачайте OpenCode со [страницы загрузки](https://opencode.ai/ru/download) и выберите вариант для своей операционной системы. После установки проверьте версию:

```bash
opencode --version
```

В выводе должна быть вторая версия, например `opencode v2.0.13`. Инструкции ниже написаны для неё. Если стоит версия 1.x, удалите её и поставьте OpenCode заново со страницы загрузки. На старой версии часть команд называется иначе, а в списке интеграций нет нужных пунктов.

Запустите агента командой `opencode` в каталоге проекта.

## Выбор модели

Модель выбирается внутри OpenCode командой `/models`. Модели тратят токены по-разному, поэтому под простую задачу стоит брать недорогую модель.

### Бесплатные модели

OpenCode даёт набор бесплатных моделей. Для них не нужны ни вход в аккаунт, ни ключ, ни карта: после установки они сразу видны в `/models`. В названии такой модели обычно стоит `free`.

Состав бесплатных моделей OpenCode меняет, поэтому модель из урока через месяц может пропасть из списка. Актуальный список лежит в [документации OpenCode](https://opencode.ai/docs/zen/). Если модели из урока нет, возьмите любую другую бесплатную.

В GitHub Actions бесплатные модели работают плохо. Первая версия OpenCode их там больше не поддерживает, а во второй их урезают по адресам дата-центров, к которым относятся и серверы GitHub (подробности в [issue OpenCode](https://github.com/anomalyco/opencode/issues/56719)). Для [агента в GitHub Actions](#агент-в-github-actions) берите платную модель.

У бесплатных моделей есть дневной лимит запросов. Кроме того, запросы к части из них OpenCode и авторы моделей используют для обучения, поэтому личные данные, пароли и чужой закрытый код туда не отправляйте.

### Платные модели

Для платных моделей нужен аккаунт OpenCode. Выполните в терминале:

```bash
opencode auth login opencode
```

OpenCode спросит способ входа:

```text
┌  Connect an integration
│
◆  Select login method
│  ● OpenCode Console account
│  ○ API key (service account)
└
```

Выберите **OpenCode Console account**, это вход через браузер. Второй пункт нужен для ключа сервисного аккаунта, в терминале он не используется. OpenCode напечатает код и адрес:

```text
┌  Connect an integration
│
◇  Select login method
│  OpenCode Console account
│
◇  Authorization started
│
●  Enter code: CDDW-LVGK
│
●  https://opencode.ai/console/device?user_code=CDDW-LVGK&client_id=opencode-cli
│
◐  Waiting for authorization.
```

Откройте адрес в браузере, проверьте код и войдите через Google или GitHub. После подтверждения команда завершится сама. Внутри OpenCode то же самое делает команда `/connect`.

![Страница входа в OpenCode Console: кнопки Continue with Google, Continue with GitHub и Continue with email](/img/docs/img-208--opencode-console-login.png)

Проверить подключение можно командой:

```bash
opencode auth list
```

В выводе стоит интеграция, имя пространства и статус `stored`:

```text
OpenCode Console  Default             stored
```

Оплата и расход живут в кабинете [opencode.ai/console](https://opencode.ai/console). Ключ другого провайдера, например OpenAI или Anthropic, подключается той же командой `/connect`.

Если вы вошли в аккаунт, но работаете на бесплатных моделях, на вкладке **Logs** в кабинете появятся отклонённые запросы `402 Rejected` к платной модели, например GPT-5.4 Nano или GPT-6 Luna. Эти запросы отправляет сам OpenCode. Заголовок сессии он генерирует отдельной лёгкой моделью и без настройки берёт для этого платную. На пустом балансе запрос отклоняется, деньги не списываются, а сессия остаётся без заголовка. Город в логе определяется по адресу сервера или VPN, поэтому он бывает чужим.

Чтобы таких запросов не было, укажите бесплатную модель для заголовков в поле `small_model` файла `~/.config/opencode/opencode.json`. Если файла нет, создайте его, а в существующий файл добавьте только это поле. Например, модель Big Pickle остаётся бесплатной с осени 2025 года.

```json
{
  "small_model": "opencode/big-pickle"
}
```

Если Big Pickle пропала из `/models`, возьмите любую другую бесплатную модель из [списка OpenCode](https://opencode.ai/docs/zen/) и запишите её как `opencode/<id модели>`.

## Доступ к моделям от Хекслета

В части программ Хекслет даёт студентам доступ к платным моделям через пространство **Hexlet Students** в OpenCode. Устройство OpenCode и команды остаются теми же, что описаны выше. Меняется пространство, из которого идут запросы. Ключ для GitHub Actions выпускается по [шагам ниже](#ключ-для-github-actions), только в поле **Workspace** выберите **Hexlet Students**.

Если куратор не сообщал вам о доступе к **Hexlet Students**, пользуйтесь бесплатными моделями из разделов выше.

### Приглашение в пространство

Приглашение приходит на почту, которую вы указали в анкете курса. Войти в OpenCode можно только через Google или GitHub, поэтому почта аккаунта, через который вы входите, должна совпадать с почтой из анкеты. Какая почта привязана к GitHub, видно в [настройках GitHub](https://github.com/settings/emails).

![Письмо от OpenCode с приглашением в пространство Hexlet Students и кнопкой Join workspace](/img/docs/img-209--opencode-workspace-invite.png)

Если приглашение пришло на `student@gmail.com`, а вы входите через GitHub с почтой `student@yandex.ru`, OpenCode создаст новый пустой аккаунт без доступа к моделям курса.

Если письма нет, проверьте папку «Спам» и зайдите на [opencode.ai/console](https://opencode.ai/console) напрямую: доступ уже выдан на почту из анкеты, и письмо для входа не требуется.

### Подключение

1. Откройте [opencode.ai/console](https://opencode.ai/console). По умолчанию там открывается ваше личное пространство. В переключателе пространств в левом верхнем углу выберите **Hexlet Students**.

   ![Переключатель пространств в левом верхнем углу кабинета с выбранным Hexlet Students и блок Connect OpenCode CLI с командами для V2 и V1](/img/docs/img-210--opencode-workspace-switch.png)

2. В терминале выполните `opencode auth login opencode` и войдите через браузер с той же почтой.

3. Проверьте подключение командой `opencode auth list`. В выводе должна быть строка с **Hexlet Students**:

   ```text
   OpenCode Console  Hexlet Students             stored
   ```

4. Запустите OpenCode и выберите модель командой `/models`.

![Список моделей в OpenCode: у каждой модели подпись Hexlet Students / OpenCode](/img/docs/img-211--opencode-models-hexlet-students.png)

Для проверки напишите агенту `ping`, он должен ответить.

![Ответ агента pong на сообщение ping в пространстве Hexlet Students](/img/docs/img-212--opencode-ping.png)

Если OpenCode просит оплату, активен аккаунт личного пространства. Переключитесь командой `opencode auth switch` и выберите **Hexlet Students**. Если пространства **Hexlet Students** нет в переключателе, почта входа не совпала с анкетой: напишите куратору, с какой почты вы вошли.

![Кабинет OpenCode в личном пространстве Default: этот вариант неверный](/img/docs/img-213--opencode-workspace-default.png)

![Кабинет OpenCode в пространстве Hexlet Students: этот вариант верный](/img/docs/img-214--opencode-workspace-hexlet-students.png)

В OpenCode список подключений открывает команда `/connect`. У активного аккаунта курса рядом с **OpenCode Console** стоит **Hexlet Students**.

![Окно Connect an integration в OpenCode: строка OpenCode Console с подписью Hexlet Students](/img/docs/img-215--opencode-connect-integration.png)

### Лимит

У каждого студента в пространстве **Hexlet Students** есть личный бюджет $20 в месяц. Из него оплачивается и работа в терминале, и запросы агента в GitHub Actions. Бюджет обновляется первого числа каждого месяца. Остаток виден в кабинете на вкладке **Overview** в блоке **Monthly budget**, отдельные запросы с ценой лежат на вкладке **Logs**.

Агент в GitHub Actions запускается сам на каждый пулреквест, комментарий или по расписанию, поэтому расход копится незаметно. Одно ревью пулреквеста моделью `kimi-k3` стоит от $0.20 до $0.45, и активный день проверок может съесть весь бюджет. Для автоматических проверок берите в воркфлоу модель `opencode/deepseek-v4.1-flash`, она справляется с ревью и стоит намного дешевле. Сильную модель оставьте для терминала, где вы видите каждый запрос.

## Агент в GitHub Actions

OpenCode можно запускать в своём репозитории на GitHub. Агент работает на серверах GitHub и отвечает на комментарий в задаче или пулреквесте, а воркфлоу можно настроить и на запуск по каждому пулреквесту или по расписанию.

С 27 октября 2026 года команда OpenCode прекратила поддержку GitHub Action и приложения OpenCode GitHub App (см. [issue OpenCode](https://github.com/anomalyco/opencode/issues/57911)). Во второй версии нет команд `opencode github install` и `opencode github run`, а страница `opencode.ai/docs/github` теперь ведёт в архив первой версии. Поэтому приложение в репозиторий ставить не нужно. Воркфлоу сам устанавливает консольную программу `@opencode/cli` закреплённой версии и вызывает её командой `opencode run`. Закреплять версию стоит, потому что иначе любой новый выпуск OpenCode изменит поведение агента во всех ваших репозиториях сразу.

Для запуска в воркфлоу нужны три флага команды `opencode run`, подробнее они описаны в [разделе про CI документации](https://opencode.ai/docs/cli/commands/#ci). Флаг `--standalone` запускает приватный сервер OpenCode внутри шага. Флаг `--auto` разрешает всё, что явно не запрещено, потому что на сервере GitHub некому подтверждать действия. Флаг `--archived` убирает сессию из списка ваших сессий. Модель выбирается флагом `--model`.

Вот минимальный воркфлоу `.github/workflows/opencode.yml`. Он отвечает на комментарий с `/oc` в задаче.

```yaml
name: opencode

on:
  issue_comment:
    types: [created]

permissions:
  contents: read
  issues: write

jobs:
  opencode:
    if: >-
      github.event.issue.pull_request == null &&
      github.event.comment.user.type != 'Bot' &&
      contains(fromJSON('["OWNER","COLLABORATOR","MEMBER"]'), github.event.comment.author_association) &&
      contains(github.event.comment.body, '/oc')
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-node@v7
        with:
          node-version: 24.x
      - name: Install OpenCode
        run: npm install --global @opencode/cli@2.5.1
      - name: Answer the comment
        env:
          OPENCODE_API_KEY: ${{ secrets.OPENCODE_API_KEY }}
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          # Nobody answers a question on the runner.
          OPENCODE_CONFIG_CONTENT: '{"permissions":[{"action":"question","resource":"*","effect":"deny"}]}'
          ISSUE: ${{ github.event.issue.number }}
          COMMENT: ${{ github.event.comment.body }}
        run: |
          opencode run --standalone --auto --archived --model opencode/deepseek-v4.1-flash \
            "Ответь на комментарий в issue $ISSUE репозитория $GITHUB_REPOSITORY. Прочитай issue командой gh issue view и опубликуй ответ командой gh issue comment. Комментарий: $COMMENT"
```

Условие `if:` пропускает только комментарии не от ботов, оставленные владельцем, участником или приглашённым соавтором репозитория, и только с командой `/oc`. Без этого фильтра любой посторонний комментарий запускал бы агента за ваш счёт. Текст комментария передаётся через переменную окружения `COMMENT`, а не вставляется в команду напрямую, чтобы чужой текст не превратился в команду оболочки. Переменная `OPENCODE_CONFIG_CONTENT` запрещает агенту задавать вопросы, потому что на сервере GitHub ответить на них некому. Агент публикует ответ сам командой `gh issue comment` с токеном `GITHUB_TOKEN`. Права на запись нужны только в задачах (`issues: write`), а OpenCode GitHub App и права `id-token: write` больше не нужны.

События от `GITHUB_TOKEN` не запускают новые воркфлоу. Поэтому ответ агента с командой `/oc` не вызовет агента повторно, а это защищает от бесконечной цепочки запусков. Но если агент должен отправить ветку или открыть пулреквест, на которых запустятся CI и ревью, `GITHUB_TOKEN` не подходит. Для этого выпустите в GitHub [fine-grained personal access token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens) и сохраните его в отдельный секрет, например `AGENT_GITHUB_TOKEN`. Дайте токену доступ только к своему репозиторию и права на чтение и запись для **Contents** и **Pull requests**, больше ничего. Подробнее о том, чем токен воркфлоу отличается от личного, написано в [документации GitHub](https://docs.github.com/en/actions/concepts/security/github_token).

Полный набор воркфлоу лежит в репозитории [opencode-github-workflows](https://github.com/hexlet-components/opencode-github-workflows). Там агент отвечает на `/oc`, разбирает новые задачи, проверяет пулреквесты и раз в неделю проводит аудит, и на вкладке Actions видно, как эти запуски прошли. В этом публичном репозитории агента может вызвать только тот, чей логин записан в переменной `AGENT_USERS`. Если копируете воркфлоу к себе, замените эту проверку условием на владельца репозитория `github.event.comment.user.login == github.repository_owner`.

Модель задаётся флагом `--model`, и от её провайдера зависит имя секрета с ключом. Для `opencode/<модель>` нужен секрет `OPENCODE_API_KEY`, он передан в примере выше. Модели других провайдеров ждут ключ в своей переменной окружения, например `OPENAI_API_KEY` или `ANTHROPIC_API_KEY`.

Секрет добавляется в репозитории на GitHub: **Settings → Secrets and variables → Actions**, кнопка **New repository secret**.

### Ключ для GitHub Actions

**Ключ нужен для любой модели.** Для моделей `opencode/…` вы выпускаете его сами в кабинете OpenCode, для остальных моделей в кабинете провайдера.

1. Откройте [opencode.ai/console](https://opencode.ai/console) и войдите в свой аккаунт.
2. Нажмите на свою почту в правом верхнем углу и выберите **Account**.
3. В блоке **Personal API keys** нажмите **Add API key**.
4. В поле **Workspace** выберите пространство, которое будет платить за запросы агента. По умолчанию там стоит **Personal**, ваш личный аккаунт с бесплатными моделями. Если у вас есть доступ к **Hexlet Students**, выберите это пространство, и запросы пойдут из бюджета курса.
5. В поле **Key name** напишите понятное имя, например `github-actions`.
6. В поле **Expiration** выберите **Custom** и в поле **Days until expiration** укажите, сколько дней вам нужен ключ. Ключ без срока живёт вечно, и про него легко забыть.
7. Нажмите **Create** и сразу скопируйте ключ в секрет `OPENCODE_API_KEY`, кабинет показывает его один раз. Пустой секрет роняет запуск на аутентификации.

Ключ может только получить список моделей и вызвать их от вашего имени. Храните его только в секретах репозитория и не вставляйте в код.

Если проверка в GitHub Actions упала, причину подсказывает ответ OpenCode в логе.

- Ошибка лимита на бесплатной модели означает, что кончился дневной лимит запросов. Повторите запуск позже или переключитесь на платную модель.
- `429 Policy budget exceeded` в пространстве **Hexlet Students** означает, что закончился месячный бюджет. Новый ключ не поможет, потому что все ключи тратят один бюджет. Дождитесь первого числа или напишите куратору.
- «Reconnect OpenCode Console to continue» означает, что вторая версия не приняла ключ из секрета. Выпустите ключ заново по шагам выше и замените значение секрета `OPENCODE_API_KEY`.
- `401` означает, что ключ истёк или отозван. Выпустите новый ключ по шагам выше и замените значение секрета.

Если ключ попал к посторонним, удалите его в блоке **Personal API keys** и выпустите новый. Старый перестаёт работать сразу. Когда вы покидаете пространство **Hexlet Students**, ключи этого пространства отзываются автоматически.

## Если остались вопросы

Студентам с доступом к **Hexlet Students** отвечает куратор. Остальным поможет поддержка: support@hexlet.io.

## Полезные ссылки

[Документация OpenCode](https://opencode.ai/docs/)

[Запуск OpenCode в CI](https://opencode.ai/docs/cli/commands/#ci)

[Пример воркфлоу агента OpenCode](https://github.com/hexlet-components/opencode-github-workflows)
