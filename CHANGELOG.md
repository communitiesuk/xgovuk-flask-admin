# Changelog

## 0.2.2
- Fixing a bug in the select-with-search component whereby css classes were not properly applied (caused by removal of a space during formatting).

## 0.2.1

- Updating GOV.UK frontend to v6.6.0, MOJ frontend to 12.0.0 and govuk-frontend-jinja to >=4.1.0
- Using the new `govukGenericHeader` component instead of `govukHeader`, and the `header` block becomes `govukHeader`
- `beforeContent` blocks changed to `containerStart`, as per the GOV.UK frontend updates.

## 0.1.5

- Split header into two blocks in base template, to allow just overriding govukHeader

## 0.1.4

- Add filters for array columns

## 0.1.3

- Add support for postgres' ARRAY/ARRAY[type] (where type maps to an enum in python)

## 0.1.2

- Fix handling of nullable enums

## 0.1.1

- Update the layout.messages macro to render GOV.UK Notification banner flash messages; render flashes on all pages

## 0.1.0

- Bump GOV.UK Frontend to 5.13.0 and govuk-frontend-jinja to 3.9.0

## 0.0.1-8

- Initial release.
