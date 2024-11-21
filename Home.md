![Code 128B viivakoodi](https://github.com/50904/PythonYmparisto/blob/development/docs/pictures/Viivakoodi128B.drawio.png)

# Näytteenottosovelluksen suunnittelu ja toteutus

Tässä harjoituksessa luodaan sovellus, jonka avulla lääkäri voi kirjoittaa lähetteen laboratoriotutkimukseen.
Laboratoriohoitaja taas käyttää sovellusta asiakkaan tietojen hakemiseen ja näytepakkausten viivakoodietikettien tulostamiseen.

## Sovelluksen ohjelmointi
Sovellus toteutetaan **Python**-ohjelmointikielellä. Tietokantana, johon asiakkaan ja tutkimuksen tiedot tallennetaan, 
toimii **PostgreSQL**-palvelin. Käyttöliittymä toteutetaan **Qt**:n työkaluilla. Sovelluksen moduulien nimet ja käyttötarkoitukset ilmenevät seuraavasta taulukosta: 

| Moduulin nimi | Käyttötarkoitus | 
|---|---|
main.py | sovelluksen pääohjelma
labra.ui | Käyttöliittymä pääikkuna
barcode.py | Code128B viivakoodien tarkistus ja muodostaminen
identityCheck2.py | Henkilötunnusten tarkistus ja iän laskenta
sound.py | Sovelluksen äänet 
dataBase.py | Tietokantayhteydet

Kirjastojen ja moduulien riippuvuudet ilmenevät seuraavasta kaaviosta. Vihreä väri tarkoittaa valmista kirjastoa. Sininen on itse koodattu moduuli ja violetti on QtDesignerilla luoto käyttöliittymätiedosto. PySide6 eikä PyQt6


![Kirjastojen ja moduulien riipuvuudet](https://github.com/50904/PythonYmparisto/blob/dev-code128b/docs/pictures/Riipuvuudet.drawio.png)


## Tarvittavat kirjastot
Sovellus käyttää sekä Pythonin sisäisiä kirjastoja että erikseen ladattavia ulkoisia kirjastoja. Täerkaimmät ulkoiset kirjastot ovat `PyQt6` käyttöliittymään  ja `psycopg2` tietokantayhteyksiin.

> :reminder_ribbon: Muista aina kun lisäät ulkoisen kirjaston `pip install`-komennolla, päivittää myös `requirements.txt` tiedosto komennolla `pip freeze` `> requirements.txt`.

# Dokumentaatio ja muut lähteet

Seuraavassa taulukossa on joitakin sivustoja ja repositorioita, joista löytyy tietoa käytettävistä työkaluista

| Linkki | Sisältö | 
|---|---|
https://doc.qt.io/qtforpython-6/ | PySide6:n viralliset wiki sivut
https://www.riverbankcomputing.com/software/pyqt/ | PyQt6:n viralliset sivut
https://www.riverbankcomputing.com/software/pyqt/ | Harjoitus, jossa metsästysseuralle rakennettiin PyQt-sovellus ja tietokantayhteys
