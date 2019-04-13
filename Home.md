Welcome to the flutter-sqlite-m8-generator wiki!


## Example project

### Generate 

After changing models you must to regenerate database proxies. 

```bash
cd ./example
flutter packages get
flutter packages pub run build_runner build --delete-conflicting-outputs
```

### Integration test

```bash
cd ./example
flutter drive --target=test_driver/app.dart
```