# Käsitemalli
Tietokannan käsitemalli (ER-kaavio) on seuraava:
![AutolainausArchitect](https://github.com/user-attachments/assets/0a2d1919-9a9d-4ddc-a8fe-11c96367e25f)


Tietokanta koostuu kahdesta pääkäsittestä `lainaaja`ja `auto`. Välittävänä käsitteenä toimii `lainaus`, joka yhdistää käsitteet toisiinsa 1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: " Yhdellä lainaajalla on monta lainausta ja autolla monta lainausta". Lainaustapahtumassa on `lainaus` voi olla kerrallaan vain yksi `lainaaja`ja yksi `auto`.

# Tietokannan hallintajärjestelmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla. 

```
Installation Directory: C:\Program Files\PostgreSQL\17
Server Installation Directory: C:\Program Files\PostgreSQL\17
Data Directory: C:\Program Files\PostgreSQL\17\data
Database Port: 5432
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\17
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\17\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\17
Installation Log: C:\Users\elina\AppData\Local\Temp\install-postgresql.log
```
