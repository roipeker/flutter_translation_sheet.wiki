We should start this Wiki with the basics I guess, so let's installing the **fts** cli tool.

Open your Terminal and type:

```bash
flutter pub global activate flutter_translation_sheet
```

Once is installed you should see something like:

```bash
Downloading flutter_translation_sheet 1.0.15+31...
Precompiling executables...
Precompiled flutter_translation_sheet:main.
Installed executable fts.
Activated flutter_translation_sheet 1.0.15+31.
```

Now, lets check if it's installed properly:

```bash
fts --version
```

First time you run it, the kernel binary will be generated, so it might show:
```
Can't load Kernel binary: Invalid SDK hash.
Precompiling executable... (7.2s)
Precompiled flutter_translation_sheet:main.
1.0.15+31
```

Now let's see how to [Setup a project](https://github.com/roipeker/flutter_translation_sheet/wiki/Configuration-setup).
