## 1.1.0

* Added `Enviro.initializeFromFlavor()`: picks the environment from `--flavor`, then `--dart-define=ENVIRO_ENVIRONMENT`, then a fallback
* Added `EnviroEnvironment.fromName()` for case-insensitive name lookup
* Flavor detection uses `FLUTTER_APP_FLAVOR`, set by `flutter run/build --flavor`

## 1.0.1

* Added setter for fields
