# velo-brand

The golden VELO brand as data packages of the deploy machine `pridem`
(PRIMER-PROTOCOL 1.9, contract 3 rule 10). No code, no instance values; which
version an instance shows is in its passport. Same layout as `goodo-brand`.

```
skin/       the look -- slot packages.skin of velo (apply: build)
texts/      the message templates, comms/{ru,en,uk}.yaml, and the interface texts velo
            reads only from a brand, ui/{ru,en,uk}.json (0.7.0) -- slot texts of velo (FE-280)
seeds/      demo data, the sets demo and loadtest -- slot seeds of velo (BE-232)
fonts-src/  sources of the VELO Marmelad fonts (TTF, SFD, OFL.txt); not part of
            any package
tools/      subset-fonts.sh -- builds skin/assets/fonts/*.woff2 from fonts-src/
```

Each subdirectory carries its own `primer-package.yaml`; ONE tag `vX.Y.Z`
versions them together, and an instance takes this repository by that tag
through `subpath` in the passport (`subpath` is required -- the repository
root is not a package). X.Y.Z is the tag: v0.1.0 (contract 2.0, any velo
with skin contract 2.x), v0.1.1 (contract 2.1, velo with FE-230 and later),
v0.2.0 (contract 2.2, velo with FE-251 and later), v0.3.0 (contract 2.4, velo
with FE-278 and later: the weight tokens `velo.fw.medium` and `velo.fw.bold`
and the preload of the regular face only), v0.3.1 (contract 2.4, velo with the
heading weight token `velo.fw.heading`, velo PR #240), v0.4.0 (adds `texts/`; `skin/`
is the 0.3.1 one, contract 2.4; needs comms >= 4.4 and the velo of BE-268, see below),
v0.4.1 (texts only: the unsubscribe line in the e-mail of the five mailings; needs the velo of BE-276,
see CHANGELOG), v0.5.0 (adds `seeds/`; `skin/` and `texts/` are the 0.4.1 ones; the sets are read by a velo with
the slot `seeds`, BE-232), v0.6.0 (contract 2.8, velo with FE-376 and later: the dashboard action label; `texts/` is
the 0.4.1 one, `seeds/` the 0.5.0 one), v0.6.1 (texts only: the message `practice.price_set_by_admin`; goes with the
velo of BE-346, neither without the other, see CHANGELOG; `skin/` is the 0.6.0 one), v0.6.2 (texts only: the section
`oauth` of the comms sheets, the pages of the AI clients' door; goes with the velo of BE-325, see CHANGELOG; `skin/` is
the 0.6.0 one), v0.6.3 (skin only: no support address in the brand record, FE-455; `texts/` is the 0.6.2 one),
v0.6.4 (texts only: the message `practice.created_by_admin`; goes with the velo of BE-373, see CHANGELOG; `skin/` is
the 0.6.3 one), v0.6.5 (texts and seeds, BE-379: the four messages `practice.one_on_one_*` of the personal practice and
the addressee of the demo's `one_on_one` practice; goes with the velo of BE-368, see CHANGELOG; `skin/` is the 0.6.3
one), v0.6.6 (skin only: the support address `support@vel-app.com` is back in the brand record, FE-455; `texts/` and
`seeds/` are the 0.6.5 ones), v0.6.7 (texts only, FE-477: new words of the four messages `practice.one_on_one_*`;
`skin/` is the 0.6.6 one, `seeds/` the 0.6.5 one), v0.6.8 (texts only: the messages `practice.edited_by_admin`,
`practice.cancelled_by_admin`, `practice.deleted_by_admin`; goes with the velo of BE-398, see CHANGELOG; `skin/` is the
0.6.6 one, `seeds/` the 0.6.5 one), v0.6.9 (skin only: the colors of DSGN-37 for WCAG AA contrast, FE-252, FE-244,
FE-245; goes with the velo of those tasks, see CHANGELOG; `texts/` is the 0.6.8 one, `seeds/` the 0.6.5 one),
v0.6.12 (contract 2.11, velo with FE-496 and later: seven colors of DSGN-19; `texts/` is the 0.6.8 one, `seeds/` the
0.6.5 one), v0.6.11 (contract 2.10, velo with FE-495 and later: the menu's `velo.menu.border` and
`velo.menu.danger`; `texts/` is the 0.6.8 one, `seeds/` the 0.6.5 one), v0.6.10 (contract 2.9, velo with FE-244 and later: the secondary text on the light-blue tint
`velo.text.on.tint.secondary`; `texts/` is the 0.6.8 one, `seeds/` the 0.6.5 one), v0.7.0 (texts only: adds
`texts/ui/`, the interface texts velo reads only from a brand -- first the four of the translation quotas, BE-409;
goes with the velo of BE-409, see CHANGELOG; and the fifteen of a master's education documents, BE-137 and BE-338,
for the velo of those; `skin/` is the 0.6.12 one, contract 2.11, `seeds/` the 0.6.5 one), v0.7.1 (texts only: the words
of the call screen, `user.screens.meetCall` in `texts/ui/`; goes with the velo of FE-197; the rest is the 0.7.0 one), v0.7.2 (texts only: the
21 texts of the screens that show a master's education documents, `education` in `texts/ui/`; goes with the velo of FE-405
and FE-406; the rest is the 0.7.1 one), v0.7.3 (texts only: the call
screen of FE-197 after its review; the rest is the 0.7.2 one), v0.7.4 (texts only: the label of the option `meet` in
`texts/ui/` and the three templates of a session moved to another service in `texts/comms/`, BE-372, BE-407; the velo of those
needs it, see CHANGELOG; the rest is the 0.7.3 one), v0.7.5 (texts only: the comment of a method request,
`user.screens.editProfile.methods.comment` in `texts/ui/`; goes with the velo of FE-515; the rest is the 0.7.4 one), v0.7.6 (texts only: a company's
invite link in the console, `console.companies.invite` in `texts/ui/`; goes with the velo of FE-456; the rest is the
0.7.5 one),
v0.7.7 (texts only: the document of a method request, `user.screens.editProfile.methods.document` in `texts/ui/`; goes
with the velo of FE-518; the rest is the 0.7.6 one),
v0.7.8 (texts only: the admins' note about an employee of a company, `console.companies.employees` in `texts/ui/`; goes
with the velo of FE-484; the rest is the 0.7.7 one),
v0.7.9 (texts only: the switch of the meetings' platform, `console.settings.platform` in `texts/ui/`; goes with the velo of
FE-448; the rest is the 0.7.8 one),
v0.7.10 (texts only: adds `texts/legal/`, the legal documents, contract 1.2 of `texts/`; needs the velo of BE-225, see
CHANGELOG; the rest is the 0.7.9 one),
v0.7.11 (texts only: the screen of a legal document, `legal.viewer` in `texts/ui/`; goes with the velo of FE-194; the
rest is the 0.7.10 one),
v0.7.12 (texts only: the move of a session to another service in `texts/ui/`; goes with
the velo of FE-505; the rest is the 0.7.11 one),
v0.7.13 (texts only: the step of the sign-up where the legal documents are accepted, `legal.consent` and `legal.signUp` in
`texts/ui/`; goes with the velo of FE-195; the rest is the 0.7.12 one),
v0.7.14 (texts only: the master's legal documents in the application, `masterScreens.masterApply.legal` in `texts/ui/`; goes
with the velo of FE-196; the rest is the 0.7.13 one),
v0.7.22 (texts only: the option `stream` and a meeting moved to the next service, `user.screens.practiceMove` in `texts/ui/`, three
types of `texts/comms/` renamed; needs the velo of BE-422, see CHANGELOG; the rest is the 0.7.21 one):

```yaml
packages:
  skin:  { repo: git@github.com:VELO2026-app/velo-brand.git, version: X.Y.Z, subpath: skin }
  texts: { repo: git@github.com:VELO2026-app/velo-brand.git, version: X.Y.Z, subpath: texts }  # 0.4.0 and later
  seeds: { repo: git@github.com:VELO2026-app/velo-brand.git, version: X.Y.Z, subpath: seeds }  # 0.5.0 and later
```

The repository is public; the machine reads it with the deploy key of its
passport, velo CI clones it over https (the skinned bundle budget, FE-230).

Releases are tags; a released tag is never moved. The format and its checks
are defined by the product: velo `tz-whitelabel.md` §3 / §3.2, engine
`frontend/scripts/lib/skin-package.mjs`.
