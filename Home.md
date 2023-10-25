# Bienvenue dans la nouvelle version de Tchap-Android ! 

## Au programme 

Tchap Android V2 instaure un nouveau socle qui permettra d'introduire des nouveautés plus simplement dans votre application, et de la maintenir aux meilleurs standards fonctionnels et de sécurité. 


### Une organisation simplifiée

* Disparition de l'onglet contacts
* Disparition des favoris


### Une interface plus ergonomique

* Design épuré
* Icônes plus lisibles
* Disponibilité du mode sombre

### Une application plus performante

* Délais de chargement plus courts

## Comment se procurer Tchap Android V2 ? 

**Si vous avez accès au [Google Play Store](https://play.google.com/store/apps/details?id=fr.gouv.tchap.a&gl=FR),** vous pouvez directement y télécharger l'application.

**Pour les détenteurs d'appareils sécurisés ne pouvant accéder au Play Store,** l'application peut être téléchargée via la plateforme dédiée mise à disposition par votre administration. 

Il est également possible de l'installer manuellement en suivant les étapes suivantes :


## Quelles versions d'APKs choisir pour le store privé de mes appareils ?

Les APKs sont disponibles [en cliquant ici](https://github.com/tchapgouv/tchap-android-v2/releases/latest).

**Les google services sont installés sur le téléphone pour la gestion des notifications et vous ne faites pas d'interception de traffic HTTPS ?**
Voici les APKs à installer :
```
gplay-tchap-rustCrypto-withoutvoip-withpinning-arm64-v8a-v_.apk (Tous les derniers téléphone)
gplay-tchap-rustCrypto-withoutvoip-withpinning-armeabi-v7a-v_.apk
gplay-tchap-rustCrypto-withoutvoip-withpinning-x86-v_.apk
gplay-tchap-rustCrypto-withoutvoip-withpinning-x86_64-v_.apk
```

**Vous n'avez pas les google services sur les téléphones et vous faites de l'interception de traffic HTTPS avec un certificat embarqué sur les téléphones ?**
Voici les APKs à installer : 
```
fdroid-tchap-rustCrypto-withoutvoip-withoutpinning-arm64-v8a-v_.apk
fdroid-tchap-rustCrypto-withoutvoip-withoutpinning-armeabi-v7a-v_.apk
fdroid-tchap-rustCrypto-withoutvoip-withoutpinning-x86-v_.apk
fdroid-tchap-rustCrypto-withoutvoip-withoutpinning-x86_64-v_.apk
```

Pour rester informer et obtenir les hashs de contrôle, un salon Tchap est disponible à l'adresse suivante https://tchap.gouv.fr/#/room/#TchapAppareilsscuriss1RxZRqODmjC:agent.dinum.tchap.gouv.fr ou en recherchant "Tchap - Appareils sécurisés" dans l'annuaire (Vous devez avoir un compte Tchap pour accèder au salon). 

Ces APKs consomment plus de batterie car l'application doit rester connectée au serveur Tchap en continu.

> Si vous ne connaissez pas l'architecture de vos appareils et que vous ne pouvez pas mettre plusieurs APKs dans votre store, arm64-v8a est le plus probable si vous avez des appareils récents, sinon armeabi-v7a est compatible avec tous mais il est moins optimisé.

## Des questions ?
✉️  **Pour toute question, contactez l'équipe à l'adresse support@tchap.beta.gouv.fr**

**Vos retours d'expérience sont également les bienvenus sur le forum [Tchap Retex](https://tchap.gouv.fr/#/room/#TchapretexQAD0C1J:agent.dinum.tchap.gouv.fr) !**
