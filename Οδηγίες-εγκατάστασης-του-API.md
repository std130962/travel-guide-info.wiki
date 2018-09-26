##  Οδηγίες εγκατάσταση του API

Η εγκατάσταση του API απαιτεί server με έκδοση PHP 7 και βάση δεδομένων MySQL έκδοσης τουλάχιστον 5.6 καθώς και web server Apache ή Nginx (προαιρετικά Git και Composer).

### Εγκατάσταση για χρήστες με πλήρη δικαιώματα στον διακομιστή.

Κλωνοποιήστε το αποθετήριο σε κάποιο κατάλογο.

`$ cd /var/www`

`$ sudo git clone https://github.com/std130962/travel-guide-api.git`

Δημιουργήστε μια βάση δεδομένων και ένα χρήστη

`$ sudo mysql -u root -p`

```
mysql> create database travel_guide;
mysql> create user 'travel_guide_user'@'localhost' identified by 'password';
mysql> grant all privileges on travel_guide.* to 'travel_guide_user'@'localhost' identified by 'password';
mysql> flush privileges;
```
Δημιουργήστε τους πίνακες της βάσης δεδομένων με τα δεδομένα της Σύρου

```
mysql> use travel_guide;
mysql> source /var/www/travel-guide-api/files/syros-travel-guide.sql
```

Για τη δημιουργία κενού πίνακα για την προσθήκη άλλων περιοχών χρησιμοποιήστε το αρχείο empty-travel-guide.sql

```
mysql> use travel_guide;
mysql> source /var/www/travel-guide-api/files/empty-travel-guide.sql
```

Προσθέστε τα στοιχεία του χρήστη και της βάσης δεδομένων στο αρχείο src/settings.php στην ενότητα DB settings.

`$ sudo nano /var/www/travel-guide-api/src/settings.php `
```
'db' => [
            'host' => 'localhost',
            'dbname' => 'travel_guide',
            'user' => 'travel_guide_user',
            'pass' => 'password'
        ],
```
Αν έχετε δημιουργίσει κενή εφαρμογή για προσθήκη δεδομένων άλλης περιοχής εισάγετε στο settings.php και το κεντρικό σημείο της περιοχής που θα χρησιμοποιείται για την επιστροφή των αποστάσεων αν το στίγμα δεν δίνεται από την εφαρμογή.
```
 'center' => [
            'lat' => 37.444650,
            'lng' => 24.942922
        ]
```
Εγκαταστήστε τις εξαρτήσεις με το Composer.

`$ cd /var/www/travel-guide-api`

`$ composer install`

 Ρυθμίστε ένα Virtual Host του web server με root στον φάκελο public των αρχείων όπως περιγράφεται στο επόμενο link, ανάλογα με τον Web Server που χρησιμοποιείται.
https://www.slimframework.com/docs/v3/start/web-servers.html

Δώστε τα δικαιώματα των αρχείων στον web server.

`sudo chown -R "$USER":www-data /var/www/travel-guide-api`

`sudo chmod -R 0755 /var/www/travel-guide-api`