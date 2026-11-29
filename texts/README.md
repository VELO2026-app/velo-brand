# VELO texts

The VELO wording of the messages a person receives, as the `texts` slot package of
VELO instances (velo `tz-i18n.md` section 7.4; data only, no code).

```
primer-package.yaml   schema: 1, contract: "1.0"
comms/ru.yaml         the message templates, ru
comms/en.yaml         same for en
comms/uk.yaml         same for uk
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
| `email` | `subject`, `body` | plain text; no links (comms composes no HTML) |

- Every human type has all three channels. The chat types `msg.*` are pass-through
  (`{title}`, `{body}`: the messaging engine supplies the words) and have `in_app` and
  `telegram` only.
- E-mail only types: the code letters `login.email_code.<purpose>` (`verify`, `reset`,
  `link`, `sign_in`; the `link` letter names what is linked in `{link_label}`) and the
  notices `account.password_changed`, `account.already_exists`, `account.email_changed`
  (the new address as `{new_address:mask_email}`: `anna.k@example.com` -> `a***@e***.com`),
  `account.telegram_linked`. **These keys are provisional**: velo's contract `texts`
  (BE-268) names the types and their variables, and a rename is a key change here.
- Format: Python `{name}`, no filters. A name velo does not send for the type is printed as
  the placeholder itself, so each type's comment in the sheets lists the variables velo sends
  (from the backend code of 29.11; `{title}`/`{body}` of the request for
  `system.announcement`).
- YAML trap: a value with braces must be quoted. Every string is double-quoted here.
- No domains or links in any text (comms checks profile data for them).
- The telegram `ru` and `en` texts are the ones `comms-profile/templates/` held, word for
  word; `uk` is new (the profile had no uk sheet), as are the `in_app`
  (bell: the words that were written into velo's backend code) and `email` texts.

## Check

Needs comms with `comms validate --profile <velo>/comms-profile --texts <this dir>`
(comms 4.4). The velo CI runs it on the pinned tag.
