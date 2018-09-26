Εγκαταστήστε το Cordova CLI και τα προαπαιτούμενα (JDK, Gradle, Android SDK, Android Studio, Node.js, Git) όπως περιγράφεται στην τεκμηρίωση του Cordova για την πλατφόρμα του Android.
https://cordova.apache.org/docs/en/latest/guide/platforms/android/index.html

Δημιουργήστε τη δομή του project

`$ cordova create travel-guide-app com.example.travel-guide-app travelGuideApp`

Μπείτε στον φάκελο που δημιουργήθηκε (travel-guide-app)

`$ cd travel-guide-all`

Προσθέστε την πλατφόρμα Android στο project

`$ cordova platform add android`

Προσθέστε τα παρακάτω plugins

```
$ cordova plugin add cordova-plugin-device
$ cordova plugin add cordova-plugin-geolocation
$ cordova plugin add cordova-plugin-network-information
$ cordova plugin add cordova-plugin-statusbar
```
Κατεβάστε όλα τα αρχεία από το αποθετήριο https://github.com/std130962/travel-guide-app και αντιγράψτε τα στον φάκελο www που βρίσκεται μέσα στο φάκελο travel-guide-app που δημιουργήθηκε πριν αντικαθιστώντας τα αρχεία που δημιουργήθηκαν από το Cordova σαν δείγμα.

Εκτελέστε την εντολή prepere

`$ cordova prepare`

Εκτελέστε την εντολή build

`$ cordova build android`

Αν υπάρχει εξοικείωση με το Android Studio μετά την εντολή cordova prepare μπορείτε να ανοίξετε το Android project που έχει δημιουργηθεί στο φάκελο `travel-guide-app/platforms/android` και να τρέξετε την εφαρμογή στον emulator ή τη συσκευή σας μέσω του Android Studio.



