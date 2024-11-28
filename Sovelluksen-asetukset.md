# Sovellusasetukset
Ohjelman asetuksia ei tallenneta ohjelmakoodiin, vaan ne löytyvät erillisestä asetustiedostosta settings.json. Ohjelmaan luodaan oma lomake (sivu), jonka kautta asetukset syötetään. Ne muutetaan ohjelmallisesti Python-sanakirjaksi:
![image](https://github.com/user-attachments/assets/6ccac50d-6f25-4034-98e4-2dfbe500a401)

Koodikatkelmassa on joitakin tietokantaan liittyviä asetuksia Python-sanakirjana. Kun tiedot tallennetaan levylle, JSON on kätevä esitystapa. Sanakirja voidaan muuntaa JSON-objektiksi json-kirjaston avulla komennolla asetuksetJson = json.dumps(asetuksetDict).

💡 Pythonin JSON-kirjastosta löytyy myös load()- ja dump()-metodit. Niille annetaan parameriksi käsiteltävän tiedoston nimi.

Levylle kirjoittamisessa kannattaa hyödyntää with-rakennetta. Se huolehtii tiedoston sulkemisesta ja muistin vapauttamisesta tallennusoperaation jälkeen:
![chrome_zPN0famfkc](https://github.com/user-attachments/assets/71da967e-9ff1-4091-ae3b-6265d263c26f)
Komennolla json.loads() muunnetaan JSON-pohainen data takaisin Python-sanakirjaksi.

## Tiedostomoodit
Kun tiedosto avataan, käyttöjärjestelmälle on kerrottava avataanko se lukutilaan vai kirjoitustilaan. Jos se avataan kirjoitustilaan, käyttöjärjestelmä lukitsee tiedoston muilta käyttäjiltä tai ohjelmilta. Kirjoitustilassa lukitusta ei tehdä, mutta myös lukuoperaation päätyttyä tiedosta kannattaa sulkea. Edellisissä esimerkeissä käytettiin with-rakennetta tiedoston automaattiseen sulkemiseen käsittelyn jälkeen. Avaaminen ja sulkeminen voidaan myös tehdä ilman rakennetta:
![chrome_w6WGxkjQTG](https://github.com/user-attachments/assets/d2545894-455b-4d16-bd8d-364d75c0076b)
<html>
<body>
<!--StartFragment--><p style="box-sizing: border-box; margin-top: 0px; margin-bottom: var(--base-size-16); color: rgb(31, 35, 40); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, &quot;Noto Sans&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Koodikatkelmassa<span> </span><code style="box-sizing: border-box; font-family: var(--fontStack-monospace, ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace); font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: var(--bgColor-neutral-muted, var(--color-neutral-muted)); border-radius: 6px;">settings.txt</code>-tiedosto avataan kirjoitustilaan (w). Tiedosto on tekstitiedosto (t).<span> </span><code style="box-sizing: border-box; font-family: var(--fontStack-monospace, ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace); font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: var(--bgColor-neutral-muted, var(--color-neutral-muted)); border-radius: 6px;">write()</code>-metodilla suoritetaan tiedostoon kirjoittaminen ja jotta tiedostoa voitaisiin käsitellä uudelleen, esim. lukea, tiedosto suljetaan<span> </span><code style="box-sizing: border-box; font-family: var(--fontStack-monospace, ui-monospace, SFMono-Regular, SF Mono, Menlo, Consolas, Liberation Mono, monospace); font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; white-space: break-spaces; background-color: var(--bgColor-neutral-muted, var(--color-neutral-muted)); border-radius: 6px;">close()</code>-metodilla. Avaus komennossa annettavat tilat ja tiedostomuotojen lyhenteet ilmenevät seuraavasta taulukosta:</p>
Kirjain | Merkitys
-- | --
r | lukutila (read)
w | kirjoitustila (write)
a | lisäystila (append)
+ | avaamisen jälkeen tehää useampia operaatioita, esim. w+ ensin kirjoitetaan, sitten luetaan
t | tiedoston sisältö on tekstiä, oletus voi jättää tarvittaessa pois
b | tiedosto sisältää binääridataa, kuvat, äänet tms.

<!--EndFragment-->
</body>
</html>




