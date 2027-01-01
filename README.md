# GoEasyERP apps

The list of extension apps for [GoEasyERP](https://github.com/hansjlachmann/goeasyerp). It does
two things:

- **Shows which apps exist**, where their code is and which versions are released (`apps/`).
- **Hands out number ranges and prefixes**, so that two apps never clash in the same installation
  (`reserved.yaml`).

The apps themselves are not here. Each app has its own repository.

## Being on the list is not a guarantee

An app's code is built into the GoEasyERP server. Install only apps whose publisher you trust. The
checks GoEasyERP makes when an app is installed and built apply to every app, listed or not.

## Apps

| App | What it does | Newest version |
| --- | --- | --- |
| [Test Extension App](apps/test-extension-app.yaml) | An example of a released app: customer categories | 1.0.2 |

## Installing an app

In GoEasyERP: **Administration → Installed Apps → Install App**, with the `repository`, the
release's `tag` and the `folder` from the app's file here. The repository must be among the
Allowed Repositories in App Build Setup.

Compare the commit GoEasyERP shows for the app with the `commit` in the list: they must be the same.

## Files

| Path | Holds |
| --- | --- |
| `reserved.yaml` | number range and prefix of every app, also of apps not released yet |
| `apps/<app>.yaml` | one file per released app |
| `schema/app.schema.json` | the format of an app's file |

To add an app or a release, see [CONTRIBUTING.md](CONTRIBUTING.md). To write an app, start from the
[app template](https://github.com/hansjlachmann/goeasyerp-app-template).
