Pour générer une version Play Store de Tchap Android, il faut merger des modifications sur la branche `main` (souvent à partir de `develop`) et ajouter un tag de version.

Ce tag de version est le numéro de version de la version Tchap Android qui va être poussée sur le Play Store (ex '2.8.3').

Ce tag de version doit correspondre à la version interne de l'application. Celle-ci est définie dans `vector-app/build.gradle` : 
```
// Note: 2 digits max for each value
ext.versionMajor = 2
ext.versionMinor = 8
ext.versionPatch = 3
```

Une fois ces modifications mergées sur laq branche `main` et le tag ajouté, la CI GitHub va produire les APK Tchap Android non signés (ceux-ci sont trouvables dans les 'actions').

Ces APK doivent ensuite être signés. Ils pourront ensuite être uploadés à la main sur la console développeur du Google Play Store.

### Problème de sécurité
Les APK déployés sur les appareils NEO de la gendarmerie sont signés avec la même clé. Pour des raisons de sécurité, seul Julien Dauphant a accès à cette clé. C'est donc lui qui signe les APK pour le Play Store.

### Tchap pour les appareils NEO
Les APK destinés aux appareils NEO de la gendarmerie sont les versions FDroid car les NEO n'ont pas les Google Play Services d'installés.

L'ANSSI prépare les versions FDroid. À partir du code source de la version classique, l'ANSSI fait des modifications dont l'équipe Tchap ne connaît rien. Puis elle signe et prépare au déploiement cette version NEO de l'application Tchap.

### Amélioration envisagée
Il est envisagé d'avoir des clés distinctes pour signer la version Play Store et la version NEO.

Actuellement, la console Play Store semble posséder une clé et signer elle-même la version poussée sur le Play Store. À confirmer.