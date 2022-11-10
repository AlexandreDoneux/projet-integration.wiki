# Installation de l'application

Nous nous concentrons sur la création d'une application disponible pour Android. Une amélioration future sera de également le rendre utilisable sur IOS.

Bien que mettre notre application disponible sur un store (par exemple Google play store) est une bonne idée, il faudra aussi le rendre accessible dans ces versions test. Pour cela on va mettre à disposition un fichier .apk sur notre Github qui permettra de télécharger l'application sur un Android.

# Fichier apk et comment le créer

## Qu'est-ce qu'est un fichier apk

Un fichier avec l'extension .apk est un exécutable Android (Android Package) qui permets de lancer toutes les actions permettant l'installation d'une application mobile. C'est un peu un équivalent à un fichier .exe sur windows ou .dmg sur Mac. Quand on l'exécute, le fichier app va placer tous les fichiers importants où il faut puis va se refermer. Quand on télécharge une application d'un store, celui-ci télécharge en fait un fichier app et le lance. Attention cependant aux fichier app qu'on peut trouver sur internet, certains peuvent être malveillant. 

## Créer un fichier apk

Dans le cadre du test de la communication Bluetooth on sera obligé de tester l'application directement sur un smartphone en le téléchargeant vu qu'il est très complexe de faire fonctionner le Bluetooth sur expo Go. On le mettra dans le Github pour le stage de développement mais il est intéressant de le mettre ensuite sur le playstore.


1. Installer expo-cli et eas-cli en global. 
```
npm install --global expo-cli eas-cli
```

2. Créez vous un compte expo à [cette adresse](https://expo.dev). C'est sur votre compte expo que vous pourrez visualiser votre projet et récupérer l'apk.

3. Connectez vus avec `expo login``et vérifiez que vous êtes connecté avec `expo whoami``.
```
expo login
expo whoami
```

4. Un build eas donnes de base build file pour le play store. Pour avoir un .apk créez un fichier une fichier eas.json qui paramètres un build. Le paramètre ``"buildType": "apk"``indique qu'on veut un fichier .apk.
```
{
  "build": {
    "preview": {
      "android": {
        "buildType": "apk"
      }
    },
    "preview2": {
      "android": {
        "gradleCommand": ":app:assembleRelease"
      }
    },
    "preview3": {
      "developmentClient": true
    },
    "production": {}
  }
}
```

5. Lancez le build de l'apk.
```
eas build --platform android --profile preview
```
Le flag ``--platform`` indique pour quelle plateforme on veut build. Sa valeur peut être android, ios ou all. On se concentre sur Android dans on va mettre la première option. Le flag ``--profile`` indique quel profile de build on veut utiliser du fichier `pas.json``. Ici on utilise le profile preview. 

Acceptez les différentes propositions données (création d'un projet, création d'une keystore) et attendez. Le build peut prendre quelques minutes.

6. Allez chercher l'apk sur votre compte expo.





## Mettre à disposition l'app sur un store

On crée un fichier apk capable d'être envoyé à un store.

// à compléter plus tard :





# Bibliographie (à développer)
https://www.phonandroid.com/qu-est-ce-qu-un-fichier-apk-android.html

https://www.frandroid.com/comment-faire/tutoriaux/184151_comment-installer-un-fichier-apk-sur-son-terminal-android

https://dev.to/chinmaymhatre/how-to-generate-apk-using-react-native-expo-kae

https://instamobile.io/android-development/generate-react-native-release-build-android/

https://docs.expo.dev/build/setup/
