<p align="center">
  <img src="src/main/resources/META-INF/pluginIcon.svg" width="80" height="80" alt="Jetclipse Nostalgia logo">
</p>

# Jetclipse Nostalgia

Light themes for JetBrains IDEs, inspired by the classic look of the Eclipse IDE.
They bring back its familiar editor colors and file icons.

![Jetclipse Nostalgia](docs/screenshots/jetclipse-standard.png)

## Features

- Three light themes that share one editor color scheme
- Editor colors based on the Eclipse Java defaults
- Classic icons for projects, folders, packages, classes, interfaces, enums, records, and libraries

## Themes

### Jetclipse Nostalgia

The default variant. It is based on Islands Light, with a light blue window background. See the screenshot above.

### Jetclipse Nostalgia Classic

A flat look without islands.

![Jetclipse Nostalgia Classic](docs/screenshots/jetclipse-classic.png)

### Jetclipse Nostalgia Retro

Light blue window frames, blue tabs, and compact rows.

![Jetclipse Nostalgia Retro](docs/screenshots/jetclipse-retro.png)

## Compatibility

Requires version 2025.3 or later of a JetBrains IDE. The plugin depends only on the common platform, so it is not
limited to IntelliJ IDEA. So far, it has been tested in IntelliJ IDEA 2026.3.

## Installation

1. Build the plugin as described below.
2. In your IDE, open **Settings | Plugins**, click the gear icon, and choose **Install Plugin from Disk...**.
3. Select the ZIP file from `build/distributions`.
4. Choose a theme in **Settings | Appearance & Behavior | Appearance**.

## Development

Build the plugin:

```shell
./gradlew buildPlugin
```

Start a test IDE with the plugin installed:

```shell
./gradlew runIde
```

On Windows Command Prompt, use `gradlew.bat` instead of `./gradlew`.

## License and credits

This project is licensed under the [Eclipse Public License 2.0](LICENSE).

The icons and editor colors are derived from the
[Eclipse Platform](https://github.com/eclipse-platform/eclipse.platform) and
[Eclipse JDT UI](https://github.com/eclipse-jdt/eclipse.jdt.ui) projects, which use the same license.
See [NOTICE.md](src/main/resources/theme/icons/eclipse/NOTICE.md) for details about the icons.

This project is not affiliated with or endorsed by the Eclipse Foundation or JetBrains.
Eclipse is a trademark of the Eclipse Foundation.
