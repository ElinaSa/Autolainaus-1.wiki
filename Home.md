# Projektin alkutoimet

Projektin aluksi luodaan repositorioon virtuaaliympäristö komennolla `python -m venv venv`. Ympäristö aktivoidaan `venv\scripts`-hakemistosta komennolla `.\Activate.ps1`. Aktivoinnin jälkeen varmistetaan, että käytetään venv:n python tulkkia. Sen varmistamiseksi voi luoda Python-tiedoston, jolloin tulkki ja sen versiotiedot näkyvät Visual Studio Coden tilarivillä.
![image](https://github.com/user-attachments/assets/20623fd6-d9a1-4e22-a556-488f30255658)

Virtuaaliympäristön luonnin jälkeen päivitetään pakettienhallintasovellus **pip** komennolla `python -m pip install --upgrade pip`.

Kun pakettien hallinta on päivitetty asennetaan **PySide6**:n kirjastot komennolla `pip install PySide6`. Uusien kirjastojen latauksen jälkeen päivitetään `requirements.txt`-tiedosto komennolla `pip freeze > requirements.txt`. Muut sovelluskehittäjät voivat tämän jälkeen päivittää oman repositorionsa riippuvuudet komennolla `pip install -r requirements.txt`.

# Käyttöliittymätiedoston kääntäminen Python-koodiksi

Visual Studio Code -laajennus **Qt for Python** mahdollistaa `.ui`-tiedostojen automaattisen konvertoinnin. Jos laajennus ei käynnisty:

1. Sulje Visual Studio Code
2. Avaa se uudelleen
3. Tallenna ui-tiedosto QtDesignerissa uudelleen. Varmista, että tallennukansio on VSCodeessa projektin juurikansio.
4. Kuittaa laajennuksen ilmoitusikkuna OK-painikkeella.

Jos `_ui.py`-tiedostoa ei muodostu, sen voi myös tehdä komentoriviltä `pyside6-uic tiedosto.ui -o tiedosto_ui.py`, jossa `tiedosto` on QtDesignerin käyttöliittymätiedoston nimi.

# Sovelluksen moduulirakenne

Ohjelmisto hyödyntää **PostgreSQL**-tietokantapalvelinta. Siinä on kaksi erillistä sovellusta:

![image](https://github.com/user-attachments/assets/e7f589a3-5655-4512-b73c-cf0eef307119)

1. Opiskelijan sovellus, joka mahdollistaa ainoastaan auton lainaamisen ja palauttamisen. Sen pääikkunan sisältö on määritelty tiedostossa `user.ui`. Python-kielelle käännetty tiedosto on `user_ui.py` ja varsinainen ohjelmatiedosto `user.py`
2. Opettajan sovellus, joka mahdollistaa uusien opiskelijoiden ja autojen rekisteröinnin. Pääikkuna on `administrative.ui`. Python-kielelle käännetty tiedosto on `administrative_ui.py` ja varsinainen ohjelmatiedosto `administrative.py`

Lisäksi sovellukset käyttävät yhteisiä moduuleita, jotka ilmenevät seuraavasta taulukosta:
![image](https://github.com/user-attachments/assets/882c08e5-f676-48e7-a3c9-4b41d6afe15c)

Moduulit on tallennettu kirjastoksi kansioon `lendingModules`. Jotta kansiota voi käyttää kirjastona sinne on luotava `__init__.py`-tiedosto.

Tiedostojen väliset riippuvuudet ilmenevät seuraavasta kaaviosta:
![image](https://github.com/user-attachments/assets/1fb9b1bb-71db-4b0d-807c-5a65ad7791cc)


