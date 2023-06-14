Pour générer une version Play Store de Tchap Android, il faut merger des modifications sur la branche `main` (souvent à partir de `develop`) et ajouter un tag de version.

Ce tag de version est le numéro de version de la version Tchap Android qui va être poussée sur le Play Store (ex '2.8.3').

Ce tag de version doit correspondre à la version interne de l'application. Celle-ci est définie dans `vector-app/build.gradle` : 
```
// Note: 2 digits max for each value
ext.versionMajor = 2
ext.versionMinor = 8
ext.versionPatch = 3
```

Il faut aussi mettre au même niveau le numéro de version dans le fichier `towncrier.toml`.

Une fois ces modifications mergées sur laq branche `main` et le tag ajouté, la CI GitHub va produire les APK Tchap Android non signés (ceux-ci sont trouvables dans les 'actions').

Ces APK doivent ensuite être signés. Ils pourront ensuite être uploadés à la main sur la console développeur du Google Play Store.