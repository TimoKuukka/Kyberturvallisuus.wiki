# Tietoturvan määritelmä

## Tietotuvan määritelmä

## Tietoturvan klassiseen määritelmään kuuluu 3 osa-aluetta:
1. Luottamuksellisuus (Confidentality)
2. Eheys (Integrity)
3. Käytettävyys (Availability)

Nykyisin ajatellaan, että näiden lisäksi on huolehdittava myös:

    Pääsynvalvonnasta (Access control)
    Kiistämättömyydestä (Nonrepudiation)

## Luottamuksellisuus

Tiedot ovat vain niihin oikeutettujen henkilöiden käytössä. -> käyttöoikeuksien hallinta

## Eheys
Tiedot ovat paikkaansa pitäviä ja liittyvät toisiinsa oikealla tavalla.

## Käytettävyys
Tiedot ovat tarvitsijan saatavilla järjellisessä ajassa. Tidot eivät pääse häviämään tai yhteydet tietovarastoihin eivät katkea liian pitkäksi ajaksi.

## Pääsynvalvonta
Ulkopuoliset henkilöt eivät pääse luvatta käyttämään laitteistoja tai tietoverkkoja.

## Kiistämättömyys
Tiedetään kuka tietojärjestelmiä käyttää ja voidaan osoitta kuka teki muutoksia tietoihin tai katseli niitä. -> lokijärjestelmät ja sähköinen tunnistus eli autentikaatio (authentication).

## Riskienhallinta
Tietoturvallisuuden ylläpito on osa riskienhallintaa. Siihen kuuluu riskien tunnistaminen (etsiminen, assesment), niiden vaikutusten arviointi (mitä vaikuttaa, jos vahinko tapahtuu, evaluation) sekä miten riskeihin reagoidaan (counter measures).

## Riskikartoitus
Mitä vahinkoja on tapahtunut ja mitä voisi tapahtua :arrow_right: realisoituneet riskit ja potentiaaliset riskit.

## Vaikutusten arviointi
Mitä vahingon tapahtuminen aiheuttaa organisaatiolle. Luokitus apuna:

* Hyväksyttävä riski :arrow_right: ei vaikutusta toimintaan
* Tavanomainen riski :arrow_right: haittaa toimintaa
* Sietämätön riski :arrow_right: toiminta keskeytyy tai päättyy kokonaan

Luokitus voi olla moniportainen tai yksinkertaistettu, kuten edellä.

## Riskin realisoitumisen todennäköisyys

Miten usein riski todennäköisesti realisoituu esim.

* Äärimmäisen harvoin 1 pistettä
* N. Viiden vuoden sisällä 2 pistettä
* Vuoden-parin välein 3 pistettä
* Useammin 4 pistettä

![Riskienevaluointitaulukko](https://user-images.githubusercontent.com/101090056/187874764-f776736c-a638-4a60-8146-3d5973a06455.png)

Organisaation ylin johto määrittelee hyväksyttävän riskin rajat eli kuinka yleinen tai vaikutuksiltaan suuri riski voidaan hyväksyä.

## Riskeihin varautuminen

Riskeihin voi (ainakin ISO standardien mukaan) reagoida ainoastaan 3:lla tavalla

* Hyväksytään riski, otetaan tietoisesti riski, koska vahinko on vaaraton tai äärimmäisen harvinainen
* Pienennetään riskiä, tehdään varotoimenpiteitä, ettei vahinkoa sattuisi :arrow_right: varaudutaan
* Siirretään riski jonkun muun kannettavaksi :arrow_right: ulkoistaminen tai vastuuvakuutukset

# Raseko:n tietojärjestelmät

Rasekolla on n. 400 yksittäistä työasemaa, joitakin omia palvelimia sekä pilveen sijoitettuja tietojärjestelmiä. RASEKO:n tietotekniset palvelut ylläpitävät kampusalueen verkkoja. Internet-yhteyksistä vastaa 3 vuoden välein kilpailutettava operaattori.

![RasekonTietojärjestelmät](https://user-images.githubusercontent.com/101090056/187894904-ed1ebfcf-c562-44d4-a420-c079dfa4d8ba.png)

## Riskikartoitus
* Mitä riskejä? Mikä tapahtuma voisi vaarantaa tietoturvallisuuden"
* Mihin tietoturvallisuuden osa-alueeseen tai -alueisiin se vaikuttaisi?

Kartoituksen apuvälineenä käytetään miellekarttoja (mind map), jolloin tapahtumien (incident)väliset yhteydet saadaan näkyviin.
