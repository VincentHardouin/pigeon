# Changelog

## [1.1.1](https://github.com/VincentHardouin/pigeon/compare/v1.1.0...v1.1.1) (2026-12-28)


### Bug Fixes

* **plugin:** keep the scan of the last failed sync ([5c165b0](https://github.com/VincentHardouin/pigeon/commit/5c165b07955060770caf2aaa994b804ecdc0d851))
* **plugin:** log why gatttool rejected each candidate ([0457ebd](https://github.com/VincentHardouin/pigeon/commit/0457ebd8865df0601c7499f588f77f1f1c5ab91f))
* **plugin:** recover a sync that the e-reader slept through ([19dad36](https://github.com/VincentHardouin/pigeon/commit/19dad36d17d34480a82c7bc5f64f015588308cfa))
* **plugin:** recover when bluetoothd refuses to scan ([c304132](https://github.com/VincentHardouin/pigeon/commit/c3041326b3137bd8a1dfcf48b16ac8f2697aa40a))
* **plugin:** restart Bluetooth when bluetoothd refuses to scan ([056f632](https://github.com/VincentHardouin/pigeon/commit/056f6321ea9fb5e56d6dc0c1ede274a589e8956e))
* **plugin:** start a sync over when the e-reader slept during it ([404a48e](https://github.com/VincentHardouin/pigeon/commit/404a48eef1f3b8c87380a6417153a45fdd394d29))

## [1.1.0](https://github.com/VincentHardouin/pigeon/compare/v1.0.0...v1.1.0) (2026-11-22)


### Features

* **ios:** show the last BLE contact with the e-reader ([89bf479](https://github.com/VincentHardouin/pigeon/commit/89bf47924991f54aa20b66ee66f197a8fddf921b))
* **plugin:** keep a history of sync runs on the e-reader ([5afe17f](https://github.com/VincentHardouin/pigeon/commit/5afe17f601bf664d5d100a35711b4f240ce33845))


### Bug Fixes

* **ios:** re-add the GATT service after Bluetooth turns back on ([9d2a9f4](https://github.com/VincentHardouin/pigeon/commit/9d2a9f4eab099a40f2a21f8de5e0666377615d89))
* **plugin:** find the backgrounded iPhone app among nearby Apple devices ([2c735ad](https://github.com/VincentHardouin/pigeon/commit/2c735addaf39883c22c4cc4517aa0949cb7c2a73))
* **plugin:** parse the overflow area from real bluetoothctl output ([f6418cd](https://github.com/VincentHardouin/pigeon/commit/f6418cdaa98e75c2fe5dd8047e9dc2cd873cee2b))
* **plugin:** parse the overflow area when Bluetooth was just turned on ([0fb43d0](https://github.com/VincentHardouin/pigeon/commit/0fb43d0bcc56e434585b88f81875e8b482442204))
* **plugin:** retry a refused write once before giving up on the iPhone ([dd2fa42](https://github.com/VincentHardouin/pigeon/commit/dd2fa4292b6f24ef9b172d161d0a8eb5e3747fc6))
* sync with the iPhone app while it is in the background ([bb039d6](https://github.com/VincentHardouin/pigeon/commit/bb039d66211c366d7f153fc3a20825a5fb6ed1b9))
