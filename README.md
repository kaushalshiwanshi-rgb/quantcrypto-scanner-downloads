# QuantCrypto Scanner

**A lightweight command-line tool for cryptography inventory and heuristic static analysis.**

[![Latest release](https://img.shields.io/github/v/release/kaushalshiwanshi-rgb/quantcrypto-scanner-downloads?label=latest%20release)](https://github.com/kaushalshiwanshi-rgb/quantcrypto-scanner-downloads/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-blue)](https://github.com/kaushalshiwanshi-rgb/quantcrypto-scanner-downloads/releases/latest)
[![License](https://img.shields.io/badge/license-proprietary-red)](./LICENSE)

QuantCrypto Scanner helps security practitioners inspect software for cryptography-related indicators and build an inventory for further assessment. It is distributed as a Windows x64 executable; Python source code and build automation are maintained separately in a private repository.

## Download

**Current release: [QuantCrypto Scanner v0.2.0](https://github.com/kaushalshiwanshi-rgb/quantcrypto-scanner-downloads/releases/tag/v0.2.0)**

Download **QuantCryptoScanner-Windows-x64.zip** from the release assets. Extract the ZIP to a folder before running the executable.

## Quick start

1. Download the Windows x64 ZIP from the release page.
2. Extract the ZIP.
3. Open PowerShell or Command Prompt in the extracted folder.
4. Run the help command:

   **PowerShell**
   ```powershell
   .\QuantCryptoScanner.exe --help
   ```

   **Command Prompt**
   ```bat
   QuantCryptoScanner.exe --help
   ```

5. Follow the options and examples displayed by the tool. The ZIP also includes `README.txt` with usage guidance.

> This is a command-line application, not a graphical Windows app. A terminal is required.

## What it does

- Performs heuristic static analysis for cryptography-related indicators.
- Helps create a cryptography inventory for follow-up review.
- Surfaces candidate findings that a security practitioner can investigate.

The scanner is an aid to assessment, not a replacement for code review, testing, or expert judgment.

## Intended use

Designed as an initial aid for developers, application security teams, and security researchers who are assessing cryptographic usage in software they are authorized to inspect.

Only scan software and systems you own or have explicit permission to assess.

## Important limitations

- Heuristic results can include false positives and false negatives.
- A finding is a lead for manual validation, not proof that a vulnerability exists.
- A clean scan does not prove that software is secure or that it uses quantum-safe cryptography.
- The tool does not provide a security certification or guarantee regulatory compliance.
- The current published build targets **Windows x64**. Other platforms are not covered by this release.

## Release integrity and source

Releases are versioned and published from the project's build workflow. Review the release notes and downloaded asset before use. The Python source and build workflow are kept in a private repository; this public repository is for end-user downloads and documentation.

## Feedback and issues

Please use the [GitHub Issues page](https://github.com/kaushalshiwanshi-rgb/quantcrypto-scanner-downloads/issues) to report a reproducible packaging or documentation problem. Do not include secrets, private source code, or sensitive assessment data in an issue.

## License and commercial permission

QuantCrypto Scanner is proprietary software and is **not open source**. The [LICENSE](./LICENSE) file describes the limited personal, non-commercial evaluation permission and restrictions.

**Commercial use requires prior explicit written approval in digital form from the project owner.** A request or informal discussion is not approval. Redistribution, modification, and sublicensing are also restricted unless separately authorized in writing.

The license notice is a project-drafted starting point, not a substitute for legal advice.