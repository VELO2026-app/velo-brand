# Changelog

## 0.7.37 (prepared; the tag waits for the owner)

BE-348 (https://linear.app/velo-space/issue/BE-348): **the reminder three days before a practice: to the participant, with the
moment until which he may cancel for nothing, and to the master of a practice somebody is booked on.** `texts/comms/` alone;
`skin/`, `texts/ui/`, `texts/legal/` and `seeds/` are untouched.

- `texts/comms/{ru,uk,en}.yaml`, three new types, each in `in_app`, `telegram` and `email`:
  - `booking.reminder_3d` (`practice_title`, `master_name`, `scheduled_at`, `free_cancel_until`) -- «Практика через 3 дня» / «Практика через 3 дні» /
    “Practice in 3 days”. The words of the reminder of 24 hours and one line more, in every channel: «Отменить бесплатно можно до
    {free_cancel_until}.» / «Скасувати безкоштовно можна до {free_cancel_until}.» / “You can cancel free of charge until
    {free_cancel_until}.”
  - `booking.reminder_3d_past_deadline` (the same without `free_cancel_until`) -- the same title and words without that line: for an
    instance whose deadline of a free cancellation is over three days before.
  - `practice.master_reminder_3d` (`practice_title`, `scheduled_at`) -- «Ваша практика через 3 дня» / «Ваша практика через 3 дні» / “Your practice in 3 days”.
- The buttons are the ones of the other reminders.
- Checked with velo's `backend/scripts/check_comms_texts.py` of the BE-348 branch and with `comms validate` v4.6.1: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) in the commit of BE-348, and the
  instance's passport takes this tag together with that velo: comms refuses a profile type without a template and a
  template of a type the profile does not declare. No pin is raised to this tag before that commit.

## 0.7.36 (prepared; the tag waits for the owner)

FE-560 (https://linear.app/velo-space/issue/FE-560), DSGN-83: **the words of the meeting host's music panel and of the status
card above the people.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

All keys are under `user.screens.meetCall.music.` in `texts/ui/{ru,uk,en}.json`.

- New, 37 keys: `collapse`, `intro`, `fileTitle`, `filePhone`, `fileComputer`, `tabText`, `fileLength`, `connected`,
  `notYet`, `change`, `tip.{lead,windowTitle,windowText,orderTitle,orderText}`, `pickTab`, `pickTabAgain`, `sending`,
  `pausedStatus`, `mutedStatus`, `checkSound`, `silentTitle`, `problemTitle.{denied,noSound,unreadable,ended}`,
  `unsupportedTitle`, `unsupportedText`, `strip.{off,live,stopped,lost,muted,noSound}`, `hears.{voice,both,none}`.
- Reworded, 10 keys: `repeat`, `volume`, `tab`, `tabControls`, `paused`, `silent`,
  `problem.{denied,noSound,unreadable,ended}`. The four `problem` lines now say what to do; what happened is in the new
  `problemTitle`.
- Kept: `otherFile`, `tabHint`, `headphones`. A velo with FE-560 reads them no more, an older one does.
- **Order of release.** Tag, then the pin in velo (`.github/brand-skins.json`), then the velo pull request of FE-560, or
  both in one release. A velo with FE-560 over an older tag shows the paths of the new keys in place of words. A velo
  without FE-560 over this tag shows the reworded lines in its old panel, where the four `problem` lines have no title.
- **Passports.** The pin only rules velo's CI. An instance takes its words from the package of its passport (velo
  `docs/delivery.md`): move each passport to this tag no later than the release of FE-560.

## 0.7.35 (prepared; the tag waits for the owner)

FE-559 (https://linear.app/velo-space/issue/FE-559): **the refusal of a curator or an admin who creates a practice for a
master while the master's own draft holds that title and time.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `errors.practice_exists_as_draft`.
- **Order of release.** The velo pull request of FE-559 and this tag need no order: a velo that reads the code over an
  older tag shows its generic failure. The words appear once velo raises its pin (`.github/brand-skins.json`) to this tag.

## 0.7.34 (prepared; the tag waits for the owner)

FE-558 (https://linear.app/velo-space/issue/FE-558), DSGN-66: **the label of the light (secondary) button gets its own colour,
`#334d6e`**, 6.05:1 on the button's fill over white in place of 4.16:1. `skin/` alone; `texts/` and `seeds/` are untouched.

- `skin/tokens/skin.tokens.json`: `velo.button.secondary.text`.
- `skin/primer-package.yaml`: contract `2.13`.
- **Order of release.** The velo pull request of FE-558 merges first (it reads contract 2.13 and knows the token), then this
  one is tagged by the owner, then velo raises its pin (`.github/brand-skins.json`). A velo of an older contract refuses
  this package.

## 0.7.33 (prepared; the tag waits for the owner)

FE-387 (https://linear.app/velo-space/issue/FE-387): **the sessions a company pays for its employee: what is left on the
profile, and who pays on the practice page, in the booking window and on the waitlist screen.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.companySessions.*` and
  `user.screens.companyDue.*`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-387 merges: a velo that reads these keys over an older tag shows the key's path in place of the words.

## 0.7.31 (prepared; the tag waits for the owner)

FE-553 (https://linear.app/velo-space/issue/FE-553) and FE-554 (https://linear.app/velo-space/issue/FE-554): **"Check-in" is
spelled one way in the ru and uk texts, and the refusal of a taken slot in a series is true at creation too.**
`texts/ui/`, `texts/comms/` and `seeds/` change; `skin/` and `texts/legal/` are untouched.

- `texts/ui/{ru,uk}.json`: `user.screens.checkin.sentNote`.
- `texts/comms/{ru,uk}.yaml`: the title and the subject of `practice.checkin_received`.
- `texts/ui/{ru,uk,en}.json`: `errors.series_slot_taken`. velo refuses with this code both when a series is created and when
  it is published, so the words no longer say "was not published".
- `seeds/demo.json`: the title of one practice and the description of one draft. A seed run without reset, over an instance
  that already holds the old title, adds a second practice under the new one (seed.py finds a practice by master and title).
- **Order of release.** No new key and no new contract: the tag first, then velo raises its pin
  (`.github/brand-skins.json`). The velo pull request of FE-553 changes the core's own catalogs and needs no tag to build.

## 0.7.30 (prepared; the tag waits for the owner)

FE-555 (https://linear.app/velo-space/issue/FE-555): **the word for a card in the payout queue of the web console.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.finance.withdrawals.card`. velo puts the mask and the
  last four digits of the card after the word.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-555 merges: a velo that reads the key over an older tag shows the key's path in place of the word; the digits stay.

## 0.7.29 (prepared; the tag waits for the owner)

FE-550 (https://linear.app/velo-space/issue/FE-550): **the words of the input limits on the psychologist's screens** (a text
over its limit, a promo code that is too short, an avatar link that is not https). `texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/` and `seeds/` are
untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `common.fieldTooLong` (`{have}`, `{max}`),
  `masterScreens.masterNewPromocode.validation.codeTooShort` (`{min}`), `user.screens.schoolPage.edit.avatarLinkInvalid`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-550 merges: a velo that reads the keys over an older tag shows the key's path in place of the words.

## 0.7.28 (prepared; the tag waits for the owner)

FE-550 (https://linear.app/velo-space/issue/FE-550): **the words under an emptied first name on the profile edit screen.**
`texts/ui/` alone; `skin/`, `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.editProfile.firstNameRequired`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), then the velo pull request of
  FE-550 merges: a velo that reads the key over an older tag shows the key's path under an emptied first name.

## 0.7.27 (prepared; the tag waits for the owner)

FE-547 (https://linear.app/velo-space/issue/FE-547): **the words of the host's background music on the call screen of a practice.**
`texts/ui/` alone; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.music.` `title`, `forAll`, `start`, `stop`,
  `stopShort`, `pause`, `resume`, `repeat`, `volume`, `file`, `otherFile`, `tab`, `tabPicked`, `tabHint`, `tabControls`,
  `headphones`, `paused`, `notHeard`, `silent`, `problem.` `denied`, `noSound`, `unreadable`, `ended`, `failed`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) together with the screen that reads
  the keys: a velo that reads them over an older tag shows the keys' paths in the host's call.

## 0.7.26 (prepared; the tag waits for the owner)

FE-548 (https://linear.app/velo-space/issue/FE-548): **whether the microphone and the camera are on, under their buttons on
the call screen.** `texts/ui/` alone; `skin/` is the 0.6.12 one (contract `2.11`),
`texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.` `deviceOn`, `deviceOff`.
- `texts/ui/uk.json`: `user.screens.meetCall.devicesShort` gets a soft hyphen. The name is the longest under the buttons
  of a phone and takes two lines there.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`), and only then is the velo PR of
  FE-548 merged: with the tag 0.7.25 or older the call screen shows the key path in place of the word.

## 0.7.25 (prepared; the tag waits for the owner)

FE-546 (https://linear.app/velo-space/issue/FE-546): **the words that stand in the Check-in button's place once the check-in
is sent.** `texts/ui/` alone; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.checkin.sentNote`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) together with the screens that read
  the key: a velo that reads it over the tag 0.7.24 or older shows the key's path on a practice with a sent check-in.

## 0.7.24 (prepared; the tag waits for the owner)

FE-536 (https://linear.app/velo-space/issue/FE-536): **the words of four new refusals: a slot already taken by another of the
master's practices, and two refused renames in the admin's catalog.** `texts/ui/` alone; `skin/` is the 0.6.12 one (contract `2.11`),
`texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `errors.` `practice_slot_taken`, `series_slot_taken`,
  `taxonomy_label_taken`, `taxonomy_label_separator`.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). With the tag 0.7.23 or older the
  screen shows its own general phrase of the failed action, as before.

## 0.7.23 (prepared; the tag waits for the owner)

FE-522 (https://linear.app/velo-space/issue/FE-522): **the words of the connected stream services on the admin's "instance"
tab.** `texts/ui/` alone; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/`, `texts/legal/` and `seeds/` are untouched.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.instance.streams.` `title`, `main`, `reserve`,
  `connected`, `full`, `load` (`{now}`, `{limit}`), `loadNoLimit` (`{now}`), `problems`, `empty`. The practices counted are
  those running on a service now.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) in the pull request of FE-522. With
  an older tag the card shows the keys' paths.

## 0.7.22 (prepared; the tag waits for the owner)

BE-422 (https://linear.app/velo-space/issue/BE-422): **the calls of a practice name no service: the words of the option `stream` and of a
meeting moved to the next one.** `texts/ui/`, `texts/comms/`; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one; `seeds/` changes in its
comments alone.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.instance.option.stream.` `title`, `hint`;
  `user.screens.practiceMove.` `action`, `lostTitle`, `wait`, `askTitle`, `askText`, `busy`, `inProgress`, `failed`, `refused`,
  `mayCome`, `moved.title`, `moved.text`; `user.screens.practiceLive.unknownCall.` `title`, `text` (a meeting this version of the
  app cannot open); `masterScreens.masterDashboard.meetingNoPlace`; `console.practices.detail.meeting.status.` `no_place`,
  `replaced`, `moved`.
- Removed: `console.settings.platform.*`, `console.settings.instance.option.meet.*`, `user.screens.meetCall.move.*`,
  `user.screens.meetCall.end.moved.*`, `user.screens.meetCall.entry.*` -- what read them is gone with BE-422.
- `texts/comms/{ru,uk,en}.yaml`: three types under new names and words, the same variables and buttons:
  `practice.meeting_moved` (to every person booked), `practice.meeting_moved_admins`, `practice.service_busy_admins` (to the admins).
- `README.md`, `CHANGELOG.md`, `texts/README.md`, `skin/README.md`: the services are not named.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) in the commit of BE-422, and the
  instance's passport takes this tag together with that velo: comms refuses a profile type without a template and a
  template of a type the profile does not declare.

## 0.7.21 (prepared; the tag waits for the owner)

FE-519 (https://linear.app/velo-space/issue/FE-519): **the words of the late cancellations and moves on the admin's card of a practice.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.practices.detail.lateChanges.title` (the card of what the
  master cancelled or moved past the deadline), `.cancelled` and `.moved` (the action of one entry). No key of before is
  changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-519 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-519 the
  three keys are dead keys, nothing on screen changes. The velo of FE-519 with an older tag shows the keys' paths in the
  card, which is there only for a practice with a late change.

## 0.7.20 (prepared; the tag waits for the owner)

FE-369 (https://linear.app/velo-space/issue/FE-369): **two words of the masters' invite links in the console.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.masters.invites.expired` (a link that ran out) and
  `console.masters.invites.until` (takes `{date}`: the last day of an open one). No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-369 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-369 the
  two keys are dead keys, nothing on screen changes. The velo of FE-369 with an older tag shows the keys' paths beside
  the open and the expired links of the tab "Invitations" of the console's masters.

## 0.7.19 (prepared; the tag waits for the owner)

FE-447 (https://linear.app/velo-space/issue/FE-447): **the words of a practice closed to the viewer: whose it is and how to
get in.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.practiceClosed.` `title`, `students` and `group` (both
  take `{name}`, the master's name in the nominative).
- Changed: `user.screens.practiceUnavailable.text`, until now the core's own words. It stands for a plain 404: a one-on-one
  session, a block, a deleted practice. It no longer advises to ask the master for an invitation (that is what a closed practice
  says now), and stays true while `closed_practice_reveals_master` is off.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-447 branch: 0 problems.
- **Order of release.** After 0.7.18 (FE-385). The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo
  without FE-447 the three new keys are dead keys. The velo of FE-447 with an older tag shows the keys' paths on that screen,
  and only where `closed_practice_reveals_master` is on: turn it on after the tag is out.

## 0.7.18 (prepared; the tag waits for the owner)

FE-385 (https://linear.app/velo-space/issue/FE-385): **the words of a late cancellation or move of a booked
practice by its master.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `masterScreens.lateChange.` `notice` (takes `{hours}`), `agreed`,
  `reason`, `reasonHint`, `moveTitle`, `move`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-385 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-385 the
  six keys are dead keys, nothing on screen changes. The velo of FE-385 with an older tag shows the keys' paths in the
  dialogs, and only where `late_master_change_requires_reason` is on: turn it on after the tag is out.

## 0.7.17 (prepared; the tag waits for the owner)

FE-503, FE-504 (https://linear.app/velo-space/issue/FE-503): **the words beside a practice's link, by whom the link lets in.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `masterScreens.masterPracticeDetail.shareLinkHintBooked`,
  `masterScreens.masterPracticeDetail.shareLinkHintOwn`, `masterScreens.shareMessage.ownTitle`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-503 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-503 the
  three keys are dead keys, nothing on screen changes. The velo of FE-503 with an older tag shows the keys' paths under the
  link and in the copied message.

## 0.7.16 (prepared; the tag waits for the owner)

FE-517 (https://linear.app/velo-space/issue/FE-517): **the words of the host's timer in a meet call.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.timer.` `title`, `start`,
  `pause`, `resume`, `reset`, `minutes`, `less`, `more`, `done`, `left`, `paused`, `onlyYou`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-517 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-517
  the keys are dead keys, nothing on screen changes. The velo of FE-517 with an older tag shows the keys' paths on the
  timer of a call.

## 0.7.15 (prepared; the tag waits for the owner)

BE-319, BE-374 (https://linear.app/velo-space/issue/BE-319): **the labels of two switches of the instance's settings.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.values.field.` +
  `late_master_change_requires_reason.label` and `closed_practice_reveals_master.label`. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the BE-319 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without BE-319 the
  two keys are dead keys, nothing on screen changes. The velo of BE-319 with an older tag shows the keys' paths at the two
  switches of the console's settings.

## 0.7.14 (prepared; the tag waits for the owner)

FE-196 (https://linear.app/velo-space/issue/FE-196): **the words of the master's set of legal documents in the
application.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `masterScreens.masterApply.legal.` `title`, `required`. No key of
  before is changed. The rest of the block (its rows, the consent, the failures) has the words of FE-195.
- Checked with velo's `frontend/scripts/validate-texts.mjs`: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`). On a velo without FE-196 the
  two keys are dead keys, nothing on screen changes. The velo of FE-196 with an older tag shows the keys' paths.

## 0.7.13 (prepared; the tag waits for the owner)

FE-195 (https://linear.app/velo-space/issue/FE-195): **the words of the sign-up's step where a person accepts the legal
documents.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the
0.7.4 one, `seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `legal.consent.` `accept`, `version`, `newVersion`, `updated`,
  `empty`, `failed`, `saveFailed` -- the list of the documents with its consent, any form's; `legal.signUp.` `section`,
  `title`, `hint`, `hintEmail`, `continue` -- the step of the sign-up. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-195 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.13`. On a velo without
  FE-195 the twelve keys are dead keys, nothing on screen changes. The velo of FE-195 with an older tag shows the keys'
  paths on the step.

## 0.7.12 (prepared; the tag waits for the owner)

FE-505 (https://linear.app/velo-space/issue/FE-505): **the words of a session that goes on at another service when the call
does not work.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.meetCall.move.` `action`, `lostTitle`, `wait`,
  `askTitle`, `askText`, the word for a busy service, `inProgress`, `failed`, `refused`, `mayCome` -- the question to the host and its
  refusals, and what a participant is told while the call is down; `user.screens.meetCall.end.moved.` `title`, `text` --
  the session went to the other service. No key of before is changed.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-505 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.12`. On a velo without
  FE-505 the twelve keys are dead keys, nothing on screen changes. The velo of FE-505 with an older tag shows the keys'
  paths in the question and in the notice.

## 0.7.11 (prepared; the tag waits for the owner)

FE-194 (https://linear.app/velo-space/issue/FE-194): **the words of the screen that shows a legal document in the app.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/legal/` the 0.7.10 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `legal.viewer.*` -- `label`, `meta`, `sample`, `newVersion`,
  `newVersionSample`, `failed`, `failedHint`, `unavailable`, `unavailableHint`.
- `texts/README.md`: a version of a document below `1.0` is a draft, and velo marks its text as a sample.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-194 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.11`: on a velo without
  FE-194 the keys are dead keys, nothing on screen changes. The velo of FE-194 with an older tag shows the keys' paths on
  the screen of a document.

## 0.7.10 (prepared; the tag waits for the owner)

BE-225 (https://linear.app/velo-space/issue/BE-225): **the legal documents of the instance, temporary texts until the lawyer's.**
`texts/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/ui/` the 0.7.9 one, `texts/comms/` the 0.7.4 one,
`seeds/` the 0.6.5 one.

- `texts/primer-package.yaml`: contract `"1.2"` (it was `"1.0"`).
- `texts/legal/index.json`, new: the documents, each with its id, set (`user` or `master`), version, `effective_from` and
  title in ru, uk and en -- `terms` and `privacy` of the user, `master-agreement` of the master; all of version `0.1`.
- `texts/legal/<id>/<version>/<lang>.md`, new: their texts, nine files, a temporary line each.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of `659a3879` (BE-225): 0 problems.
- **Order of release.** Needs the velo of BE-225: a velo without it reads contract `1.x` up to `1.1` and refuses this
  package before the rollout. The velo of BE-225 takes an older package too, with a warning that there are no documents.
- **A new version of a document** is a new folder and the new `version` in the index; the folder before it goes (one version
  is in force, the texts before it stay in the history of this repository). Consents are recorded by id and version, so a
  text is never changed under a version that was released.

## 0.7.9 (prepared; the tag waits for the owner)

FE-448 (https://linear.app/velo-space/issue/FE-448): **the words of the switch of the meetings' platform.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.7.4 one, `seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.settings.platform.*` -- `title`, `hint`, the names of the
  two platforms, `none`, `moving`, `ask`, `askHint`, `onlyNew`, `newAndScheduled`, `saved`, `failed`. `ask` has the plural forms of its
  language.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-448 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.9`: on a velo without
  FE-448 the keys are dead keys, nothing on screen changes. The velo of FE-448 with an older tag shows the keys' paths on
  the card.

## 0.7.8 (prepared; the tag waits for the owner)

FE-484 (https://linear.app/velo-space/issue/FE-484): **the words of the admins' note about an employee of a company.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.7.4 one, `seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `console.companies.employees.note.*` -- `label`, `edit`,
  `editName`, `placeholder`, `erase`, `eraseConfirm`, `saved`, `erased`, `failed`.
- `texts/ui/{ru,uk,en}.json`, `console.companies.employees.search` over velo's own word: the search of a company's people
  finds by the note too (velo BE-392).
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-484 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.8`. On a velo without
  FE-484 the keys of the note are dead keys; the search field already reads the new hint, and that is true since BE-392.
  The velo of FE-484 with an older tag shows the keys' paths at the note.

## 0.7.7 (prepared; the tag waits for the owner)

FE-518 (https://linear.app/velo-space/issue/FE-518): **the words of the document a master sends with a request to change
methods.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.7.4 one, `seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.editProfile.methods.document.` `add`, `title`,
  `hint`, `none`, `upload`, `remove` and `consentRequired`, the optional document of the profile screen. The caption, the refusals
  and the consent are the application's words (`masterScreens.masterApply`), already here.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-518 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.7`: on a velo without
  FE-518 the seven keys are dead keys, nothing on screen changes. The velo of FE-518 with an older tag shows the keys' paths
  at the document.

## 0.7.6 (prepared; the tag waits for the owner)

FE-456 (https://linear.app/velo-space/issue/FE-456): **the words of a company's invite link and QR code on its card in the
console.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.7.4 one, `seeds/`
the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: 11 keys per language under `console.companies.invite` -- `title`,
  `hint`, `frozen`, `copy`, `copyFailed`, `download`, `downloadFailed`, `change`, `changeConfirm`, `changed`, `changeFailed`.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-456 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.6`: on a velo without
  FE-456 the keys are dead keys, nothing on screen changes. The velo of FE-456 with an older tag shows the keys' paths on
  the card.

## 0.7.5 (prepared; the tag waits for the owner)

FE-515 (https://linear.app/velo-space/issue/FE-515): **the words of the comment a master sends with a request to change
methods.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.7.4 one, `seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, new, in no catalog of velo: `user.screens.editProfile.methods.comment.label` and
  `user.screens.editProfile.methods.comment.placeholder`, the optional field of the profile screen.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-515 branch: 0 problems.
- **Order of release.** The tag first, then velo raises its pin (`.github/brand-skins.json`) to `v0.7.5`: on a velo without
  FE-515 the two keys are dead keys, nothing on screen changes. The velo of FE-515 with an older tag shows the keys' paths
  at the field.

## 0.7.4 (prepared; the tag waits for the owner)

BE-372, BE-407 (https://linear.app/velo-space/issue/BE-372, https://linear.app/velo-space/issue/BE-407): **the label of
the option `meet` and the words of a session moved to the other service.** `texts/` only; `skin/` is the 0.6.12 one (contract `2.11`), `seeds/` the 0.6.5 one; the rest is the 0.7.3 one.

- `texts/ui/{ru,uk,en}.json`, 2 keys per language, which velo's core drops with BE-372 (what differs between instances
  lives in the brands; velo lists the keys in `frontend/src/locales/brand-keys.json`):
  - `console.settings.instance.option.meet.title`: "Meet" in every language;
  - `console.settings.instance.option.meet.hint`: "Встречи практик в Meet" / "Зустрічі практик у Meet" / "Practice meetings in Meet" -- the row of
    the option in the console's instance panel.
- `texts/comms/{ru,uk,en}.yaml`: three new types right after `practice.deleted_by_admin` (68 types and the section
  `oauth` in each sheet; the other 65 types and `oauth` unchanged), each with `in_app` (title, body), `telegram` (title,
  body, button_text) and `email` (subject, body); variables `practice_title`, `master_name`:
  - to every person booked on a session its psychologist moved from meet to the other service:
    that it goes on there, press «Войти» (BE-407's words, the app's button);
  - to the admins: the move was made;
  - to the admins: the move was refused, the other service runs another session.
- Checked with velo's `frontend/scripts/validate-texts.mjs` and `backend/scripts/check_comms_texts.py` of the BE-372
  branch: 0 problems.
- **Order of release.** The tag first. The velo of BE-372 / BE-407 names the three types in its profile, and comms
  refuses to start while a type lacks a template in a language the instance has on: that velo needs this tag (and
  velo's CI job "comms texts" checks its profile against the pinned tag). A velo without BE-372 takes this tag: two
  dead keys (warnings), three templates of types it does not send.

## 0.7.3 (prepared; the tag waits for the owner)

FE-197 (https://linear.app/velo-space/issue/FE-197): **two words of the call screen after its review.** `texts/ui/`
only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.6.8 one, `seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, the group `user.screens.meetCall.end`:
  - `tooEarly.text`: the app no longer enters by itself when the door opens, it goes back to the check of the camera and
    waits for a press; the old words promised the entry;
  - `replaced.title`, `replaced.text`, new: the person came in from another device, and this one was let go.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-197 branch: 0 problems.
- **Order of release.** The tag first, then velo's FE-197 raises its pin (`.github/brand-skins.json`) to `v0.7.3`. A velo
  without FE-197 shows none of these words.

## 0.7.2 (prepared; the tag waits for the owner)

FE-405, FE-406 (https://linear.app/velo-space/issue/FE-405, https://linear.app/velo-space/issue/FE-406): **the words of
the screens that show a master's education documents.** `texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.6.8 one, `seeds/` the 0.6.5 one.

- `texts/ui/{ru,uk,en}.json`, a new root `education`, 21 keys per language, none of them in velo's catalogs:
  - `education.title`, `education.status.*`, `education.mine.*`: the documents screen of the master's profile and the
    section of the client's card;
  - `education.mine.hint.*`: what the statuses mean for the master. The app is not told whether the instance shows the
    documents to clients (`education_documents_public`), so gold says "may be shown to clients": true with the setting on
    and off;
  - `education.viewer.*`: the scan on the whole screen (its slider's name, a document taken back, a file that cannot be
    shown);
  - `education.admin.*`: the card of the console (add, check, replace, delete).
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-405 branch: 0 problems; `education` is named a dead
  key in each language, by design.
- **Order of release.** The tag first: on a velo without FE-405 the keys are dead keys, nothing on screen changes. Then
  velo raises its pin (`.github/brand-skins.json`) to `v0.7.2`. The velo of FE-405 with an older tag shows the keys'
  paths, only where one of the two education settings is on or a master has documents.

## 0.7.1 (prepared; the tag waits for the customer)

FE-197 (https://linear.app/velo-space/issue/FE-197): **the words of the call screen of a practice on meet.**
`texts/ui/` only; `skin/` is the 0.6.12 one (contract `2.11`), `texts/comms/` the 0.6.8 one, `seeds/` the 0.6.5 one. The owner's ruling of 22.12 again: a new text of a velo delivery is written into the brands
only (velo lists the keys in `frontend/src/locales/brand-keys.json`).

- `texts/ui/{ru,uk,en}.json`, the group `user.screens.meetCall`, 77 new keys per language: the check of the camera and
  the microphone, the entry and the wait for the host, the controls and their names for a screen reader, a lost
  connection, leaving and ending for everybody, the end screens (too early, ended, full, too many attempts, changed,
  removed, unavailable, unsupported browser, failed), and the entry block of the practice screen.
  The meeting is a "практика" led by a "мастер", as everywhere in the gold package.
  Nothing names the product behind the calls.
- The words are the frontend's draft: the owner let the screen be made before the designer (23.12); she and the PM may
  change them here, without a delivery of velo.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the FE-197 branch: 0 problems.
- **Order of release.** The tag first: on a velo without FE-197 the keys are dead keys (warnings; the machine takes the
  package), nothing on screen changes. Then velo's FE-197 raises its pin (`.github/brand-skins.json`) to `v0.7.1`. The
  other way round a call screen shows key paths instead of words.

## 0.7.0 (prepared; the tag waits for the customer)

BE-409 (https://linear.app/velo-space/issue/BE-409): **the words of the translation quotas, and the first interface
texts of the gold package.** `texts/` only: `texts/comms/` is the 0.6.8 one, `skin/` the 0.6.12 one (contract `2.11`),
`seeds/` the 0.6.5 one. Owner's ruling of 22.12: what differs between instances, the interface texts included, lives in
the brands; velo's core keeps its old strings until BE-411, and a new text of a velo delivery is written into the brands
only (velo lists such keys in `frontend/src/locales/brand-keys.json`).

- `texts/ui/{ru,uk,en}.json`, new -- a new part of the package, so the minor goes up (as `seeds/` did at 0.5.0). Four
  keys per language, none of them in velo's catalogs:
  - `adminScreens.adminSupportDetail.translation.quota`: "Не переведено: квота" / "Не перекладено: квота" / "Not
    translated: quota" -- the mark of a user's support message over their day's quota, in the admin's feed;
  - `adminScreens.adminSupportDetail.translation.translate`: "Перевести" / "Перекласти" / "Translate" -- the button
    next to it (the admin's own retry; a failed job keeps velo's "Повторить");
  - `console.settings.values.field.support_translation_daily_limit.label`: "Переводов сообщений в поддержку в день на
    человека" / "Перекладів повідомлень у підтримку на день на людину" / "Support message translations per person a
    day";
  - `console.settings.values.field.bio_translation_daily_versions.label`: "Переводов «О себе» в день на мастера" /
    "Перекладів «Про себе» на день на майстра" / "“About” translations per master a day" -- the en "About" in quotes, as
    the console names the field.

  The words were approved by the owner (22.12). No hint for the two settings, as their neighbour
  `transcription_daily_limit` has none.
- `texts/primer-package.yaml`: the comment names `ui/`; `contract: "1.0"` stays (`ui/` is part of contract 1.0).
- `texts/README.md`: the section `ui/`; `README.md`: the layout and the tag.
- Checked with velo's `frontend/scripts/validate-texts.mjs` of the BE-409 branch: 0 problems, 12 warnings -- the four
  keys in each language named dead keys (velo's catalogs do not hold them, by design, until velo BE-411). `texts/comms/`
  is not changed.
- **Order of release.** The tag first: on a velo without BE-409 the keys are dead keys (warnings; the machine takes the
  package), nothing on screen changes. Then velo's BE-409 raises its pin (`.github/brand-skins.json`) and the skinned
  bundle budget's tag (`frontend/bundle-budget.json`) to `v0.7.0`. The instance passport takes this tag together with
  that velo: the velo of BE-409 with an older tag shows the four keys' paths.

BE-137, BE-338 (https://linear.app/velo-space/issue/BE-137, https://linear.app/velo-space/issue/BE-338): **the words of
a master's education documents** -- the diplomas and certificates of the application. `texts/ui/` only, in the same
version.

- `texts/ui/{ru,uk,en}.json`, 15 keys per language:
  - `console.settings.values.field.education_document_required.label` and
    `console.settings.values.field.education_documents_public.label`: the labels of the instance's two settings,
    "Документ об образовании обязателен в заявке" and "Клиенты видят проверенные документы об образовании". No hint;
  - `masterScreens.masterApply.step3.privacyNote` and `masterScreens.masterApply.step3.docsConsent`: the note and the
    consent of step 3 of the application. velo's own words promised an encrypted storage and the deletion of an
    identity document that is no longer asked for (owner's ruling 93); the velo of BE-137 drops them from its core;
  - `masterScreens.masterApply.document.*`, 11 keys: the caption's three fields (title, institution, year), the name of
    the delete button (`{name}` -- the document's title) and the seven messages of the form.

  The words were approved by the owner (22.12).
- Checked with velo's `frontend/scripts/validate-texts.mjs`, the texts of BE-409 included: 0 problems; 21 warnings on
  `deploy-machine` (`4ba0eaec`), 27 on the BE-137 branch -- dead keys, by design. No other key is changed.
- **Order of release.** The same tag. On a velo without BE-137, 13 of the 15 keys are dead keys; the two of `step3` are
  still in its core, so its step 3 shows the new note and consent while the upload is still closed there. Then velo's
  BE-137 needs this tag in its pin (`.github/brand-skins.json`) and in the skinned bundle budget's tag
  (`frontend/bundle-budget.json`); that velo with an older tag shows the keys' paths.

## 0.6.12

FE-496 to FE-502 (https://linear.app/velo-space/issue/FE-496): **seven gold colors of DSGN-19** (the designer's
values, approved by the owner on 22.12). `skin/` only; the contract becomes `2.11`. `texts/` is the 0.6.8 one, `seeds/`
the 0.6.5 one.

- `skin/tokens/skin.tokens.json`, all new:
  - `velo.secondary.text.70` = `rgba(76, 101, 137, 0.7)` (FE-496): the secondary text and dates of the student profile
    and the check-ins. The alpha is written as 0.7, not as hex8 `b2` (178/255 = 0.698), so the value stays the
    designer's one. On white it is 3.12:1, under WCAG AA for small text; the owner knows and approved it.
  - `velo.feedback.danger.text` = `#ad3444` (FE-497): the text of the block notice and the record-deleted notice.
  - `velo.diary.input.bg` = `rgba(98, 122, 156, 0.15)` (FE-498): the fill of the student's input and search fields.
  - `velo.checkin.done.bg` = `rgba(118, 221, 230, 0.3)` (FE-499): the fill of the Done status of a check-in.
  - `velo.checkin.done.text` = `#2f9ea8` (FE-500): the text of the Done status. On white it is 3.19:1, under WCAG AA for
    small text; the owner knows and approved it.
  - `velo.practice.checkins.bg` = `rgba(255, 255, 255, 0.01)` (FE-501): the fill of the Check-ins button of a practice.
  - `velo.friend.badge.bg` = `#feecdb` (FE-502): the fill of the "Friend" badge.

  In velo's core the seven equal existing tokens (`velo.text.secondary`, `velo.danger.text`, `velo.glass.blue.15`,
  `velo.glass.teal.30`, `velo.success.text`, `velo.glass.white.01`, `velo.glass.peach.40`), so a skin that does not set
  them looks as before. velo has no consumer of the seven yet, so the look of the app does not change.
- `skin/primer-package.yaml`: `contract: "2.11"`. velo refuses the tokens under an older minor.
- **Order of release.** A velo before contract `2.11` refuses this package (unknown tokens). The PR of FE-496 in velo
  brings contract `2.11` and raises the pin to this tag in one PR; the instance passports move to this tag after that
  velo is deployed.

## 0.6.11

FE-494, FE-495 (https://linear.app/velo-space/issue/FE-495): **the three-dots menu gets its own border and danger
colors** (the designer's values for DSGN-19, approved by the owner on 21.12). `skin/` only; the contract becomes `2.10`.
`texts/` is the 0.6.8 one, `seeds/` the 0.6.5 one.

- `skin/tokens/skin.tokens.json`: `velo.menu.border` = `#aabedc` (new): the frame and the dividers of the open menu.
  `velo.menu.danger` = `#cf243d` (new): the text and icons of the destructive commands (delete, block); on white it is
  5.29:1. In velo's core the two equal `velo.border` and `velo.danger.text`, so a skin that does not set them looks as
  before. velo does not draw the labelled menu yet, so the look of the app does not change.
- `skin/primer-package.yaml`: `contract: "2.10"`. velo refuses the tokens under an older minor.
- **Order of release.** A velo before contract `2.10` refuses this package (unknown tokens). The PR of FE-495 in velo
  brings contract `2.10` and raises the pin to this tag in one PR; the instance passports move to this tag after that
  velo is deployed.

## 0.6.10 (prepared; the tag waits for the owner)

FE-244 (https://linear.app/velo-space/issue/FE-244): **the secondary text on the light-blue tint holds WCAG AA
contrast** (owner, 21.12: a new token with the designer's value of DSGN-37). `skin/` only; the contract becomes `2.9`.
`texts/` is the 0.6.8 one, `seeds/` the 0.6.5 one.

- `skin/tokens/skin.tokens.json`: `velo.text.on.tint.secondary` = `#506686` (new). velo draws the filter chips at rest,
  the muted badge and the zone id and offset of the picked time zone row in it; on their tint `#e7ebf0` it is 4.89:1
  (`velo.text.secondary` there is 3.92:1). In velo's core the token equals `velo.text.secondary`, so a skin that does
  not set it looks as before.
- `skin/primer-package.yaml`: `contract: "2.9"`. velo refuses the token under an older minor.
- **Order of release.** A velo before contract `2.9` refuses this package (unknown token). The PR of FE-252 in velo
  (#476) brings contract `2.9` and raises the pin to this tag in one PR; the instance passports move to this tag after
  that velo is deployed.

## 0.6.9 (prepared; the tag waits for the owner)

FE-252, FE-244, FE-245 (https://linear.app/velo-space/issue/FE-252): **the golden colors hold WCAG AA contrast**, with
the designer's values of 15.12 in DSGN-37 (https://linear.app/velo-space/issue/DSGN-37), approved by the owner on
21.12. `skin/` only; the contract stays `2.8`. `texts/` is the 0.6.8 one, `seeds/` the 0.6.5 one.

- `skin/tokens/skin.tokens.json`, ten values (text on surface, ratio):
  - `velo.primary` `#627a9c` -> `#60789a`: white on the primary fill (buttons, active chips, segments) 4.52:1.
  - `velo.text.secondary` alpha 0.7 -> 0.88 and `velo.text.muted` alpha 0.5 -> 0.88 (`rgba(76, 101, 137, 0.88)`):
    4.54:1 on the white card (the designer's 88% of `#4c6589`).
  - `velo.teal.600` `#2f9ea8` -> `#176d75`: success and info badge on `#d6f5f8` 5.25:1.
  - `velo.peach.700` `#a16124` -> `#91531f`: warning badge on `#fde6cf` 5.03:1, sand tag on `#fdf3e2` 5.52:1.
  - `velo.pink.700` `#ad3444` -> `#a23850`: the pink tag and the error badge on `#fde2e2` 5.33:1 (velo of FE-245 draws
    them in the danger text, which is `pink.700`).
  - `velo.pink.500` `#d66674` -> `#b84257`: the falling delta and the "no places" value on white 5.31:1.
  - `velo.blue.400` `#619cd2` -> `#4c6589`: the "free places" pill on `#e2f0fd` 5.13:1 (owner, 21.12; replaces the
    choice of 30.09).
  - `velo.error` `var(--velo-pink-300)` -> `#e36374`: the danger fill ("Delete"); white on it is 3.33:1.
  - `velo.success` `var(--velo-teal-400)` -> `#48c3cd`: the success fill (the "Saved" toast); white on it is 2.11:1.
  The last two stay under 4.5:1 by the owner's decision of 21.12; velo's accessibility check lists them as decisions.
  `velo.teal.400` and `velo.pink.300` keep their values: the light fills mixed from them (`#d6f5f8`, the pink plates)
  and the decorative borders and dots do not change.
- `skin/tokens/brand.tokens.json`: `contrastExceptions` removed. The declared pair (`velo.text.secondary` on
  `velo.bg.card.solid`) now clears 4.5:1, and velo's `validate-skin` asks to drop a declaration that clears the floor.
- Checked with velo's `frontend/scripts/validate-skin.mjs` of `deploy-machine` (`5f581234`): 0 fails; the 8 warnings
  are the deprecated size tokens, as before. velo's axe check (`frontend/e2e/a11y/`) on a build of this package with the
  velo of FE-252, on a seeded backend: 97 screens, 0 open violations with the allowlist of that velo.
- **Order of release.** The package is read by the velo of today (contract `2.8`). The look the designer set needs the
  velo of FE-252 as well: it draws the danger button in `velo.error`, the pink tag and the error badge in the danger
  text, and the blue badge and tag in `velo.primary.dark`. Tag `v0.6.9`, the PR of FE-252 raises velo's pin
  (`.github/brand-skins.json`), then the instance passports move to this tag after that velo is deployed.

## 0.6.8 (prepared; the tag waits for the customer)

BE-398 (https://linear.app/velo-space/issue/BE-398): **the master hears that an administrator changed his practice,
cancelled it or deleted his draft.** `texts/comms/` only; `skin/` is the 0.6.6 one (contract `2.8`), `seeds/` the
0.6.5 one.

- `texts/comms/{ru,uk,en}.yaml`: three new types right after `practice.created_by_admin` --
  `practice.edited_by_admin`, `practice.cancelled_by_admin`, `practice.deleted_by_admin` (65 types and the section
  `oauth` in each sheet; the other 62 types and `oauth` unchanged), each with `in_app` (title, body), `telegram`
  (title, body, button_text) and `email` (subject, body). Variables: `practice_title`, `scheduled_at`, and
  `cancelled_count` for the cancellation, whose line is in every channel, as in `practice.cancelled_by_curator`. The
  administrator is not named, nor a school: a practice an administrator acts on may have none. The words were
  approved by the owner (21.12, the backend line's ruling 83).
- Checked with comms v4.6.0 (`e4a8fe0d`) and velo's `backend/scripts/check_comms_texts.py`, both against velo's
  profile and texts contract of BE-398 (the three types added): `comms validate --profile <that profile> --texts
  texts/comms --languages en,ru,uk` says "good", `check_comms_texts.py` finds 0 problems. Against velo's profile of
  `61da9ba5` (no such types) `check_comms_texts.py` refuses each template in each language (`not a type of the
  profile`); that velo of BE-398 with the package 0.6.7 is refused too (`no template`).
- **Order of release.** The types come with velo's BE-398. Tag `v0.6.8`, then BE-398 raises velo's pin
  (`.github/brand-skins.json`, tag and sha) in the same commit as the types: either one without the other leaves
  velo's CI `comms-texts` red. The instance's passport takes this tag together with that velo.

## 0.6.7 (prepared; the tag waits for the owner)

FE-477 (https://linear.app/velo-space/issue/FE-477): **the format is called "личная практика" / "personal practice" /
"особиста практика" in the messages** (owner, 16.12; replaces "тет-а-тет" of 15.12). `texts/comms/` only; `skin/` is the
0.6.6 one, `seeds/` the 0.6.5 one.

- `texts/comms/{ru,uk,en}.yaml`: `title`/`subject` and `body` of `practice.one_on_one_requested` and
  `practice.one_on_one_assigned` (the person's name moves to the title; the body is the practice's title, the time and
  the call to act), `body` of `practice.one_on_one_declined` and `practice.one_on_one_expired` (no gendered verb).
  In Telegram the two new titles are bold (comms does not bold a title that a sheet writes).
  The `in_app` body stays one line: the bell does not show line breaks. Variables, button texts and all other types
  are unchanged.
- **Order of release.** No velo change is needed. Tag `v0.6.7`, raise velo's CI pin (`.github/brand-skins.json`), then
  move the instance's `texts` slot to this tag.

## 0.6.6 (prepared; the tag waits for the owner)

FE-455 (https://linear.app/velo-space/issue/FE-455): **the golden brand record names the support address again**, now
`support@vel-app.com`: the mailbox on our own domain works, mail passes both ways (PM-52, 16.12). `skin/` only; the
contract stays `2.8`. `texts/` and `seeds/` are the 0.6.5 ones.

- `skin/tokens/brand.tokens.json`: `supportEmail` set to `support@vel-app.com`. The support screens of the user and the
  master draw the address line, and the instance panel of the console shows the address.
- **Order of release.** This change needs no velo change. The tag also carries `texts/` and `seeds/` of 0.6.5, which go
  with the velo of BE-368: an instance takes `skin` 0.6.6 by itself, or all slots together with that velo. Tag
  `v0.6.6`, raise velo's CI pin (`.github/brand-skins.json`), then move the instance passports and rebuild: the address
  is not on screen until an instance is built from this tag.

## 0.6.5 (prepared; the tag waits for the owner)

BE-379 (https://linear.app/velo-space/issue/BE-379), for BE-368: **the personal practice ("тет-а-тет") -- its four
messages, and the demo's personal practice has an addressee.** `texts/comms/` and `seeds/`; `skin/` is the 0.6.3 one
(contract `2.8`).

- `texts/comms/{ru,uk,en}.yaml`: four new types right after `practice.created_by_admin`, in this order:
  `practice.one_on_one_assigned` (to the addressee; `master_name`, `practice_title`, `scheduled_at`),
  `practice.one_on_one_requested` (to the master, a request by the one-time link; `requester_name`, `practice_title`,
  `scheduled_at`), `practice.one_on_one_declined` and `practice.one_on_one_expired` (to the person who asked;
  `master_name`, `practice_title`). 62 types and the section `oauth` in each sheet; the other 58 types and `oauth`
  unchanged. Each with `in_app` (title, body), `telegram` (title, body, button_text) and `email` (subject, body). The
  words were approved by the owner (15.12).
- `seeds/demo.json`: the set's one `one_on_one` practice ("Персональная сессия: дыхание один на один", master `main`)
  gets `"addressee": "olga"`, and its booking is `olga`'s (`confirmed`) instead of `katya`'s. By velo's BE-368 the
  addressee is one of the master's students: someone of the set who attended a completed practice of that master.
  `katya` has only a `no_show` with `main`, `olga` two `attended`. The other practices are unchanged; the manifest
  stays contract `"1.0"`.
- Checked with comms v4.6.0 (`e4a8fe0d`) and velo's `backend/scripts/check_comms_texts.py`, both against a copy of
  velo's profile and texts contract at `99fc35cd` with the four types added in the form of `practice.created_by_admin`:
  `comms validate --profile <that profile> --texts texts/comms --languages en,ru,uk` says "good",
  `check_comms_texts.py` finds 0 problems. Against velo's profile as it is both refuse the four templates in each
  language. The same copy against the sheets of `v0.6.4`: `check_comms_texts.py` says `no template` for each type and
  language, while `comms validate` says "good" -- it does not see a type without a template. The set: velo's
  `scripts/seed.py --validate` at `99fc35cd` finds it clean.
- **Order of release.** The four types come with velo's BE-368. Tag `v0.6.5` and goodo-brand's `v0.11.8`, then BE-368
  raises velo's pins of both brands (`.github/brand-skins.json`, tag and sha) in the same commit as the types: with a
  velo whose profile lacks them, velo's CI refuses this package (`<lang>/practice.one_on_one_*: not a type of the
  profile`); with the velo of BE-368 and an older package of either brand, velo's CI is red too (`no template`), while
  `comms validate` passes. A velo before BE-368 seeds this set and does not read `addressee`; by BE-368's rule, its
  velo stops the seeding of a `one_on_one` practice without an addressee. The instance's passport takes this tag
  (texts and seeds) together with that velo.

## 0.6.4 (prepared; the tag waits for the owner)

BE-377 (https://linear.app/velo-space/issue/BE-377), for BE-373: **the master hears that an administrator created and
published a practice on their behalf.** `texts/comms/` only; `skin/` is the 0.6.3 one (contract `2.8`), `seeds/` the
0.5.0 one.

- `texts/comms/{ru,uk,en}.yaml`: the new type `practice.created_by_admin`, right after `practice.price_set_by_admin`
  (58 types and the section `oauth` in each sheet; the other 57 types and `oauth` unchanged) with `in_app` (title,
  body), `telegram` (title, body, button_text) and `email` (subject, body). Variables: `practice_title`,
  `scheduled_at`. The words were approved by the owner (15.12).
- Checked with comms v4.6.0 (`e4a8fe0d`) and velo's `backend/scripts/check_comms_texts.py`, both against a copy of
  velo's profile and texts contract at `81ad01b8` with the type added in the form of `practice.price_set_by_admin`:
  `comms validate --profile <that profile> --texts texts/comms --languages ru,uk,en` says "good",
  `check_comms_texts.py` finds 0 problems. Against velo's profile as it is (no such type) both refuse the template in
  each language. `comms validate` reads no variables: only `check_comms_texts.py` holds the sheets to the variables
  velo sends.
- **Order of release.** The type comes with velo's BE-373. Tag `v0.6.4`, then BE-373 raises velo's pin
  (`.github/brand-skins.json`, tag and sha) in the same commit as the type: with a velo whose profile lacks it, velo's
  CI refuses this package (`<lang>/practice.created_by_admin: not a type of the profile`); with the velo of BE-373 and
  an older package, velo's CI is red too (`no template`), while `comms validate` passes, so nothing else stops a
  rollout that left the old tag in the passport. The instance's passport takes this tag together with that velo.

## 0.6.3 (prepared; the tag waits for the owner)

FE-455 (https://linear.app/velo-space/issue/FE-455): **the golden brand record names no support address** until the
support mailbox on our own domain works (owner, 15.12). `skin/` only; the contract stays `2.8`. `texts/` is the
0.6.2 one, `seeds/` the 0.5.0 one.

- `skin/tokens/brand.tokens.json`: `supportEmail` removed. The field is optional (contract `2.2`): the support screens
  of the user and the master then draw no address line, and the instance panel of the console shows a dash.
- **Order of release.** No velo change is needed: every velo that reads contract `2.8` takes the package. Tag
  `v0.6.3`, raise velo's CI pin (`.github/brand-skins.json`), then move the instance passports and rebuild: the address
  stays on screen until an instance is built from this tag.
- To bring the address back, set `supportEmail` in the same record and release a new tag.

## 0.6.2 (prepared; the tag waits for the owner)

BE-358 (https://linear.app/velo-space/issue/BE-358), for BE-325: **the pages comms-auth shows an AI client's person
-- sign-in and consent -- say VELO's words.** `texts/comms/` only; `skin/` is the 0.6.0 one (contract `2.8`), `seeds/`
the 0.5.0 one.

- `texts/comms/{ru,uk,en}.yaml`: the section `oauth` at the end of each sheet (comms 4.6,
  `deploy/contract/profile.schema.json` `$defs/oauthTexts`): the 15 texts of the page and, under `scopes`, the text
  of each right of velo's profile -- `read`, `diary:write`, `bookings:write`. Not a type: the 57 types are unchanged.
  `{client}`, the AI client's name, stands in `consent_heading` alone. The words were approved by the owner (12.12).
- Checked with comms v4.6.0 (`e4a8fe0d`), `comms validate --profile <velo's profile with the section oauth> --texts
  texts/comms --languages ru,uk,en`: "good". The same against the 0.6.1 sheets refuses each of the 18 texts in each
  language (54 lines); against a profile of two of the three rights, the text of the third right in each language.
- **Order of release.** `comms validate` 4.5.0 (the comms of a velo before BE-324) refuses this package: it reads
  `oauth` as a template of a type the profile does not declare. With comms 4.6 (velo BE-324 and later) and velo's
  profile as it is before BE-325 (no section `oauth`), `comms validate` says "good" and the door stays closed. velo's
  CI takes the package with the velo of BE-325 alone: before it, velo's `check_comms_texts.py` says
  `<lang>/oauth: not a type of the profile`; with it, an older package lacks the 18 texts. The pin in velo moves in
  the commit of BE-325, and the instance's passport takes this tag with that velo.

## 0.6.1 (prepared; the tag waits for the owner)

FE-421 (https://linear.app/velo-space/issue/FE-421), for BE-346: **the master hears that an administrator changed the
price of their practice.** `texts/comms/` only; `skin/` is the 0.6.0 one (contract `2.8`), `seeds/` the 0.5.0 one.

- `texts/comms/{ru,en,uk}.yaml`: the new type `practice.price_set_by_admin` (57 keys each, the other 56 unchanged) with
  `in_app` (title, body), `telegram` (title, body, button_text) and `email` (subject, body). Variables:
  `practice_title`, `scheduled_at`. No amount: the person opens the practice to see the price.
- **Order of release.** The type comes with velo's BE-346. With a velo whose profile lacks it, `comms validate`
  refuses this package (a template of a type the profile does not declare). With the velo of BE-346 and an older
  package, velo's CI is red (`check_comms_texts.py`: no template) but `comms validate` 4.5.0 passes, so nothing stops a
  rollout that left the old tag in the passport. The pin in velo moves in the commit of BE-346, and the instance's
  passport takes this tag together with that velo.

## 0.6.0 (prepared; the tag waits for the owner)

FE-376 (https://linear.app/velo-space/issue/FE-376): **the call and Check-in labels of the dashboards are 20 px
again.** `skin/` only; the contract is `2.8`. `texts/` is the 0.4.1 one, `seeds/` the 0.5.0 one.

- New `velo.dashboard.action.fs` = `{velo.fs.20}` (DSGN-48: the golden dashboard buttons are Bold 20/23). velo drew
  them at 14 on both skins since FE-300.
- Needs velo from the PR of FE-376 (contract `2.8`). An older velo refuses the package, so the instance's passport
  takes this tag after velo is rolled out.

## 0.5.0 (prepared; the tag waits for the owner)

FE-372 (https://linear.app/velo-space/issue/FE-372), the brand's half of BE-232: **the demo data of VELO moves
into this repository.** `skin/` and `texts/` are the 0.4.1 ones.

- New package `seeds/` (`primer-package.yaml`: schema 1, contract "1.0"; `README.md`).
- `seeds/loadtest.json` is velo `backend/scripts/seed_profiles/11102026-loadtest.json` byte for byte (velo
  deploy-machine 25260a76).
- `seeds/demo.json` is `02102026-demo.json` without the key `currency` of its three paid practices (three lines
  removed, nothing reformatted). With velo BE-295 an instance has one currency, from its passport, and the package
  check refuses the key. A velo before BE-295 seeds the same data: it takes `eur` when the key is absent.
- The `_notes` of both sets still name the old profiles.
- Needs a velo with the slot `seeds` (BE-232, profiles `demo` and `loadtest`). A velo without it has no use for
  the package. The passport takes `seeds` from this tag; the other slots may stay where they are.

## 0.4.1 (prepared; the tag waits for the owner)

FE-280, tail (https://linear.app/velo-space/issue/FE-280): the unsubscribe line in the e-mail of the
mailings. velo's backend (BE-276) puts `unsubscribe_url` in the job of `system.announcement`,
`school.practice_published`, `prompt.leave_review`, `prompt.leave_feedback` and `prompt.rate_support`
(`contracts/comms-texts.yaml` of velo); the address is `<app>/open/notification_settings`, the app's
notification settings (the `/open/` door, FE-287). The look is not touched: `skin/` is the 0.3.1 one,
contract stays `2.4`; the tag moves in velo's `.github/brand-skins.json`, the look, the bundle and the
precache do not.

- `texts/comms/{ru,en,uk}.yaml`: the `email.body` of those five types ends with a blank line and the line
  `Отписаться от таких писем: {unsubscribe_url}` (ru), `Unsubscribe from emails like this: {unsubscribe_url}` (en),
  `Відписатися від таких листів: {unsubscribe_url}` (uk). `in_app`, `telegram`, every `subject` and every other
  type are as in 0.4.0 (56 keys each, unchanged); the comment above each of the five types lists the new
  variable.
- Both the header of the sheets and `texts/README.md` now say: no literal link in any text, the one link is the
  variable `{unsubscribe_url}`.
- **Order of release.** Needs the velo of BE-276 (the job carries `unsubscribe_url`): a velo without it prints a
  name it does not send as the placeholder itself, so the letter would end with the text `{unsubscribe_url}`.
  Tag `v0.4.1` on this `main`, then the pin in velo.

## 0.4.0 (prepared; the tag waits for the owner)

FE-280 (https://linear.app/velo-space/issue/FE-280): the message templates of VELO move out
of velo's `comms-profile/templates/` into this package, as comms 4.4 reads them (the `texts`
slot, catalogue `comms/`; velo BE-268). The look is not touched: `skin/` is the 0.3.1 one,
contract stays `2.4`, so the pin in velo's `.github/brand-skins.json` does not have to move.

- New package `texts/` (`primer-package.yaml`: schema 1, contract "1.0"; `README.md`).
- `texts/comms/{ru,en,uk}.yaml`: 56 keys each. The 48 human types of `types.yaml` with
  `in_app` (title, body), `telegram` (title, body, button_text) and `email` (subject, body);
  the three `msg.*` chat types as pass-through (`in_app`, `telegram`); five e-mail only types:
  `login.email_code` (one letter for all four purposes: comms has one template per type),
  `account.exists`, `account.password_changed`, `account.telegram_linked` (velo's own, BE-271/272;
  ru and en are the profile's words) and `account.email_changed` (BE-270, not sent yet).
- ru and en `telegram` are the profile's sheets word for word (checked leaf by leaf against
  deploy-machine dc5ba0c5).
  `prompt.leave_review` gets a button (the old sheets had none). New: the whole uk sheet (the
  profile never had one), the `in_app` words (they were strings in velo's backend code, BE-269;
  ru is that wording turned into variables, en and uk are translations), the `email` texts.
- Variables per type are the ones velo sends today (backend code, 29.11); the comment above each
  type lists them. `support.*` sheets name the topic line per language (`{topic_line_ru}`,
  `{topic_line_en}`): velo sends no `topic_line_uk`, so uk uses `{topic_line_en}`.
- **To confirm against the contract `texts` (BE-268, not written yet):** the key and variables of
  `account.email_changed`, and the variables of `login.email_code` (`code`, `link_label`,
  `expires_minutes`, as comms 4.4 sends them).

**Order of release.** Needs comms >= 4.4 (templates from the brand package, `comms validate
--texts`) and the velo of BE-268 (mount of `comms/`, a profile with no `templates/`). A velo
without it ignores `texts/`. Tag `v0.4.0` on this `main` when both are in; then the passport
gets the `texts` package at this tag.

## 0.3.1

FE-278 (https://linear.app/velo-space/issue/FE-278), owner's decisions 26.11:
headings and buttons of the golden skin are Bold, and the TrueType hinting
comes back. Needs velo with the heading weight token `velo.fw.heading` (velo
PR #240); contract stays `2.4`.

- `skin/tokens/skin.tokens.json`: new `velo.fw.heading` = `{velo.fw.bold}`
  (headings, header titles and buttons use Bold; the velo core keeps its medium
  step, so Goodo does not change). 185 tokens. velo preloads the Regular face
  and the heading face, so the first paint gets Regular and Bold.
- `skin/assets/fonts/`: the subsets keep hinting. 0.3.0 dropped it, and Chromium
  on Linux (the CI Visual job) set Regular text differently from 0.2.0 because
  it rounds the advance widths of a hinted face. Regular carries the
  instructions it was built with (identical to the 0.2.0 file: same
  instructions in all 288 shared glyphs that have any, same fpgm / prep / cvt /
  gasp). Medium and Bold had no instructions in the sources, so
  `tools/autohint-missing.py` runs ttfautohint (ttfautohint-py 0.6.1, default
  settings, `no_info`: name ID 5 stays "Version 1.102") on them first; the
  glyph outlines and widths are untouched.
  Sizes: Regular 23 916 -> 35 552 B, Medium 39 440 -> 58 972 B, Bold 40 712 ->
  60 860 B (0.2.0: one file, 31 868 B). The output is reproducible.
- **Known gap, Medium and Bold.** ttfautohint gives no instructions to 28
  glyphs of the Medium subset and 30 of the Bold subset (Regular: none). They
  render unhinted, so on Linux and Windows they sit on the pixel grid a little
  differently from their neighbours. The ones the app text uses: `! $ K M N Y
  k`, `И Й Ч д и ф` (Bold also `Д Ж`); the rest are rare (`¡ ¢ þ ћ`, Cyrillic
  extensions such as `ү Ҷ ҷ Ҹ ҹ Ӌ ӌ`, Bold also `ѣ Ѫ Җ Һ`). In the sources these
  letters are one dense contour of 330 to 780 points (in Regular: 28 to 44
  points), the outline of a stroke. The fix is in the sources (the `.sfd`
  outlines), not in this package, and is a separate task.
- `tools/subset-fonts.sh` runs the autohint step and no longer passes
  `--no-hinting`.

**Order of release.** A velo without `velo.fw.heading` refuses the token as
unknown, so the package does not build there: the velo PR that raises the pin
carries the token, and that PR is the first to read `0.3.1`.

## 0.3.0

FE-278 (https://linear.app/velo-space/issue/FE-278): the golden skin gets its
own fonts, VELO Marmelad (Regular, Medium, Bold), instead of one
Regular face with a browser-drawn bold. Owner's decision 26.11: weight 600
becomes Medium 500, weight 700 becomes Bold 700. Light is not shipped until
the app uses it (its TTF and SFD stay in `fonts-src/`). Needs
velo with FE-278 (weight tokens `velo.fw.*`, preload of the regular face only);
contract `2.4`.

- `skin/primer-package.yaml`: contract `2.4` (the weight tokens `velo.fw.*`;
  velo FE-278 refuses them in a package that declares less).
- `skin/assets/fonts/`: `marmelad-subset.woff2` (31 868 B) is replaced by three
  subsets, `velo-marmelad-regular|medium|bold.woff2` (23 916, 39 440,
  40 712 B). Latin + Cyrillic with the Ukrainian letters, apostrophes,
  punctuation, ₽ € ₴; hinting dropped.
- `skin/tokens/brand.tokens.json`: `fonts` lists the three faces, family
  `VELO Marmelad`, weights 400 / 500 / 700.
- `skin/tokens/skin.tokens.json`: `bare.font-body` is `VELO Marmelad, Noto Sans,
  sans-serif`; new `velo.fw.medium` = 500 and `velo.fw.bold` = 700. 184 tokens.
- `skin/LICENSE`: the OFL text of VELO Marmelad with the VELO line (modified
  and renamed, 2026); the scope section now names the font subsets.
- `fonts-src/`: TTF and SFD sources of the four faces, `OFL.txt`, a README.
  `tools/subset-fonts.sh` rebuilds the `woff2` files from them.
- Font metadata fixed by `tools/patch-font-metadata.py` (glyphs, widths and
  layout tables untouched; checked against the original files): Bold is now
  flagged Bold (`OS/2.fsSelection` BOLD, not REGULAR; `head.macStyle` bold; the
  `.sfd` `StyleMap` 0x0020), and nameID 0 of all four faces, like the `.sfd`
  `Copyright:`, carries `Copyright 2026 VELO.` Installed from `fonts-src/*.ttf`,
  the four faces form one family "VELO Marmelad" (nameID 16 / 17: Light,
  Regular, Medium, Bold; weight classes 300 / 400 / 500 / 700).

**Order of release.** A velo older than FE-278 refuses `velo.fw.*` as unknown
tokens, so the package does not build there. The contract minor cannot stop
that earlier: an older reader checks the major only (the slot says `>=2,<3`).
From FE-278 on, `validate-skin` requires `2.4` for `velo.fw.*`.
1. Merge the velo FE-278 PR (weight tokens, Regular-only preload, 600 / 700
   replaced by the tokens). The CI pin stays on `v0.2.0`: gold does not change.
2. Merge this PR, then the owner tags `v0.3.0`.
3. A velo PR raises the pin (`.github/brand-skins.json`, `skinned` of
   `frontend/bundle-budget.json`). It changes gold on screen (`visual-change`)
   and grows the gold precache by about 73 KB (`bundle-growth`).
4. The passports move to `0.3.0` after the velo rollout.

## 0.2.0

FE-251 (https://linear.app/velo-space/issue/FE-251): the support address
comes from the brand package. velo no longer carries `support@velo.app`; the
support screens of the user and the master show the address of the brand
record, and no address line without one. Needs velo with FE-251 (contract
`2.2`).

- `skin/primer-package.yaml`: contract `2.2`.
- `skin/tokens/brand.tokens.json`: `supportEmail` `support@velo.app`.

**Order of release: merge the velo FE-251 PR first, then tag `v0.2.0`.** A
velo older than FE-251 refuses `supportEmail` as an unknown field, so the
package does not build there. After the tag, velo raises its CI pin
(`.github/brand-skins.json`) and the passports move to `0.2.0`.

## 0.1.1

FE-230 (https://linear.app/velo-space/issue/FE-230): the package for the
neutral velo core. velo no longer carries a golden look; everything golden
comes from this package. Needs velo with FE-230 (contract `2.1`).

- `skin/primer-package.yaml`: contract `2.1`.
- `skin/tokens/skin.tokens.json`: `velo.text.secondary` (`rgba(76, 101, 137,
  0.7)`) and `velo.bg.card.solid` (`#ffffff`), the golden values. 182 tokens.
- `skin/tokens/brand.tokens.json`: `contrastExceptions` declares the pair
  `velo.text.secondary` on `velo.bg.card.solid` (3.12:1) with its reason;
  `validate-skin` reports it as a warning.

## 0.1.0

FE-229 (https://linear.app/velo-space/issue/FE-229): the golden VELO look of
velo `deploy-machine` (commit 1b57405e) as a skin package, contract `2.0`.

- `skin/tokens/skin.tokens.json`: 180 tokens at their golden values (every
  `velo.*` colour, shadow, radius, size and `bare.font-body`).
- `skin/tokens/brand.tokens.json`: VELO / VELO, `themeColor` `#334D6E`,
  `backgroundColor` `#ffffff`, font Marmelad.
- `skin/assets/`: logos, mandalas, favicon, PWA icons, `bg/background.webp`,
  nine `onboarding/` illustrations, `fonts/marmelad-subset.woff2`
  (Cyrillic + Latin subset, SIL OFL 1.1, text in `skin/LICENSE`).
- Copied byte for byte from velo `frontend/public/`; nothing redrawn.

Not in the package, on purpose (the golden value stays the product's):
- 14 tokens the product re-sets in its `prefers-reduced-motion` block:
  `--velo-dur-press`, `-fast`, `-base`, `-page`, `-page-exit`, `-tab`,
  `-tab-out`, `-tab-in`, `-resize`, `-sheet`, `-sheet-exit`, `-calm`,
  `-calm-long` (all `--velo-dur-*`) and `--velo-shift-page`. A skin's `:root`
  rule comes after that block and would switch reduced motion off.
- `velo.text.secondary` and `velo.bg.card.solid`. The golden pair measures
  3.12:1, under the 4.5:1 gate of `validate-skin`; the gate skips a pair the
  skin does not override. Carrying both would make `pnpm build` fail. This is
  an open design decision (see `skin/README.md`).

Checked against velo `deploy-machine` 1b57405e: `validate-skin` 0 fail, 0 warn;
a build with this package against a build without it: same custom properties,
same CSS rules, same manifests and static assets byte for byte; 19 key screens
of `e2e/visual` pixel-identical. The only difference in `index.html` is the
font preload, which points into `/skin/`.
