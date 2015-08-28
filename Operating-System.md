# Συνοπτική περιγραφή

![banana-pi-first-boot.png](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/banana-pi-first-boot.png)

Για τις ανάγκες του λειτουργικού συστήματος του έργου BusinessPi, μετά την επιλογή που έγινε σχετικά με το Hardware (βλέπε [Hardware](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Hardware)) επιλέχτηκε να χρησιμοποιηθεί ως βάση το **Bananian**.

Το [Bananian](https://www.bananian.org) είναι ένα ΕΛ/ΛΑΚ λειτουργικό σύστημα το οποίο είναι μια τροποποιημένη ελαφρώς και βελτιστοποιημένη για το Banana Pi εκδοχή του Debian GNU/Linux. Χρησιμοποιεί τα επίσημα αποθετήρια του Debian για αρχιτεκτονικές [armhf](https://www.debian.org/ports/) και πυρήνα Linux μαζί με bootmanager [u-boot](http://linux-sunxi.org/U-boot) μεταγλωττισμένο για το Banana Pi. 

Ως αποτέλεσμα των παραπάνω το λειτουργικό του BusinessPi εκμεταλλεύεται την βελτιστοποίηση που έχει υποστεί το **Bananian** για την συμβατότητά του με το Banana Pi Board με την αξιοπιστία, διαθεσιμότητα λογισμικού και υποστήριξης που έχει απο την κοινότητά του το **Debian GNU/Linux**   

# Εγκατάσταση Λειτουργικού

Για να κάνετε εγκατάσταση του λειτουργικού συστήματος θα χρειαστείτε :
* Λήψη Λειτουργικού συστήματος (-- to do --)
* SD Card class 10 (ελάχιστος απαιτούμενος χώρος 2GB)
* SD Card Reader

Αφού κάνετε λήψη του λειτουργικού συστήματος, συνδέστε την SD κάρτα στον υπολογιστή σας και ανάλογα με το λειτουργικό σύστημα του υπολογιστή σας εκτελέστε μια από τις παρακάτω διαδικασίες:

### Linux

1. Εντοπίστε το όνομα της SD κάρτας στον υπολογιστή σας με την εντολή lsblk ή την dmesg (π.χ. μπορεί να το δείτε προσαρτημένο με το όνομα /dev/mmcblk0 ) και κάντε αποπροσάρτηση με την εντολή umount π.χ. 

    `sudo umount /dev/<όμομα συσκευής>`

2. Κάντε εγγραφή του image του λειτουργικού στην SD κάρτα με το λογισμικό dd :

    `sudo dd if=bananian-1504.img of=/dev/<όνομα συσκευής> bs=1M && sync`

### Windows

Οι χρήστες Windows μπορούν να χρησιμοποιήσουν το Win32 Disk Imager. Για λήψη του λογσιμικού επισκεφθείτε την ιστοσελίδα : [http://sourceforge.net/projects/win32diskimager/](http://sourceforge.net/projects/win32diskimager/)

### OS X

1. Εντοπίστε το όνομα της SD κάρτας στον υπολογιστή σας με την εντολή 'diskutil list' και κάντε αποπροσάρτηση με την εντολή 'diskutil unmountDisk' όλη την συσκευή π.χ (έστω η συσκευή είναι disk9).

    `diskutil unmountDisk disk9`

2. Κάντε εγγραφή του image του λειτουργικού στην SD κάρτα με το λογισμικό dd :

    `sudo dd if=bananian-1504.img of=/dev/disk9 bs=1M && diskutil eject disk9`

[Πηγή Οδηγού](https://www.bananian.org/download)

# Σύνδεση και πρώτη εκκίνηση

Αφού έχετε ολοκληρώσει την εγγραφή του λειτουργικού συστήματος στην SD κάρτα, τώρα μένει:

1. Συνδέστε την Κάρτα SD στο Pi board
2. Συνδέστε το καλώδιο δικτύου στο Pi board και την άλλη άκρη σε μια θύρα του router σας
3. Συνδέστε την παροχή ρεύματος στο Pi Board σας (MicroUSB 28/24 AWG καλώδιο 2Αmp/5V DC)

Το σύστημα θα εκκινήσει άμεσα και θα δείτε τα χαρακτηριστικά led να αναβοσβήνουν. 

### Εύρεση IP του Pi board

Το Pi Board είναι ρυθμισμένο να λαμβάνει αυτόματα μια IP που θα έχει αναθέσει ο DHCP Server του router σας. 
Ενδεικτικά για να εντοπίσετε την IP του board σας μπορείτε να συνδεθείτε στο router σας μέσω του browser του υπολογιστή σας (διαβάστε το manual του μοντέλου του router σας) γράφοντας στην διεύθυνση του browser σας την IP του router σας (θα έχει την μορφή 192.168.1.0). Αφού συνδεθείτε στις βρείτε την DHCP list που θα περιλαμβάνει όλα τα IP που έχουν ανατεθεί απο το router.
Εναλλακτικά μπορείτε σε περιβάλλον Linux να χρησιμοποιείσετε το λογισμικό Arp-Scan :

`sudo arp-scan -l -v`

το αποτέλεσμα της εντολής θα επιστρέψει κάτι που μοιάζει με το παρακάτω

```
Interface: wlan0, datalink type: EN10MB (Ethernet)
Using 10.3.2.0:255.255.255.0 for localnet
Starting arp-scan 1.8.1 with 256 hosts (http://www.nta-monitor.com/tools/arp-scan/)
10.3.2.8	ec:1a:59:87:60:b8	(Unknown)
10.3.2.40	10:60:4b:4e:09:73	(Unknown)
---	Pass 1 complete
10.3.2.88	02:4f:0b:42:97:35	(Unknown)
---	Pass 2 complete`
```

### Σύνδεση με SSH στο Pi Board

Για την σύνδεση με τον Pi Board θα χρειαστείτε τερματικό περιβάλλον ικανό να εκτελεί SSH συνδέσεις (Επισκεφθείτε την επίσημη ιστοσελίδα η την κοινότητα που αντιστοιχεί στο λειτουργικό του υπολογιστή σας για περισσότερες πληροφορίες). Μια από τις IP που αναφέρονται είτε στην λίστα DHCP του router σας είτε στη επιστροφή που έδωση η εντολή `arp-scan` είναι του η IP του Pi board σας οπότε μπορείτε αν δοκιμάσετε να συνδεθείτε με SSH σε μια απο αυτές.

> Το _όνομα χρήστη_ είναι **root** και το _password_ είναι **pi** (το οποίο θα πρέπει να το αλλάξετε για λόγους ασφαλείας)

Αν απορριφθεί η σύνδεση συνεχίζετε με την επόμενη IP. Παράδειγμα: 

```
semin@debian:~$ ssh root@10.3.2.40
ssh: connect to host 10.3.2.40 port 22: Connection refused

semin@debian:~$ ssh root@10.3.2.88
The authenticity of host '10.3.2.88 (10.3.2.88)' can't be established.
RSA key fingerprint is SHA256:epMOnRf1EN+l7M6FaSd1Qkvsu9bvx6k2v20mSnYX8LE.
Are you sure you want to continue connecting (yes/no)? yes (εδώ πληκτορλογείτε yes και πατάτε enter)
Warning: Permanently added '10.3.2.88' (RSA) to the list of known hosts.

root@10.3.2.88's password: 
Linux bananapi 3.4.104-bananian #1 SMP PREEMPT Mon Apr 6 18:25:40 UTC 2015 armv7l

------------------------------------------------------------------------ 
Welcome to Bananian Linux!
For news and updates check: https://www.bananian.org
Any questions? Read the FAQ first: https://www.bananian.org/faq

Run 'bananian-config' to set up Bananian Linux
Run 'bananian-update' to check for distribution updates
------------------------------------------------------------------------
root@bananapi ~ #
```
Εφόσον δείτε την επιστροφή `root@bananapi ~ #` είστε πλέον συνδεδεμένοι στο λειτουργικό σύστημα του Pi board σας, όπου μπορείτε να εκτελείτε όλες τις διαθέσιμες εργασίες που παρέχει ένα [Debian GNU/Linux](https://www.debian.org/index.el.html) λειτουργικό σύστημα.