# VELO texts

The VELO wording of the messages a person receives and of the interface texts velo keeps
out of its core, as the `texts` slot package of VELO instances (velo `tz-i18n.md` section
7.4; data only, no code).

```
primer-package.yaml   schema: 1, contract: "1.2"
comms/ru.yaml         the message templates, ru
comms/en.yaml         same for en
comms/uk.yaml         same for uk
ui/ru.json            the interface texts velo reads only from a brand, ru (0.7.0 and later)
ui/en.json            same for en
ui/uk.json            same for uk
legal/index.json      the legal documents: id, set, version, date, titles (0.7.10 and later)
legal/<id>/<version>/<lang>.md  their texts
README.md
```

Languages: `ru`, `en`, `uk` -- every language the product has (`primer.yaml` `languages`).
comms (>= 4.4) refuses to start when a language the instance has on lacks a template, so a
language is never left out here.

## What `comms/<lang>.yaml` holds

The form is the one the profile's `templates/<lang>.yaml` had: `{type: {channel: {field: str}}}`.
Since comms 4.4 the velo profile (`comms-profile/`) holds the types only; the words are here.

| channel | fields | notes |
|---|---|---|
| `in_app` | `title`, `body` | the bell; plain text |
| `telegram` | `title`, `body`, `button_text` | `<b>` is the only markup; comms escapes the variables |
| `email` | `subject`, `body` | plain text; no literal links (comms composes no HTML); the one link is `{unsubscribe_url}` |

- Every human type has all three channels. The chat types `msg.*` are pass-through
  (`{title}`, `{body}`: the messaging engine supplies the words) and have `in_app` and
  `telegram` only.
- E-mail only types: `login.email_code` -- the code letter, **one text for all four purposes**
  (`verify`, `reset`, `link`, `sign_in`): comms sends one template of the type for all of them and a
  template cannot branch, so the words are neutral. Its variables are `{code}`, `{expires_minutes}`
  and `{link_label}` (empty except for a link, otherwise "Telegram @anna": it stands on its own
  line under the code); and the account notices `account.exists`, `account.password_changed`,
  `account.telegram_linked` (`{telegram_label}`) -- velo's own types (BE-271, BE-272), their ru and en
  words are the profile's -- and `account.email_changed` (the new address as
  `{new_address:mask_email}`: `anna.k@example.com` -> `a***@e***.com`), the one velo does not send yet
  (BE-270): its key is the one FE-280 names, the rest of its form is still to be confirmed with the
  contract `texts` (BE-268).
- Format: Python `{name}`, no filters. A name velo does not send for the type is printed as
  the placeholder itself, so each type's comment in the sheets lists the variables velo sends
  (from the backend code of 29.11; `{title}`/`{body}` of the request for
  `system.announcement`).
- YAML trap: a value with braces must be quoted. Every string is double-quoted here.
- No domains or literal links in any text (comms checks profile data for them); the one link is the
  variable `{unsubscribe_url}` of the mailings, below.
- Mailings: the e-mail of `system.announcement`, `school.practice_published`, `prompt.leave_review`,
  `prompt.leave_feedback` and `prompt.rate_support` ends with a line that links to the app's notification settings,
  `Unsubscribe from emails like this: {unsubscribe_url}` (ru and uk the same, in their words). `{unsubscribe_url}` is velo's
  variable (BE-276: `<app>/open/notification_settings`); no other type has it, and `in_app` and `telegram` do not
  use it.
- The telegram `ru` and `en` texts are the ones `comms-profile/templates/` held, word for
  word; `uk` is new (the profile had no uk sheet), as are the `in_app`
  (bell: the words that were written into velo's backend code) and `email` texts.

## The section `oauth`: the pages of the AI clients' door (comms >= 4.6)

Not a type: the section `oauth` at the end of each sheet holds the texts comms-auth draws on the sign-in and consent
pages of an AI client (comms `deploy/contract/profile.schema.json` `$defs/oauthTexts`; velo BE-358).

- The 15 texts of the page: `title`, `signin_heading`, `signin_telegram`, `signin_email_label`, `signin_email_button`,
  `signin_code_label`, `signin_code_button`, `signin_code_sent`, `signin_retry`, `consent_heading`, `consent_allow`,
  `consent_deny`, `not_in_product`, `nothing_to_grant`, `client_error`; and under `scopes` the text of each right of
  velo's profile (`comms-profile/types.yaml` `oauth.scopes`: `read`, `diary:write`, `bookings:write`), no other --
  comms refuses a text of a right the profile does not declare.
- Every text in every language; plain text (comms escapes it), not blank, no format. `{client}`, the AI client's name,
  may stand in a text of the page alone -- here in `consent_heading`; a text of a right takes no placeholder.
  `signin_retry` shows both after a refused address and after a wrong code.

## `ui/`: the interface texts velo reads only from a brand (0.7.0 and later)

Owner's ruling of 22.12 (velo BE-409): what differs between instances, the interface texts
included, lives in the brands; velo's core keeps its old strings until velo BE-411, and a
new text of a velo delivery is written into the brands only, never into velo's catalogs.
velo lists the keys it reads that way in `frontend/src/locales/brand-keys.json`.

- The form of velo's catalogs (`frontend/src/locales/<lang>/*.json` merged root-wise):
  nested objects, string leaves. The instance serves the folder at `/texts/ui/<lang>.json`
  and the app lays it over its catalogs at start (velo `src/platform/texts.ts`).
- Only keys velo's core does not hold: the gold words of everything else are velo's own
  catalogs, so nothing here re-words them.
- A velo that reads a key and an instance whose package lacks it (an older tag, no
  package) shows the key's path on screen (velo's ruling 26): a velo delivery that adds a
  key here raises velo's pin to the tag that has it.
- velo's `frontend/scripts/validate-texts.mjs` names these keys dead keys -- warnings, 0
  problems: it compares a package with velo's catalogs alone, and these keys are not in
  them by design (until velo BE-411).

The keys (0.7.0, velo BE-409, the translation quotas):

| key | ru | uk | en |
|---|---|---|---|
| `adminScreens.adminSupportDetail.translation.quota` | Не переведено: квота | Не перекладено: квота | Not translated: quota |
| `adminScreens.adminSupportDetail.translation.translate` | Перевести | Перекласти | Translate |
| `console.settings.values.field.support_translation_daily_limit.label` | Переводов сообщений в поддержку в день на человека | Перекладів повідомлень у підтримку на день на людину | Support message translations per person a day |
| `console.settings.values.field.bio_translation_daily_versions.label` | Переводов «О себе» в день на мастера | Перекладів «Про себе» на день на майстра | “About” translations per master a day |

The keys (0.7.0, velo BE-137 and BE-338, a master's education documents). The two of `step3` are in the core of a velo
before BE-137, which drops them:

| key | ru | uk | en |
|---|---|---|---|
| `console.settings.values.field.education_document_required.label` | Документ об образовании обязателен в заявке | Документ про освіту обов'язковий у заявці | Education document required in the application |
| `console.settings.values.field.education_documents_public.label` | Клиенты видят проверенные документы об образовании | Клієнти бачать перевірені документи про освіту | Clients see verified education documents |
| `masterScreens.masterApply.step3.privacyNote` | Дипломы и сертификаты проверяет администратор. Проверенные документы могут быть показаны клиентам в вашем профиле. | Дипломи та сертифікати перевіряє адміністратор. Перевірені документи можуть бути показані клієнтам у вашому профілі. | An administrator checks diplomas and certificates. Verified documents may be shown to clients in your profile. |
| `masterScreens.masterApply.step3.docsConsent` | Я даю согласие на обработку загруженных документов для проверки и на показ проверенных документов клиентам | Я даю згоду на обробку завантажених документів для перевірки та на показ перевірених документів клієнтам | I consent to the processing of the uploaded documents for verification and to showing the verified documents to clients |
| `masterScreens.masterApply.document.title` | Название | Назва | Title |
| `masterScreens.masterApply.document.institution` | Учебное заведение | Навчальний заклад | Educational institution |
| `masterScreens.masterApply.document.year` | Год | Рік | Year |
| `masterScreens.masterApply.document.remove` | Удалить документ: {name} | Видалити документ: {name} | Delete the document: {name} |
| `masterScreens.masterApply.document.required` | Загрузите диплом или сертификат | Завантажте диплом або сертифікат | Upload a diploma or a certificate |
| `masterScreens.masterApply.document.fillCaption` | Укажите название, учебное заведение и год | Вкажіть назву, навчальний заклад і рік | Fill in the title, the institution and the year |
| `masterScreens.masterApply.document.wrongYear` | Проверьте год | Перевірте рік | Check the year |
| `masterScreens.masterApply.document.wrongFile` | Подойдёт файл PDF, JPEG или PNG | Підійде файл PDF, JPEG або PNG | The file must be a PDF, a JPEG or a PNG |
| `masterScreens.masterApply.document.tooLarge` | Файл больше 10 МБ | Файл більший за 10 МБ | The file is larger than 10 MB |
| `masterScreens.masterApply.document.tooMany` | Можно загрузить не больше 20 документов | Можна завантажити не більше 20 документів | You can upload at most 20 documents |
| `masterScreens.masterApply.document.failed` | Не получилось. Попробуйте ещё раз | Не вийшло. Спробуйте ще раз | That did not work. Please try again |

The keys (0.7.1, velo FE-197, the call screen of a practice on meet): the whole group `user.screens.meetCall`, 76 keys (two of
them, `end.replaced`, since 0.7.3; the three of `entry` left with 0.7.22).
`{n}` is how many people are in the call, `{name}` a person's name, `{time}` when the entry opens.

The keys (0.7.2, velo FE-405 and FE-406, the screens that show the documents):

| key | ru | uk | en |
|---|---|---|---|
| `education.title` | Образование и сертификаты | Освіта та сертифікати | Education and certificates |
| `education.status.verified` | Проверено | Перевірено | Verified |
| `education.status.onReview` | На проверке | На перевірці | On review |
| `education.mine.list` | Ваши документы | Ваші документи | Your documents |
| `education.mine.none` | Документов пока нет. | Документів ще немає. | No documents yet. |
| `education.mine.support` | Изменить или добавить документ → Поддержка | Змінити або додати документ → Підтримка | Change or add a document → Support |
| `education.mine.hint.none` | Дипломы и сертификаты проверяет администратор. | Дипломи та сертифікати перевіряє адміністратор. | Diplomas and certificates are checked by an administrator. |
| `education.mine.hint.review` | Администратор проверяет ваши документы. | Адміністратор перевіряє ваші документи. | An administrator is checking your documents. |
| `education.mine.hint.verified` | Все документы проверены. Они могут быть показаны клиентам в вашем профиле. | Усі документи перевірено. Їх можуть бачити клієнти у вашому профілі. | All your documents are verified. They may be shown to clients in your profile. |
| `education.mine.hint.partial` | Часть документов проверена и может быть показана клиентам в вашем профиле. Остальные ещё проверяет администратор. | Частину документів перевірено, її можуть бачити клієнти у вашому профілі. Решту ще перевіряє адміністратор. | Some of your documents are verified and may be shown to clients in your profile. An administrator is still checking the rest. |
| `education.viewer.slides` | Документы | Документи | Documents |
| `education.viewer.gone` | Документ больше недоступен | Документ більше недоступний | This document is no longer available |
| `education.viewer.unreadable` | Не получилось показать файл: он повреждён или защищён паролем | Не вдалося показати файл: він пошкоджений або захищений паролем | The file cannot be shown: it is damaged or protected with a password |
| `education.admin.none` | Документов пока нет. | Документів ще немає. | No documents yet. |
| `education.admin.add` | Добавить документ | Додати документ | Add a document |
| `education.admin.verify` | Отметить проверенным | Позначити перевіреним | Mark as verified |
| `education.admin.unverify` | Снять отметку | Зняти позначку | Remove the mark |
| `education.admin.pickFile` | Выбрать файл | Вибрати файл | Choose a file |
| `education.admin.replace` | Заменить файл | Замінити файл | Replace the file |
| `education.admin.replacing` | Новый файл вместо «{name}» | Новий файл замість «{name}» | A new file in place of “{name}” |
| `education.admin.removeConfirm` | Удалить документ «{name}»? Файл не восстановить. | Видалити документ «{name}»? Файл не можна буде відновити. | Delete the document “{name}”? The file cannot be restored. |

The keys (0.7.5, velo FE-515, the comment of a request to change methods):

| key | ru | uk | en |
|---|---|---|---|
| `user.screens.editProfile.methods.comment.label` | Комментарий для администратора (необязательно) | Коментар для адміністратора (необов’язково) | Comment for the administrator (optional) |
| `user.screens.editProfile.methods.comment.placeholder` | Например, какое обучение вы прошли | Наприклад, яке навчання ви пройшли | For example, the training you have completed |

The keys (0.7.6, velo FE-456, a company's invite link and QR code in the console):

| key | ru | uk | en |
|---|---|---|---|
| `console.companies.invite.title` | Ссылка-приглашение | Посилання-запрошення | Invite link |
| `console.companies.invite.hint` | По ссылке или QR в компанию вступают сотрудники и их близкие. | За посиланням або QR до компанії вступають співробітники та їхні близькі. | Employees and their families join the company by the link or the QR code. |
| `console.companies.invite.frozen` | Компания заморожена: пока вступить по ссылке нельзя. | Компанію заморожено: поки що вступити за посиланням не можна. | The company is frozen: nobody can join by the link for now. |
| `console.companies.invite.copy` | Скопировать ссылку | Скопіювати посилання | Copy link |
| `console.companies.invite.copyFailed` | Не удалось скопировать. Выделите ссылку на карточке | Не вдалося скопіювати. Виділіть посилання на картці | Could not copy. Select the link on the card |
| `console.companies.invite.download` | Скачать QR | Завантажити QR | Download QR |
| `console.companies.invite.downloadFailed` | Не удалось скачать QR | Не вдалося завантажити QR | Could not download the QR code |
| `console.companies.invite.change` | Сменить ссылку | Змінити посилання | Change link |
| `console.companies.invite.changeConfirm` | Старая ссылка и QR перестанут работать. Кто уже вступил, останется в компании. | Старе посилання та QR перестануть працювати. Хто вже вступив, залишиться в компанії. | The old link and QR code will stop working. Everyone who has already joined stays in the company. |
| `console.companies.invite.changed` | Ссылка изменена | Посилання змінено | Link changed |
| `console.companies.invite.changeFailed` | Не удалось сменить ссылку | Не вдалося змінити посилання | Could not change the link |

The keys (0.7.7, velo FE-518, the document of a request to change methods), under `user.screens.editProfile.methods.document`:

| key | ru | uk | en |
|---|---|---|---|
| `add` | Приложить документ | Додати документ | Attach a document |
| `title` | Документ к заявке (необязательно) | Документ до заявки (необов’язково) | Document for the request (optional) |
| `hint` | Диплом или сертификат: PDF, JPEG или PNG, до 10 МБ. Администратор увидит его вместе с заявкой. | Диплом або сертифікат: PDF, JPEG або PNG, до 10 МБ. Адміністратор побачить його разом із заявкою. | A diploma or a certificate: PDF, JPEG or PNG, up to 10 MB. The administrator will see it with the request. |
| `none` | Без документа | Без документа | No document |
| `upload` | Загрузить файл | Завантажити файл | Upload a file |
| `remove` | Удалить выбранный документ | Видалити вибраний документ | Delete the chosen document |
| `consentRequired` | Дайте согласие на обработку документов | Дайте згоду на обробку документів | Give your consent to the processing of the documents |

The keys (0.7.8, velo FE-484, the admins' note about an employee of a company):

| key | ru | uk | en |
|---|---|---|---|
| `console.companies.employees.note.label` | Заметка | Нотатка | Note |
| `console.companies.employees.note.edit` | Изменить заметку | Змінити нотатку | Edit note |
| `console.companies.employees.note.editName` | Изменить заметку: {name} | Змінити нотатку: {name} | Edit note: {name} |
| `console.companies.employees.note.placeholder` | Например: Близкий — Иван Петров | Наприклад: Близький — Іван Петров | For example: Relative of Ivan Petrov |
| `console.companies.employees.note.erase` | Стереть | Стерти | Erase |
| `console.companies.employees.note.eraseConfirm` | Стереть заметку? Вернуть её не получится. | Стерти нотатку? Повернути її не вийде. | Erase the note? It cannot be brought back. |
| `console.companies.employees.note.saved` | Заметка сохранена | Нотатку збережено | The note is saved |
| `console.companies.employees.note.erased` | Заметка стёрта | Нотатку стерто | The note is erased |
| `console.companies.employees.note.failed` | Не удалось сохранить заметку | Не вдалося зберегти нотатку | Could not save the note |
| `console.companies.employees.search` (over velo's own) | Имя, почта или заметка | Ім’я, пошта або нотатка | Name, email or note |

The keys (0.7.22, velo BE-422, the calls of any service: the option, the move of a meeting to the next service, a meeting with no
place, a meeting this version of the app cannot open):

| key | ru | uk | en |
|---|---|---|---|
| `user.screens.practiceMove.action` | Перенести встречу | Перенести зустріч | Move the meeting |
| `user.screens.practiceMove.lostTitle` | Видеосвязь не работает | Відеозв’язок не працює | The video call is not working |
| `user.screens.practiceMove.wait` | Подождать ещё | Зачекати ще | Wait a little longer |
| `user.screens.practiceMove.askTitle` | Перенести встречу на другой сервис? | Перенести зустріч на інший сервіс? | Move the meeting to another service? |
| `user.screens.practiceMove.askText` | Участники получат уведомление и войдут на новую встречу. Вернуться на эту не получится. | Учасники отримають сповіщення і зайдуть на нову зустріч. Повернутися на цю не вийде. | Participants will be notified and join the new meeting. There is no way back to this one. |
| `user.screens.practiceMove.busy` | Сейчас все места заняты. Попробуйте через минуту | Зараз усі місця зайняті. Спробуйте за хвилину | All places are taken right now. Try again in a minute |
| `user.screens.practiceMove.inProgress` | Практика уже переносится. Повторите через минуту | Практику вже переносять. Повторіть за хвилину | The practice is already being moved. Try again in a minute |
| `user.screens.practiceMove.failed` | Перенести не получилось. Проверьте интернет и повторите | Перенести не вдалося. Перевірте інтернет і повторіть | Could not move the practice. Check your internet connection and try again |
| `user.screens.practiceMove.refused` | Перенести эту практику уже нельзя | Перенести цю практику вже не можна | This practice can no longer be moved |
| `user.screens.practiceMove.mayCome` | Если связь не вернётся, мастер перенесёт встречу. Мы пришлём уведомление. | Якщо зв’язок не повернеться, майстер перенесе зустріч. Ми надішлемо сповіщення. | If the connection does not come back, the master will move the meeting. We will notify you. |
| `user.screens.practiceMove.moved.title` | Практика продолжится на новой встрече | Практика продовжиться на новій зустрічі | The practice continues in a new meeting |
| `user.screens.practiceMove.moved.text` | Нажмите «Войти», и вы снова будете вместе. | Натисніть «Увійти», і ви знову будете разом. | Press “Join” to be together again. |
| `user.screens.practiceLive.unknownCall.title` | Обновите приложение | Оновіть застосунок | Update the app |
| `user.screens.practiceLive.unknownCall.text` | Эта встреча открывается только в новой версии. Закройте приложение и откройте его снова. | Ця зустріч відкривається лише в новій версії. Закрийте застосунок і відкрийте його знову. | This meeting opens only in the new version. Close the app and open it again. |
| `masterScreens.masterDashboard.meetingNoPlace` | На это время все места для встреч заняты. Повторите позже или смените время | На цей час усі місця для зустрічей зайняті. Повторіть пізніше або змініть час | All meeting places are taken at this time. Try again later or change the time |
| `console.practices.detail.meeting.status.no_place` | Нет места | Немає місця | No place |
| `console.practices.detail.meeting.status.replaced` | Заменена | Замінена | Replaced |
| `console.practices.detail.meeting.status.moved` | Перенесена | Перенесена | Moved |
| `console.settings.instance.option.stream.title` | Видеозвонки | Відеодзвінки | Video calls |
| `console.settings.instance.option.stream.hint` | Встречи практик внутри приложения | Зустрічі практик усередині застосунку | Practice meetings inside the app |

### `ui/`: the screen of a legal document (velo FE-194)

The texts of the documents themselves are in `legal/`, below.

| key | ru | uk | en |
|---|---|---|---|
| `legal.viewer.label` | Документ | Документ | Document |
| `legal.viewer.meta` | Версия {version} · Действует с {date} | Версія {version} · Діє з {date} | Version {version} · Effective from {date} |
| `legal.viewer.sample` | Пример документа | Приклад документа | Sample document |
| `legal.viewer.newVersion` | Новая версия | Нова версія | New version |
| `legal.viewer.newVersionSample` | Новая версия · пример | Нова версія · приклад | New version · sample |
| `legal.viewer.failed` | Не удалось открыть документ | Не вдалося відкрити документ | Could not open the document |
| `legal.viewer.failedHint` | Проверьте подключение к интернету. | Перевірте підключення до інтернету. | Check your internet connection. |
| `legal.viewer.unavailable` | Документ пока недоступен | Документ поки недоступний | The document is not available yet |
| `legal.viewer.unavailableHint` | Попробуйте ещё раз позже. | Спробуйте ще раз пізніше. | Try again later. |

### `ui/`: the consent to the legal documents (velo FE-195)

`legal.consent` is the list with its consent, `legal.signUp` the step of the sign-up around it.

| key | ru | uk | en |
|---|---|---|---|
| `legal.consent.accept` | Я принимаю все документы | Я приймаю всі документи | I accept all the documents |
| `legal.consent.version` | Версия {version} | Версія {version} | Version {version} |
| `legal.consent.newVersion` | Новая версия {version} | Нова версія {version} | New version {version} |
| `legal.consent.updated` | Документ обновился.<br>Подтвердите согласие ещё раз. | Документ оновився.<br>Підтвердьте згоду ще раз. | A document has changed.<br>Confirm your consent again. |
| `legal.consent.empty` | Список документов пуст | Список документів порожній | The list of documents is empty |
| `legal.consent.failed` | Документы не загрузились | Документи не завантажилися | The documents did not load |
| `legal.consent.saveFailed` | Согласие не сохранилось. Попробуйте ещё раз. | Згода не збереглася. Спробуйте ще раз. | Your consent was not saved. Try again. |
| `legal.signUp.section` | Регистрация | Реєстрація | Registration |
| `legal.signUp.title` | Документы | Документи | Documents |
| `legal.signUp.hint` | Ознакомьтесь с документами и подтвердите согласие, чтобы завершить регистрацию. | Ознайомтеся з документами й підтвердьте згоду, щоб завершити реєстрацію. | Read the documents and confirm your consent to finish signing up. |
| `legal.signUp.hintEmail` | Чтобы завершить регистрацию по почте, ознакомьтесь с документами и подтвердите согласие. | Щоб завершити реєстрацію поштою, ознайомтеся з документами й підтвердьте згоду. | To finish signing up by email, read the documents and confirm your consent. |
| `legal.signUp.continue` | Продолжить | Продовжити | Continue |

### `ui/`: the master's legal documents in the application (velo FE-196)

| key | ru | uk | en |
|---|---|---|---|
| `masterScreens.masterApply.legal.title` | Документы мастера | Документи майстра | The master's documents |
| `masterScreens.masterApply.legal.required` | Чтобы продолжить, примите документы мастера. | Щоб продовжити, прийміть документи майстра. | To continue, accept the master's documents. |

## `legal/`: the legal documents

What a person accepts when signing up (the set `user`) and a master in the application (the set `master`). velo shows
the texts as they are and records each consent: who, which document, which version, in which language, when (velo BE-225).

| id | set | ru | uk | en |
|---|---|---|---|---|
| `terms` | user | Условия использования | Умови використання | Terms of Use |
| `privacy` | user | Политика конфиденциальности | Політика конфіденційності | Privacy Policy |
| `master-agreement` | master | Соглашение с мастером | Угода з майстром | Agreement with the Master |

Version `0.1` is a temporary line in every one until the lawyer's texts come.
A version below `1.0` is a draft: velo marks its text as a sample (`legal.viewer.sample` in `ui/`, velo FE-194). The
lawyer's first text comes as `1.0`.

- `index.json` names the documents: `id` (a-z, 0-9, "-"), `set`, `version` (`X.Y`), `effective_from`, a `title` per
  language. `<id>/<version>/<lang>.md` is the text: Markdown, no HTML, no images, one for every sheet of `comms/`.
- **A new version**: a new folder, the new `version` and `effective_from` in the index, the old folder deleted. A text is
  never changed under a version that was released: the consents name the version.

## Check

Needs comms with `comms validate --profile <velo>/comms-profile --texts <this dir>`
(comms 4.4). The velo CI runs it on the pinned tag. `ui/`: `node
frontend/scripts/validate-texts.mjs <this dir>` from a velo checkout -- 0 problems.
