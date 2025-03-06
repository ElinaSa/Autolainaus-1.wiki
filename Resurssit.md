# Resurssitiedostot

Kuvat ja kuvakkeet kannattaa tallentaa erilliseen resurssitiedostoon, jolloin sovelluksen muuntaminen `exe`-tiedostoksi **PyInstaller**-ohjelmalla yksinkertaistuu. QtDesigner sisältää **Resource Browser** -työkalun, jonka avulla resurssitiedosto luodaan:

![image](https://github.com/user-attachments/assets/e5bdaf89-7d2e-4e78-a6f0-649f107c2579)

Esimerkissä on `user.py` ohjelmaan liittyvä kansio `uiPictures` ja siinä olevista kuvista luotu resurssitiedosto. Klikkaamalla kiintoavain-kuvaketta saadaan näkyviin työkalu, jolla resurssitiedostot luodaan:

![image](https://github.com/user-attachments/assets/431ec593-a2b8-4b82-ad94-7ec1494b506d)

Luodaan uusi resurssitiedosto (1), jonka jälkeen luodaan virtuaalinen alikansio eri tyyppisille resursseille (2). Tämän jälkeen lisätää varsinaiset kuvatiedostot (3).

Resurssitiedosto kannattaa sijoittaa projektin juurihakemistoon. Kuville voi määritellä oman kansion (`uiPictures`), jolloin juuren tiedostomäärä pysyy järkevänä. `Prefix / Path` on resurssitiedoston virtuaalinen kansio, joka mahdollistaa erilaisten resurssien ryhmittelyn. Kuvassa se on `pictures`. Työkalu luo juurihakemistoon tiedoston `userUIResources.qrc`. Käyttöliittymän kääntämisen jälkeen syntyy myös `userUiResources_rc.py`-tiedosto.

Tämän jälkeen resurssitiedostosta voi valita kuvia ja kuvakkeita käyttöliittymän elementeille:

![image](https://github.com/user-attachments/assets/034e4a0b-8afa-432d-b3c4-c9ef3e7891a6)


