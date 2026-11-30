# Mangly-Extension

Mangly-Extension is the official companion app for [Mangly](https://github.com/76eren/Mangly), the open-source manga and comic reader. It provides the tools needed to develop and package extensions, which act as content sources for the main Mangly app.

These extensions are imported into Mangly to fetch and display manga/comic content from supported websites.

---

## Status

This project is currently in active development. Expect frequent updates, breaking changes, and incomplete features as we iterate rapidly.

---

## Configuring `plugin.json`

Each plugin module needs a `plugin.json` in its root directory, next to its `build.gradle.kts` and `icon.svg`. See [the test source manifest](plugins/testsource/plugin.json) for an example.

The build copies this file unchanged into the `.mangly` archive as `meta/plugin.json`. Mangly reads it when importing or loading the extension.

```json
{
  "entryClass": "com.eren76.manglyextension.plugins.testsource.TestSource",
  "name": "TestSource",
  "version": "1.2",
  "targetApiVersion": 2
}
```

| Field | Required | JSON type | What to provide |
| --- | --- | --- | --- |
| `entryClass` | Yes | String | The fully qualified name of the extension's `Source` implementation, including its package and class name. It must match the compiled class exactly. |
| `name` | Yes | String | The extension's display name in Mangly. |
| `version` | Yes | String | The extension's release version, such as `"1.2"`. Update this when releasing a new version of the extension. |
| `targetApiVersion` | No | Integer or `null` | The Source API version the extension targets. Use the `Source.API_VERSION` value defined in the main Mangly app release you are developing and testing against. |

The required string fields must not be blank. The entry class must extend `Source` and have a constructor accepting `IPreferences?`, as shown in [TestSource.kt](plugins/testsource/src/main/kotlin/com/eren76/manglyextension/plugins/testsource/TestSource.kt).

`version` and `targetApiVersion` have different purposes. For example, an extension release `"1.2"` can target Source API version `2`. The example above declares API version `2`, so replace that number with the API version your extension targets. Supply it as a JSON integer, such as `2`, rather than a quoted string.

### API compatibility

The main Mangly app defines `Source.API_VERSION`. Extensions declare their target through `plugin.json`.

Mangly applies these checks when loading a source:

1. The extension must implement every abstract function required by the app's `Source` class, with compatible parameters and return types. This check always runs.
2. If `targetApiVersion` is provided, it must be greater than or equal to the app's `Source.API_VERSION`. A lower target API version disables the source and requires an extension update.
3. If `targetApiVersion` is omitted or `null`, Mangly uses the required-function check without comparing API versions. The source must still instantiate successfully.

A matching or higher target API version does not bypass the required-function check. When targeting a different Source API, implement its required functions and test the extension before changing `targetApiVersion`.

For an extension without a declared target API version, omit the field:

```json
{
  "entryClass": "com.eren76.manglyextension.plugins.testsource.TestSource",
  "name": "TestSource",
  "version": "1.2"
}
```

---

## How to build module for each plugin

```bash
.\gradlew.bat :plugins:testsource:build
```

This will generate a .mangly file, which then can be imported into the main App. 
The .mangly file is essentially a zip file containing the extension's code and resources.

---

## Disclaimer

This project does **not** host or distribute any manga, comics, or copyrighted material.

The Mangly Extension Builder exists solely as a **development tool**. It contains **no actual content sources**, only **sample/test extensions** for demonstration and testing purposes.

**We do not support or condone piracy.** Developers are responsible for ensuring their extensions comply with the terms of service and copyright laws of the content providers they target.

---
