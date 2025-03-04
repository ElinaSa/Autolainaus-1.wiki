# Käsitemalli
Tietokannan käsitemalli (ER-kaavio) on seuraava:

![AutolainausKäsitemalli](https://github.com/user-attachments/assets/19529315-126f-4d5d-8753-2da8481dc156)


Tietokanta koostuu kahdesta pääkäsittestä `lainaaja`ja `auto`. Välittävänä käsitteenä toimii `lainaus`, joka yhdistää käsitteet toisiinsa 1-moneen-relaatiolla. Käsitemallia luetaan sanallisesti: " Yhdellä lainaajalla on monta lainausta ja autolla monta lainausta". Lainaustapahtumassa on `lainaus` voi olla kerrallaan vain yksi `lainaaja`ja yksi `auto`.

# Tietokannan hallintajärjestelmä
Sovelluksen tietokannaksi on ennalta valittu **PostgreSQL**, joka on valmiiksi asennettuna työasemissa. Hallinta tapahtuu **PG-Admin**-ohjelman avulla. 

```
Installation Directory: C:\Program Files\PostgreSQL\16
Server Installation Directory: C:\Program Files\PostgreSQL\16
Data Directory: C:\Program Files\PostgreSQL\16\data
Database Port: 5433
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-16
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\16
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\16\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\16
Installation Log: C:\Users\elina\AppData\Local\Temp\install-postgresql.log
```
