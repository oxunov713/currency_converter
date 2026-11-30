# Currency Converter

Converts between the Uzbek som and other currencies using the official rates of the Central Bank of Uzbekistan (cbu.uz).

- Today's rates for every currency the Central Bank publishes, with country flags
- Convert in both directions, numbers formatted with thousands separators as you type
- Shows a notice when you're offline instead of failing quietly
- Uzbek, Russian and English
- Portrait and landscape layouts

## Stack

Flutter, flutter_bloc (one cubit for conversion, one for connection state), dio, connectivity_plus, country_flags, intl.

```
lib/
  bloc/        converter and connection cubits
  data/        Central Bank API client
  model/       currency model
  ui/          screens
  localization/
```

```bash
flutter pub get
flutter run
```
