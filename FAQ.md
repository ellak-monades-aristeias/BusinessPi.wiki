# Συχνές Ερωτήσεις

![faq logo](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/1dc29e85e8801968e4024e65853ddbe05ecc47c0/Images/faq-logo.png)

- Ερ: Γιατί BananaPi Board και όχι κάτι άλλο;

Α: Για τις ανάγκες της έρευνας και ανάπτυξης αξιολογήθηκαν οι άλλες λύσεις και επιλέχθηκε το BananaPi ως το ποιο οικονομικό σε σχέση τιμής/απόδοσης [Βλέπε Hardware](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Hardware). 

___

- Ερ: Ποια είναι η προεπιλεγμένη διεύθυνση IP που χρησιμοποιεί το λειτουργικό του BusinessPi;
Α: Απο προεπιλογή είναι συθμισμένει να λαμβάνει αυτόματα μια δυναμική IP μέσω του DHCP του router σας . Θα χρειαστεί να το δειτε στο DHCP Client list του router σας ή να σαρώσετε τις IP του υποδικτύου σας. [Βλέπε Εύρεση IP](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Operating-System#%CE%95%CF%8D%CF%81%CE%B5%CF%83%CE%B7-ip-%CF%84%CE%BF%CF%85-pi-board)

---

- Ερ: Τι γίνεται με ενημερώσεις ασφαλείας;

Α: Το λειτουργικό σύστημα του BusinessPi χρησιμοποιεί τα επίσημα αποθετήρια του Debian armhf [Βλέπε Operating System](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Operating-System) οπότε Θα λαμβάνετε όλες τις ενημερώσεις ασφαλείας του Debian.

---

- Ερ: Και με τις ενημερώσεις πυρήνα;

Α: Χρησιμοποιήστε την εντολή «bananian-update» για να πάρει τις τελευταίες ενημερώσεις του πυρήνα και της διανομής.

---

- Ερ: Πού μπορώ να βρω τον πηγαίο κώδικα του πυρήνα Linux;

Α: Χρησιμοποιήστε `apt-get install linux-headers-$(uname -r)` για να τους κατεβάστε.

---

- Ερ: Έχω διφορετικό board απο αυτό που είναι συμβατό με το λειτουργικό σύστημα του BusinessPi, πως μπορώ να εγκαταστήσω τα λογισμικά που διαθέτει το έργο στο δικό μου Board ; 

Α: Δημιουργήσαμε ένα αυτόματο εγκαταστάτη των λογισμικών που παρέχονται στο BusinessPi για να μπορείτε να τα εγκαταστήσετε σε περίπτωση που έχετε διαφορετικό Board. [Βλέπε Software Stack](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Software-Stack)

---