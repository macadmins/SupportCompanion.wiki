# Localization

Support Companion is localized in:

- Swedish
- Norwegian Bokmål
- French
- German
- Japanese

If the Mac's language is not one of these, the app falls back to **English**, which is the source
language.

Strings live in a single string catalog,
[`SupportCompanion/Localizable.xcstrings`](https://github.com/macadmins/SupportCompanion/blob/main/SupportCompanion/Localizable.xcstrings),
which Xcode edits directly.

## Contributing a language

Pull requests are welcome. Open the string catalog in Xcode, add your language, and translate the
entries — Xcode will show you which ones are still missing. Entries are keyed by name, so a
translation that is left out falls back to English rather than showing a key.
