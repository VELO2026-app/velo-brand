# The demo data of VELO

The data package of velo's slot `seeds` (BE-232). This directory is the package root: the manifest, the sets and
this file, nothing else (velo `backend/scripts/seed_package.py`). The passport of an instance takes it as

```yaml
packages:
  seeds: { repo: git@github.com:VELO2026-app/velo-brand.git, version: 0.5.0, subpath: seeds }
```

| file | profile | what it seeds |
|---|---|---|
| `demo.json` | `demo` | the full show: all practice types and states, 3 masters, 14 students, 2 schools, 28 practices |
| `loadtest.json` | `loadtest` | 11 verified masters for the load test, no students, no practices |

The file name is the profile name, and velo seeds `demo` and `loadtest` only. The commands run on the roles
`test` and `preview` only (velo `primer.yaml`):

```
pridem seed velo --profile demo
pridem seed velo --profile demo --reset --confirm <server>
```

A reset of any set deletes every synthetic account `600001..699999` of the instance, the people of the other set
included. `demo` also has one live account as a master (see its `_notes`); a reset keeps it.

The sets come from velo `backend/scripts/seed_profiles/`: `loadtest.json` is a byte-for-byte copy of
`11102026-loadtest.json`; `demo.json` is `02102026-demo.json` without the key `currency` of its three paid
practices. Their `_notes` still name the old profiles: read `demo` and `loadtest`.

No set names a currency: with velo BE-295 an instance has one currency, from its passport, and the package check
refuses the key.

## Check before a tag

From a velo checkout, no database and no environment needed:

```
cd backend && python scripts/seed.py --validate <path to this repository>/seeds
```

Exit code 0 and `clean` mean the package is good. The machine runs the same check before a rollout.
