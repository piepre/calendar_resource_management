# Changes in this fork

This patch keeps the original Nextcloud app ID (`calendar_resource_management`) and
namespace. It is intended as a replacement build of the original app, not as a
second app that runs beside it.

## Implemented in this working tree

- Vehicle type is now a free-text value. Existing stored values (including the
  previous predefined values) remain valid and are shown unchanged when editing.
  The existing `vehicle_type` database column is reused; no schema migration is
  needed for this change.
- General resources can now have an optional contact person. The selected
  Nextcloud user ID is stored in the existing `contact_person_user_id` column.
  Editing can change or clear the contact person.
- A Restrictions tab lists resources, rooms and vehicles. It lets an admin enable
  or disable the restricted flag and select multiple Nextcloud groups. Existing
  group assignments are loaded and can be changed.
- Translation files for English, German, French, Spanish and Italian are included
  for the new and changed UI strings. Other existing strings continue to use
  Nextcloud's English source-string fallback unless translated in the upstream
  translation catalog.

## Restriction implementation note

The web UI uses the app's existing restriction mapper/table and the same
`restricted` flag semantics as the existing OCC commands. It does not shell out
to `occ` from an HTTP request (which would be unsafe and is not an appropriate
web-controller backend). Resource/room managers are refreshed after changes.

## Build

The uploaded repository is a source archive and does not contain the compiled
admin JavaScript bundle. Build it with the Node/npm versions required by
`package.json` (Node 24 and npm 11):

```sh
npm ci
npm run build
```

Then deploy the app directory as `calendar_resource_management` in place of the
original app. Do not enable a second copy with the same app ID. Back up the app
directory and database before testing.

## Validation performed here

- PHP syntax checks passed for all PHP files under `lib/`.
- All five translation JSON files parse successfully.
- The frontend bundle and TypeScript checks could not be run in this environment:
  the repository requires Node 24/npm 11, while the available environment had
  Node 22/npm 10 and dependency installation timed out.

This is a first implementation pass and should be tested on a staging instance
before being used in production or submitted as a pull request.
