# NFC e-Passport Reader

A native Android application built with **React Native and TypeScript** for reading NFC-enabled electronic passports. The workflow combines machine-readable zone (MRZ) capture, NFC chip communication, ICAO 9303 Basic Access Control (BAC), secure messaging, selected data-group extraction, and a local scan-result report.

> **Security and validation notice:** This is a research/engineering project, not a certified border-control or identity-verification product. The documented implementation does not complete the full eMRTD trust chain: Passive Authentication hash comparison is not the same as validating the government's Document Signer Certificate (DSC) and Country Signing CA (CSCA) chain. Do not use its result as proof of identity or passport authenticity.

## Implemented workflow

1. **Consent** — presents the data-processing consent screen and starts a scan session.
2. **MRZ capture** — scans or accepts MRZ text and validates ICAO check digits for supported formats.
3. **NFC access** — communicates with the passport chip and performs BAC-based access where supported.
4. **Data extraction** — reads documented data groups such as DG1, DG2, and the Security Object Document (SOD).
5. **Result and report** — displays scan status, keeps session history in the app, and offers a user-initiated report export.

The app includes separate screens for Home, Consent, MRZ Scanner, NFC Scan, Passport Result, History, About, and Dashboard.

## Technical stack

| Area | Libraries / standards |
|---|---|
| Mobile application | React Native 0.84, React 19, TypeScript |
| Navigation | React Navigation 7 |
| NFC | `react-native-nfc-manager` |
| Camera and OCR | Vision Camera, Google ML Kit Text Recognition |
| Passport cryptography | CryptoJS; BAC and secure-messaging routines |
| File/report handling | `react-native-fs`, native share integration |
| Testing and quality | Jest, ESLint |
| Document standards | ICAO 9303, ISO 14443-4, ISO 7816-4 |

## Requirements

- Node.js **22.11.0 or newer** (see `package.json`).
- Android Studio with a compatible Android SDK and JDK.
- Android device or emulator for general UI development.
- A **physical Android device with NFC** for passport-chip testing.
- React Native native-development environment configured using the official [React Native environment setup guide](https://reactnative.dev/docs/set-up-your-environment).

The repository includes Android and iOS project folders, but the documented NFC configuration and testing target Android. iOS support is not established by this README.

## Setup

Clone the repository and install JavaScript dependencies:

```bash
git clone https://github.com/didar-ali-deed/NFC-e-Passport-reader.git
cd NFC-e-Passport-reader
npm install
```

Start Metro in one terminal:

```bash
npm start
```

In another terminal, build and launch on Android:

```bash
npm run android
```

For iOS, follow the React Native iOS setup instructions and install CocoaPods dependencies before attempting a build:

```bash
bundle install
bundle exec pod install
npm run ios
```

The iOS command is included by the React Native template; it should not be interpreted as evidence that NFC passport reading has been implemented or tested on iOS.

## Development checks

Run the configured lint and test scripts:

```bash
npm run lint
npm test
```

## Security model and limitations

The project documentation describes the following capabilities and gaps:

| Capability | Documented status |
|---|---|
| MRZ parsing and check-digit validation | Implemented for TD3; TD1 parser is documented |
| BAC mutual authentication | Implemented |
| Secure Messaging | Implemented using 3DES-based routines |
| Passive Authentication data-group hash comparison | Implemented for documented groups |
| DSC signature and CSCA certificate-chain validation | Not implemented |
| PACE | Not implemented |
| Chip Authentication | Not implemented |
| Extended Access Control and protected biometric groups | Not implemented |
| Full TD1 identity-card scan flow | Not implemented |
| Persistent scan history across app restarts | Not implemented / in-memory according to project documentation |
| iOS NFC passport reading | Not verified |

A matching data-group hash against the SOD only checks consistency with the hash recorded in that SOD. Without validating the SOD signature and certificate chain against trusted country certificates, it does **not** establish that a government authority issued the document. BAC is also an access-control mechanism, not a complete authenticity check.

## Privacy considerations

Passport MRZ values, chip data, and face images are highly sensitive personal information. The project documentation describes processing them in memory and allowing report export at the user's request. Before using real documents, review the implementation and verify data handling on the target device, including logs, crash reports, temporary files, backups, and exported reports. Do not commit passport images, MRZ data, keys, or real scan reports to the repository.

## Project documentation

The detailed engineering notes are available in [PROJECT_DOCUMENTATION.md](PROJECT_DOCUMENTATION.md). They describe the screen flow, MRZ parsing, BAC and Secure Messaging implementation, APDU handling, data groups, and known protocol limitations.

## Current project status

This repository contains a substantial React Native application structure and passport-reading workflow. Hardware compatibility and cryptographic correctness depend on the passport chip, device NFC implementation, and protocol details. Successful compilation or a successful BAC exchange alone is not a security certification.

## License

Check the repository's license file and third-party dependency terms before redistributing this project or derived components.
