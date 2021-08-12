This sample shows how to integrate **fts** with GetX.

Use the following [template](https://github.com/roipeker/flutter_translation_sheet/blob/main/example/wiki/samples/getx/step1/main.dart) as starting point.

It uses `GetMaterialApp` and a local `HomePageController` to control the counter.



## Table of contents:

<details>
<summary>Click to expand</summary>

- [Step 1](#step-1)
- [Step 2](#step-2)
- [Step 3](#step-3)
- [Step 4](#step-4)
- [Step 5](#step-5)
- [Step 6](#step-6)
- [Step 7](#step-7)
- [Make language change](#make-language-change)
- [Modifying Translations](#modifying-translations)

</details>

## step 1

If you come from the [Setup Wiki](https://github.com/roipeker/flutter_translation_sheet/wiki/Configuration-setup), delete the following folders and their contents so you can start clean:

* /strings/
* /assets/
* /lib/i18n/

Add the needed dependencies in `pubspec.yaml`, as stated in the [docs](https://github.com/jonataslaw/getx#installing):

```yaml
dependencies:
  flutter:
    sdk: flutter
  get:
```


## step 2

Let's take the Strings from the [template app](https://github.com/roipeker/flutter_translation_sheet/blob/main/example/wiki/samples/getx/step1/main.dart).

Open your terminal and execute:
```bash
fts extract -s -p lib/ -o strings/strings.yaml
```

<details>
<summary>show sample</summary>

![fts extract output.](https://user-images.githubusercontent.com/33768711/128784203-469db47f-076c-477e-8abd-a5a86451cff4.png)

</details>

*extract* searches recursively in `--path lib/` for any dart files (check `fts extract --help` to define other extensions), and tries to capture the Strings it finds, by default creating the keys based on a counter (`textN`) and a folder-file structure.

_strings/strings.yaml_

```yaml
main:
  text1: "{{value}}"
  text2: A beautiful counter
  text3: "You have pushed the button this many times:"
  text4: Increment
```


> The Counter App template is very basic, just a few lines of code. But in real projects, `extract` can truly help to keep the keys and strings in a single place very fast.

Clean, and rename keys in the master strings file to keep what we will use:

```yaml
appbarTitle: A beautiful counter
message: "You have pushed the button this many times:"
tooltip: Increment
```


## step 3

Configure the output from trconfig.yaml

Open trconfig.yaml and comment (or remove) the following line:
 
```yaml
#output_arb_template: lib/l10n/intl_*
```
We will not use .arb files this time.

Also make these changes:

```yaml
entry_file: strings/strings.yaml

dart:
## let's make use of hardcoded generated Maps for messages.
  use_maps: true.
```

With comments removed, trconfig.yaml should look like this:

```yaml
output_json_template: assets/i18n/*.json
entry_file: strings/strings.yaml
param_output_pattern: "{*}"
dart:
  output_dir: lib/i18n
  keys_id: TKeys
  translations_id: TData
  use_maps: true
locales:
  - en
  - es
  - ja

gsheets:
  use_iterative_cache: false
  credentials_path: credentials.json
  spreadsheet_id: {SHEET_ID} ## Sheet id from Configuration setup page.
  worksheet: Sheet1
```

***

## step 4

In the Terminal execute `fts run` again. The output might be a little verbose, but shows you the progress while it tries to sync the data, clearing some, now, inexistent keys from the sheet and creating new rows for the data we just defined in `strings.yaml`.


<details>
<summary>The worksheet should look like this:</summary>

![new data in google sheet](https://user-images.githubusercontent.com/33768711/128784882-134548b0-596a-47ec-861d-6b064e26218c.png)

</details>



<details>
<summary>And your project should have new files and folders generated:</summary>

![getx project view](https://user-images.githubusercontent.com/33768711/128785044-f25f3a70-58c1-4cac-aac8-229c87ab4da9.png)

</details>

## step 5

Open `lib/main.dart` and modify `GetMaterialApp` to support locales:

```dart
import 'i18n/i18n.dart';
/// ...
return GetMaterialApp(
  debugShowCheckedModeBanner: false,
  localeResolutionCallback: (_, __) => const Locale('en'),
  locale: Locale('es'), /// new
  supportedLocales: AppLocales.supportedLocales, /// new
  translationsKeys: TData.byText, /// new
  home: HomePageView(),
);
```

> Warning:
> In Flutter >= 2.2.3, setting `localeResolutionCallback` avoids the exception "No MaterialLocalizations found." when not using `flutter_localizations` dependency.

Set an existing locale to `GetMaterialApp`... the default template already generated _en_, _es_ and _ja_ if you didn't modify it.

Getx localization works with a [simple key/value Map](https://github.com/jonataslaw/getx#internationalization)... that's why we defined `use_maps: true` in trconfig.yaml. 
Yet, with this simple approach, we will be able to load external .json files and use the same code.


By using `TData.byText` we will associate the master text to the yaml keys, instead of consuming the keys. So just append `.tr` to your Strings. Let's change the AppBar's title:

```dart
appBar: AppBar(
  title: Text('A beautiful counter'.tr),
),
```

After hot-restart you should see:
![getx localized appbar title in es](https://user-images.githubusercontent.com/33768711/128787299-9100cca7-15d2-435a-b9ad-e84a1482746c.png)

Is really easy to get a String translated in this way; yet, we should agree that relying on existing Strings in the app as keys **is dangerous**, and doesn't scale well. Just know that you have the option to quickly localize your Strings this way.

To be safe, we'll use the keys instead.

Change in `GetMaterialApp`:
```dart
translationsKeys: TData.byKeys,
```

Using the keys defined in trconfig.yaml, in [step 2](#step-2), we access the `Map` associated with the current locale. 

Let's change the AppBar's title again:

```dart
appBar: AppBar(
  // title: Text('A beautiful counter'.tr),
  title: Text('appbarTitle'.tr), // new
),
```

You should see exactly the same text. 
Using keys like this allow us to change the master text independently from the code, and scale without issues. But in bigger apps, when you have hundreds of localized strings, becomes tedious very soon to look which key is the correct one for specific UI element. 

Also, hardcoded Strings are error-prone, let's say we make a typo and write `appbarTitl` or `appbartitle` ... the key doesn't exists in the translation `Map`, and even if the missing key error will be visible on screen while you test your app; if the app is big enough, with several nested Routes, it will become risky to make a mistake you will not notice.

That's why we have `keys_id: TKeys` in trconfig.yaml. 
It resolves the key access in a Type-safe way, navigating through the objects, replicating the master text structure in strings.yaml

```dart
appBar: AppBar(
  // title: Text('A beautiful counter'.tr),
  // title: Text('appbarTitle'.tr), 
  title: Text(TKeys.appbarTitle.tr), // new
),
```

Now, we have code hints in the IDE for the keys (remember it just resolves the actual key String, so you have to add the `.tr`)

![using TKeys in getx](https://user-images.githubusercontent.com/33768711/128789707-589b1b5b-32f7-441c-a3f1-96c24f44d1a5.png)

## step 6

Maybe you notice we need to add the variable `counter` in our Strings

### GetX Placeholders

In getx you have 2 ways to add the placeholders:
- using positional arguments `List<String>`
- or [parameters](https://github.com/jonataslaw/getx#using-translation-with-parameters) `Map<String,String>`.

The translation parameters in GetX are interpreted as `@variable`, so we need to modify trconfig.yaml to generate placeholders in that fashion. That's the purpose of `param_output_pattern`:

```yaml
## param_output_pattern: "{*}"
param_output_pattern: "@*" ## new
```

As we don't change our master data structure in strings.yaml, you can run `fts fetch`.

Let's change the code to take parameters:

```dart
body: Center(
  child: Column(
    mainAxisAlignment: MainAxisAlignment.center,
    children: <Widget>[
      Obx(
        () => Text(
          TKeys.message.trParams({'counter': controller.counterText}),
        ),
      ),
    ],
  ),
),
```

... hot-restart:

![getx trParams](https://media.giphy.com/media/xuBg25UIG3BeyV5jm8/giphy.gif)


## step 7

### fts code utilities:

As we noticed, `fts` generates some utility code at `lib/i18n/i18n.dart` to simplify part of the integration.

`AppLocales` contains the available Locales and `LangVo` objects (`LangVo` (ValueObjects models) holds some useful properties: english name, native name, emoji flag and locale id and instance) of the current available locales.

For quick tests switching languages, `SimpleLangPicker`, is a dropdown menu that automatically fills the items with `AppLocales.available`.

#### Make language change

In order to change Locale (language), we need to re-build `GetMaterialApp`, with Getx is [pretty simple](https://github.com/jonataslaw/getx#change-locale), just call `Get.updateLocale()` and the Widgets will rebuild. 

Let's add the language selector:

```dart
appBar: AppBar(
  title: Text(TKeys.appbarTitle.tr),
  actions: [
    SimpleLangPicker(
      onSelected: Get.updateLocale,
      selected: Get.locale,
    ),
  ],
),
```

![SimpleLangPicker](https://media.giphy.com/media/afCWxy24jLUccKgs4v/giphy.gif)


The power of **fts** is the simplicity to keep a single structured data source.
Add a [a few more languages](https://cloud.google.com/translate/docs/languages) to trconfig.yaml.

```yaml
locales:
  - en
  - es
  - ja
  - fa # Persian
  - el # Greek
  - ru # Russian 
  - zh # simplified Chinese
```

open Terminal and run:

`fts run`

Right away, new columns in your worksheet will hold the new available locales with the automatic translations and everything will be synced (also the [app bundles](https://github.com/roipeker/flutter_translation_sheet/wiki/Integration-with-Flutter-Intl/_edit#localizing-ios-and-macos).)


... hot-restart

![new locales on hot reload](https://media.giphy.com/media/ITFOLkEAr62zgyyEbL/giphy.gif)


### Modifying translations

If you speak Spanish, you can spot the inaccurate translations in the `es` column in the worksheet.

When you try to edit the cell's text, you will see the translate formula instead:
![cell formula](https://user-images.githubusercontent.com/33768711/128791948-e3b2fd7a-c10e-4e64-8b3e-5a74729e7c86.png)

Although you can type right away and replace the cell's content with the raw text, might be more practical to have the raw translated text:

1. Select all cells (⌘+A or Ctrl+A)
1. Copy (⌘+C or Ctrl+C)
1. Paste "special" (⌘+Shift+V or Ctrl+Shift+V)

Or right click on the selection and find the context menu item:
![Paste Special](https://user-images.githubusercontent.com/33768711/128792123-bb9c6b6d-04bb-49c8-8f46-cf4e005126b0.png)

Every row requires a modification:
* "Un hermoso mostrador" > "Un hermoso contador"
* "Has presionado el botón {{0}} Times:" > "Has presionado el botón {{0}} veces:"
* "Incremento:" >  "Incrementar"

`fts` needs to get the updated strings from the sheet...

Instead of using the `run` command, we can use `fetch`, as there's no need to sync the source data into the sheet... only retrieve the values, so overall, it's a faster and lighter process, as long as you didn't change the keys or master text in `strings.yaml`. In that case your data will end up out of sync.

Run in your terminal:
```bash
fts fetch
```

And the output files (dart files in this case) will be updated:

![update text with fts fetch](https://media.giphy.com/media/XCMHFNMZNbMI5PZIoJ/giphy.gif)

***

Later we will show how to use the generated json files to load your localized texts at runtime.