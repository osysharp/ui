# Osysharp.Ui — changes

## 3.14.0
- `SettingText` — a line of text edited in place, beside `SettingSwitch`, `SettingChoice` and `SettingNumber`: the number's
  box, place and size, `placeholder` while it is empty, Cancel and Save once it is typed, `maxLength` ("Enter at most 2,000
  characters.") and the app's own `check` on Save (it answers "" or the sentence said under the box), and every row's
  provenance, `reason:`, `saveWith`, `saves: Explicit`, `note:` and `chipless:`. Read-only it wraps however long, and an
  empty one says `emptyWords` ("Not set").
- Enter saves and Escape cancels a typed `SettingNumber` or `SettingText`, as their Save and Cancel do. Cancel now also puts
  the stored value back in the number's box.

## 3.5.0
- `note:` on `SettingSwitch`, `SettingChoice` and `SettingNumber` — a line on the row's provenance line (the latest reason).
- `words:` on `SettingNumber` — a read-only number said in the app's own words ("8 dollars"), a display formatter.
- `SettingsPage` draws its head as a band across the whole area (the page-head tokens' ground, rule and padding) with its title
  and line in the page's column; `PageHead` gains `column:` (`PageColumn.Settings` / `People`) to draw a page's head the same way. On the floor the
  band is transparent and the rule is `Length.PageHeadEdge`'s.
- Theme tokens for the runtime's busy spinner: `Colors.SpinnerInk` (default `currentColor`) and `Length.SpinnerSize` (default `1em`).
- `FontSize.PageSectionTitle` (default `Subhead`) and the `PageSectionHeading(text)` control — a page section's heading, smaller than
  the page title when a shell says so.
