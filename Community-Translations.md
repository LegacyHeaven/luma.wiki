# Community Translations

Luma's interface is fully translatable. It ships with English and Dutch, and adding another language is one JSON file - no code changes, no rebuild.

## Where locale files live

The first time Luma runs, it seeds `<config dir>/locales/` with a copy of every built-in locale (see [Configuration](Configuration) for where `<config dir>` is on your platform). Each file is `<locale-id>.json` - a flat object of `"key": "translated string"` pairs, one per UI string.

Any `.json` file you drop into that folder becomes a selectable language in Settings' Language section, live, without a restart - the filename (minus `.json`) is the locale's id.

## Making a translation

1. Copy `<config dir>/locales/en.json` to `<config dir>/locales/<your-locale-id>.json` - use a short id, e.g. `de`, `fr`, `pt-br`.
2. Add a `"_display_name"` key with the name your language should show as in the picker (e.g. `"Deutsch"`). It isn't itself a UI string - it's stripped out before the strings reach the app.
3. Translate the rest of the values. Leave the keys themselves alone; they're just lookup ids and aren't shown anywhere.
4. Open Settings' Language section - your locale should already be listed. Pick it to see your translation live.

You don't need to translate every key to start. Luma always builds each locale by merging your file on top of a complete English base, so anything you haven't translated yet (or a key added in a later Luma version that your file predates) just shows in English rather than breaking or showing blank.

## Two special string formats

A few strings carry placeholders - keep these tokens in your translation, just move them wherever your language's word order needs them to go:

- **`{0}`, `{1}`, ...** - filled in with a value at runtime, e.g. `"Update failed: {0}"`.
- **`{code}...{/code}`** - the wrapped text renders in a `<code>` span. Used for things like key names in the search hint: `"type {code}!bang{/code} before your search"`.

## Tips for translators

- Check your translation in both the main window and the spotlight - the spotlight is narrower, so a string that wraps fine in the main window can crowd the smaller bar.
- Keep placeholder tokens (`{0}`, `{code}...{/code}`) intact even if your language's grammar wants the surrounding words in a different order - move the token, don't drop or rewrite it.
- If a string reads awkwardly out of context, look at where else it's used - the same key can appear in more than one place, so a translation that fits one spot should still make sense in the other.
- It's fine to submit a partial translation. Untranslated keys fall back to English automatically (see above), so there's no requirement to finish every string before it's useful to someone.

<details>
<summary><b>Contributing your translation back</b> (click to expand) - for making your locale one of the built-in options everyone gets automatically.</summary>

Once you're happy with it, you can add it to the repo itself so everyone gets it out of the box: put your file at `src-tauri/resources/locales/<locale-id>.json`, add its `(id, display_name)` entry to `BUILTIN_LOCALES` in `src-tauri/src/locales.rs`, and open a PR (see [Contributing](Contributing)). It'll need a rebuild to test that part, since built-in locales are compiled into the binary - but the translation work itself is done entirely by editing a JSON file, same as testing it locally.

</details>

## Next

- [Configuration](Configuration) for the `locale` config field and config directory paths
- [Contributing](Contributing) for how to open a PR