# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopionnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää :arrow_right: varmuuskopiointistrategiat

⭐ **Täysvarmistus** (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
<br>
⭐ **Differentiaalivarmistus** (diffecential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, mutta ei merkitä varmistetuiksi
<br>
⭐ **Inkrementaalivarmistus** (icremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi
<br>

Palauttaminen:
Differentiaalivarmistusstrategiassa palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentiaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin kun varmistusta ollaan ottamassa.

Inkrementaalisvarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä :arrow_right: **RAID** (Redundant Array of Inexpencive Disks)

:octopus: Lisää RAID järjestelmästä:
[RAID-tasot wikipediassa](https://en.wikipedia.org/wiki/Standard_RAID_levels)

2. Ryvästämällä palvelimia (clustering): samat tiedo tallenetaan useampaan eri palvelimen muodostamaan ryväkseen eli klusteriin. Tiedot voidaan tallentaa samanaikaisesti tai siten, että päivitys tapahtuu yhteen palvelimeen, josta tiedot kopioidaan muihin palvelimiin (replikointi, replication).

3. Tapahtumakäsittelyä (transactions) tukevia tietokantoja käyttämällä: Tietokantaan tehdyt muutokset (CUD, Create, Update, Delete) kirjoitetaan tietokantatiedoston (database file) lisäksi erilliseen tapahtumalokitiedostoon (transaction log). Joka sijoitetaan eri fyysiselle levylle tai palvelimelle kuin varsinainen tietokanta.

Palautus: Täysvarmistus + viimeinen differentaalikopio / kaikki inkrementaalikopiot + häntäloki (tail log).

**Palauttamista pitää säännöllisesti testata testiympäristössä**, varmistusmedian sisältö pitää myös verrata alkuperäiseen mediaan :arrow_right: verify.