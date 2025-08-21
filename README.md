# 1. Dependencies'leri indir
flutter pub get

# 2. Hive model'leri generate et
flutter packages pub run build_runner build --delete-conflicting-outputs

# 3. Flutter doctor kontrol (opsiyonel)
flutter doctor
