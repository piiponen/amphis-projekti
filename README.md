# amphis-projekti

Toteutetaan Ansiblella neljän kohdepalvelimen käyttöönotto sekä oma kotisivu.

---

## Ohjeistus


### ansible.cfg

test

### hosts.ini

test

### masterrun.yml sekä tehtävät

test

### update.yml sekä tehtävät

test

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

