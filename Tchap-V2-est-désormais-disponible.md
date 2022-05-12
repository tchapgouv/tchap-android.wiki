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

Il est également possible de l'installer manuellement via [ce répertoire](https://github.com/tchapgouv/tchap-android-v2/releases/latest),  en téléchargeant le fichier .apk correspondant à l'architecture de votre appareil. 

Considérez premièrement les fichiers .apk dont le l'intitulé contient "arm64-v8a", et reportez-vous sur les intitulés "armeabi-v7a" en cas d'échec d'installation.

✉️  **Pour toute question, contactez l'équipe à l'adresse support@tchap.beta.gouv.fr**

**Vos retours d'expérience sont également les bienvenus sur le forum [Tchap Retex](https://tchap.gouv.fr/#/room/#TchapretexQAD0C1J:agent.dinum.tchap.gouv.fr) !**

## Quels versions d'APKs pour le store privé de mes appareils ?


### Les google services sont installés sur le téléphone pour la gestion des notifications et vous ne faites pas d'interception de traffic HTTPS ?
Voici les APKs à installer :
gplay-tchap-withoutvoip-withpinning-arm64-v8a-v_.apk (Tous les derniers téléphone)
gplay-tchap-withoutvoip-withpinning-armeabi-v7a-v_.apk
gplay-tchap-withoutvoip-withpinning-x86-v_.apk
gplay-tchap-withoutvoip-withpinning-x86_64-v_.apk

> Si vous ne connaissez pas l'architecture de vos appareils et que vous ne pouvez pas mettre plusieurs APKs dans votre store, choissisez arm64-v8a si vous avez des appareils récents (après 2017) sinon armeabi-v7a.

### Vous n'avez pas les google services sur les téléphones et vous faites de l'interception de traffic HTTPS avec un certificat embarqué sur les téléphones ?
Voici les APKs à installer : 
fdroid-tchap-withoutvoip-withoutpinning-arm64-v8a-v_.apk
fdroid-tchap-withoutvoip-withoutpinning-armeabi-v7a-v_.apk
fdroid-tchap-withoutvoip-withoutpinning-x86-v_.apk
fdroid-tchap-withoutvoip-withoutpinning-x86_64-v_.apk

Ces APKs consomment plus de batterie car l'application doit rester connecter au serveur Tchap en continue.

> Si vous ne connaissez pas l'architecture de vos appareils et que vous ne pouvez pas mettre plusieurs APKs dans votre store, choissisez arm64-v8a si vous avez des appareils récents (après 2017) sinon armeabi-v7a.

