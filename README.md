# amphis-projekti

Toteutetaan Ansiblella neljän kohdepalvelimen käyttöönotto, kotisivu, salasanaton sudo-käyttö sekä SSH-kirjautuminen.

---

## Ansiblen tehtävät


### ansible.cfg

* Ansiblen asetustiedosto.
* "hosts.ini": Hallittavien koneiden IP-osoitteet, sekä testiajoa varten "localhost".
* ansible_ssh_common_args='-o StrictHostKeyChecking=accept-new': SSH hyväksyy ja tallentaa ensimmäisen yhdistävän laitteen julkisen avaimen, ilman salasana-tarkistusta. 

### hosts.ini

* Neljän kohdepalvelimen IP-osoitteet.
* Jotta Ansible ei suorittaisi kaikkea ainoastaan "root"-käyttäjänä, määritimme käyttäjät eri ryhmiin tiedostossa.

### masterrun.yml sekä tehtävät

* Ajaa kaikki viisi alla olevaa tiedostoa järjestyksessä läpi ('import_playbook').

### update.yml sekä tehtävät

* Päivittää kaikkien neljän kohdekoneen pakettilistat ja asentaa uusimmat päivitykset.

### sshenable.yml sekä tehtävät

- Asentaa SSH- sekä UFW-paketin kohdekoneelle ja ottaa SSH-palvelun käyttöön.
- Kopioi julkisen avaimen (.pub) jokaisen kohdepalvelimen /root/.ssh/authorized_keys -tiedostoon.
- Avaa portin (22) SSH-yhteydelle palomuurissa ja ottaa UFW-palomuurin käyttöön.

### rootchange.yml sekä tehtävät

- Luo uuden käyttäjän hostname-nimellä (ansible.builtin.user).
- Luo kotihakemiston (usermod -aG sudoless "käyttäjä").
- Luo SSH-hakemiston (/home/"käyttäjä"/.ssh/) ja muuttaa hakemiston oikeudet käyttäjälle (0644).
- Luo pääkäyttäjien ryhmän (sudoless).
- Konfiguroi salasanattoman sudottelun ryhmän käyttäjille (NOPASSWD).
- Lukitsee lopuksi root-käyttäjän ja kopioi SSH-avaimen root-käyttäjältä "hostname" -käyttäjälle. 

### apprun.yml sekä tehtävät

- "set_fact", "package_facts" ja "apt" - moduulit: Määrittää sekä asentaa halutut paketit (apache2, bash-completion, tree).
- "command" - moduulit: Tarkistaa onko root-käyttäjän lukituksen sekä palomuurin statuksen.
- "copy": Kopioi ja korvaa index.html - tiedoston verkkosivukoodin, sekä potkaisee handleria.
- Tarkistaa että apache2 on päällä.
- Sallii verkkoliikenteen palomuurista (portti 80).

### finalrun.yml sekä tehtävät

- Asettaa aikavyöhykkeen arvoon Europe/Helsinki, ja potkaisee handleria.
- Handler suorittaa palvelimen uudelleenkäynnistyksen

---

Muutama kuva lopputuloksesta: 
![lopputulos0](Kuvat/amphis_projekti0.png)
---
![lopputulos1](Kuvat/amphis_projekti1.png)
