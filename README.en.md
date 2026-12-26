<p align="center">
  <img src="assets/logo_linklado.png" alt="Linklado logo" width="180">
</p>

# Linklado

[Português](README.md) · **English**

Linklado is a free, open-source digital keyboard for the Indigenous languages of the Amazon. It brings together letters and diacritics that ordinary keyboards leave out, such as `ʉ`, `ɨ`, `ɛ`, `ŋ` and `ü̃`, and covers more than 50 languages.

Linklado does not collect, store or transmit anything you type.

## Download

| Platform | Status |
|---|---|
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.linklado.tuklado.tuklado_flutter) |
| iPhone and iPad | [App Store](https://apps.apple.com/app/linklado/id6444014624) |
| Windows | [Microsoft Store](https://www.microsoft.com/store/productId/9NC03Q98DGF9) |
| macOS | In development, not yet released |

## How it works

- **Android and iOS:** Linklado installs as a system keyboard. The app walks you through turning it on. The purple keys hold the special characters.
- **Windows and macOS:** a small window stays on top of the others and types the character you choose into the program you are using. macOS requires the Accessibility permission.

## Development

You need [Flutter](https://docs.flutter.dev/get-started/install) (stable channel) and, for Android, Java 17.

```bash
git clone https://github.com/julianodportela/linklado_flutter.git
cd linklado_flutter
flutter pub get
flutter run              # connected phone or emulator
flutter run -d windows   # Windows
flutter run -d macos     # macOS
```

| Path | Contents |
|---|---|
| `lib/` | Flutter interface, one file per platform |
| `android/app/src/main/java/.../Linklado.kt` | Android keyboard |
| `ios/Linklado/Linklado.swift` | iOS keyboard |
| `lib/linklado_windows.dart` | Windows keyboard |
| `lib/linklado_macos.dart` and `macos/Runner/` | macOS keyboard |

## Contributing

Is a character from your language missing? Found a bug? [Open an issue](https://github.com/julianodportela/linklado_flutter/issues) with the language, the character and, if you can, an example word. Pull requests are welcome too.

A good first contribution: `test/widget_test.dart` is still Flutter's default test and needs to be replaced with tests for Linklado.

## Who makes it

Linklado was created by Juliano Portela and Samuel Minev-Benzecry, in collaboration with researchers Noemia Ishikawa and Ana Carla Bruno of Brazil's National Institute of Amazonian Research (INPA). It was a semifinalist for the Prêmio Jabuti in 2023 and a finalist in 2024, and it led to the founding of the [Instituto de Sustentabilidade Linguística da Amazônia (ISLA)](https://islamazonia.org).

## License

Copyright (C) 2022-2026 Juliano Portela and Samuel Minev-Benzecry

Linklado is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License, version 3, as published by the Free Software Foundation. This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY. See [LICENSE](LICENSE) for details.
