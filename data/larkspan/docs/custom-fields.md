# Custom fields

Custom fields let you add your own information to tasks, such as a budget, a customer name or a risk level.

## Field types

| Type | What it accepts | Example |
|---|---|---|
| Text | Any text | Acme Corp |
| Number | Digits, an optional minus sign and one decimal point | 1250.50 |
| Date | A calendar date | 2026-03-14 |
| Dropdown | One value from a list you define | High |
| Person | A member of the workspace | Dana Lee |

## ERR-4220: custom field type mismatch

ERR-4220 means a value doesn't fit the field's type. The most common case is a Number field that gets text, such as "USD 1,250". Number fields don't accept currency signs, letters or thousands separators. Write 1250 instead.

You see ERR-4220 when you type into the field, when an import fills it, and when the API or an automation sets it.

## Changing a field's type

You can change a field's type under Project settings > Custom fields. Values that don't fit the new type are cleared, so export the project first if you want to keep them.
