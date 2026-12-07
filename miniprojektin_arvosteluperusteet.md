---
layout: page
title: Miniprojektin arvosteluperusteet
inheader: no
permalink: /miniprojektin_arvosteluperusteet/
---

- [Henkilökohtainen suoriutuminen](/miniprojektin_arvosteluperusteet#henkilökohtainen-suoriutuminen)
- [Ensimmäisen sprintin arvosteluperusteet](/miniprojektin_arvosteluperusteet#ensimmäisen-sprintin-arvosteluperusteet)
- [Toisen sprintin arvosteluperusteet](/miniprojektin_arvosteluperusteet#toisen-sprintin-arvosteluperusteet)
- [Kolmannen sprintin arvosteluperusteet](/miniprojektin_arvosteluperusteet#kolmannen-sprintin-arvosteluperusteet)
- [Neljännen sprintin arvosteluperusteet](/miniprojektin_arvosteluperusteet/#neljännen-sprintin-arvosteluperusteet)
- [Lopputoimenpiteet](/miniprojektin_arvosteluperusteet#lopputoimenpiteet)

Miniprojektista saa maksimissaan 11 kurssipistettä seuraavien kriteereiden ja periaatteiden mukaan:

- Jokaisesta sprintistä on jaossa **ryhmälle** 2.5 kurssipistettä, eli maksimissaan neljästä sprintistä ryhmä voi saada 10 pistettä
  - Ensisijainen arvostelukriteeri on prosessin seuraaminen, tasainen eteneminen ja ohjelmaan toteutettujen ominaisuuksien laatu
  - Prosessiin kuuluvat myös pelisäännöt ja retrospektiivit. Niistä arvioidaan se, että ne on tehty asiallisesti, ei sitä, mitä niissä on päätetty.
  - Toteutettujen ominaisuuksien määrän merkitys arvostelussa on aika pieni mutta ei toki nolla, eli jotain koodiakin tulee tehdä
  - Tarkemmat sprinttikohtaiset arvosteluperusteet alla
- Henkilökohtaisesta suoriutumisesta on jaossa -1p ... 1p, poikkeustapauksissa -2p tai 2p, ks. [henkilökohtainen suoriutuminen](/miniprojektin_arvosteluperusteet#henkilökohtainen-suoriutuminen)

Perusteeton osallistumattomuus johonkin sprinttiin johtaa miniprojektisuorituksen hylkäämiseen.

### Henkilökohtainen suoriutuminen

Henkilökohtaisesta suoriutumisesta on jaossa -1p ... 1p, poikkeustapauksissa -2p tai 2p on mahdollinen.

- Henkilökohtaisen suoriutumisen pisteet perustuvat lopussa tehtävään vertaisarvioon sekä ryhmän repositoriosta ja backlogeilta näkyvään "digitaaliseen jalanjälkeen"
- Henkilökohtaista suoriutumista arvioidessa arvostetaan seuraavia asioita:
  - Fyysistä ja henkistä läsnäoloa
  - Aktiivista otetta
  - Luotettavuutta
  - Ryhmätyön sujuvuutta
  - Työskentelyn tasaisuutta
  - Ongelmien rakentavaa esiin nostamista ja muiden auttamista
  - Kontribuutiota ryhmän tuotoksiin (koodi, testit, CI/CD-pipeline, backlogit)
    - [varmista, että committisi näkyvät GitHubissa oikein](/miniprojektin_arvosteluperusteet#varmista-että-commitisi-näkyvät-githubissa-oikein)
- **Sankarikoodauksella ei voi kompensoida muuten puutteellista ryhmätyöskentelyä**
- Kannattaa myös ottaa tosissaan noin 6 tunnin sprinteittäinen työaika. Työajan reilu ylitys ei tuo "lisäpisteitä" vaan pikemminkin päinvastoin.

### Ensimmäisen sprintin arvosteluperusteet

Projekti tulee olla rekisteröity palautussovellukseen <{{site.stats_url}}>.

- **Yksi ryhmäläinen** kirjautuu järjestelmään, menee välilehdelle _miniprojects_
  - Luo projektin _create project_ -napista avautuvasta lomakkeesta
  - Ja jakaa muille ryhmäläisille luodun projektin id:n
- **Muut ryhmäläiset** kirjautuvat järjestelmään ja liittyvät id:n avulla ryhmään _join project_ -napista avautuvasta lomakkeesta

**Jokaisen ryhmäläisen on oltava rekisteröitynyt projektiin viimeistään ensimmäisen sprintin lopuksi pidettävässä asiakastapaamisessa.**
- Ne ryhmäläiset joita ei ole rekisteröity ensimmäisen sprintin asiakastapaamiseen mennessä, eivät saa ryhmälle sprintistä tulevia pisteitä

Linkit projektin backlogeihin ja muihin dokumentteihin (ja niihin tulee olla koko maailmalla lukuoikeus), ja GitHub Actionsiin (tai muuhun käytössä olevaan CI-palveluun) tulee laittaa projektin GitHub-repositorion README:hen!

Pisteitä kertyy seuraavista asioista:

- (0.25p) GitHub README:
  - README:sta löytyy linkki ryhmän pelisääntöihin (tiedosto `pelisaannot.md`, ks. [vihjeitä ryhmätyöskentelyyn](/miniprojekti/#vihjeitä-ryhmätyöskentelyyn))
    - Pelisäännöistä arvioidaan ainoastaan se, että ne on laadittu, ei niiden sisältöä
  - README:sta löytyy linkki backlogeihin (ja niihin on _koko maailmalla_ lukuoikeudet)
  - Definition of done kirjattu eksplisiittisesti
  - Linkki OKD-klusterilla toimivaan sovellukseen (riittää, että boilerplate tai sprintin ensimmäinen story toimii siellä)
- (0.25p) product backlog
  - Backlog on DEEP (storyjä ei tarvitse estimoida)
- (0.25p) sprintin 1 backlog
  - Sprintiin valitut user storyt jaettu teknisen tason taskeiksi
  - Sprintin etenemistä seurataan valmistuneiden taskien perusteella burndown- tai burnup-kaaviona
    - Kaavio voi olla esim. GitHub Projectsin automaattisesti piirtämä
  - Jokaiseen taskiin on merkitty sen tekijä(t)
  - Taskin status on näkyvissä (esim. todo, doing, done)
- (0.25p) sprintiin 1 valittujen user storyjen hyväksymiskriteerit kirjattu
- (0.25p) testaus
  - Projektissa on ainakin yksi ryhmän itse tekemä Robot-testi (boilerplaten valmiita testejä ei lasketa)
- (0.25p) jatkuva integraatio
  - Projektin koodi on GitHubissa
  - GitHub Actions suorittaa testit ja ne menevät läpi
- (0.25p) toteutus
  - Ainakin _yksi_ sprintin tavoitteeseen sovituista storyista toteutettu _definition of donen_ mukaisella tasolla
  - storyt arvioidaan OKD-klusterilla toimivasta versiosta: **jos sovellus ei toimi OKD:ssä, kohdasta saa enintään puolet (0.125p)**
- (0.25p) työtä tehty tasaisesti
  - Kaikki työ ei saa olla yhtenä päivänä tehty
- (0.25p) GitHubissa on järkevästi määritelty .gitignore ja repositoriossa ei ole sinne kuulumattomia tiedostoja
- (0.25p) sprintin katselmointiin on valmistauduttu asiallisesti
  - Katselmoinnin pitäjä on sovittu ja tarvittavat esivalmistelut on tehty etukäteen
  - Katselmoinnin aikana asiakkaalle demonstroidaan ne sprinttiin valitut user storyt jotka on toteutettu hyväksymiskriteerien mukaisesti

Sprintin maksimi on 2.5 pistettä.

#### Retrospektiivi

- Sprintin 1 päätteeksi tulee pitää retrospektiivi
- Ohjeet retrospektiivin pitämiseen löytyvät [miniprojektin ohjeista](/miniprojekti/#retrospektiivin-pitäminen)
- Retrospektiivista tulee kirjoittaa lyhyet muistiinpanot projektin repositorion juureen laitettavaan tiedostoon `retro.md`
- Retrospektiivissa havaituista asioista tulee identifioida vähintään kolme _konkreettista parannuskohdetta_, eli asiaa joissa tiimi parantaa toimintaansa seuraavassa sprintissä
  - parannuskohteen tulee olla sellainen, että sen toteutumisen voi sprintin lopussa tarkistaa: esim. _jokainen pull request katselmoidaan ennen mergeämistä_ eikä _kommunikoidaan paremmin_
  - parannuskohteet kirjataan muistiinpanoihin ja lisätään seuraavan sprintin backlogiin omiksi taskeikseen, joille on merkitty vastuuhenkilö
- Jokaisen retrospektiivin alussa käydään läpi edellisen retrospektiivin parannuskohteet ja kirjataan muistiinpanoihin, miten kukin toteutui (toteutui / osittain / ei) ja miksi
- Retrospektiivin perusteella kannattaa tarvittaessa päivittää myös ryhmän pelisääntöjä
- Retrospektiivi vaikuttaa sprintin 2 pisteytykseen

### Toisen sprintin arvosteluperusteet

Pisteitä kertyy seuraavista asioista:

- (0.25p) product backlog
  - Backlog on DEEP (storyjä ei tarvitse estimoida)
- (0.25p) sprintin 2 backlog
  - Sprintiin valitut user storyt jaettu teknisen tason taskeiksi
  - Sprintin etenemistä seurataan valmistuneiden taskien perusteella burndown- tai burnup-kaaviona
  - Jokaiseen taskiin on merkitty sen tekijä(t)
- (0.25p) sprintiin 2 valittujen storyjen hyväksymisehdot kirjattu
- (0.25p) ainakin osa storeista testattu storytasolla (Robot-frameworkilla)
- (0.25p) sovellukseen on tehty ainakin yksi ryhmän itse tekemä yksikkötesti (boilerplaten valmiita testejä ei lasketa)
  - testit voi kirjoittaa boilerplaten tapaan unittest-kirjastolla, ja ne suoritetaan pytestillä
  - kannattaa lukea [tämä](/flask/#testeistä) testaukseen liittyvä huomio
- (0.25p) jatkuva integraatio
  - CI-palvelu suorittaa testit
  - main-haara ei ole hajonnut sprintin lopussa
- (0.125p) projektille määritelty järkevät Pylint-säännöt, jotka tarkistetaan CI:n toimesta
- (0.25p) suurin osa sprintin user storyistä toteutettu definition of donen mukaisella tasolla
  - storyt arvioidaan OKD-klusterilla toimivasta versiosta: **jos sovellus ei toimi OKD:ssä, kohdasta saa enintään puolet (0.125p)**
- (0.125p) toimivasta, demossa näytettävästä versiosta on luotu GitHubiin [release](https://help.github.com/articles/creating-releases/).
  - releasella tulee olla järkevä nimi ja kuvaus, ks. mallia esim. [täältä](/release)
- (0.125p) [Retrospektiivi](/miniprojektin_arvosteluperusteet/#retrospektiivi) on pidetty sprintin 1 lopussa, siitä on tehty asialliset muistiinpanot ja niissä on vähintään kolme konkreettista parannuskohdetta
- (0.25p) Sprintin 1 retrospektiivin parannuskohteet ovat sprintin 2 backlogissa taskeina, ja tiimi on toiminut niiden mukaisesti
- (0.125p) sprintin katselmointiin on valmistauduttu asiallisesti
  - Katselmoinnin pitää eri henkilö, kuin edellisessä katselmoinnissa
  - Katselmoinnin pitäjä on sovittu ja tarvittavat esivalmistelut on tehty etukäteen
  - Katselmoinnin aikana asiakkaalle näytetään, että jokainen sprinttiin valittu user story on toteutettu hyväksymiskriteerien mukaisesti
- **Pitäkää sprintin päätteeksi retrospektiivi**, pisteet retrospektiivista annetaan sprintin 3 arvostelussa, ks. [ohje](/miniprojektin_arvosteluperusteet/#retrospektiivi)

Sprintin maksimi on 2.5 pistettä.

### Kolmannen sprintin arvosteluperusteet

Pisteitä kertyy seuraavista asioista:

- (0.25p) product backlog
  - Backlog on DEEP (storyjä ei tarvitse estimoida)
  - Backlogiin ei jää sinne kuulumatonta roskaa, storyjen statukset on kirjattu oikein, jne...
- (0.25p) sprintiin 3 valittujen storyjen hyväksymisehdot kirjattu Robot Framework -tiedostoihin
  - Hyväksymisehtoja **ei kirjoteta erikseen backlogiin**, vaan backlogista, kustakin storystä on linkki hyväksymistestin tiedostoon
- (0.25p) sprintin 3 backlog
  - Vaatimukset kuten edellisissä sprinteissä
- (0.25p) kattavahko testaus storytasolla
- (0.25p) ohjelmalla on sopivissa määrin yksikkötestejä
  - edeleen kannattaa huomioida [tämä](/flask/#testeistä) liittyen testaukseen
- (0.25p) jatkuva integraatio
  - CI-palvelu suorittaa yksikkö- ja storytestit ja PyLintin
  - main-branch ei ole hajonnut kuin korkeintaan noin 25% sprintin commiteista 
- (0.125p) GitHubin README:stä linkki testikattavuusraporttiin
  - raportti kattaa ainoastaan ne tiedostot joita on mielekästä yksikkötestata
- (0.125p) [Retrospektiivi](/miniprojektin_arvosteluperusteet/#retrospektiivi) on pidetty sprintin 2 lopussa, siitä on tehty asialliset muistiinpanot ja niissä on vähintään kolme konkreettista parannuskohdetta
  - muistiinpanoista käy ilmi, miten sprintin 1 retrospektiivin parannuskohteet toteutuivat
- (0.25p) Sprintin 2 retrospektiivin parannuskohteet ovat sprintin 3 backlogissa taskeina, ja tiimi on toiminut niiden mukaisesti
- (0.25p) suurin osa sprintin user storyistä toteutettu definition of donen mukaisella tasolla
  - storyt arvioidaan OKD-klusterilla toimivasta versiosta: **jos sovellus ei toimi OKD:ssä, kohdasta saa enintään puolet (0.125p)**
- (0.125p) release ja lisenssi
  - toimivasta, demossa näytettävästä versiosta on luotu GitHubiin asiallisesti nimetty ja kuvattu [release](https://help.github.com/articles/creating-releases/)
  - ohjelmalle on valittu sopiva lisenssi, ja se on määritelty repositorioon. Lue [täältä](/lisenssit/) enemmän ohjelmistolisensseistä
- (0.125p) sprintin katselmointiin on valmistauduttu asiallisesti
  - Katselmoinnin pitää eri henkilö, kuin edellisessä katselmoinnissa
  - Katselmoinnin pitäjä on sovittu ja tarvittavat esivalmistelut on tehty etukäteen
  - Katselmoinnin aikana asiakkaalle näytetään, että jokainen sprinttiin valittu user story on toteutettu hyväksymiskriteerien mukaisesti
  - Katselmoinnissa sovellus näytetään videotykillä. Koneen kytkemistä videotykkiin **tulee harjoitella** etukäteen, esim. näyttö tulee olla valmiiksi konfiguroida oikein (display mirroring) tai konfiguraatio tulee osata tehdä maksimissaan viidessä sekunnissa

Sprintin maksimi on 2.5 pistettä.

### Neljännen sprintin arvosteluperusteet

Pisteitä kertyy seuraavista asioista:

- (0.375p) backlogit
  - Product backlog on DEEP (storyjä ei tarvitse estimoida)
  - Backlogiin ei jää sinne kuulumatonta roskaa, storyjen statukset on kirjattu oikein, jne...
  - Sprintin 4 backlogin vaatimukset kuten edellisissä sprinteissä
- (0.25p) sprintiin 4 valittujen storyjen hyväksymisehdot kirjattu Robot Framework -tiedostoihin
  - Hyväksymisehtoja ei kirjoteta erikseen backlogiin, vaan backlogista on linkki hyväksymistestin tiedostoon
- (0.125p) relevantit osat sovellusta testattu yksikkötestein
  - kattavuusraportti README-tiedostossa
  - huomioi [tämä](/flask/#testeistä) liittyen testaukseen
- (0.25p) kattavahko testaus storytasolla
  - testit toimivat vähintään lokaalisti suoritettaessa
- (0.25p) jatkuva integraatio
  - CI-palvelu suorittaa yksikkö- ja storytestit sekä Pylintin
  - main-branch ei ole hajonnut kuin korkeintaan noin 25% sprintin commiteista 
- (0.25p) suurin osa sprintin user storyistä toteutettu definition of donen mukaisella tasolla
  - storyt arvioidaan OKD-klusterilla toimivasta versiosta: **jos sovellus ei toimi OKD:ssä, kohdasta saa enintään puolet (0.125p)**
- (0.125p) [Retrospektiivi](/miniprojektin_arvosteluperusteet/#retrospektiivi) on pidetty sprintin 3 lopussa, siitä on tehty asialliset muistiinpanot ja niissä on vähintään kolme konkreettista parannuskohdetta
  - muistiinpanoista käy ilmi, miten sprintin 2 retrospektiivin parannuskohteet toteutuivat
- (0.25p) Sprintin 3 retrospektiivin parannuskohteet ovat sprintin 4 backlogissa taskeina, ja tiimi on toiminut niiden mukaisesti
- (0.25p) Koodin sisäinen laatu on kohtuullisella tasolla
  - koodi on jaoteltu järkevästi tiedostoihin ja hakemistoihin
  - koodissa käytetään järkevää nimentää 
  - koodissa ei ole liikaa ilmeistä copypastea
  - koodissa ei ole sinne kuulumatonta roskaa, esim. pois kommentoitua koodia
- (0.125p) Commitit ja commit-viestit on muodostettu järkevästi (suurimmassa osassa sprintin commiteista), katso ohjeita [täältä](/commit) 
- (0.25p) loppudemoon on valmistauduttu asiallisesti (valmistautuminen arvioidaan sen perusteella miten demo menee)
  - Kone osataan kytkeä videotykkiin nopeasti (5 sekunnissa) siten, että näyttö on konfiguroitu oikein
  - Sovittu etukäteen kuka tekee mitäkin
  - Mietitty mitä esitetään
    - Kannattaa esitellä tärkein toiminnallisuus, aikaa demossa on vähän joten ei kannata rönsyillä
  - Testidata on järkevää
    - tietokanta ei saa olla etukäteen tyhjä
    - tietokannassa oleva data ja demottaessa käytettävät syötteet järkeviä, eli _ei_ esimerkiksi _12345_, _asdf_, _nimi1_, _nimi2_
  - **Lue viimeinen bullet uudelleen** jostain syystä se jää 25% huomaamatta...
    - jos tuollainen syöte nähdään niin pisteitä tulee heti nolla

Sprintin maksimi on 2.5 pistettä.

### Lopputoimenpiteet

#### Loppudemo ja sprintin 4 päättyminen

Kuten tunnettua, loppudemot pidetään
- tiistaina 8.12. klo 14–16 B123
- keskiviikkona 9.12. klo 10–12 B123

Demossa on aikaa noin 5 minuuttia per ryhmä. Ajasta 4 minuuttia käytetään tuotteen esittelyyn. Aika on lyhyt, joten tuotteesta kannattaa esitellä ainoastaan muutama ydintoiminnallisuus. Loppudemon viimeisen minuutin aikana ryhmä kertoo lyhyesti kokemuksistaan: mikä onnistui hyvin ja mihin jäi parantamisen varaa.

Lue tarkasti neljännen sprintin arvosteluperusteista loppudemoon liittyvät arvostelukriteerit. Aika on lyhyt, joten kannattaa erityisesti huomioida seuraava arvostelukriteeri
- _kone osataan kytkeä videotykkiin nopeasti (5 sekunnissa) siten, että näyttö on konfiguroitu oikein_

Loppudemossa demotaan softaa siinä tilassa missä se demon hetkellä on. Sprinttiä voi vielä jatkaa perjantaihin 11.12. klo 16 asti jos työtunteja on vielä käytettävissä. Sprinttien arvostelu tapahtuu vasta tämän jälkeen.

Sprintin 4 päätteeksi ei erillistä asiakaspalaveria enää järjestetä.

#### Vertaispalaute

- [Henkilökohtainen pisteytys](/miniprojektin_arvosteluperusteet#henkilökohtainen-suoriutuminen) perustuu mm. vertaispalautteeseen
- Jokaisen ryhmäläisen tulee antaa **vertaispalaute viimeistään su 20.12. klo 23:59**
  - Vertaispalautteen antaminen on _pakollista_. Jos vertaispalaute puuttuu, ovat miniprojektin henkilökohtaiset pisteet -1.5p
- Vertaispalautteen antaminen tapahtuu [tehtävänpalautussovelluksen]({{site.stats_url}}) miniproject-tabissa
  - Ryhmäläiset eivät näe toistensa vertaispalautteita

#### Raportti

Vertaispalautteen lisäksi ryhmä laatii projektin kulusta pienen raportin (noin 2 sivua)

- Kerrataan jokaisen sprintin aikana kohdatut ongelmat (prosessiin-, projektityöskentelyyn- ja teknisiin asioihin liittyvät)
- Mikä sujui projektissa hyvin, mitä pitäisi parantaa seuraavaa kertaa varten
- Mitä asioita opitte, mitä asioita olisitte halunneet oppia, mikä tuntui turhalta
- Jos raportti puuttuu, vähennetään ryhmältä 2 pistettä
- Raportti palautetaan lisäämällä raporttiin linkki projektin GitHubin README:hen
- Raportista tulee ilmetä jokaisen projektiin osallistuneen nimi
- **Raportin deadline su 20.12. klo 23:59**


### Varmista, että commitisi näkyvät GitHubissa oikein

Koska GitHubiin tehtävien commitien määrä (ja laatu) vaikuttaa henkilökohtaisiin pisteisiin, varmista, että olet konfiguroinit email-osoitteesi Gitiin (ks. [viikon 1 laskareiden tehtävä 2](/tehtavat1#2-githubiin-versionhallinta)), ja että commitatessasi ryhmäsi repositorioon tunnuksesi näkyy oikein repositorion commit-listalla, ja että tunnuksesi tulee repositorion [contributors](https://github.com/ohjelmistotuotanto-hy/ohjelmistotuotanto-hy.github.io/graphs/contributors)-listalle.

On suositeltavaa, että jokainen tekee (omalta koneeltaan) heti alussa yhden testicommitin ja tarkastaa, että Git on konfiguroitu oikein.

### Pariohjelmointi ja commitit

Jos pariohjelmoit (se kannattaa!) saat commitit näkyviin molemmille
[tämän ohjeen](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/creating-a-commit-with-multiple-authors) mukaan.

### Commitit kadoksissa

Jos committisi yhteydessä näkyy (Gitin email-osoitteen konfiguroinnista huolimatta) harmaa symboli kuten seuraavista alempi

![](https://raw.githubusercontent.com/mluukkai/ohtu2017/master/images/commit1.png)

Klikkaa harmaan commitin nimeä katso mikä on email-osoite, joka commitiin liittyy mutta mitä GitHub ei tunnista osoitteeksesi.

![](https://raw.githubusercontent.com/mluukkai/ohtu2017/master/images/commit2.png)

Lisää osoite _settings_-valikosta:

![](https://raw.githubusercontent.com/mluukkai/ohtu2017/master/images/commit3.png)
