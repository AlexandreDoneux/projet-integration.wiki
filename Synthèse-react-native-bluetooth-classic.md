React-native-bluetooth-classic est une librairie React Native permettant d'utiliser les fonctionnalités Bluetooth sur Android et sur IOS. Elle est basée sur les librairie [react-native-bluetooth-serial](https://github.com/rusel1989/react-native-bluetooth-serial) et [react-native-bluetooth-serial-next](https://github.com/nuttawutmalee/react-native-bluetooth-serial-next). Elle a pour but de compléter l'implémentation de BLE (Bluetooth Low Energy) sous IOS en remplaçant le framework [Core Bluetooth](https://developer.apple.com/documentation/corebluetooth) par l'utilisation de [External Accessory](https://developer.apple.com/documentation/externalaccessory/eaaccessory). 

Cette librairie utilise l'[autolinking](https://github.com/react-native-community/cli/blob/main/docs/autolinking.md) (peut-être pas depuis 1.0.0, faire attention) de React Native qui permets à un projet de facilement trouver et utiliser le code propre à sa plateforme contenue dans la librairie.

Il existe des exemples de code : https://github.com/kenjdavidson/react-native-bluetooth-classic-apps. Ici les codes regroupent les codes proposés dans la documentation.

### ⚠️ Il y a peut être possibilité d'utiliser la librairie avec expo : https://kenjdavidson.com/react-native-bluetooth-classic/expo/


# Versions

Des changements importants ont étés fait pour React Native 0.60. L'auteur de cette librairie ne sait pas si ces changements affecteront le fonctionnement de celle-ci. Il faut donc veiller à être vigilant. **Attention** : la librairie n'utilise pas le versionnement sémantique pour définir ses versions. Elle utilise le versionnement de type : ``<bluetooth-classic-version>.<lowest-react-native-version>.<release-version>``.


Version | React Native | Android | IOS | Notable Changes
-- | -- | -- | -- | --
0.9.x | 0.41.0 - 0.59.9 | >= 4.1 (16) | >= IOS 9 | - Accept connection mode
0.10.x | >= 0.60.0 | >= 4.1 (16) | >= IOS 9 | - Accept connection mode
1.60.x | >= 0.60.0 | >= 8 (26) | >= IOS 9

<br class="Apple-interchange-newline" style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration: none;"><br class="Apple-interchange-newline">


# [License](https://github.com/kenjdavidson/react-native-bluetooth-classic/blob/HEAD/LICENSE)

La librairie est sous licence MIT permettant à chacun de la modifier, la distribuer, l'utiliser à des fins commerciales et à des fins privées. L'auteur ne fournit aucune garantie ....


# Documentation

La documentation entière de la librairie est disponible [ici](https://kenjdavidson.com/react-native-bluetooth-classic/)

Pour utiliser la librairie, installez-là avec nom et importez là. 
```
$ npm install react-native-bluetooth-classic --save
```
```
import RNBluetoothClassic, { BluetoothEventType } from 'react-native-bluetooth-classic';
```

## Bluetooth Classic Module


## Bluetooth Device


# Bibliographie

https://www.npmjs.com/package/react-native-bluetooth-classic

https://kenjdavidson.com/react-native-bluetooth-classic/

https://developer.apple.com/documentation/corebluetooth

https://developer.apple.com/documentation/externalaccessory/eaaccessory