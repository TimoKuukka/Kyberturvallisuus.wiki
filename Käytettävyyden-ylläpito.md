# Käytettävyyden ylläpito

## Varmuuskopiot
Varmuuskopionnin suunnittelussa huomioitava:

1. Media, johon varmistetaan: nauhat, levyt, pilvipalvelut
2. Miten usein varmuuskopiot tehdään, kuinka kauan varmistaminen kestää :arrow_right: varmuuskopiointistrategiat

⭐ Täysvarmistus (full backup): kaikki tiedot varmistetaan ja kaikkien tiedostojen arkistointiatribuutti asetetaan
<br>
⭐ Differentiaalivarmistus (diffecential backup): kaikki edellisen täysvarmistuksen jälkeen muuttuneet tiedostot varmistetaan, mutta ei merkitä varmistetuiksi
<br>
⭐ Inkrementaalivarmistus (icremental backup): edellisen varmistuksen jälkeen muuttuneet tai lisätyt tiedostot varmistetaan ja merkitään varmistetuiksi
<br>

Palauttaminen:
Differentiaalivarmistusstrategiassa palautetaan ensin täysvarmistus ja sitten viimeinen differentiaalivarmistus. Ajan myötä differentiaalivarmistusten ottamiseen tarvittava aika kasvaa ja kaikkia järjestelmiä ei voi käyttää silloin kun varmistusta ollaan ottamassa.

Inkrementaalisvarmistuksessa palautetaan ensin täysvarmistus ja kaikki inkrementaalivarmistukset samassa järjestyksessä kuin ne on otettu. Päivittäisen inkrementaalivarmistuksen vaatima aika pysyy "lyhyenä", mutta palautusaika yleensä pidempi kuin viimeisen differentaalivarmistuksen tekniikassa.

### Miten hoidetaan varmistusten välillä lisätyt tai muutetut tiedot

Varmistusten välillä muuttuneet tiedot eivät sisälly varmuuskopioihin. Niiden säilymistä voidaan turvata:
1. Vikasietoisilla levyalijärjestelmillä :arrow_right: **RAID** (Redundant Array of Inexpencive Disks)