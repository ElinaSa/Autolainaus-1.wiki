# Käsitemalli
Tietokannan käsitemalli (ER-kaavio) on seuraava:
![AutolainausArchitect](https://github.com/user-attachments/assets/0a2d1919-9a9d-4ddc-a8fe-11c96367e25f)


Tietokanta koostuu kahdesta pääkäsittestä `lainaaja`ja `auto`. Välittävänä käsitteenä toimii `lainaus`, joka yhdistää käsitteet toisiinsa 1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: " Yhdellä lainaajalla on monta lainausta ja autolla monta lainausta". Lainaustapahtumassa on `lainaus` voi olla kerrallaan vain yksi `lainaaja`ja yksi `auto`.

# Tietokannan hallintajärjestelmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla. 


