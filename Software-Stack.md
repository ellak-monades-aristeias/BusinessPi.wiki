![Software Stack](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/software-stack.png)
---
**Περιεχόμενα**
- [Συνοπτική περιγραφή](#Συνοπτική-περιγραφή)
  - [Bananian Linux](#bananian-linux)
  - [Υπηρεσίες](#Υπηρεσίες)
  - [Λογισμικό](#Λογισμικό)
    - [VtigerCRM](#vtigercrm)
- [Πρώτη ρύθμιση](#Πρώτη-ρύθμιση)
  - [Ρύθμιση του BusinessPi](#Ρύθμιση-του-businesspi)
    - [Αρχικές Ρυθμίσεις λειτουργικού συστήματος](#Αρχικές-Ρυθμίσεις-λειτουργικού-συστήματος)
    - [Ρύθμιση Στατικής IP για το BusinessPi](#Ρύθμιση-Στατικής-ip-για-το-businesspi)
    - [Ρύθμιση αναγνώρισης του Domain τοu BusinessPi](#Ρύθμιση-αναγνώρισης-του-domain-του-businesspi)
  - [Ρύθμιση του Vtiger](#Ρύθμιση-του-vtiger)

---
# Συνοπτική περιγραφή

Το λειτουργικό σύστημα του έργου BusinessPi αποτελείται απο:
- Bananian Linux (βλέπε [Operating System](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Operating-System))
- Υπηρεσίες (LAMP)
- Λογισμικό

#### Bananian Linux

Το Bananian Linux παρέχει προεγκατεστημένα τα εξής:
- Μινιμαλιστικό Debian 7 (Wheezy) armhf
- Επίσημα αποθετήρια του Debian
- Linux kernel: 3.4.x (sunxi-linux)
- Σύστημα init: SysVinit 
- zsh (κέλυφος με ρυθμίσεις απο το http://grml.org/zsh/, το κέλυφος bash είναι επίσης διαθέσιμο)

#### Υπηρεσίες

Το λειτουργικό σύστημα είναι προρυθμισμένο να παρέχει στους χρήστες του δικτύου τις εξής υπηρεσίες
- SSH server (user/pass: root/businesspi)
- apache server 
- mysql server (user/pass: root/businesspi)
- lm-sensors (θερμοκρασίες)
- NTP server
- haveged (entropy daemon)
- rsyslogd (syslog daemon)

#### Λογισμικό

Το λειτουργικό σύστημα παρέχει προεγκατεστημένα τα εξής λογισμικά
- VTiger CRM (Διαχείριση Πελατολογίου και Προϊόντων/Υπηρεσιών) 
- htop (παρακολούθηση του συστήματος)
- bwm-ng (παρακολούθηση bandwith)
- screen (terminal multiplexer)
- bananian-config: ορισμός timezone, locales, hostname, root password, video acceleration, hardware platform, OTG port και επέκταση συστήματος αρχείων (για να ρυθμίσετε το σύστημα αρχείων να καταλαμβάνει όλη την κάρτα SD)
- bananian-update: αναβάθμιση του Bananian σε νέα έκδοση του λειτουργικού.

###### VtigerCRM

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen8.jpg)

Το Vtiger είναι ένα ελεύθερο και ανοιχτού κώδικα ([βλέπε Vtiger Open Source](https://www.vtiger.com/open-source/)) εταιρικό λογισμικό που εντάσσεται στην κατηγορία λογισμικών "Διαχείρισης Πελατειακών Σχέσεων" CRM και είναι ήδη προεγκατεστημένο στο BusinessPi. 
 
Η Διαχείριση Πελατειακών Σχέσεων (CRM) είναι μία ευρέως εφαρμοσμένη στρατηγική για την διαχείριση των αλληλεπιδράσεων μιας επιχείρησης με πελάτες, συμβολαιούχους πελάτες και προοπτικές πωλήσεων. Το Vtiger χρησιμοποιείται για να οργανώσει, αυτοματοποιήσει και να συγχρονίσει διεργασίες – κυρίως δραστηριότητες πωλήσεων, αλλά και αυτές που αφορούν το μάρκετινγκ, την εξυπηρέτηση πελατών και την τεχνική υποστήριξη μιας επιχείρησης. 

Οι γενικοί στόχοι του Vtiger είναι να βοηθήσει σε όλες τις εργασίες που έχουν να κάνουν με την εύρεση, προσέλκυση και απόκτηση νέων συμβολαιούχους πελάτες, να διατηρήσει αυτούς που η επιχείρηση ήδη έχει, να δελεάσει πρώην πελάτες να έρθουν πίσω, και να μειώσει το κόστος του μάρκετινγκ και της εξυπηρέτησης πελατών. 

Οι δυνατότητες που παρέχει απευθύνονται σε όλες τις επιχειρήσεις που κάνουν πώληση προϊόντων ή υπηρεσιών αλλά και εταιρίες συμβούλων, δικηγόρων, ιατρών, λογιστών, ασφαλιστών και άλλων.

Συνοπτικά περιλαμβάνει:

- Ημερολόγιο
- Διαχείριση Email
- Πελατολόγιο / Ιστορικό συναλλαγών
- Διαχείριση Προωθητικών ενεργειών
- Τιμολόγηση
- Διαχείριση Έργων 
- Αναφορές / Στατιστικά δεδομένα

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen9.jpg)

Σας συστήνουμε ανεπιφύλακτα να μελετήσετε τον επίσημο οδηγό χρήσης του Vtiger <https://wiki.vtiger.com/vtiger6/index.php/Main_Page> . Να σημειώσουμε ότι στον οδηγό πολλές φορές μπορεί να αναφέρονται για το Online Vtiger ή ως On-demand Vtiger, το οποίο είναι η online έκδοση που προσφέρεται ως ενοικιαζόμενη υπηρεσία από την εταιρία Vtiger.

Τέλος να αναφέρουμε ότι έχουμε εξελληνισμένο το Vtiger 6 και μπορείτε να προσθέσετε το πακέτο ελληνικής γλώσσας μέσα απο το CRM σας . Επισκεφθείτε το επίσημο [Vtiger Marketpalce](https://marketplace.vtiger.com/app/listings?id=51) για να δείτε λεπτομέρειες.


# Πρώτη ρύθμιση

Παρακάτω ακολουθεί οδηγός πρώτης ρύθμισης. Για την χρήση του λογισμικού Vtiger που έρχεται προεγκατεστιμένο στο BusinessPi θα πρέπει να ρυθμίσετε τον υπολογιστή σας να αναγνωρίζει το domain του BusinessPi αλλά και να θέσετε μια στατική IP στο BusinessPi

## Ρύθμιση του BusinessPi

Οι ρυθμίσεις που θα πρέπει να κάνετε είναι οι εξής:

1. [Αρχικές Ρυθμίσεις λειτουργικού συστήματος](#%CE%91%CF%81%CF%87%CE%B9%CE%BA%CE%AD%CF%82-%CE%A1%CF%85%CE%B8%CE%BC%CE%AF%CF%83%CE%B5%CE%B9%CF%82-%CE%BB%CE%B5%CE%B9%CF%84%CE%BF%CF%85%CF%81%CE%B3%CE%B9%CE%BA%CE%BF%CF%8D-%CF%83%CF%85%CF%83%CF%84%CE%AE%CE%BC%CE%B1%CF%84%CE%BF%CF%82)
2. [Ρύθμιση Στατικής IP για το BusinessPi](#%CE%A1%CF%8D%CE%B8%CE%BC%CE%B9%CF%83%CE%B7-%CE%A3%CF%84%CE%B1%CF%84%CE%B9%CE%BA%CE%AE%CF%82-ip-%CE%B3%CE%B9%CE%B1-%CF%84%CE%BF-businesspi)
3. [Ρύθμιση αναγνώρισης του Domain τοu BusinessPi](#%CE%A1%CF%8D%CE%B8%CE%BC%CE%B9%CF%83%CE%B7-%CE%B1%CE%BD%CE%B1%CE%B3%CE%BD%CF%8E%CF%81%CE%B9%CF%83%CE%B7%CF%82-%CF%84%CE%BF%CF%85-domain-%CF%84%CE%BFu-businesspi)

#### Αρχικές Ρυθμίσεις λειτουργικού συστήματος

Συνδεθείτε στο BusinessPi χρησιμοποιώντας την IP του BusinessPi. [βλέπε Εύρεση IP](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Operating-System#%CE%95%CF%8D%CF%81%CE%B5%CF%83%CE%B7-ip-%CF%84%CE%BF%CF%85-pi-board)

```
ssh root@<IP-Τοu-BusinessPi>
```
Ο κωδικός σύνδεση είναι : **businesspi** (τον οποίο τον αλλάξετε αμέσως μετά).
Έπειτα εκτελέστε της εντολή

```
bananian-config 
```
και απαντήστε στις ερωτήσεις όπως παρακάτω:

1. Αλλαγή **root password** : Υ (αλλάξτε τον κωδικό)
2. Τime zone : Ν
3. Character set : N
4. Hostname : N (είναι προορισμένη σε vtiger )
5. Video acceleration : N (Απαντήστε θετικά ΜΟΝΟ αν σκοπεύετε να συνδέσετε οθόνη στο BananaPi σας )
6. USB OTG status : N
7. Size of the root file system : Y - (Για να επεκταθεί το σύστημα αρχείων στο μέγεθος της κάρτας SD)

Η ρύθμιση έχει ολοκληρωθεί. 

#### Ρύθμιση Στατικής IP για το BusinessPi

Πριν όμως κάνουμε επανεκκίνηση το σύστημα θα πρέπει να ρυθμίσουμε μια στατική IP ώστε να μην χρειάζεται κάθε φορά να ψάχνουμε την IP του board μας επειδή ο DHCP λαμβάνει αυτόματα την IP απο το rooter μας.  

Θα χρειαστεί να επεξεργαστούμε το αρχείο `/etc/network/interfaces`

```
root@vtiger ~ # nano /etc/network/interfaces

# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback

auto eth0

# dhcp configuration 
# iface eth0 inet dhcp (<--- ΕΔΩ βάζουμε # στην αρχή)

# static ip configuration ( Συμπληρώνουμε όπως παρακάτω)
iface eth0 inet static
        address 192.168.10.200 
        netmask 255.255.255.0
        gateway 192.168.10.1
``` 
Για την τιμή που θα βάλετε στην **address**, **netmask** και gateway** θα πρέπει να δείτε ποιες είναι οι σωστές από τις ρυθμίσεις του router σας ή απο τον υπολογιστή σας (πληροφορίες δικτύου). Θα πρέπει να προσέξετε να μην βάλετε κάποια IP στην τιμή `address` για να μην προκληθεί διένεξη των διευθύνσεων. 

Αποθηκεύστε το αρχείο και κλείστε το. Μια τελευταία ρύθμιση είναι να προσθέσετε την στατική IP και στο `/etc/hosts` αρχείο.

```
root@vtiger ~ # nano /etc/hosts

127.0.0.1	localhost
127.0.1.1	vtiger.businesspi.local	     vtiger
192.168.10.200	vtiger.businesspi.local	     vtiger

# The following lines are desirable for IPv6 capable hosts
::1     localhost ip6-localhost ip6-loopback
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
```
Αποθηκεύστε το αρχείο και κλείστε το. Επιτα κάντε επανεκκίνηση του συστήματος :

```
shutdown -r now
```

#### Ρύθμιση αναγνώρισης του Domain του BusinessPi

Ο υπολογιστής απο τον οποίο συνδέεστε στον BusinessPi σας θα πρέπει να ρυθμιστεί ώστε να αναγνωρίζει το domain του BusinessPi.

Ανάλογα με το λειτουργικό σας σύστημα θα χρειαστεί να βρείτε και να ανοίξετε το αρχείο **hosts** και να **βάλετε την IP** που θέσατε για το Board σας και να γράψετε δίπλα το Domain **vtiger.businesspi.local** όπως κάνατε παραπάνω στο αρχείο `/etc/hosts` του board σας.

![Hosts file location in OS](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/hosts-file-location-os.jpg)

Επαναλάβετε την ίδια διαδικασία σε όσους υπολογιστές στο εταιρικό σας δίκτυο διαθέτετε και επιθυμείτε να χρησιμοποιούν το Vtiger του BusinessPi.

Πλέον μπορείτε να συνδέεστε και όπως παρακάτω (χωρίς χρήση IP):

```
ssh root@vtiger.businesspi.local
```

## Ρύθμιση του Vtiger

Η πρώτη ρύθμιση του Vtiger ξεκινάει με την πρώτη επίσκεψη στο domain http://vtiger.businesspi.local

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen1.jpg)

Αφού πατήσετε **Install** το Vtiger θα ελέγξει αν όλες οι προαπαιτούμενες ρυθμίσεις του συστήματος είναι έγκυρες. 

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen2.jpg)

Εφόσον όλα είναι εντάξει πατήστε **Next** για να συμπληρώσετε τα στοιχεία του διαχειριστή Vtiger, τα στοιχεία εισόδου στην βάση δεδομένων MySQL (από προεπιλογή είναι : root/businesspi ) και το νόμισμα. Εάν δεν έχετε δημιουργήσει βάση δεδομένων από πριν, τότε κάντε κλικ στο κουτάκι "Create New Database" και εισάγετε τα στοιχεία εισόδου διαχειριστή της βάσης (root).

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen3.jpg)

Εφόσον όλα τα στοιχεία που δώσατε είναι ορθά, η εγκατάσταση θα ξεκινήσει μόλις πατήσετε **Next**. Η εγκατάσταση και ρύθμιση της βάση μπορεί να πάρει αρκετά λεπτά.

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen4.jpg)

Μόλις ολοκληρωθεί η παραπάνω διαδικασία, θα ερωτηθείτε ποιες δυνατότητες του Vtiger θέλετε να είναι εξαρχής ενεργοποιημένες. Επιλέξτε αυτά που σας ενδιαφέρουν ή αρμόζουν στην ιδιότητα της επιχείρησης σας και πατήστε **Next**. Η ρύθμιση των επιπλέον διαθέσιμων δυνατοτήτων μπορεί να γίνει και μετά την εγκατάσταση, στις ρυθμίσεις του CRM.

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen5.jpg)

Μόλις ολοκληρωθεί η ενεργοποίηση των δυνατοτήτων, το Vtiger θα σας συνδέσει αυτόματα ως διαχειριστή όπου θα κάνετε την πρώτη ρύθμιση του λογαριασμού του διαχειριστή. 

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen6.jpg)

Είστε έτοιμοι ! Τώρα μπορείτε κάνοντας κλικ στο "Γρανάζι" δεξιά επάνω, να επιλέξετε "CRM Settings" για να προσθέσετε νέες δυνατότητες, νέους χρήστες, ομάδες, ρυθμίσεις αναφορών κ.α.

![](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/vtigerinstall-screen7.jpg)

Σας συστήνουμε ανεπιφύλακτα να μελετήσετε τον επίσημο οδηγό χρήσης του Vtiger <https://wiki.vtiger.com/vtiger6/index.php/Main_Page> . Να σημειώσουμε ότι στον οδηγό πολλές φορές μπορεί να αναφέρονται για το Online Vtiger ή ως On-demand Vtiger, το οποίο είναι η online έκδοση που προσφέρεται ως ενοικιαζόμενοι υπηρεσία από την εταιρία Vtiger. 