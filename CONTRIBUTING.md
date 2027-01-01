# Adding an app

For now the list takes apps from approved publishers only. To become one, open an issue and say who
you are and what your app does.

## 1. Reserve numbers and a prefix

Do this before you write the app. Add it to `reserved.yaml` in a pull request:

- **Numbers:** the next free block of 100, used for both objects and fields. Say why if you need more.
- **Prefix:** 2–10 lower case letters and digits, starting with a letter, not used by another app.

A reservation is permanent. An app that is withdrawn keeps its numbers and prefix, because
installations may still hold its data.

## 2. Build and release the app

Start from the [app template](https://github.com/hansjlachmann/goeasyerp-app-template) and use your
reserved numbers and prefix. Release it with a tag, `v<version>`. When the app has its `id`, add it to
your reservation.

## 3. Add the app to the list

Add `apps/<app>.yaml` in a pull request, in the format of `schema/app.schema.json`
(`apps/test-extension-app.yaml` is an example).

- `id` is the one in the app's `application.yaml`. It never changes.
- The app's name, publisher, prefix and numbers are not repeated: they are in its `application.yaml`.
- `description` is plain text in en-US, nb-NO and da-DK.
- `commit` is the full commit the tag points to.

Also add the app to the table in `README.md`.

## 4. A new release

Add it at the **top** of `releases`. Never change or remove an older release: if one should not be
used, mark it `withdrawn: true` with a `reason`.

## What is checked

The list's owner checks by hand that:

- the tag points to the commit, and the version and lowest base version match `application.yaml`
- the app's numbers and prefix are the reserved ones
- the app passes the GoEasyERP app audit
