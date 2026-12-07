# amphis-projekti

Toteutetaan Ansiblella neljän kohdepalvelimen käyttöönotto sekä oma kotisivu.

---

## Ohjeistus


### ansible.cfg

* Ansiblen asetustiedosto, johon laitoin että käytetään 'hosts.ini'-tiedostoa.
* ansible_ssh_common_args='-o StrictHostKeyChecking=accept-new': SSH hyväksyy ja tallentaa ensimmäisen yhdistävän laitteen julkisen avaimen, ilman salasana-tarkistusta. 

### hosts.ini

* Neljän kohdepalvelimen IP-osoitteet.
* Jotta Ansible ei suorittaisi kaikkea ainoastaan "root"-käyttäjänä, määritimme käyttäjät eri ryhmiin tiedostossa.

### masterrun.yml sekä tehtävät

* Ajaa kaikki viisi alla olevaa tiedostoa järjestyksessä läpi ('import_playbook').

### update.yml sekä tehtävät

* Päivittää kaikkien neljän kohdekoneen pakettilistat ja asentaa uusimmat päivitykset.

### sshenable.yml sekä tehtävät

test

### rootchange.yml sekä tehtävät

test 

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

