![Software Stack](https://raw.githubusercontent.com/ellak-monades-aristeias/BusinessPi/master/Images/software-stack.png)

# Συνοπτική περιγραφή

Το λειτουργικό σύστημα του έργου BusinessPi αποτελείται απο:
- Bananian Linux (βλέπε [Operating System](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Operating-System))
- Υπηρεσίες (LAMP)
- Λογισμικό

#### Bananian Linux

Το Bananian Linux παρέχει προεγκατεστημένα τα εξής:
- Μινιμαλιστικό Debian 7 (Wheezy) armhf εικόνα δίσκου (Image)
- Επίσημα αποθετήρια του Debian
- Linux kernel: 3.4.x
- Σύστημα init: SysVinit 
- zsh (κέλυφος με ρυθμίσεις απο το http://grml.org/zsh/, το κέλυφος bash είναι επίσης διαθέσιμο)

#### Υπηρεσίες

Το λειτουργικό σύστημα είναι προρυθμισμένο να παρέχει στους χρήστες του δικτύου τις εξής υπηρεσίες
- SSH server (user/pass: root/businesspi)
- apache server (παρέχει μέσω του /var/www/* και http://<ip το banana pi σας>. για την IP βλέπε [Εύρεση IP του Banana Pi](https://github.com/ellak-monades-aristeias/BusinessPi/wiki/Operating-System#%CE%95%CF%8D%CF%81%CE%B5%CF%83%CE%B7-ip-%CF%84%CE%BF%CF%85-pi-board)  ) 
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
