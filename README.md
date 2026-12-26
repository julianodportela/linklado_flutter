<p align="center">
  <img src="assets/logo_linklado.png" alt="Logo do Linklado" width="180">
</p>

# Linklado

**Português** · [English](README.en.md)

O Linklado é um teclado digital gratuito e de código aberto para as línguas indígenas da Amazônia. Ele reúne letras e diacríticos que faltam nos teclados comuns, como `ʉ`, `ɨ`, `ɛ`, `ŋ` e `ü̃`, e atende a mais de 50 línguas.

O Linklado não coleta, armazena nem transmite nenhum texto digitado.

## Baixar

| Plataforma | Situação |
|---|---|
| Android | [Google Play](https://play.google.com/store/apps/details?id=com.linklado.tuklado.tuklado_flutter) |
| iPhone e iPad | [App Store](https://apps.apple.com/app/linklado/id6444014624) |
| Windows | [Microsoft Store](https://www.microsoft.com/store/productId/9NC03Q98DGF9) |
| macOS | Em desenvolvimento, ainda não lançado |

## Como funciona

- **Android e iOS:** o Linklado é instalado como um teclado do sistema. O aplicativo mostra o passo a passo para ativá-lo. As teclas em roxo trazem os caracteres especiais.
- **Windows e macOS:** uma pequena janela fica sobre as outras e insere o caractere escolhido no programa que você está usando. No macOS, é preciso dar permissão de Acessibilidade.

## Desenvolvimento

Você precisa do [Flutter](https://docs.flutter.dev/get-started/install) (canal stable) e, para Android, do Java 17.

```bash
git clone https://github.com/julianodportela/linklado_flutter.git
cd linklado_flutter
flutter pub get
flutter run              # celular ou emulador conectado
flutter run -d windows   # Windows
flutter run -d macos     # macOS
```

| Caminho | Conteúdo |
|---|---|
| `lib/` | Interface em Flutter, com um arquivo por plataforma |
| `android/app/src/main/java/.../Linklado.kt` | Teclado Android |
| `ios/Linklado/Linklado.swift` | Teclado iOS |
| `lib/linklado_windows.dart` | Teclado Windows |
| `lib/linklado_macos.dart` e `macos/Runner/` | Teclado macOS |

## Como contribuir

Falta um caractere da sua língua? Encontrou um erro? [Abra uma issue](https://github.com/julianodportela/linklado_flutter/issues) dizendo qual é a língua, o caractere e, se possível, uma palavra de exemplo. Pull requests também são bem-vindos.

Uma boa primeira contribuição: `test/widget_test.dart` ainda é o teste padrão do Flutter e precisa ser substituído por testes do Linklado.

## Quem faz

O Linklado foi criado por Juliano Portela e Samuel Minev-Benzecry, em colaboração com as pesquisadoras Noemia Ishikawa e Ana Carla Bruno, do Instituto Nacional de Pesquisas da Amazônia (INPA). Foi semifinalista do Prêmio Jabuti em 2023 e finalista em 2024, e deu origem ao [Instituto de Sustentabilidade Linguística da Amazônia (ISLA)](https://islamazonia.org).

## Licença

Copyright (C) 2022-2026 Juliano Portela e Samuel Minev-Benzecry

O Linklado é software livre: você pode redistribuí-lo e/ou modificá-lo sob os termos da GNU General Public License, versão 3, conforme publicada pela Free Software Foundation. Este programa é distribuído na esperança de que seja útil, mas SEM QUALQUER GARANTIA. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
