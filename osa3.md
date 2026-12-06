---
layout: page
title: Osa 3
title_long: 'Ohjelmistojen laadunhallinta'
inheader: yes
permalink: /osa3/
---

<a rel="license" href="https://creativecommons.org/licenses/by-nc-sa/4.0/">
  <img alt="Creative Commons -lisenssi" style="border-width:0" src="https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png"
  />
</a>

{% include miniproj_ilmo.md %}

Tässä osassa tutustumme ohjelmistojen laadunhallintaan ja erityisesti ketterien menetelmien suosimiin testauksen ja laadunhallinnan menetelmiin.

## Typoja materiaalissa

{% include typo_instructions.md path="/osa3.md" %}

{% include norppa.md %}

## Laadunhallinnan peruskysymykset: verifiointi ja validointi

Ohjelmiston laadunhallintaan liittyy oleellisena asiana _verifiointi_ ja _validointi_.

_Verifioinnissa_ pyritään varmistamaan, että ohjelmisto toteuttaa vaatimusmäärittelyn aikana sille asetetut vaatimukset. Yleensä tämä tapahtuu testaamalla, että ohjelma toteuttaa vaatimusmäärittelyyn kirjatut toiminnalliset ja ei-toiminnalliset vaatimukset. Verifiointi siis pyrkii vastaamaan kysymykseen _are we building the product right_.

Validointi taas pyrkii varmistamaan, että ohjelmisto täyttää käyttäjän odotukset ja tarpeet. Vaatimusmäärittelyn aikana kirjatut ohjelmiston vaatimukset eivät ole aina se mitä käyttäjä todella tarvitsee. Validointiin liittyvä oleellinen kysymys onkin _are we building the right product_, eli ollaanko ylipäätään tekemässä oikeaa järjestelmää kulloiseenkin käyttötarkoitukseen.

Verifioinnin ja validoinnin tavoitteena on varmistaa, että ohjelma on _riittävän hyvä_ siihen käyttötarkoitukseen, mihin ohjelma on tarkoitettu. Hyvyys on suhteellista ja riippuu ohjelman käyttötarkoituksesta. Ohjelman ei tarvitse yleensä olla täysin virheetön ollakseen kuitenkin riittävän hyvä loppukäyttäjän tarpeisiin.

Verifioinnin ja validoinnin suorittamista käytetään yleisesti nimitystä _laadunhallinta_ (engl. quality assurance, QA). Jos laadunhallinta on erillisen tiimin vastuulla, käytetään tästä usein nimitystä QA-tiimi.

## Laadunhallinnan tekniikat

Perinteisesti laadunhallinnassa on käytetty kahta erihenkistä tekniikkaa, katselmointeja/tarkastuksia sekä testausta.

_Katselmoinnissa_ (engl. review) käydään läpi ohjelmiston tuotantoprosessin aikana syntyneitä dokumentteja sekä ohjelmakoodia, ja etsitään näistä erilaisia ongelmia.

Tarkastukset (engl. inspection) taas ovat katselmoinnin muodollisempi versio.
Tarkastus suoritetaan järjestämällä formaali kokous, jolla on tarkkaan määritelty agenda ja kokouksen osallistujilla ennalta määritellyt roolit. Tarkastukset kuuluvat vesiputousmallin maailmaan, eikä niitä nykyään juuri suosita lukuun ottamatta turvallisuuskriittisten järjestelmien kehitystä.

Katselmointi on _staattinen tekniikka_, suorituskelpoista ohjelmakoodia ei välttämättä tarvita. Jos kohteena on ohjelmakoodi, ohjelmaa ei yleensä suoriteta katselmoinnin yhteydessä.
 
Testaus taas on _dynaaminen tekniikka_, joka edellyttää aina ohjelmakoodin suorittamista. Testauksessa tarkkaillaan, miten ohjelma reagoi annettuihin testisyötteisiin.

## Vaatimusten validointi

Validointi siis vastaa kysymykseen, _ollaanko tekemässä asiakkaan tarpeiden kannalta oikeanlaista järjestelmää_.

Ohjelmistolle määritellyt vaatimukset onkin validoitava, eli on varmistettava, että määrittelydokumentti kuvaa sellaisen ohjelmiston, joka vastaa asiakkaan tarpeita.

Vesiputousmallissa määrittelydokumenttiin kirjattujen vaatimusten validointi suoritetaan nimenomaan katselmoimalla. Vaatimusmäärittely päättyy siihen, että asiakas katselmoi määrittelydokumentin ja varmistaa, että kirjatut vaatimukset vastaavat asiakkaan mielikuvaa tilattavasta järjestelmästä. Vesiputousmallia sovellettaessa määrittelydokumentti jäädytetään katselmoinnin jälkeen ja sen muuttaminen vaatii yleensä monimutkaista prosessia, ja saattaa edellyttää uutta sopimusta asiakkaan ja sovelluksen toimittajan kesken.

Ketterässä ohjelmistotuotannossa vaatimusten validointi tapahtuu iteraation päättävien demonstraatioiden (Scrumissa sprint reviewin) yhteydessä.

Asiakkaalle näytetään toimivaa versiota ohjelmistosta ja asiakas voi itse verrata vastaako lopputulos sitä mitä asiakas lopulta haluaa. Asiakkaan tarvitsema toiminnallisuushan voi poiketa ennen iteraatiota määritellystä toiminnallisuudesta ja/tai ohjelmistokehittäjät saattavat tulkita väärin user storyjen kuvaamia vaatimuksia.

Jos asiakas havaitsee, että sovellus ei ole etenemässä haluttuun suuntaan, eli kirjatut vaatimukset eivät vastanneet todellista tarvetta, tarve on muuttunut tai vaatimuksia on tulkittu väärin, on seuraavassa iteraatiossa mahdollista ottaa korjausliike.

On ilmeistä, että ketterän mallin käyttämä vaatimusten validointitapa toimii paremmin tuotekehitystä muistuttavissa tilanteissa, joissa ollaan tekemässä tuotetta, joka on vaikea määritellä tarkkaan etukäteen.

## Koodin katselmointi

Koodin katselmointi eli koodin lukeminen jonkun muun kuin ohjelmoijan toimesta on havaittu erittäin tehokkaaksi keinoksi koodin laadun parantamisessa. Katselmoinnin avulla voidaan havaita koodista ongelmia, joita on vaikea havaita testaamalla, esim. noudattaako koodi sovittua tyyliä ja onko se ylläpidettävää.

Koodin katselmoinnissa on perinteisesti käyty koodia läpi varmistaen, ettei siitä löydy erilaisissa checklisteissä lueteltuja riskialttiita piirteitä. Esimerkiksi eräs c-kielisten ohjelmien katselmoinnin checklist löytyy [täältä](https://www.oualline.com/talks/ins/inspection/c_check.html). Joissakin kielissä, esim. Javassa, kääntäjän tekemät tarkastukset tekevät osan linkin takana olevan listan tarkistuksista turhaksi.

Nykyään on useita paljon katselmointia automatisoivia _staattista analyysiä_ tekeviä työkaluja, esimerkiksi JavaScript-ekosysteemissä [ESlint](https://eslint.org/) ja Pythonin [Pylint](https://pypi.org/project/pylint/), johon tutustuttiin jo viikon 2 laskareissa. Pythonissa yhä suositumpi vaihtoehto on nopea [Ruff](https://docs.astral.sh/ruff/), joka yhdistää lintterin ja koodin muotoilijan.

### Staattinen analyysi pilvessä

Pilvipalvelut ovat helpottaneet sovelluskehittäjien työtä monissa asioissa, esim. GitHubin ansiosta omaa versionhallintapalvelinta ei ole tarvinnut ylläpitää vuosiin.

Staattista analyysiä tehdään myös pilvipalveluina. GitHubiin on sisäänrakennettu esimerkiksi tietoturva-aukkoja etsivä [CodeQL](https://codeql.github.com/) sekä [Dependabot](https://docs.github.com/en/code-security/dependabot), joka varoittaa haavoittuvista riippuvuuksista ja ehdottaa niiden päivityksiä. Kattavamman analyysin tarjoaa esimerkiksi [Qlty](https://qlty.sh/), joka analysoi koodista mm. seuraavia asioita:

- koodissa oleva turha monimutkaisuus
- koodissa olevat tietoturvariskit
- copy paste -koodi
- testaamaton koodi

Minkä tahansa GitHubissa olevan projektin saa konfiguroitua Qltyn tarkastettavaksi nappia painamalla. Qlty suorittaa tarkastukset koodille aina kun uutta koodia pushataan GitHubiin.

Helsingin yliopistossa oppimisanalytiikkaan käytettävän [Oodikone](https://github.com/UniversityOfHelsinkiCS/oodikone)-sovelluksen yleisraportti näyttää seuraavalta:

![]({{ "/images/qlty1.png" | relative_url }})

Sovelluksen ylläpidettävyyden arvosana on B, eli toisiksi korkein, tietoturvaan liittyviä ongelmia ei ole havaittu. Qlty arvioi sovelluksessa olevan teknisen velan takaisinmaksuajaksi vajaat 1000 tuntia. Oikealla oleva diagrammi näyttää sovelluksen koodin ylläpidettävyyden hotspotit, eli sovelluksen osat, jotka kaipaisivat eniten koodin huoltotoimia.

Qlty tarjoaa paljon erilaisia näkymiä. Koodin ylläpidettävyyttä voidaan tarkastella monella tasolla. Seuraava paljastaa, että hakemistoissa _faculty_ ja _studyProgramme_ oleva koodi kaipaa kenties parantelua:

![]({{ "/images/qlt4.png" | relative_url }})

Vastaavia palveluita on olemassa useita, mm. [SonarQube](https://www.sonarsource.com/) ja [Codacy](https://www.codacy.com/). Staattisen analyysin työkalut mainostavat yhä enenevässä määrin olevansa AI:lla tehostettuja. Esim. Qlty tarjoaa mahdollisuuden AI:n generoimiin korjausehdotuksiin.

Valtaosa nykyisten sovellusten koodista on peräisin kolmannen osapuolen kirjastoista, joten sovelluksen turvallisuus riippuu myös niistä. Tätä kutsutaan _toimitusketjun turvallisuudeksi_ (engl. software supply chain security). Riippuvuuksien haavoittuvuuksia valvovan Dependabotin lisäksi GitHub tarjoaa [salaisuuksien skannauksen](https://docs.github.com/en/code-security/secret-scanning), joka varoittaa, jos repositorioon päätyy vahingossa esimerkiksi API-avain tai salasana.

### Koodin katselmointi: GitHub ja pull requestit

Suuri osa ohjelmistokehitysprojekteista tallettaa sovelluksen lähdekoodin GitHubiin. GitHubin _pull requestit_ tarjoavatkin hyvän ja paljon käytetyn työkalun koodikatselmointien tekoon.

Pull requesteja käytettäessä työn kulku on seuraava:

- Sovelluskehittäjä tekee muutokset omaan versionhallinnan haaraansa (branch) ja avaa siitä pull requestin. Open source -projekteissa ulkopuolinen kehittäjä tekee muutokset yleensä forkkaamaansa kopioon repositoriosta.
- Hallinnoija, esimerkiksi tiimin senior developer, open source -projektin vastaava tai joku muu sovelluskehittäjä tekee katselmoinnin pull requestille.
- Jos koodi ei ole vielä siinä kunnossa, että tehdyt muutokset voidaan liittää repositorioon, hallinnoija kirjoittaa pull requestin tekijälle joukon parannusehdotuksia.
- Muutosten ollessa hyväksyttävästi tehtyjä, pull request mergetään eli yhdistetään päärepositorioon.

![]({{ "/images/3-35.png" | relative_url }})

Seuraavassa esimerkki [miniprojektin boilerplate-repositorioon](https://github.com/ohjelmistotuotanto-hy/miniprojekti-boilerplate/pull/46) tehdystä pull requestista. Pull request toteuttaa todon poistamisen. Kuvauksessa mainitaan story, johon muutos liittyy, ja rivit _Closes #28_ ja _Closes #29_ kertovat GitHubille, että pull requestin mergeäminen sulkee samalla storyn kaksi taskia. Oikeassa reunassa näkyy pull requestille pyydetty katselmoija.

![]({{ "/images/3-1.png" | relative_url }})

Katselmoija ei vielä hyväksy muutoksia, vaan pyytää korjauksia (_request changes_). Poisto on toteutettu linkkinä eli GET-pyyntönä, mikä on riskialtista, ja katselmoija ehdottaa tilalle POST-pyyntöä. Ehdotukset on tehty GitHubin _suggested change_ -toiminnolla, jolloin pull requestin tekijä voi hyväksyä muutoksen yhdellä napin painalluksella. Katselmoija huomauttaa myös, että definition of donen edellyttämät Robot-testit puuttuvat.

![]({{ "/images/3-2.png" | relative_url }}){:height="700px" }

Nykyään moni ohjelmistokehitystiimi käyttää säännöllisesti pull requesteja ja on jopa kirjannut definition of doneen, että yksi valmiin kriteereistä on, että joku muu kuin toteuttaja on katselmoinut koodin. Katselmoija voi olla joko toinen sovelluskehittäjä, tai aloittelevien koodareiden tapauksessa joku hieman seniorimpi tiimin jäsen.

Katselmoinnin hyödyt eivät rajoitu virheiden löytämiseen. Microsoftilla tehdyssä [tutkimuksessa](https://doi.org/10.1109/ICSE.2013.6606617) havaittiin, että vaikka kehittäjät pitivät virheiden löytämistä katselmoinnin päätavoitteena, valtaosa kommenteista koski ylläpidettävyyttä ja koodin ymmärrettävyyttä. Tärkeiksi hyödyiksi nousivat myös tiedon levittäminen tiimissä ja vaihtoehtoisten ratkaisujen löytäminen. Samansuuntaisia tuloksia saatiin [Googlella](https://doi.org/10.1145/3183519.3183525), jossa katselmointi on pakollista kaikelle koodille: katselmointi nähtiin ennen kaikkea keinona pitää koodi ymmärrettävänä ja levittää osaamista. Googlella katselmoitavat muutokset ovat tyypillisesti pieniä, ja niiden katselmointi valmistuu yleensä muutamassa tunnissa. Katselmoinnin sujuvuuden kannalta tärkein yksittäinen asia onkin pitää pull requestit [pieninä](https://google.github.io/eng-practices/review/developer/small-cls.html): pienen muutoksen voi katselmoida huolellisesti, kun taas tuhannen rivin muutokselle annetaan helposti pelkkä "LGTM".

Katselmointi on myös vuorovaikutustilanne: virheiden osoittaminen ja eriävä mielipide ovat ihmissuhteisiin liittyviä riskejä niin katselmoijalle kuin koodin kirjoittajalle. Siksi kommentit kannattaa kohdistaa koodiin eikä sen kirjoittajaan, kuten esim. [Googlen katselmointiohjeissa](https://google.github.io/eng-practices/review/reviewer/comments.html) neuvotaan. Katselmoinnin voi tehdä myös yhdessä, jolloin siitä tulee yhteistyötä ja molemmat saavat mahdollisuuden perustella ratkaisujaan ja kasvattaa ymmärrystään.

### AI:n hyödyntäminen koodin katselmoinnissa

GitHubissa on mahdollista pyytää Copilotia tekemään koodikatselmointi pull requesteille. Esimerkissä ohtuvarastoon on vibe-koodattu interaktiivinen käyttöliittymä, ja lisäyksestä on tehty [pull request](https://github.com/mluukkai/ohtuvarasto25/pull/1), jonka katselmointia on pyydetty Copilotilta. Katselmoinnin yleiskatsaus näyttää seuraavalta

![]({{ "/images/vibe4.png" | relative_url }}){:height="500px" }

Copilot antaa myös detaljoidumpia kommentteja sekä parannusehdotuksia

![]({{ "/images/vibe3.png" | relative_url }}){:height="500px" }

Kommentti sekä korjausehdotus näyttävät tällä kertaa asiallisilta. Korjausehdotuksen voi halutessaan commitoida, jolloin commit lisätään pull requestiin.

AI-katselmoinnin vahvuuksia ja rajoituksia käsitellään tarkemmin [tekoälymateriaalissa](/genai/#ai-koodin-katselmoinnissa).

### Extreme programmingin katselmoinnin menetelmiä

Toisin kuin Scrum, [eXtreme Programming](http://www.extremeprogramming.org/) eli XP, joka oli erityisen suosittu 2000-luvun alkuvuosina, määrittelee useita ohjelmiston kehittäjän työskentelyyn kantaa ottavia käytänteitä.

Suurin osa XP:n käytänteistä on jo vuosikymmeniä hyvin tunnettuja _parhaita käytänteitä_ (engl. best practices), mutta usein vietynä äärimmäiseen (extreme) muotoon. Osa XP:n käytänteistä tähtää ohjelmiston laadun maksimoimiseen ja muutama palvelee samaa funktiota kuin koodikatselmointi.

_Pariohjelmoinnissa_ (engl. pair programming) kaksi ohjelmoijaa työskentelee yhdessä käyttäen ainoastaan yhtä konetta. Koodia kirjoittava osapuoli toimii _ohjaajana_ (engl. driver) ja toinen _navigoijana_ (engl. navigator), roolia vaihdetaan sopivin väliajoin. Navigoija tekee koodiin _jatkuvaa katselmointia_.

Pariohjelmointi parantaa ohjelmoijien kuria ja keskittymistä työhön sekä on erinomainen oppimisen väline: parit oppivat toisiltaan, erityisesti noviisit kokeneemmilta. Jos pariohjelmointia sovelletaan systemaattisesti, ei koodiin jää osa-alueita, jotka ainoastaan yksi ohjelmoija tuntee.

Pariohjelmointia on tutkittu suhteellisen paljon. [Tutkimusten](https://doi.org/10.1016/j.infsof.2009.02.001) mukaan se parantaa laatua jossain määrin ja voi lyhentää tehtävän kestoa, mutta kokonaistyömäärä kasvaa. Vaikutukset riippuvat paljon tehtävästä ja tekijöistä: pariohjelmoinnista on eniten hyötyä monimutkaisissa tehtävissä ja silloin, kun tavoitteena on myös oppiminen tai osaamisen levittäminen tiimissä. Tutkimukset korostavat koodin tasolla näkyvien hyötyjen lisäksi myönteistä vaikutusta tiimidynamiikkaan ja työtyytyväisyyteen. Pariohjelmointi kytkeytyy myös tiimin [psykologiseen turvallisuuteen](/osa1#psykologinen-turvallisuus): oman keskeneräisen ajattelun näyttäminen toiselle on helpompaa turvallisessa ilmapiirissä, ja toisaalta onnistunut yhteistyö vahvistaa luottamusta. Jatkuva pariohjelmointi koetaan myös kuormittavaksi, joten monissa tiimeissä sitä käytetään valikoidusti.

Vaikka pariohjelmointi tai jopa useamman ihmisen versio siitä, [mob-programming](https://en.wikipedia.org/wiki/Mob_programming) on melko suosittua, ei kovin monissa paikoissa kuitenkaan harrasteta systemaattisesti määritelmän mukaista pariohjelmointia ainakaan joka päivä. Hyvin yleistä on, että kehittäjät työskentelevät suurimman osan aikaa yksin, mutta tekevät tarpeen mukaan spontaaneja pari- tai mob-ohjelmointisessioita, erityisesti kohdatessaan teknisiä haasteita.

Koodin laatuun katselmoinnin kaltaisesti vaikuttavat myös XP:n periaatteet: yhteisomistajuus ja ohjelmointistandardit.

Koodin _yhteisomistajuus_ (engl. collective code ownership) tarkoittaa periaatetta, jossa kukaan yksittäinen ohjelmoija ei hallitse yksin mitään kohtaa koodista, eli kaikilla on lupa tehdä muutoksia ja laajennuksia mihin tahansa kohtaan koodia. Pariohjelmointi tukee yhteisomistajuutta.

Yhteisomistajuudessa on omat riskinsä: joku koodia kunnolla tuntematon voi saada huolimattomilla muutoksilla pahaa jälkeä aikaan. XP pyrkii eliminoimaan tästä aiheutuvia riskejä testaukseen liittyvillä käytänteillä, käytännössä automatisoiduilla regressiotesteillä.

_Ohjelmointistandardi_ (engl. coding standards) tarkoittaa, että tiimi määrittelee koodityylin, johon kaikki ohjelmoijat sitoutuvat. Tyylillä tarkoitetaan nimeämiskäytäntöä, koodin muotoilua ja tiettyjä ohjelman rakenteeseen liittyviä seikkoja. Ohjelmointistandardin noudattamista voidaan kontrolloida osittain automaattisesti staattisen analyysin työkaluilla, esimerkiksi Pythonin Pylint, sekä JavaScript-maailman [Eslint](https://eslint.org/) ja [Prettier](https://prettier.io/) ovat työkaluja, joiden avulla voidaan seurata, että koodi seuraa määriteltyä ohjelmointistandardia. Pythonissa yleisesti noudatettu ohjelmointistandardi on [PEP 8](https://peps.python.org/pep-0008/).

## Testaus

Ohjelmistojen osoittaminen täysin virheettömiksi on käytännössä mahdotonta, sillä ohjelmiston mahdollisten käyttöskenaarioiden ja syötteiden kombinaatio on yksinkertaisesti liian suuri. Testauksen tarkoituksena onkin vakuuttaa asiakkaat ja järjestelmän kehitystiimi siitä, että ohjelmisto on riittävän hyvä käytettäväksi.

Testauksella on kaksi hieman toisistaan poikkeavaa tavoitetta. Ensinnäkin tulee _osoittaa, että ohjelmisto täyttää sille asetetut vaatimukset_. Käytännössä tämä tarkoittaa vaatimusmäärittelyssä kirjattujen asioiden toteutumisen demonstroimista toteutetusta ohjelmistosta. Toinen tavoite on _löytää ohjelmistosta virheitä_ eli testatessa yritetään rikkoa ohjelma tai saattaa se jollain tavalla epäyhtenäiseen tilaan. Näin havaitut viat pyritään korjaamaan ennen kuin todelliset käyttäjät törmäävät samoihin ongelmiin.

Molemmat tavoitteet tähtäävät ensisijaisesti ohjelman _ulkoisen laadun_ (engl. external quality) eli käyttäjän kokeman laadun varmistamiseen. [Ulkoisella laadulla](https://wiki.c2.com/?InternalAndExternalQuality) tarkoitetaan sitä, onko ohjelmisto sopiva käyttötarkoitukseensa, eli pystyykö käyttäjä tekemään ohjelmistolla haluamansa asiat.

### Testauksen tasot

Testaus jakaantuu eri _tasoihin_ sen mukaan, mikä testauksen ensisijaisena kohteena on. Ohjelmiston elinkaarta vesiputousmaisesti kuvaava _testauksen V-malli_ havainnollistaa testauksen eri tasoja.

![]({{ "/images/v-malli.png" | relative_url }}){:height="300px" }

Alimmalla tasolla on _yksikkötestaus_ (engl. unit testing), jossa tarkastellaan yksittäisten luokkien, metodien ja moduulien toimintaa, yleensä erillään muusta kokonaisuudesta. Yksikkötestauksen hoitavat sovelluskehittäjät.

_Integraatiotestaus_ (engl. integration testing) taas sisältää yksittäisistä komponenteista koostettujen kokonaisuuksien toiminnallisuuden testaamisen. Myös integraatiotestauksesta huolehtivat sovelluskehittäjät.

_Järjestelmätestauksessa_ (engl. system testing) varmistetaan, että ohjelmisto kokonaisuudessaan toimii vaatimuksiin kirjatulla tavalla. Ohjelmistoa testataan saman rajapinnan käyttäen, kuin loppukäyttäjät sitä käyttävät. Perinteisesti järjestelmätestauksesta ovat vastanneet kehittäjäorganisaation erilliset testaajat tai laadunhallintatiimi. Ketterän ohjelmistokehityksen ihanteena taas on, että testaus kuuluu koko tiimille: tiimi on [cross-functional](/osa1/#kehittäjät), ja järjestelmätason testit pyritään automatisoimaan ja tekemään osana kunkin ominaisuuden toteutusta. Käytännössä tilanne on usein jotain näiden väliltä. Monissa organisaatioissa on edelleen erillisiä testaajia tai QA-tiimejä, jotka tekevät esimerkiksi [tutkivaa testausta](/osa3/#tutkiva-testaaminen), testiautomaation kehitystä tai viranomaisvaatimusten edellyttämää testausta, joko tiimin jäseninä tai sen ulkopuolella.

Ohjelmiston tilaaja- tai käyttäjäorganisaation tekemää testausta kutsutaan _käyttäjän hyväksymistestaukseksi_ (engl. user acceptance testing), ja sen on tarkoitus varmistaa, että kehitetty ohjelmisto on varmasti odotusten mukainen ja toimii oikeassa käytössä. Käyttäjän hyväksymistestaus tapahtuu monesti normaalissa tuotantokäytössä ohjelmiston tilanneen organisaation tai loppukäyttäjien toimesta, esim. betatestaamalla sovellusta pienen käyttäjäjoukon avulla. Käyttäjän hyväksymistestaus ei siis keskity siihen, toimiiko ohjelmisto juuri niin kuin vaatimusmääritelmässä sanotaan, vaatimusmääritelmähän ei välttämättä kuvaa täsmälleen käyttäjän todellista tarvetta.

## Järjestelmätestaus

Järjestelmätestauksen tarkoitus on siis varmistaa, että ohjelmisto toimii vaatimusmäärittelyssä kirjatulla tavalla. Sovellusta testataan useimmiten saman rajapinnan kautta, jonka kautta sitä käytetään, eli testaus voi tapahtua esimerkiksi graafisen käyttöliittymän kautta.

Järjestelmätestaus tapahtuu ilman tietoa järjestelmän sisäisestä rakenteesta, tällaista testauksen tapaa nimitetään _black box_ -testaukseksi.

Järjestelmätesteille on tyypillistä, että ne tarkastelevat sovelluksen toiminnallisuutta sen kaikilla tasoilla käyttöliittymästä sovelluslogiikkaan ja tietokantaan. Tämän takia järjestelmätestejä kutsutaan usein _end to end -testeiksi_.

Yleensä järjestelmätestaus perustuu sovelluksen potentiaalisiin käyttöskenaarioihin. Jos vaatimukset on ilmaistu user storyina, on storyjen hyväksymiskriteereistä melko helppo muotoilla testejä, joiden avulla voidaan varmistaa, että ohjelmistolla on storyjen kuvaamat vaatimukset sekä tyypilliset virheskenaariot.

Sovelluksen toiminnallisuutta kartoittavan järjestelmätestauksen (jota joskus kutsutaan [funktionaaliseksi testaamiseksi](https://en.wikipedia.org/wiki/Functional_testing)) lisäksi on olemassa paljon [muitakin](https://en.wikipedia.org/wiki/System_testing) järjestelmätestauksen muotoja, mm.

- käytettävyystestaus
- suorituskykytestaus
- tietoturvan testaus
- saavutettavuustestaus

Järjestelmätestaus tapahtuu pääosin kehittäjäorganisaation toimesta. Joissain tapauksissa esim. tietoturvan tai saavutettavuuden testaaminen saatetaan antaa niihin erikoistuneiden tahojen vastuulle.

## Testitapausten valinta

Täysin kattava testaaminen on mahdotonta ja testaus on joka tapauksessa työlästä. Onkin tärkeää löytää kohtuullisen kokoinen testitapausten joukko, jonka avulla on kuitenkin mahdollista löytää mahdollisimman suuri määrä virheitä.


Yksittäinen _testitapaus_ (engl. test case) testaa järjestelmän toiminnallisuutta yhdellä syötearvolla tai arvojen yhdistelmällä, mikäli toiminnallisuus vaatii useita syötteitä. Useat syötteet ovat järjestelmän toiminnan kannalta samanlaisia. Esimerkiksi, jos henkilötietoja käsittelevä järjestelmä tallettaa henkilön iän, on todennäköistä, että järjestelmän toiminta ei poikkea ollenkaan sen suhteen, onko ikä 20 tai 30, mutta jos ikä taas on 17, saattaa järjestelmän toiminnallisuus olla erilainen kuin iän ollessa vähintään 18.

Testeissä kannattaakin pyrkiä jakamaan syötteet _ekvivalenssiluokkiin_, eli ryhmiin joihin kuuluvien syötteiden suhteen ohjelma toimii oleellisesti samalla tavalla. Testitapauksia kannattaa tehdä useimmiten ainoastaan yksi tai kaksi kutakin ekvivalenssiluokkaa tai syötteiden ekvivalenssiluokkien kombinaatiota kohti. Ekvivalenssiluokkien edustajiksi kannattaa erityisesti valita näiden _raja-arvoja_, koodissa olevat bugit nimittäin liittyvät erittäin usein toisto- ja ehtolauseiden ehtojen äärimmäisiin arvoihin.

Esimerkiksi henkilötietoja käsittelevässä järjestelmässä iän suhteen ekvivalenssiluokkia olisivat ehkä _alaikäinen_ 0-17 vuotta, _työikäinen_ 18-65 vuotta ja _eläkeläinen_ 66- vuotta. Ekvivalenssiluokkien raja-arvojen järkevä määrittely edellyttää tietoa järjestelmän toiminnallisuudesta. Todennäköisesti työikäisten ja eläkeläisten suhteen ei olisi mahdollista tehdä selkeää jakoa iän perusteella. Jos oletetaan, että edelliset ekvivalenssiluokat olisivat järkeviä, sopivat iän _raja-arvot_ testitapauksia varten olisivat 17, 18, 65 ja 66 vuotta, eli näitä kaikkia kohti voitaisiin tehdä oma testitapauksensa. Myös virheelliset syötteet, kuten negatiiviset luvut, muodostavat oman ekvivalenssiluokkansa, jonka raja-arvot ovat -1 ja 0.

![Iän ekvivalenssiluokat, kustakin luokasta valittu edustaja sekä luokkien väliset raja-arvot]({{ "/images/3-36.png" | relative_url }})

Tarkastellaan toisena esimerkkinä teksti-tv:n selainversiota.

![]({{ "/images/tekstitv26.png" | relative_url }}){:height="450px" }

Mitä testitapauksia kannattaisi valita tekstitv:n sivun valintaikkunan toimivuuden testaamisessa?

Tekstitv:n sivu vastaa lukua väliltä 100-899. Osaa välin luvuista vastaavaa sivua ei kuitenkaan ole olemassa.

Syötteen ekvivalenssiluokkia olisivat ainakin seuraavat:

- olemassa olevaa sivua vastaavat luvut
- validit luvut, jotka eivät vastaa mitään sivua
- liian pienet ja liian suuret luvut
- syötteet, jotka sisältävät kiellettyjä merkkejä (esimerkiksi aakkosia)
- tyhjä syöte

Jos testeistä halutaan kattavat, olisi jokaisesta ekvivalenssiluokasta hyvä valita ainakin yksi testattava syötearvo.

Olemassa olevaa sivua vastaavan ekvivalenssiluokan rajatapaukset, eli luvut 100 ja 899 kannattaisi ehkä valita testisyötteiksi, samoin luvut 99 ja 900, jotka ovat oman ekvivalenssiluokkansa rajatapauksia.

Alla oleva kuva havainnollistaa syötteen ekvivalenssiluokkia ja niistä valittavia testisyötteitä:

![Tekstitv:n sivunumeron ekvivalenssiluokat ja raja-arvot]({{ "/images/3-27.svg" | relative_url }})

## Yksikkötestaus

Yksikkötestauksen kohteena ovat yksittäiset metodit ja luokat. Yksikkötestauksen hoitavat ohjelmoijat. Usein oletetaan, että uuteen koodiin tehdään yksikkötestit jo samalla kuin koodi kirjoitetaan. Ohjelmoijien vastuulla olevasta testauksesta, eli yksikkö- ja integraatiotestauksesta käytetään usein nimitystä [developer testing](https://developertesting.rocks/).

Yksikkötestejä laadittaessa saatetaan ottaa huomioon testattavan koodin rakenne, esimerkiksi minkälaisia ehtolauseita koodissa on käytetty. Jos testeissä huomioidaan testattavan järjestelmän sisäinen rakenne, puhutaan usein _lasilaatikkotestauksesta_ (engl. white box testing).

Yksikkötestauksella ei testata suoranaisesti sitä, täyttääkö ohjelmisto käyttäjän sille asettamat vaatimukset, pikemminkin tavoitteena on ohjelman _sisäisen laadun_ (engl. internal quality) kontrollointi. [Sisäinen laatu](https://wiki.c2.com/?InternalAndExternalQuality) viittaa koodin sisäisen rakenteen hyvyyteen: onko koodia helppo jatkokehittää, onko virheiden jäljittäminen ja korjaaminen helppoa, ja pystytäänkö koodin toiminnallisuuden oikeellisuus varmistamaan muutoksia tehtäessä.

Sisäinen laatu kiinnostaa ensisijaisesti ohjelmistokehittäjiä: jos koodi on sisäiseltä laadultaan heikkoa, on sen parissa työskenteleminen ikävää ja hidasta. Jos koodin sisäinen laatu alkaa rapistua, sovelluksen kehitystahti hidastuu, ja ohjelmistoon alkaa todennäköisesti kertyä enenevässä määrin bugeja jotka näkyvät myös loppukäyttäjälle.

Pelkkä sisäisen laadun kontrollimekanismi yksikkötestaus ei siis ole. Kattavilla yksikkötesteillä saadaan parannettua myös ohjelman ulkoista, eli asiakkaan kokemaa laatua. Yksikkötestit voivat eliminoida joitain asiakkaalle näkyviä virheitä, joita järjestelmätestauksen testitapaukset eivät löydä.

Mitä nopeammin virhe havaitaan sen aiheuttaneen muutoksen jälkeen, sitä helpompi se yleensä on paikallistaa ja korjata, sillä muutos on vielä tuoreessa muistissa ja epäiltyjä kohtia on vähän. Yksikkötestit antavat tämän palautteen nopeimmin, jo ohjelmoinnin aikana. Perinteinen käsitys siitä, että myöhään havaitun virheen korjaaminen on aina moninkertaisesti kalliimpaa, on tosin [kyseenalaistettu](/osa2#vaatimusmäärittely-vesiputousmallin-valtakaudella).

Koska yksikkötestejä joudutaan suorittamaan moneen kertaan, tulee niiden suorittaminen ja testien tulosten raportointi automatisoida, ja nykyinen hyvä työkalutuki tekeekin automatisoinnin helpoksi. Java-maailmasta tuttu JUnit on edelleen yksi suosituimpia testikirjastoja, muita suosittuja ovat mm. RSpec (Ruby) sekä Jest ja Vitest (JavaScript). Pythonin suosituin testikirjasto on [pytest](https://docs.pytest.org/), jota käytämme testien suorittamiseen. Testit kirjoitetaan kurssilla Pythonin standardikirjaston unittest-moduulin avulla, ja pytest osaa suorittaa myös ne.

Kurssilla [Ohjelmistotekniikka](https://ohjelmistotekniikka-hy.github.io/) tehdyt testit ovat useimmiten juurikin yksikkötestejä.

### Mitä ja miten paljon tulee testata?

Mitä kaikkea ohjelmistosta tulisi testata yksikkötesteillä? Vastaus ei ole helppo. [JUnitin FAQ](https://junit.org/junit4/faq.html#best_2) vastaa kysymykseen seuraavasti:

> "Do I have to write a test for everything?"
> "No, just test everything that could reasonably break"

Kaikkea ei käytännössä voi eikä kannata testata, joten testit kannattaa kohdistaa erityisesti

- monimutkaiseen ja virheherkkään logiikkaan, esimerkiksi laskentaan ja ehtoihin
- tavallisen käytön lisäksi virheellisiin syötteisiin ja reunatapauksiin
- kohtiin, joista on aiemmin löytynyt bugeja

Jos pyritään kattavaan yksikkötestaukseen, tulisi ainakin testata kaikkien metodien (ja loogisten metodikombinaatioiden) toiminta parametrien hyväksyttävillä arvoilla ja virheellisillä parametrien arvoilla.

Parametrien mahdolliset arvot kannattaa jakaa ekvivalenssiluokkiin ja jokaisesta luokasta kannattaa valita ainakin yksi arvo testisyötteeksi. Erityisesti ekvivalenssiluokkien raja-arvot kannattaa valita mukaan testattaviin arvoihin.

Koska yksikkötestejä tehtäessä ohjelmakoodi on nähtävillä, on testien parametrien ekvivalenssiluokat ja raja-arvot useimmiten pääteltävissä koodista.

Tarkastellaan esimerkkinä ensimmäisen viikon laskareista tutun _Ohtuvaraston_ metodia *ota_varastosta*. Mitä testitapauksia tulisi generoida, jotta testit olisivat kattavat?

```python
class Varasto:
    def __init__(self, tilavuus, alku_saldo = 0):
        self.tilavuus = max(tilavuus, 10)
        self.saldo = min(tilavuus, max(alku_saldo, 0))

    def ota_varastosta(self, maara):
        if maara < 0:
            return 0.0

        if maara > self.saldo:
            kaikki_mita_voidaan = self.saldo
            self.saldo = 0.0

            return kaikki_mita_voidaan

        self.saldo = self.saldo - maara

        return maara
```

Metodia *ota_varastosta* testatessa testitapauksessa on huomioitava parametrin _maara_ lisäksi varaston tilanne. Varaston tilanteella on kolme "ekvivalenssiluokkaa":

- _tyhjä_ (esim. saldo 0, tilavuus 10)
- _ei tyhjä eikä täysi_ (esim. saldo 5, tilavuus 10)
- _täysi_ (saldo 10, tilavuus 10).

Näitä kutakin kohti on metodin parametrilla _maara_ omat ekvivalenssiluokkansa. Jos varasto on "puolitäysi", eli saldo on 5, muuttujan _maara_ arvoiksi voitaisiin valita _-1, 0, 5, 6_. Jos varasto on täysi, muuttujan _maara_ arvoiksi sopisivat _-1, 0, 10, 11_. Jos varasto on tyhjä, muuttujan _maara_ arvoiksi voidaan valita _-1, 0, 1_.

Nollan ja negatiivisen määrän ottamista tuskin kannattaa erikseen testata kaikkien varastotilanteiden suhteen. Tämä voi olla riski, jos varaston sisäinen toteutus muutettaisiin täysin.

Huomaamme siis, että jo naurettavan pienen luokan yhden metodin kattava testaaminen vaatii suuren määrän testitapauksia. Useimmissa tapauksissa ei kuitenkaan ole realistista olettaa, että testejä tehdään vastaavalla kattavuudella, aika/hyötysuhde on yksinkertaisesti liian huono. Useimmat ohjelmistossa olevat ikävät bugit jäävät joka tapauksessa yksikkötestauksen ulottumattomiin.

### Ominaisuuspohjainen testaus

Testitapausten käsin valitsemiselle on myös vaihtoehto: _ominaisuuspohjainen testaus_ (engl. property-based testing). Siinä testaaja ei valitse yksittäisiä syötteitä, vaan kuvaa ominaisuuden, jonka pitää päteä kaikilla syötteillä. Testikirjasto generoi satoja syötteitä ja etsii niistä ominaisuuden rikkovia.

Esimerkiksi metodille _ota_varastosta_ pätee aina, että saldo ei mene negatiiviseksi ja että varastosta otettu määrä ja uusi saldo ovat yhteensä yhtä suuret kuin vanha saldo. Pythonin [Hypothesis](https://hypothesis.readthedocs.io/)-kirjastolla tämä ilmaistaan seuraavasti:

```python
from hypothesis import given, strategies as st

@given(st.integers(min_value=0, max_value=100), st.integers(min_value=-10, max_value=200))
def test_ottaminen_ei_hukkaa_tavaraa(alku_saldo, maara):
    varasto = Varasto(100, alku_saldo)
    otettu = varasto.ota_varastosta(maara)

    assert varasto.saldo >= 0
    assert otettu + varasto.saldo == alku_saldo
```

Testimetodi näyttää tavalliselta testiltä, jolla on parametreja. Parametrien arvot tulevat dekoraattorilta `@given`, jolle kerrotaan _strategioiden_ avulla, millaisia arvoja kullekin parametrille generoidaan. Tässä ensimmäinen parametri _alku_saldo_ saa kokonaislukuarvoja väliltä 0–100 ja toinen parametri _maara_ väliltä -10–200, eli mukaan tulee myös negatiivisia ja varaston saldoa suurempia määriä. Hypothesis suorittaa testin oletusarvoisesti sadalla eri syöteyhdistelmällä. Se ei arvo syötteitä täysin sattumanvaraisesti, vaan kokeilee tietoisesti myös tyypillisiä rajatapauksia, kuten nollaa ja välin ääripäitä.

Ominaisuuspohjainen testaus löytää helposti virheitä, joita testaaja ei olisi tullut ajatelleeksi. Kokeillaan, pysyykö konstruktorin luoman varaston saldo aina nollan ja tilavuuden välillä, kun konstruktorin parametrit voivat olla mitä tahansa kokonaislukuja:

```python
@given(st.integers(), st.integers())
def test_saldo_pysyy_rajoissa(tilavuus, alku_saldo):
    varasto = Varasto(tilavuus, alku_saldo)

    assert 0 <= varasto.saldo <= varasto.tilavuus
```

Testi ei mene läpi:

```
E       assert 0 <= -1
E           tilavuus=-1,
E           alku_saldo=0,
```

Konstruktori korjaa negatiivisen tilavuuden, mutta laskee saldon vielä alkuperäisen tilavuuden perusteella, jolloin saldosta tulee negatiivinen. Virheen aiheuttaneista syötteistä Hypothesis etsii automaattisesti yksinkertaisimman mahdollisen (engl. shrinking), mikä helpottaa virheen jäljittämistä.

Ominaisuuspohjainen testaus ei korvaa esimerkkeihin perustuvia testejä, sillä sopivien, kaikilla syötteillä pätevien ominaisuuksien keksiminen ei aina ole helppoa. Se on kuitenkin hyvä täydennys erityisesti silloin, kun syöteavaruus on suuri.

### Testauskattavuus

Yksikkötestien (ja toki myös muunlaisten testien) hyvyyttä voidaan jossain määrin mitata _testauskattavuuden_ (engl. test coverage) käsitteellä. Testauskattavuutta on muutamaa eri tyyppiä.

_Rivikattavuudella_ (engl. line coverage) tarkoitetaan kuinka montaa prosenttia ohjelman koodiriveistä testitapausten suorittaminen käy läpi. Vaikka rivikattavuus olisi 100% ei tämä tietenkään tarkoita, että kaikki oleellinen toiminnallisuus olisi tutkittu.

_Haarautumakattavuudella_ (engl. branch coverage) tarkoitetaan kuinka montaa prosenttia testattavan metodin/luokan sisältävistä ehtolauseiden haaroista testit ovat käyneet läpi.

Monet työkalut, esim. laskareissa käyttämämme [Coverage](https://coverage.readthedocs.io/en/latest/) mittaavat testien suorituksen yhteydessä testauskattavuuden. Muitakin kattavuuden tyyppejä on olemassa, mm. ehtokattavuus ja polkukattavuus, useat työkalut eivät niitä kuitenkaan tue.

Seuraavassa esimerkki Coveragella mitatusta rivi- ja haarautumakattavuudesta:

![]({{ "/images/osa3-coverage.png" | relative_url }}){:height="450px" }

Coverage ilmoittaa haarautumakattavuuden (branches). Puutteellisesti testattu haarautumiskohta esim. if ilmaistaan keltaisella ja ne rivit mitä testit eivät kata ovat punaisia.

Testauskattavuus kertoo ennen kaikkea sen, mitä koodista _ei_ ole testattu: jos jokin koodin haara ei suoritu yhdessäkään testissä, sen virheet eivät voi paljastua testeissä. Korkea kattavuus taas ei vielä tarkoita, että testit olisivat hyviä, sillä koodirivin suorittaminen ei kerro, tarkastetaanko testissä lopputulosta lainkaan. Esimerkiksi [Inozemtsevan ja Holmesin](https://doi.org/10.1145/2568225.2568271) (2014) tutkimuksessa kattavuus korreloi vain heikosti sen kanssa, kuinka hyvin testit löytävät virheitä, kun testien määrän vaikutus otettiin huomioon.

Kattavuutta ei siksi kannata asettaa tavoitteeksi sellaisenaan. Jos tiimiltä vaaditaan esim. 90 prosentin kattavuutta, syntyy helposti testejä, jotka suorittavat koodia mutta eivät tarkasta juuri mitään. Kyseessä on testauksen maailmaan siirretty [Goodhartin laki](/osa2#eri-tiimien-velositeettien-vertailu). Kattavuus on kuitenkin hyödyllinen apuväline testaamattomien kohtien löytämiseen, ja sitä kannattaa seurata esim. koodikatselmoinnin yhteydessä. Esimerkiksi Googlen [ohjeistus](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html) pitää 60 prosentin kattavuutta hyväksyttävänä ja 90 prosentin erinomaisena, mutta välttää ylhäältä annettuja kattavuustavoitteita ja painottaa sitä, että katselmoinnissa tarkastellaan nimenomaan testaamatonta koodia.

### Mutaatiotestaus

Kuten edellä todettiin, kattavuus ei vielä kerro, kuinka hyviä testit ovat. Hyvät testit ovat sellaisia, että jos ohjelmaan tulee bugi, huomaavat testit virheen. Testien hyvyys riippuu oleellisesti testien syötteiden lisäksi siitä, minkälaisia assert-lauseilla suoritettavia tarkistuksia testeissä on.

_Mutaatiotestauksen_ (engl. mutation testing) idea on nimenomaan testata testitapausten hyvyyttä generoimalla koodiin systemaattisesti mutantteja eli pieniä "bugeja", ja katsoa havaitsevatko testit koodiin tulleet bugit.

Erilaisia mutanttityyppejä, joita mutaatiotestauksessa generoidaan koodiin on paljon mm.

- manipuloidaan ehtolausetta: <tt>if ( x<0 )</tt> muutetaan muotoon <tt>if (x <= 0)</tt> tai <tt>if ( True ) </tt>
- vaihdetaan operaattoria: <tt>x += 1</tt> muutetaan muotoon <tt>x -= 1</tt>
- kovakoodataan paluuarvo: <tt>return x</tt> muutetaan muotoon <tt>return True</tt>
- korvataan konstruktorikutsu: <tt>olio = Olio()</tt> muutetaan muotoon <tt>olio = None</tt>

Jos testit huomaavat mutantin, eli jokin testi hajoaa, mutantti on _tapettu_. Jos testit menevät mutantista huolimatta läpi, mutantti jää _eloon_, ja testeistä puuttuu jotain olennaista. Alla olevassa esimerkissä funktiolla on kaksi testiä, jotka suorittavat kaikki koodirivit, eli rivikattavuus on 100 %. Silti mutantti, joka muuttaa ehdon <tt>ika < 18</tt> muotoon <tt>ika <= 18</tt>, jää eloon, sillä yksikään testi ei kokeile raja-arvoa 18. Mutaatiotestaus paljastaa siis puuttuvan raja-arvotestin, jota kattavuus ei paljasta:

![Mutaatiotestaus: kolmesta mutantista kaksi tapetaan, mutta ehdon muuttava mutantti jää eloon, kunnes lisätään raja-arvoa 18 testaava testi]({{ "/images/3-37.png" | relative_url }})

Mutaatiotestauksen haasteena on mutaatioiden suuri määrä ja ns. _ekvivalentit mutantit_, joiden takia mutaatiotestauksen tulos vaatii aina ihmisen tulkintaa.

Ekvivalentti mutantti tarkoittaa sellaista koodiin tehtyä muutosta, joka ei kuitenkaan muuta ohjelman toiminnallisuutta. Tällaisen mutantin lisäämistä koodiin ei voi mikään testi havaita. Mutantin toteaminen ekvivalentiksi algoritmisesti on mahdotonta.

Mutaatiotestaukseen on valmiita työkaluja, esimerkiksi Pythonille [mutmut](https://mutmut.readthedocs.io/), Javalle [PIT](https://pitest.org/) ja JavaScriptille [Stryker](https://stryker-mutator.io/). Koska koko koodikannan mutatointi on raskasta, käytännössä mutaatiotestausta kohdistetaan usein vain muuttuneeseen koodiin. Esimerkiksi [Googlella](https://research.google/pubs/state-of-mutation-testing-at-google/) mutantteja generoidaan katselmoitavan muutoksen riveille, ja testien havaitsematta jääneet mutantit näytetään katselmoinnin yhteydessä, jolloin kehittäjä voi täydentää testejään.

Mutaatiotestauksen periaatteesta on hyötyä erityisesti tekoälyagentin kirjoittamien testien arvioinnissa, sillä agentin testeillä on usein korkea kattavuus, mutta ne eivät välttämättä tarkista mitään olennaista. Aihetta käsitellään tarkemmin [tekoälymateriaalissa](/genai/#agentin-tekemien-testien-arviointi).

Lisätietoa mutaatiotestauksesta esim. [Wikipediassa](https://en.wikipedia.org/wiki/Mutation_testing).

## Integraatiotestaus

Järjestelmän yksittäiset, erillään yksikkötestatut luokat tulee integroida toimivaksi kokonaisuudeksi. Integroinnin yhteydessä tai sen jälkeen suoritetaan integraatiotestaus, missä painopiste on ohjelman komponenttien välisten rajapintojen toimivuuden tutkimisessa sekä komponenttien yhdessä tuottaman toiminnallisuuden oikeellisuuden varmistamisessa.

Järjestelmän integrointi voi edetä joko järjestelmän rakenteeseen perustuen tai järjestelmän toteuttamien ominaisuuksien mukaan.

_Rakenteeseen perustuvassa integraatiossa_ keskitytään kerrallaan sovelluksen yksittäisten rakenteellisten komponenttien integrointiin. Esimerkiksi verkkokaupan toteutuksessa integroitaisiin ensin arkkitehtuurilliset komponentit tai kerrokset, eli sovelluslogiikan luokat, käyttöliittymän toteutus ja tietokantarajapinta omina kokonaisuuksinaan. Tämän jälkeen kerrokset integroitaisiin kokonaiseksi sovellukseksi.

_Ominaisuuksiin perustuvassa integroinnissa_ taas liitetään yhteen alikomponentit, jotka toteuttavat järjestelmän loogisen toiminnallisuuden. Verkkokaupassa voitaisiin esimerkiksi integroida kerrallaan kaikki toiminnallisuuteen _lisää tuote ostoskoriin_ liittyvä koodi ja edetä toiminnallisuus kerralla kunnes koko sovellus on valmis.

![Rakenteeseen ja ominaisuuksiin perustuva integrointi]({{ "/images/3-28.svg" | relative_url }})

Vesiputousmallin kulta-aikoina vanhan liiton ohjelmistotuotannossa toimintatapa oli se, että kaikki ohjelman yksittäiset komponentit ohjelmoitiin ja yksikkötestattiin erikseen. Lopuksi komponentit integroitiin (yleensä rakenteeseen perustuen) kerralla yhteen.

Tällainen vesiputousmallin maailmassa yleinen, nimellä _big bang_ -integraatio kulkeva tekniikka on osoittautunut todella riskialttiiksi eikä sitä enää suositella käytettäväksi.

Big bang -integraation ongelma näkyy hyvin, kun tarkastellaan, milloin sovelluksessa on ensimmäinen toimiva toiminnallisuus. Rakenteeseen perustuvassa integraatiossa mikään ei toimi päästä päähän ennen kuin kaikki kerrokset on integroitu yhteen, ja integraation ongelmat paljastuvat vasta projektin lopussa. Ominaisuuksiin perustuvassa integraatiossa ensimmäinen toimiva toiminnallisuus on valmiina jo ensimmäisen sprintin jälkeen:

![Rakenteeseen perustuvassa integraatiossa ensimmäinen toimiva toiminnallisuus valmistuu vasta lopussa, ominaisuuksiin perustuvassa jo ensimmäisessä sprintissä]({{ "/images/3-38.png" | relative_url }})

Moderni ohjelmistotuotanto suosii _jatkuvaa integraatiota_ (engl. continuous integration), joka on hyvin tiheässä tahdissa tapahtuvaa ominaisuuksiin perustuvaa integrointia. Palaamme aiheeseen tarkemmin pian.

Itse asiassa koko termi _integraatiotestaus_ on käsitteenä melko häilyvä, ja joskus on vaikea tehdä selkeää rajanvetoa yksikkö- ja integraatiotestauksen välillä. Useimmiten ajatellaan, että yksikkötestien kohteena on yksittäinen metodi, luokka tai ohjelmamoduuli. Entä jos testauksen alla oleva luokka/moduuli pitää sisällään rajapinnan takana useita muitakin luokkia, onko kyseessä enää yksikkötesti vai onko kyseessä jo suurempaa kokonaisuutta kartoittava integraatiotesti?

Integraatiotestaukseksi luokiteltavia testejä ovat ainakin seuraavanlaiset, selkeästi isompia osakokonaisuuksia testaavat testit

- sovelluslogiikan ja tietokannan yhteistoiminnallisuuden varmistaminen
- sovelluksen palvelimen eli backendin tarjoaman HTTP-rajapinnan oikean toiminnallisuuden varmistaminen

Integraatiotesteissä tarvitaan usein oikea tietokanta tai muu ulkoinen palvelu. Aiemmin testeissä käytettiin usein kevyttä korvaavaa tietokantaa, kuten SQLiteä, jolloin testit saattoivat mennä läpi, vaikka tuotannon tietokannan kanssa koodi ei toimisi. Nykyään tyypillinen ratkaisu on käynnistää testien ajaksi oikea tietokanta Docker-kontissa, esimerkiksi [Testcontainers](https://testcontainers.com/)-kirjaston avulla.

![Yksikkötestin ja integraatiotestin kattamat kokonaisuudet]({{ "/images/3-30.svg" | relative_url }})

Kun sovellus koostuu useista erikseen kehitettävistä palveluista, kaikkien palveluiden käynnistäminen yhtä aikaa testejä varten on raskasta. Tällöin voidaan käyttää [sopimustestausta](https://martinfowler.com/bliki/ContractTest.html) (engl. contract testing): palvelun käyttäjä kirjaa, millaisia pyyntöjä se tekee ja millaisia vastauksia se odottaa, ja palvelun tarjoaja testaa erikseen täyttävänsä tämän sopimuksen. Tunnettu työkalu tähän on [Pact](https://docs.pact.io/).

Yksikkötestauksen tapaan koodin integroinnin ja usein myös integraatiotestauksen katsotaan nykyään olevan sovelluskehittäjien vastuulla, eli integraatiotestaus kuuluu käsitteen [developer testing](https://developertesting.rocks/) alle.

## Regressiotestaus

Iteratiivisessa ja ketterässä ohjelmistotuotannossa jokainen iteraatio tuottaa ohjelmistoon uusia ominaisuuksia. Samalla on varmistettava, etteivät lisäykset riko ohjelman jo toimivia osia.

Testit on siis suoritettava uudelleen aina kun ohjelmistoon tehdään muutoksia. Tätä käytäntöä kutsutaan _regressiotestaukseksi_. Jotta varmuus ohjelmiston virheettömänä pysymisestä olisi mahdollisimman suuri, on regressiotestien joukon hyvä koostua sekä yksikkö-, integraatio- että järjestelmätesteistä.

Regressiotesteinä käytetään useimmiten kaikkia sovelluskehityksen aikana tehtyjä testejä. On myös tilanteita, joissa tämä ei ole mielekästä esimerkiksi testien suorituksen viemän ajan takia, ja sopiva osajoukko kaikista testeistä voi taata riittävän luottamuksen sovelluksen virheettömänä säilymisestä.

Testaaminen on erittäin työlästä ja regressiotestauksen tarve tekee siitä entistä työläämpää. Tämän takia on erittäin tärkeää pyrkiä automatisoimaan testit mahdollisimman suurissa määrin.

Automaattisten testien hyöty edellyttää, että niiden tuloksiin voi luottaa. Erityisen haitallisia ovat _epävakaat testit_ (engl. flaky tests), jotka menevät välillä läpi ja välillä eivät, vaikka koodi ei ole muuttunut. Syynä on usein ajoitus, testien suoritusjärjestys, ulkoiset palvelut tai testien välinen jaettu tila. Jos testit punastuvat satunnaisesti, kehittäjät oppivat sivuuttamaan epäonnistumiset, ja silloin myös todelliset virheet jäävät huomaamatta. Esimerkiksi [Googlella](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html) noin 16 % testeistä on jossain määrin epävakaita. Martin Fowler [suosittelee](https://martinfowler.com/articles/nonDeterminism.html) siirtämään epävakaan testin heti karanteeniin pois päätestijoukosta ja korjaamaan sen pikaisesti.

Automatisoitu yksikkötestaus on osalle jo aiemmilta kursseilta tuttu aihe. Käsittelemme muutamia järjestelmätestauksen automatisoinnin menetelmiä seuraavissa luvuissa.

## Ketterien menetelmien testauskäytänteitä

Testauksen rooli ketterissä menetelmissä poikkeaa huomattavasti vesiputousmallisesta ohjelmistotuotannosta. Iteraation/sprintin aikana toteutettavat ominaisuudet integroidaan muuhun koodiin ja testataan yksikkö-, integraatio- sekä järjestelmätasolla. Sykli ominaisuuden määrittelystä siihen, että se on valmis ja testattu on erittäin lyhyt, viikosta kuukauteen.

Testausta tehdäänkin sprintin "ensimmäisestä päivästä" lähtien ja testaus on integroitu suunnitteluun ja toteutukseen, eikä ole ketterän näkemyksen mukaan enää oma erillinen vaiheensa.

Ketterän kehityksen luonne vaatiikin, että testejä voidaan suorittaa usein ja mahdollisimman vähällä vaivalla, siispä automatisoitu regressiotestaus on avainasemassa.

Kuten Scrumin käsittelyn yhteydessä [mainittiin](/osa1#kehittäjät), ketterien sovelluskehitystiimien tulisi olla _cross functional_, eli sisältää kaikki tietotaito, minkä järjestelmän kehittäminen ja tuotantokäyttöön valmiiksi saattaminen edellyttää. Tästä syystä testaajat sijoitetaan ihannetilanteessa kehittäjätiimeihin erillisen laatua valvovan QA-tiimin sijaan. Myös ohjelmoijat osallistuvat testien kirjoittamiseen.

Testaajan rooli muuttuu virheiden etsijästä virheiden estäjään: testaaja auttaa tiimiä kirjoittamaan automatisoituja testejä, jotka pyrkivät estämään bugien pääsyn koodiin. Eräänä kantavana teemana ketterässä laadunhallinnassa onkin "sisäänrakentaa laatu tuotteisiin", eli Lean-maailmasta tuttu periaate [build quality in](https://www.lean.org/lexicon-terms/jidoka/). Tämä tarkoittaa sitä, että laadunhallintaan ei suhtauduta erillisen organisaation (esim. QA-tiimin) vastuulla olevana asiana, vaan sovelluskehityksessä on jo lähtökohtana se, että bugeja ei pääse syntymään ja jos pääsee, ne tulee havaita mieluiten jo ohjelmointivaiheessa.

Käymme tässä luvussa läpi joukon ketterien menetelmien suosimia testauskäytäntöjä.

_Test driven development_ eli TDD on kehitysmenetelmä, jossa testit tehdään jo ennen koodin kirjoittamista. Nimestään huolimatta kyseessä tosin on enemmän suunnittelu- ja toteutustason tekniikka jonka sivutuotteena syntyy kattava joukko automaattisesti suoritettavia testejä.

User storyjen tasolla tapahtuvasta automatisoidusta testauksesta käytetään nimityksiä _acceptance test driven development_ ja _behavior driven development_.

_Continuous Integration_ eli jatkuva integraatio ja _continuous delivery_ eli jatkuva toimitusvalmius ovat perinteisen integraatio- ja integraatiotestausvaiheen korvaavia työskentelytapoja, jossa pyrkimyksenä on integroida ja jopa viedä tuotantoympäristöön jokainen sovellukseen tehty muutos.

Kaikista edellisistä käytänteistä seurauksena on suuri joukko eritasoisia (eli yksikkö-, integraatio-, järjestelmä-) automatisoituja testejä, joiden avulla tehty regressiotestaus mahdollistaa sen, että ohjelmiston jatkokehityksen aikana voidaan olla turvallisin mielin siitä, että jo toimivia asioita ei pääse hajoamaan.

Tehdään testaus miten kattavasti tahansa, on kuitenkin hyvin tyypillistä, että tiettyjä ongelmia ilmenee vasta todellisessa käytössä. Monissa organisaatioissa uusien ominaisuuksien laadunhallintaa jatketaan myös siinä vaiheessa kun osa oikeista käyttäjistä on jo ottanut ne käyttöönsä.  _Tuotantokäytössä tapahtuva testaus_ on suurta kurinalaisuutta vaativa menetelmä, joka vaatii pitkälle kehittynyttä automatisointia ja ohjelmiston sofistikoitunutta monitorointia.

Voimakkaasta automatisointitrendistä huolimatta myös manuaalisesti tehtävällä testauksella on edelleen paikkansa. _Tutkiva testaus_ (engl. exploratory testing) on pääosin manuaalinen järjestelmätestauksen tekniikka, jossa testaaminen tapahtuu ilman tarkkaa etukäteen tehtävää testaussuunnitelmaa. Testaaja luo lennossa uusia testejä edellisten testien antaman palautteen perusteella. Tutkivaa testausta käytetään usein kokonaan uusien ohjelmiston ominaisuuksien testaamiseen.

## Test driven development

[Test driven development](https://martinfowler.com/bliki/TestDrivenDevelopment.html) eli TDD (suomeksi testivetoinen kehitys) on yksi [eXtreme Programmingin](http://www.extremeprogramming.org/) käytänteistä, jossa testit on tarkoitus kirjoittaa ennen varsinaisen koodin kirjoittamista.

Alan auktoriteettien, kuten Kent Beckin ja Uncle Bob Martinin, [määritelmän mukainen](http://butunclebob.com/ArticleS.UncleBob.TheThreeRulesOfTdd) TDD etenee seuraavasti

1. Kirjoitetaan testiä sen verran että testi ei mene läpi. Testejä ei siis luoda heti kaikkia tarvittavia, vaan edetään yksi testi kerrallaan.
2. Kirjoitetaan koodia sen verran, että testi saadaan menemään läpi. Ei myöskään yritetä heti kirjoittaa lopullista koodia.
3. Jos koodin rakenteen havaitaan menneen huonoksi (koodissa on esimerkiksi paljon toisteisuutta tai liian pitkiä funktioita) _refaktoroidaan_ koodin rakenne paremmaksi, ja huolehditaan jatkuvasti siitä, että testit menevät edelleen läpi. Refaktoroinnilla tarkoitetaan koodin sisäisen rakenteen muuttamista siten, että sen rajapinta ja toiminnallisuus säilyy muuttumattomana.
4. Jatketaan askeleesta 1.

TDD:n etenemisestä käytetään usein nimitystä _red-green-refactor_, eli tehdään testi joka on punaisella, kirjoitetaan koodia siten että testit menevät taas vihreäksi ja jos tarvetta, niin refaktoroidaan. Seuraava kuva havainnollistaa syklin etenemistä:

![]({{ "/images/3-6a.png" | relative_url }}){:height="250px" }

TDD:ssä toteutettavaa komponenttia ei yleensä ole tapana suunnitella tyhjentävästi etukäteen. Testit kirjoitetaan ensisijaisesti ajatellen komponentin käyttöä, eli huomio on komponentin rajapinnassa ja rajapinnan helppokäyttöisyydessä, ei niinkään komponentin sisäisessä toteutuksessa. Komponentin sisäinen rakenne muotoutuu refaktorointien kautta.

TDD:ssä perinteisen suunnittelu-toteutus-testaus-syklin voi ajatella kääntyneen täysin päinvastaiseen järjestykseen, komponentin tarkka suunnittelu tapahtuu vasta refaktorointien yhteydessä.

### TDD:n hyviä puolia

TDD:tä sovellettaessa korostetaan yleensä lopputuloksen yksinkertaisuutta. Tarkoituksena on toteuttaa toiminnallisuutta vain sen verran, mitä testien läpimeno edellyttää. Ei siis toteuteta "varalta" ekstratoiminnallisuutta, sillä sitä ei todennäköisesti tarvita. Tästä yksinkertaisiin ratkaisuihin pyrkivästä käytännöstä käytetään usein nimitystä ["You ain't gonna need it", YAGNI](https://martinfowler.com/bliki/Yagni.html). Sama periaate on kirjattuna ketterään manifestiin muodossa _Simplicity – the art of maximizing the amount of work not done – is essential_.

Koodista on vaikea tehdä helposti testattavaa, jos se ei koostu modulaarisista ja löyhästi kytketyistä komponenteista, joilla on selkeät rajapinnat. TDD:n kehittäjän Kent Beckin mukaan testien kirjoittaminen ensin pakottaa suunnittelemaan koodin testattavaksi, jolloin siitä tulee lähtökohtaisesti modulaarista ja vähäistä turhilta riippuvuuksiltaan. Modulaarisen ja löyhästi kytketyn koodin on todettu olevan [vähemmän virhealtista](/osa4/#riippuvuuksien-vähäisyys) ja helpommin ylläpidettävää. Eli eräs argumentti TDD:n puolesta on juuri ollut sen tuottama laajennettavuuden ja jatkokehitettävyyden kannalta edullinen koodin laatu.

> Näyttö siitä, että TDD todella tuottaa tällaista koodia, on kuitenkin ristiriitaista. Esimerkiksi [Janzenin ja Saiedianin](https://doi.org/10.1109/MS.2008.34) (2008) kokeissa testit ensin kirjoittaneet ohjelmoijat tekivät pienempiä, yksinkertaisempia ja kattavammin testattuja yksiköitä, mutta väitettä paremmasta koheesiosta ja löyhemmästä kytkennästä ei pystytty vahvistamaan.

Muina TDD:n hyvinä puolina mainitaan, että se rohkaisee ottamaan pieniä askelia kerrallaan ja näin toimimaan fokusoidusti, ja että hyvin kirjoitetut testit toimivat toteutetun komponentin rajapinnan dokumentaationa.

TDD:tä on tutkittu akateemisesti kohtuullisen paljon. Kovin suurta evidenssiä sen hyödyistä [ei ole](https://researchportal.helsinki.fi/fi/publications/effects-of-test-driven-development-a-comparative-analysis-of-empi) havaittu. Esimerkiksi [meta-analyysin](https://doi.org/10.1109/TSE.2012.28) mukaan TDD parantaa laatua hieman, mutta vaikutus tuottavuuteen on epäselvä. Kiinnostava havainto on, että [hyödyt näyttävät tulevan](https://doi.org/10.1109/TSE.2016.2616877) ennen kaikkea pienin askelin etenemisestä ja tiheästä testaamisesta, eikä niinkään siitä, kirjoitetaanko testi ennen koodia vai heti sen jälkeen. Tutkimusasetelmat eivät tosin ole olleet kovin vakuuttavia ja realistisia käyttötilanteita vastaavia, eivätkä ne ole juurikaan ottaneet kantaa mahdollisiin pitkän aikavälin hyötyihin, joita ylläpidettävyydeltään laadukas koodi mahdollisesti tuottaa.

TDD on saanut uutta merkitystä tekoälyagenttien myötä, sillä testit ovat tarkka tapa kertoa agentille, mitä koodin halutaan tekevän. Tätä käsitellään tarkemmin [tekoälymateriaalissa](/genai/#tdd-agentin-kanssa).

### TDD:llä on myös ikävät puolensa

Käytettäessä TDD:tä testikoodia syntyy paljon, usein suunnilleen saman verran kuin varsinaista koodia. Jos ja kun sovellus muuttuu, tulee testejä myös ylläpitää, sillä monet suuremmat rakenteelliset muutokset rikkovat usein osan testeistä.

TDD:tä on vaikeampi soveltaa koodiin, joka huolehtii esimerkiksi käyttöliittymästä, tietokantayhteyksistä tai verkon yli kommunikoinnista. Se ei kuitenkaan ole mahdotonta. Jo olemassa olevan koodin laajentaminen TDD:llä voi olla erittäin haastavaa, erityisesti jos laajennettava koodi on rakenteeltaan vanhan liiton spagettikoodia.

## Riippuvuuksien hallinta testeissä

Testatessa on ratkaistava kysymys, siitä miten suhtaudutaan testattavien luokkien riippuvuuksiin, eli komponentteihin, joita testattava koodi käyttää.

Laskareista tuttu [riippuvuuksien injektio](/riippuvuuksien_injektointi/) -suunnittelumalli parantaa koodin testattavuutta, sillä se mahdollistaa riippuvuuksien asettamisen koodille testistä käsin.

Yksi mahdollisuus on tehdä testejä varten riippuvuudet korvaavia tynkäkomponentteja, joista käytetään yleisnimitystä _test double_. Näin tehtiin mm. [viikon 1 tehtävässä 16](/tehtavat1#16-nhl-tilastot-ohjelman-yksikk%C3%B6testaus). Tynkäkomponentteihin voidaan esim. kovakoodata metodikutsujen tulokset valmiiksi. Testit voivat myös kysellä tynkäkomponentilta, millä arvoilla testattava metodi sitä kutsui, ja näin varmistaa, että testattava koodi on kommunikoinut riippuvuuksiensa kanssa oletetulla tavalla.

Tynkäkomponentteja kutsutaan niiden ominaisuuksista riippuen joko stubeiksi tai mock-olioiksi, Martin Fowlerin [artikkeli](https://martinfowler.com/articles/mocksArentStubs.html) selventää asiaa ja terminologiaa. Yleensä stubeksi kutsutaan sellaisia tynkäkomponentteja, jotka ainoastaan palauttavat kovakoodattuja metodikutsujen paluuarvoja. Mock-olioissa taas on enemmän älyä ja ne osaavat mm. tarkkailla onko niiden määrittelemiä metodeja kutsuttu oikeilla parametreilla ja halutun monta kertaa.

On olemassa useita kirjastoja mock-olioiden luomisen helpottamiseksi, tutustumme laskareissa  [unittest-mock](https://docs.python.org/3/library/unittest.mock.html)-kirjastoon.

Tarkastellaan hieman unittest-mockin toimintalogiikkaa viikon 4 [laskareiden](/tehtavat4/) verkkokauppatehtävää esimerkkinä käyttäen. Luokan Kauppa oliolla on riippuvuutenaan Pankki- ja Viitegeneraattori-oliot.

![]({{ "/images/osa3-kauppa.png" | relative_url }})

Ostotapahtuman yhteydessä verkkokaupan tulisi veloittaa asiakkaan tililtä ostosten hinta *kutsumalla pankin metodia veloita_tilia*. Ostostapahtuman koodi näyttää seuraavalta:

```python
my_net_bank = Pankki()
viitteet = Viitegeneraattori()
kauppa = Kauppa(my_net_bank, viitteet)

# ostetaan kaupasta tuotteet joiden id on 5 ja 7
kauppa.aloita_ostokset()
kauppa.lisaa_ostos(5)
kauppa.lisaa_ostos(7)

# maksetaan ostokset
kauppa.maksa("FI1111-2222")
```

Tästä koodista pitäisi siis testata, että metodikutsu `kauppa.maksa("FI1111-2222")` tekee ostosten summaa vastaavan tilisiirron pankkitililtä _"FI1111-2222"_ kaupan tilille.

Miten varmistamme, että tilisiirron suorittavaa luokan _Pankki_ olion metodia on kutsuttu oikeilla parametreilla?

unittest-mock-kirjastoa käyttäen tämä onnistuu seuraavasti. Luodaan testissä kaupan riippuvuuksista mock-oliot:

```python
def test_kutsutaan_pankkia_oikealla_tilinumerolla_ja_summalla(self):
    # luodaan mock-oliot
    pankki_mock = Mock()
    viitegeneraattori_mock = Mock(wraps=Viitegeneraattori())

    # injektoidaan mockit kaupalle
    kauppa = Kauppa(pankki_mock, viitegeneraattori_mock)

    kauppa.aloita_ostokset()
    kauppa.lisaa_ostos(5)
    kauppa.lisaa_ostos(7)
    kauppa.maksa("FI1111-2222")

    # katsotaan, että ensimmäisen ja toisen parametrin arvo on oikea
    pankki_mock.veloita_tilia.assert_called_with("FI1111-2222", 55, ANY)
    # oletetaan että tuotteiden 5 ja 7 yhteenlaskettu hinta on 55 euroa
```

Pankkia edustavalle mock-oliolle on asetettu metodikutsulla `assert_called_with` vaatimus, joka varmistaa että pankin metodia *veloita_tilia* on kutsuttu testin aikana sopivilla parametreilla. Jos tämä vaatimus ei täyty, testi ei mene läpi.

Pääset harjoittelemaan mock-kirjastojen käyttöä viikon 4 [laskareissa](/tehtavat4/).

## User storyjen testaaminen

User storyn [määritelmän](/osa2#user-story) yhteydessä mainittiin, että user storyn käsite pitää sisällään _hyväksymiskriteerit_, Mike Cohnin sanoin:

> _tests that convey and document details and that will be used to determine that the story is complete_

Esimerkiksi user storyn _asiakas voi lisätä tuotteen ostoskoriin_ hyväksymiskriteerejä voisivat olla

- ollessaan tuotelistauksessa ja valitessaan tuotteen, jota on varastossa, menee tuote ostoskoriin ja ostoskorin hinta sekä korissa olevien tuotteiden määrä päivittyy oikein
- ollessaan tuotelistauksessa ja valitessaan tuotteen, jota ei ole varastossa, pysyy ostoskorin tilanne muuttumattomana

Optimaalisessa tilanteessa user storyjen hyväksymiskriteereistä saadaan muodostettua suurin osa ohjelmiston järjestelmätason, eli käyttäjän näkökulmasta sovelluksen toiminnallisuuden varmistavista toiminnallisista testeistä.

Storyn hyväksymiskriteerit on tarkoituksenmukaista kirjoittaa heti storyn toteuttavan sprintin alussa, mielellään yhteistyössä kehitystiimin ja product ownerin tai jonkun muun asiakkaan edustajan kesken. Usein käytäntönä on ilmaista hyväksymiskriteerit user storyjen tapaan asiakkaan kielellä, käyttämättä teknistä jargonia. Hyväksymiskriteerien kirjoitusprosessi lisääkin parhaassa tapauksessa asiakkaan ja tiimin välistä kommunikaatiota.

### Järjestelmätestauksen automatisointi, ATDD ja BDD

Ideaalitilanteessa storyjen hyväksymiskriteereistä tehdään automaattisesti suoritettavia.

Automaattiseen hyväksymistestaukseen on olemassa monia työkaluja. Eräs suosituista, erityisesti Suomessa, on suomalainen Python-pohjainen [Robot framework](https://robotframework.org/).

Automatisoidusta hyväksymistestauksesta käytetään joskus nimitystä [Acceptance Test Driven Development](https://en.wikipedia.org/wiki/Acceptance_test-driven_development) (ATDD) tai _[Behavior Driven Development](https://en.wikipedia.org/wiki/Behavior-driven_development)_ (BDD), erityisesti jos testit toteutetaan jo iteraation alkupuolella, ennen kuin storyn toteuttava koodi on valmiina.

ATDD:ssä ja BDD:ssä on kyse lähes samasta asiasta pienin painotuseroin. BDD kiinnittää tarkemmin huomiota käytettävään terminologiaan, BDD ei esimerkiksi puhu ollenkaan testeistä vaan sen sijaan kuvailee hyväksymiskriteerit esimerkkikäyttäytymisten (example behavior) avulla.

BDD:ssä hyväksymiskriteerit kirjoitetaan usein [Given–When–Then](https://martinfowler.com/bliki/GivenWhenThen.html)-muotoon: _Given_ kuvaa lähtötilanteen, _When_ toimenpiteen ja _Then_ odotetun lopputuloksen. Muoto ei taivu kovin luontevasti suomeen, joten Given–When–Then-kriteerit kirjoitetaan yleensä englanniksi. Esimerkiksi:

```
Given user kalle is registered with password kalle123
When the user logs in with username kalle and password kalle123
Then the user sees the front page
```

Muotoa käyttää mm. [Cucumber](https://cucumber.io/docs/gherkin/reference/)-työkalun Gherkin-kieli, ja sitä voi käyttää myös Robot Frameworkissa.

Käsite ATDD pitää sisällään aina ainoastaan hyväksymistason testauksen. BDD:llä voidaan tehdä myös muita, kuin hyväksymistason testejä. Rubylle alun perin kehitetty [RSpec](https://rspec.info/) sanoo olevansa BDD-kirjasto, RSpec sopii hyväksymistestien lisäksi hyvin myös yksikkötestaamiseen. Muille kielille on tehty paljon RSpecin tapaan toimivia BDD-henkisiä kirjastoja, kuten JavaScript-maailman [Mocha](https://mochajs.org/) ja [Jest](https://jestjs.io/). 

### Robot Framework

Kuten useimmissa hyväksymistason testauksen työkaluissa, myös Robot Frameworkia käytettäessä testit kirjoitetaan asiakkaan kielellä.

Tarkastellaan esimerkkinä käyttäjätunnuksen luomisen ja sisäänkirjautumisen tarjoamaa palvelua.

Palvelun vaatimuksen määrittelevät user storyt

- _a new user account can be created if a proper unused username and a proper password are given_
- _user can log in with a valid username/password-combination_

User storyn _user can log in with a valid username/password-combination_ hyväksymiskriteerit ilmaistaisiin Robotissa seuraavasti:

```
Login With Correct Credentials
    Setup Application
    Set Username  kalle
    Set Password  kalle123
    Submit Credentials
    Login Should Succeed

Login With Incorrect Password
    Setup Application
    Set Username  kalle
    Set Password  kalle456
    Submit Credentials
    Login Should Fail With Message  Invalid username or password

Login With Nonexistent Username
    Setup Application
    Set Username  palle
    Set Password  kalle456
    Submit Credentials
    Login Should Fail With Message  Invalid username or password
```

Testitapausten askeleet koostuvat _avainsanoista_ (engl. keyword) sekä niille annettavista parametreistä.

> Termi avainsana on sikäli hieman harhaanjohtava, että Robot Frameworkissa avainsanan nimet ovat usein moniosaisia, eli esim. _Submit Credentials_ on yksittäinen avainsana (vaikka se koostuukin useasta englannin kielen sanasta).

Esimerkissä avainsanoja ovat muun muassa _Setup Application_, _Set Username_, _Submit Credentials_,  ja _Login Should Succeed_. Avainsanojen merkitys tulee määritellä, joko yksinkertaisempien avainsanojen avulla tai koodina.

Avainsanojen määrittelyt näyttävät seuraavilta

```
Setup Application
    Reset Application
    Create User  kalle  kalle123    
    Go To  ${LOGIN URL}

Set Username
    [Arguments]  ${username}
    Fill Text  id=username  ${username}

Submit Credentials
    Click  button >> text=Login

Login Should Fail With Message
    [Arguments]  ${message}
    Get Title  ==  Login
    Get Text  body  *=  ${message}
```

Melkein kaikki määrittelyssä esiintyvistä avainsanoista, kuten _Fill Text_, _Click_ ja _Get Text_, ovat Robot Frameworkin Web-sovellusten testaamiseen tarkoitetun [Browser](https://robotframework-browser.org/)-kirjaston [valmiiksi määriteltyjä avainsanoja](https://marketsquare.github.io/robotframework-browser/Browser.html). Ne toimivat sellaisenaan ilman lisämäärittelyn tarvetta.

> Browser-kirjasto perustuu Microsoftin [Playwright](https://playwright.dev/)-työkaluun, jota käytetään laajasti myös sellaisenaan selainsovellusten end-to-end-testaukseen esimerkiksi JavaScriptillä tai Pythonilla.

Avainsanojen _Reset Application_ ja _Create User_ toteuttamiseen tarvitaan hieman koodia. Määrittelyt on kirjoitettu luokkaan _AppLibrary_:

```python
class AppLibrary:
    def __init__(self):
        self._base_url = "http://localhost:5001"

    # resetoidaan sovelluksen tietokanta tekemällä HTTP-pyynto
    def reset_application(self):
        requests.post(f"{self._base_url}/tests/reset")

    # luodaan tietokantaan käyttäjä HTTP-pyynnön avulla
    def create_user(self, username, password):
        data = {
            "username": username,
            "password": password,
            "password_confirmation": password
        }

        requests.post(f"{self._base_url}/register", data=data)
```

Robot Frameworkiin tutustutaan tarkemmin viikon 3 [laskareissa](/tehtavat3) ja miniprojektissa.

## Ohjelmiston integraatio

Vesiputousmallissa, eli lineaarisesti etenevässä ohjelmistokehitysprosessissa, toteutusvaihe päättyy integraatiovaiheeseen. Tässä vaiheessa erikseen testatut komponentit yhdistetään toimivaksi kokonaisuudeksi. Samalla suoritetaan integraatiotestaus, jonka tarkoituksena on varmistaa, että komponentit toimivat saumattomasti yhdessä.

Juuri integraatiovaihe on perinteisesti tuonut esiin suuren joukon ongelmia: tarkasta etukäteissuunnittelusta huolimatta erillisten tiimien toteuttamat komponentit ovat olleet keskenään epäyhteensopivia, integraatio on kestänyt ennakoimattoman kauan, ja havaitut ongelmat ovat saattaneet vaatia muutoksia jopa suunnitteluun tai vaatimuksiin. Vaihetta kuvaamaan on lanseerattu termi [integraatiohelvetti](https://wiki.c2.com/?IntegrationHell).

### Daily build ja smoke test

90-luvulla huomattiin, että integraatio kannattaa tehdä useammin kuin vain projektin lopussa. Käytännöksi vakiintui päivittäin tehtävä koko projektin koodin kääntäminen eli _daily build_, jonka yhteydessä suoritetaan _smoke test_. Käytännöt tulivat tunnetuiksi erityisesti [Microsoftin](https://stevemcconnell.com/articles/daily-build-and-smoke-test/) Excel- ja Windows 95 -tiimien ansiosta.

Smoke test on yksinkertainen järjestelmätason testi, joka käy läpi kaikki arkkitehtuurin tasot (käyttöliittymä, sovelluslogiikka, tietokanta) ja havaitsee, jos sovellus on hajonnut perustavanlaatuisella tavalla. Näin komponenttien yhteensopivuusongelmat huomataan päivän sisällä.

### Jatkuva integraatio

Kerran päivässä tapahtuva integraatiovaihe todettiin hyväksi käytännöksi. Extreme programming -yhteisö kehitti 90-luvun loppupuolella ideaa vielä pidemmälle ja päätyi edelleen tihentämään integraatiosykliä. Näin syntyi _jatkuva integraatio_ eli [continuous integration](https://martinfowler.com/articles/continuousIntegration.html) (CI).

Jatkuvaa integraatiota noudatettaessa ohjelmakoodi, ohjelman käyttämien kirjastojen konfiguraatiot, automatisoidut testit sekä ohjelmiston kääntämisestä ja testaamisesta huolehtivat määrittelyt (kuten _pyproject.toml_-tiedosto) pidetään keskitetyssä versionhallintarepositoriossa.

CI-palvelimeksi varataan ympäristö, joka vastaa mahdollisimman läheisesti tuotantoympäristöä. Ennen se oli tyypillisesti erillinen palvelin. Nykyään CI-palvelut, kuten GitHub Actions, suorittavat jokaisen buildin yleensä [puhtaassa, kertakäyttöisessä virtuaalikoneessa](https://docs.github.com/en/actions/concepts/runners/github-hosted-runners) tai kontissa, joten edellisten ajojen jäljet eivät vaikuta tulokseen. Kun keskitetyssä repositoriossa olevaan koodiin tulee muutoksia, CI-palvelin hakee ohjelmiston koodin, kääntää sen sekä suorittaa sille testit. Jos koodi ei käänny tai testit eivät mene läpi, CI-palvelin kertoo ongelmista kehittäjätiimille, ja ongelmiin on tarkoitus puuttua **välittömästi**.

Sovelluskehittäjän työskentely jatkuvaa integraatiota käytettäessä etenee seuraavasti.

Aloittaessaan uuden ominaisuuden toteuttamisen, kehittäjä hakee versionhallinnasta koodin ajantasaisen version. Kehittäjä toteuttaa työn alla olevan ominaisuuden, tekee sille automatisoidut testit ja integroi sen muuhun koodiin. Kun kaikki on valmiina, ja testit menevät läpi paikallisesti, pushaa kehittäjä koodin versionhallintaan.

CI-palvelin huomaa tehdyt muutokset, hakee koodit ja suorittaa testit. Näin minimoidaan riski, että lisätty koodi toimii vain kehittäjän omalla koneella esimerkiksi konfiguraatioerojen vuoksi.

![Kehittäjän työskentely jatkuvaa integraatiota käytettäessä]({{ "/images/3-31.svg" | relative_url }})

Jatkuvan integraation tarkoituksena on siis se, että _jokainen kehittäjä integroi työnsä muuhun koodiin mahdollisimman usein, vähintään kerran päivässä_. CI siis rohkaisee jakamaan työn pieniin osiin, sellaisiin jotka saadaan testeineen "valmiiksi" yhden työpäivän aikana. Jatkuvan integraation soveltaminen vaatiikin suurta kurinalaisuutta.

Täydellisenä kontrastina vesiputousmaailman integraatiohelvettiin, jatkuvan integraation pyrkimyksenä on tehdä ohjelmiston integraatiosta mahdollisimman vaivaton operaatio, joka takaa sen että ohjelmistosta on koko ajan saatavilla ajantasainen, kokonaisuudessaan integroitu ja testattu versio.

![Big bang -integraatio ja jatkuva integraatio]({{ "/images/3-29.svg" | relative_url }})

Jotta CI-prosessi toimisi riittävän jouhevasti, tulee testien suorittamisen tapahtua suhteellisen nopeasti. Maagisena rajana pidetään usein kymmentä minuuttia. Erityisesti käyttöliittymän läpi suoritettavat end to end -testit voivat kuitenkin olla yllättävän aikaa vieviä. Jos testien suoritusaika alkaa kasvaa liikaa, voidaan testit konfiguroida suoritettavaksi _kahdessa vaiheessa_. Testien ensimmäisen vaiheen, usein nimeltään _commit buildin_ läpimeno antaa kehittäjälle riittävän varmuuden pushata uusi koodi versionhallintaan. CI-palvelimella suoritetaan sitten myös hitaammat testit sisältävä _secondary build_.

Monimutkaisemmissa tilanteissa testaus voidaan jakaa vieläkin useampaan vaiheeseen. Sovellukselle saatetaan tehdä esim. suuren kuormituksen sietoa mittaavia testejä, joiden suorituksessa kestää useita tunteja. Tällaisia testejä ei ole missään nimessä tarkoituksenmukaista suorittaa jokaisen versionhallintaan tapahtuvan koodin muutoksen (eli commitin) yhteydessä, vaan esimerkiksi kerran vuorokaudessa.

Ensimmäisen viikon laskareissa käytetty [GitHub Actions](https://github.com/features/actions) on tällä hetkellä suosituin SaaS-palveluna eli pilvipohjainen CI-ratkaisu. Muita suosittuja vaihtoehtoja ovat esim. [GitLab CI/CD](https://docs.gitlab.com/ci/) ja [CircleCI](https://circleci.com). Eräs SaaS-palveluina toimivien CI-ratkaisujen suurista eduista on se, että tarvetta oman CI-palvelimen asentamiselle ja ylläpitämiselle ei ole.

GitHub Actionsia ja CircleCI:tä vanhempi [Jenkins](https://www.jenkins.io/) on edelleen laajasti käytetty erityisesti yritysten omissa ympäristöissä. Jenkins asennetaan yleensä omalle palvelimelle.

### Jatkuvan integraation määritelmä

Palataan vielä siihen mitä jatkuva integraatio menetelmän [pioneerien](https://martinfowler.com/articles/continuousIntegration.html) mukaan oikeastaan tarkoittaa. Jatkuvan integraation tekemiseen _ei riitä_ että joku on konfiguroinut tiimille CI-palvelimen. Jotta tiimin voidaan sanoa tekevän jatkuvaa integraatiota, tulee sovelluskehittäjien todellakin synkronoida tekemänsä koodi mahdollisimman usein (vähintään päivittäin) yhteisen keskitetyn repositorion koodin kanssa. Tämä taas tarkoittaa sitä, että esimerkiksi jokaisen aamun alussa kaikilla sovelluskehittäjillä tulisi olla päivän työnsä lähtökohtana _sama koodi_. Kuten jokainen tiimissä sovelluskehitystä tehnyt tietää, koodin päivittäinen synkronointi ei aina ole helppoa, vaan vaatii systemaattista ja kurinalaista työskentelyä.

Nykyään monin paikoin käytössä oleva tapa käyttää useiden päivien tai jopa viikkojen ikäisiä [feature branchejä](https://martinfowler.com/bliki/FeatureBranch.html), eli jokaiselle uudelle toiminnallisuudelle tarkoitettuja omia versionhallinnan haaroja tarkoittaa oikeastaan jo lähtökohtaisesti sitä, että tiimi [ei harjoita jatkuvaa integraatiota](https://www.innoq.com/en/blog/continuous-integration-contradicts-feature-branches/). Palaamme asiaan [myöhemmin](/osa3/#trunk-based-development) tässä osassa.

## Jatkuva toimittaminen ja toimitusvalmius

Jatkuvaa integraatiota on viety pidemmälle. Nykyään integraatioprosessiin kuuluu tyypillisesti myös automaattinen "deployaus", jossa käännetty ja testattu koodi siirretään automatisoidusti suoritettavaksi niin sanotulle staging- eli testipalvelimelle.

Staging-palvelin on ympäristö, joka on konfiguraatioiden sekä sovelluksessa käsiteltävän datan (käytännössä siis tietokannan sisällön) osalta mahdollisimman lähellä varsinaista tuotantoympäristöä. Tuotannon henkilötietoja ei kuitenkaan pidä kopioida sellaisenaan testiympäristöihin, sillä se on ristiriidassa EU:n tietosuoja-asetuksen (GDPR) kanssa. Testidata muodostetaan sen sijaan esim. anonymisoimalla tuotantodata tai generoimalla realistista synteettistä dataa. Kun ohjelmiston uusi versio on viety staging-palvelimelle, suoritetaan sille hyväksymistestaus. Nämä testit ovat lähinnä järjestelmätason testejä, jotka varmistavat, että sovellus toimii käyttäjän haluamalla tavalla mahdollisimman tuotannon kaltaisessa ympäristössä.

Hyväksymistestauksen jälkeen uusi versio voidaan siirtää tuotantopalvelimelle, eli loppukäyttäjien käyttöön.
Parhaassa tapauksessa myös staging-ympäristössä tehtävät hyväksymistestit ovat automatisoituja. Tällöin ohjelmisto kulkee koko CI/CD-pipelinen läpi automaattisesti: ensin sovelluskehittäjän koneelta CI-palvelimelle, sieltä staging-ympäristöön ja lopulta tuotantoon. Termillä _CI/CD-pipeline_ (tai _CI/CD-putki_, engl. CI/CD pipeline) tarkoitetaan niitä ohjelman käännöksen, testauksen ja muun laadunhallinnan vaiheita, joiden läpikäymistä edellytetään, että ohjelma saadaan siirrettyä tuotantoympäristöön loppukäyttäjien käyttöön. Nimi tulee siitä, että pipeline toteuttaa jatkuvan integraation (CI) lisäksi alempana esiteltävän jatkuvan toimitusvalmiuden tai jatkuvan toimittamisen (CD). Jatkuvan toimittamisen kirjallisuudessa samasta asiasta käytetään alkuperäistä nimitystä _deployment pipeline_.

Jokainen sovelluskehittäjän commit kulkee CI/CD-pipelinen eli käsitteellisen "liukuhihnan" läpi

- CI-palvelin suorittaa commitille staattisen analyysin (esim. Pylintiä hyödyntäen) ja joukon testejä 
- seuraavassa vaiheessa commitin aikaansaama sovelluksen uusi versio siirtyy staging-ympäristöön
- staging-ympäristössä sovelluksen uudelle versiolle suoritetaan lisää testejä
- lopulta commit siirtyy tuotantoympäristöön

![]({{ "/images/pipeline.png" | relative_url }}){:height="240px" }

Käytännöstä, jossa jokainen CI:n läpäisevä ohjelmiston commit, eli versionhallintaan pushattu versio viedään automatisoidusti staging-palvelimelle ja siellä tapahtuvan automatisoidun hyväksymistestauksen jälkeen tuotantoon, nimitetään _jatkuvaksi toimittamiseksi_ (engl. continuous deployment).

On olemassa tilanteita, jossa jokaista commitia ei haluta viedä automaattisesti tuotantoon. Jos viimeinen vaihe, eli tuotantoon vieminen tapahtuukin ainoastaan ihmisen toimesta nappia painamalla tai skripti suorittamalla, puhutaan _jatkuvasta toimitusvalmiudesta_, (engl. continuous delivery).

Erityisesti suuren kokoluokan web-palveluissa (esim. Google, Amazon, Netflix, Meta) on jo pitkään suosittu tyyliä, jossa ohjelmistosta julkaistaan uusi versio tuotantoon jopa kymmeniä tai satoja kertoja päivässä. [DORA-tutkimuksessa](https://dora.dev/guides/dora-metrics-four-keys/) parhaiten suoriutuvat organisaatiot vievät muutoksia tuotantoon tarpeen mukaan, usein useita kertoja päivässä. Suomessa tätä käytäntöä harjoittaa mm. monia TKT:n opiskelijoitakin työllistävä [Smartly](https://www.smartly.io/).

## Tutkiva testaaminen

Jotta järjestelmä saadaan niin virheettömäksi, että se voidaan laittaa tuotantoon, on testaus suoritettava erittäin perusteellisesti. Perinteinen tapa järjestelmätestauksen suorittamiseen on perustunut ennen testausta laadittuun perinpohjaiseen testaussuunnitelmaan. Jokaisesta testistä on kirjattu testisyötteet ja odotettu tulos. Testauksen tuloksen kontrolloiminen on suoritettu vertaamalla järjestelmän toimintaa testitapaukseen kirjattuun odotettuun tulokseen.

Automatisoitujen hyväksymistestien luonne on täsmälleen samanlainen, jokaisen testin syötteet sekä odotetut tulokset ovat tarkkaan etukäteen kiinnitettyjä. Jos testaus tapahtuu pelkästään etukäteen mietittyjen testien avulla, ovat ne kuinka tahansa tarkkaan harkittuja, ei kaikkia yllättäviä tilanteita osata ennakoida.

Hyvät testaajat ovat kautta aikojen tehneet "virallisen" dokumentoidun testauksen lisäksi epävirallista "ad hoc"-testausta. Sittemmin "ad hoc"-testaus on saanut virallisen aseman, ja sen strukturoitua muotoa kutsutaan nimellä _tutkiva testaaminen_ (engl. exploratory testing).

Käsitteen lanseerasi Cem Kaner 1980-luvulla, ja sen käyttöä on myöhemmin kehittänyt erityisesti James Bach, joka [määrittelee](https://en.wikipedia.org/wiki/Exploratory_testing) termin seuraavasti

> _exploratory testing is simultaneous learning, test design and test execution_

Ideana on, että testaaja ohjaa toimintaansa suorittamiensa testien ohjelmistossa aiheuttaman reaktion perusteella. Testitapauksia ei suunnitella kattavasti etukäteen, sen sijaan testaaja pyrkii kokemuksensa ja suorittamiensa testien sekä kokeilujen perusteella löytämään järjestelmästä virheitä.

Tutkiva testaus ei kuitenkaan etene täysin sattumanvaraisesti, kullekin testisessiolle asetetaan jonkinlainen tavoite, eli mitä osaa tai toiminnallisuuksia sovelluksesta on tarkoitus tutkia ja minkälaisia virheitä tarkoitus etsiä.

Ketterässä ohjelmistotuotannossa tavoite voi hyvin jäsentyä yhden tai useamman user storyn määrittelemän toiminnallisuuden ympärille. Esimerkiksi verkkokaupassa voitaisiin testata ostosten lisäystä ja poistoa ostoskorista.

Tutkivassa testauksessa keskeistä on kaikkien testattavassa ohjelmistossa tapahtuvien seikkojen havainnointi. Normaaleissa etukäteen määritellyissä testeissähän havainnoidaan ainoastaan reagoiko järjestelmä odotetulla, ennakkoon määritellyllä tavalla. Tutkivassa testaamisessa kiinnitetään huomio myös varsinaisen testattavan toiminnallisuuden ulkopuolisiin asioihin.

Esimerkiksi jos huomattaisiin selaimen osoiterivillä URL
https://kauppa.example.com/ostoskori?id=10 voitaisiin yrittää muuttaa käsin ostoskorin id:tä ja yrittää saada järjestelmä epästabiiliin tilaan.

Tutkiva testaaminen sopii hyvin erityisesti _tietoturvan_ testaamiseen. Automaattiset haavoittuvuusskannerit löytävät tunnettuja ongelmatyyppejä, mutta esimerkiksi pääsy toisen käyttäjän tietoihin edellä kuvatun id:n muuttamisen kaltaisella tavalla, sovelluslogiikan väärinkäyttö tai erilaiset injektiohyökkäykset (esim. SQL- ja JavaScript-injektiot) löytyvät usein vasta, kun testaaja tutkii järjestelmää hyökkääjän silmin. Tietoturvatestaajien tekemä [penetraatiotestaus](https://en.wikipedia.org/wiki/Penetration_test) onkin pitkälti tutkivaa testaamista.

Toinen hyvä esimerkki on _saavutettavuuden_ testaaminen. Automaattiset työkalut, kuten [axe](https://www.deque.com/axe/) tai selainten Lighthouse, löytävät vain osan saavutettavuusongelmista, esimerkiksi puuttuvat kuvien tekstivastineet tai liian heikot värikontrastit. Sen sijaan esimerkiksi sitä, pystyykö sovelluksen käyttämään pelkällä näppäimistöllä tai ruudunlukijalla järkevästi, ei voi selvittää muuten kuin kokeilemalla.

Tutkivan testaamisen avulla löydettyjen virheiden toistuminen jatkossa kannattaa eliminoida lisäämällä ohjelmalle sopivat automaattiset regressiotestit. Tutkivaa testaamista ei siis kannata käyttää regressiotestauksen menetelmänä, vaan sen avulla kannattaa ensisijaisesti testata uusia ominaisuuksia, jotka on toteutettu sprintin aikana.

Tutkiva testaaminen siis ei missään tapauksessa ole vaihtoehto normaaleille tarkkaan etukäteen määritellyille ja automatisoiduille testeille, vaan niitä täydentävä testauksen muoto.

## Tuotannossa tapahtuva testaaminen ja laadunhallinta

Perinteisesti on ajateltu, että ohjelmiston laadunhallintaan liittyvä testaus tulisi suorittaa ennen kuin ohjelmisto tai sen uudet toiminnallisuudet otetaan käyttöön eli viedään tuotantoympäristöön. Erityisesti web-sovellusten kehityksessä osa laadunhallinnasta tapahtuu nykyään monitoroimalla tuotannossa olevaa ohjelmistoa.

![Laadunhallinta ennen tuotantoon vientiä ja tuotannossa]({{ "/images/3-13.svg" | relative_url }})

### Blue-green-deployment

Eräs tuotannossa tapahtuvan testaamisen tekniikka on [blue-green-deployment](https://martinfowler.com/bliki/BlueGreenDeployment.html), missä periaatteena on ylläpitää rinnakkain kahta tuotantoympäristöä (tai palvelinta), joista käytetään usein nimiä blue ja green.

Tuotantoympäristöistä vain toinen on ohjelmiston käyttäjien aktiivisessa käytössä. Käyttäjien ja tuotantopalvelinten välissä oleva komponentti, esimerkiksi ns. [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy) ohjaa käyttäjien liikenteen aktiivisena olevaan ympäristöön.

Kun järjestelmään toteutetaan uusi ominaisuus, viedään se ensin passiivisena olevaan ympäristöön.

![Blue-green-deployment: reverse proxy ohjaa kaikki käyttäjät aktiiviseen ympäristöön, uusi versio testataan passiivisessa]({{ "/images/3-14.svg" | relative_url }})

Passiiviselle, uuden ominaisuuden sisältämälle ympäristölle voidaan sitten tehdä erilaisia testejä, esim. smoke testejä ja muita automatisoituja järjestelmätason testejä, ennen kuin käyttäjien liikenne ohjataan sinne. Uutta versiota voidaan kokeilla myös oikealla kuormalla kopioimalla siihen osa käyttäjien pyynnöistä niin, että käyttäjät saavat vastauksensa edelleen vanhasta versiosta. Tästä käytetään nimitystä [dark launching](https://martinfowler.com/bliki/DarkLaunching.html).

Kun uuden ominaisuuden sisältävän passiivisen ympäristön todetaan toimivan ongelmattomasti, voidaan palvelinten rooli vaihtaa ja uuden ominaisuuden sisältämästä palvelimesta tulee uusi aktiivinen tuotantoympäristö. Aktiivisen tuotantoympäristön vaihto tapahtuu määrittelemällä reverse proxy ohjaamaan liikenne uudelle palvelimelle.

Jos uuden ominaisuuden sisältävässä versiossa havaitaan aktivoinnin jälkeen jotain ongelmia, on mahdollista suorittaa erittäin nopeasti _rollback-operaatio_, eli vaihtaa vanha versio jälleen aktiiviseksi.

On tarkoituksenmukaista, että kaikki blue-green-deploymentiin liittyvät testit, niiden tulosten varmistaminen, tuotantoympäristön vaihto ja mahdollinen rollback tapahtuvat automatisoidusti.

### Canary release

Blue-green-deploymentin hieman pidemmälle viedyssä versiossa [canary-releasessa](https://martinfowler.com/bliki/CanaryRelease.html) uuden ominaisuuden sisältävään ympäristöön ohjataan osa, esim. 5% järjestelmän käyttäjistä:

![Canary release: 95 % käyttäjistä ohjataan vanhaan ja 5 % uuteen versioon]({{ "/images/3-15.svg" | relative_url }})

Uuden ominaisuuden sisältämää versiota monitoroidaan aktiivisesti ja jos ongelmia ei ilmene, vähitellen kaikki liikenne ohjataan uuteen versioon. Kuten blue-green-deploymentin tapauksessa, ongelmatilanteissa palautetaan käyttäjät aiempaan, toimivaksi todettuun versioon.

Uuden version toimivaksi varmistaminen siis perustuu _järjestelmän monitorointiin_. Jos kyseessä olisi esim. sosiaalisen median palvelu, monitoroinnissa voitaisiin tarkastella esim.:

- palvelun muistin ja prosessoriajan kulutusta sekä verkkoliikenteen määrää
- sovelluksen eri sivujen vasteaikoja eli latautumiseen menevää aikaa
- kirjautuneiden käyttäjien määrää
- luettujen ja lähetettyjen viestien määriä per käyttäjä
- kirjautuneen käyttäjän sovelluksessa viettämää aikaa

Monitoroinnissa tulee palvelimen yleisen toimivuuden lisäksi seurata
_käyttäjätason metriikoita_ (engl. business level metrics). Jos niissä huomataan eroavuuksia aiempaan, esim. kirjautuneet käyttäjät eivät lähetä keskimäärin samaa määrää viestejä kuin aiemmin, voidaan olettaa, että sovelluksen uudessa versiossa saattaa olla joku ongelma. Tällaisessa tilanteessa saatetaan tehdä rollback vanhaan versioon ja analysoida vikaa tarkemmin.

Pelkkä ennalta valittujen mittareiden seuraaminen kertoo, _että_ jotain on vialla, mutta ei välttämättä _miksi_. Siksi puhutaan nykyään usein [havainnoitavuudesta](https://opentelemetry.io/docs/concepts/observability-primer/) (engl. observability): sovellus tuottaa lokeja, metriikoita ja pyyntöjen kulkua palveluiden läpi kuvaavia jälkiä (engl. traces) niin, että myös ennalta arvaamattomien ongelmien syihin päästään käsiksi. Näiden tuottamiseen on vakiintunut avoin standardi [OpenTelemetry](https://opentelemetry.io/).

Katsotaan esimerkkinä muutamaa työkalua, joilla seurataan Helsingin yliopiston kurssipalautejärjestelmän Norpan toimintaa tuotannossa. Sovelluksen lokit kerätään keskitettyyn paikkaan, josta niitä on helppo hakea ja tarkastella. Norpan lokit menevät [Graylogiin](https://graylog.org/), josta nähdään esim. sovellukselle tehdyt pyynnöt ja niiden vasteajat:

![Graylogin hakunäkymä: pylväskaavio Norpan lokiviestien määrästä vuorokauden ajalta ja lista yksittäisistä pyynnöistä vasteaikoineen]({{ "/images/graylog.png" | relative_url }}){:height="450px" }

Lokeista ja metriikoista voidaan koostaa kojelautoja (engl. dashboard), joista järjestelmän tila näkyy yhdellä silmäyksellä. Tähän käytetään usein [Grafanaa](https://grafana.com/). Norpan kojelaudalla on palvelimen toimintaa kuvaavien lukujen, kuten pyyntöjen ja virheiden määrän sekä vasteaikojen, lisäksi myös käyttäjätason metriikoita, esim. annettujen palautteiden määrä:

![Grafanan kojelauta: Norpan vuorokauden pyyntöjen, kävijöiden, annettujen palautteiden ja virheiden määrät sekä kuvaajia opiskelijoiden aktiivisuudesta]({{ "/images/grafana.png" | relative_url }}){:height="350px" }

Sovelluksessa tapahtuvat virheet kannattaa kerätä talteen automaattisesti, sillä käyttäjät raportoivat kohtaamistaan virheistä vain harvoin. [Sentry](https://sentry.io/) kokoaa virheet yhteen paikkaan, ryhmittelee saman virheen toistumiset ja lähettää uusista virheistä hälytyksen, Norpan tapauksessa kehitystiimin Slack-kanavalle:

![Slack-kanava, jolle Sentry on lähettänyt ilmoituksia Norpassa tapahtuneista virheistä]({{ "/images/sentry.png" | relative_url }}){:height="450px" }

Yksittäisestä virheestä nähdään stack trace sekä tietoja tilanteesta, jossa virhe tapahtui, kuten käyttäjä, selain ja käytössä ollut sovelluksen versio. Virheen syy on näin usein selvitettävissä ilman, että sitä tarvitsee yrittää toistaa itse:

![Sentryn näkymä yksittäisestä virheestä: virheilmoitus, käyttäjän selain ja laite sekä stack trace]({{ "/images/sentry2.png" | relative_url }}){:height="450px" }

Monitoroinnin tavoitteet kannattaa määritellä etukäteen. Googlen kehittämässä Site Reliability Engineering -mallissa palvelulle asetetaan [palvelutasotavoitteita](https://sre.google/sre-book/service-level-objectives/) (engl. service level objective, SLO), esimerkiksi "99,9 % pyynnöistä onnistuu ja 95 % vastataan alle 300 millisekunnissa". Canary releasessa uusi versio voidaan perua automaattisesti, jos se alkaa rikkoa näitä tavoitteita.

SLO:n avulla määritellään myös _virhebudjetti_ (engl. [error budget](https://sre.google/sre-book/embracing-risk/)). Jos tavoitteena on, että 99,9 % pyynnöistä onnistuu, saa 0,1 % pyynnöistä epäonnistua. Niin kauan kuin budjettia on jäljellä, tiimi voi viedä uusia ominaisuuksia tuotantoon normaalisti. Jos budjetti kuluu loppuun, painopiste siirretään [sovitusti](https://sre.google/workbook/error-budget-policy/) uusista ominaisuuksista luotettavuuden parantamiseen. Virhebudjetti tekee näin näkyväksi nopeuden ja vakauden välisen tasapainon, ja siitä sovitaan yhdessä kehittäjien ja liiketoiminnan kesken.

Kun tuotannossa sattuu vakava häiriö, sen jälkeen tehdään yleensä _jälkianalyysi_ (engl. postmortem). Siinä selvitetään, mitä tapahtui, miksi ja miten vastaava estetään jatkossa. Olennaista on, että analyysi on [syyllistämätön](https://sre.google/sre-book/postmortem-culture/) (engl. blameless): virheet nähdään järjestelmän ja prosessien ongelmina eikä yksittäisten ihmisten epäonnistumisina. Jos virheistä rangaistaan, niitä aletaan piilotella, eikä organisaatio opi niistä. Ajattelu on sama kuin tämän osan lopussa esiteltävässä tavoitteisiin perustuvassa organisaatiokulttuurissa ja osassa 1 käsitellyssä [psykologisessa turvallisuudessa](/osa1#psykologinen-turvallisuus).

Myös canary releasejen yhteydessä testauksen ja kaiken tuotantoon vientiin liittyvän on syytä tapahtua automatisoidusti.

Nimi canary release periytyy kaivostyöläisten tavasta käyttää kanarialintuja tutkimaan sitä onko kaivoksessa myrkyllisiä kaasuja: jos kaivokseen viety lintu ei kuole, ilma on turvallista.

### Tuotannossa testaaminen ja tietokanta

Edellisissä kuvissa oli merkitty järjestelmän vanhalle ja uudelle versiolle erillinen tietokanta.

Tilanne ei yleensä ole tämä ja erityisesti canary releasejen yhteydessä järjestelmän molemmat versiot käyttävät yleensä samaa tietokantaa:

![Canary release, jossa vanha ja uusi versio käyttävät samaa tietokantaa]({{ "/images/3-16.svg" | relative_url }})

Tämä taas asettaa haasteita, jos järjestelmään toteutetut uudet ominaisuudet edellyttävät muutoksia tietokannan skeemaan, sillä canary releasejen yhteydessä tarvitaan usein yhtä aikaa sekä tietokannan uutta että vanhaa versiota.

Tavallinen ratkaisu on tehdä skeemamuutos vaiheittain niin sanotulla [expand/contract](https://martinfowler.com/bliki/ParallelChange.html)-menetelmällä (myös parallel change). Jos esimerkiksi sarake _nimi_ halutaan jakaa sarakkeiksi _etunimi_ ja _sukunimi_, ensin lisätään uudet sarakkeet vanhan rinnalle (expand), ja sovellus kirjoittaa tiedon molempiin. Kun kaikki sovelluksen käytössä olevat versiot käyttävät uusia sarakkeita, vanha sarake poistetaan (contract). Näin sekä vanha että uusi versio toimivat jokaisessa vaiheessa, ja muutoksen voi tarvittaessa perua.

Jos järjestelmän uusi ja vanha versio joutuvat jostain syystä käyttämään eri tietokantaa, täytyy kantojen tila synkronoida, jotta järjestelmien vaihtaminen onnistuu saumattomasti. Yhteen kantaan sovelluksen tekemät päivitykset on siis tavalla tai toisella tehtävä myös toiseen, kenties skeemaltaan jo muuttuneeseen kantaan.

### Feature flag

Canary releasea havainnollistavassa kuvassa järjestelmän uusi ja vanha versio näytettiin erillisinä palvelimina. Sama voidaan toteuttaa myös käyttäen yksittäistä palvelinta ns. [feature flageja](https://martinfowler.com/articles/feature-toggles.html) hyödyntämällä. Sama asia kulkee myös nimillä feature toggle, conditional feature ja config flag. Feature flag on nykyään yleisin nimitys, jota käyttää esim. avoin [OpenFeature](https://openfeature.dev/)-standardi.

Feature flagien periaate on erittäin yksinkertainen. Koodiin laitetaan ehtolauseita, joiden avulla osa liikenteestä ohjataan vanhan toteutuksen sijaan uuteen laadunhallinnan alla olevaan toteutukseen.

Esimerkiksi sosiaalisen median palvelussa voitaisiin käyttäjälle näytettävien uutisten listaan asettaa feature flag, jonka avulla tietyin perustein valituille käyttäjille näytettäisiinkin uuden algoritmin perusteella generoitu lista uutisia:

```python
def recommended_news_generator(user):
    if is_in_canary_release(user):
        return experimental_recommendation_algorithm(user)
    else:
        return recommendation_algorithm(user)
```

Osassa 2 [Lean-startup](/osa2/#kokeileva-vaatimusmäärittely-lean-startup)-menetelmän yhteydessä mainittu A/B-testaus toteutetaan yleensä feature flagien avulla.

Feature flagin avulla uusi ominaisuus voidaan myös julkaista vaiheittain. Normaaleille käyttäjille feature flag palauttaa vanhan version, mutta sovelluskehittäjät ja testaajat voivat valita, kumman version se palauttaa. Kun ominaisuus on valmis testattavaksi laajemmalla joukolla, se on mahdollista julkaista feature flagin avulla, esim. kehittäjäyrityksen omaan käyttöön ja tämän jälkeen osalle käyttäjistä canary releasena. Lopulta feature flag ja vanha toteutus voidaan poistaa koodista.

Suuret internetpalvelut kuten Meta, Netflix, Google ja GitHub soveltavat laajalti canary releaseihin ja feature flageihin perustuvaa kehitysmallia. Esimerkiksi GitHub [kertoo](https://github.blog/engineering/infrastructure/ship-code-faster-safer-feature-flags/) julkaisevansa lähes kaikki uudet ominaisuudet feature flagien takana.

### Trunk based development

Yleinen tapa kehittää uusia ominaisuuksia ovat [feature branchit](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow). Kyseessä on käytäntö, jossa uudet ominaisuudet, esimerkiksi user storyn vaatima toiminnallisuus toteutetaan ensin omaan versionhallinnan haaraansa (branch) ja ominaisuuden valmistuttua haara mergetään pääkehityshaaraan (esim. main-haaraan).

![Feature branchit: ominaisuudet feature-x ja feature-z toteutetaan lyhyissä haaroissa, jotka mergetään nopeasti main-haaraan, feature-y taas pitkäikäisessä haarassa, joka mergetään vasta paljon myöhemmin]({{ "/images/3-40.png" | relative_url }})

Feature branchit ovat yleinen käytäntö, mutta pitkäikäisinä ne johtavat helposti pahoihin merge-konflikteihin.

Seurauksena pienimuotoinen integraatiohelvetti, _merge hell_ ja kehitystiimin normipäivä erityisesti sprintin lopussa alkaa muistuttaa seuraavaa

![]({{ "/images/3-18.png" | relative_url }}){:height="80px" }

Mitä pidempään haara elää erillään päähaarasta, sitä enemmän päähaaraan ehtii kertyä muiden tekemiä muutoksia, ja sitä työläämpi merge lopulta on. Jos haarat sen sijaan ovat lyhytikäisiä ja ne mergetään päähaaraan useita kertoja päivässä, kukin merge on pieni ja mahdolliset konfliktit helppoja korjata:

![Pitkäikäiset haarat johtavat merge-konflikteihin, lyhytikäiset haarat mergetään päähaaraan useita kertoja päivässä]({{ "/images/3-39.png" | relative_url }})

Vaihtoehtona tälle on [trunk based development](https://trunkbaseddevelopment.com/), jossa pitkäikäisiä feature brancheja ei käytetä ollenkaan.

Kaikki muutokset tehdään suoraan pääkehityshaaraan, josta käytetään nimitystä _trunk_. Nimi tulee puun rungosta (engl. trunk), josta haarat (engl. branch) lähtevät. Termi on peräisin vanhemmista versionhallintajärjestelmistä, kuten Subversionista, jossa päähaaran nimi oli tavallisesti _trunk_. Gitissä pääkehityshaara voi olla _main_ tai  jokin muu erillinen branch käytännöistä riippuen. Ohjelmiston kustakin julkaistusta versiosta saatetaan tarvittaessa tehdä oma _release branch_. Release branchiin ei kehitetä uutta toiminnallisuutta. Jos julkaistusta versiosta löytyy virhe, korjaus tehdään ensin trunkiin ja poimitaan sieltä release branchiin (engl. cherry-pick), jonka jälkeen korjattu versio voidaan julkaista.

![Trunk based development: pienet muutokset tehdään suoraan trunkiin tai lyhytikäisissä haaroissa, julkaisuja varten tehdään release brancheja, joihin virheiden korjaukset poimitaan trunkista]({{ "/images/3-32.svg" | relative_url }})

Trunk-pohjainen kehitys pakottaa sovelluskehittäjät tekemään pieniä, nopeasti päähaaraan mergettäviä muutoksia. Se yhdistetään usein [feature flageihin](/osa3/#feature-flag): sen sijaan, että uusi ominaisuus toteutettaisiin omaan haaraansa ja mergettäisiin pääkehityshaaraan vasta valmistuttuaan, se tehdään suoraan pääkehityshaaraan mutta piilotetaan käyttäjiltä feature flagilla. Näin puolivalmiitakin ominaisuuksia voidaan viedä tuotantoympäristöön ilman sovelluksen olemassa olevan toiminnallisuuden sotkemista.

Trunk-pohjainen kehitys ei välttämättä tarkoita, että jokainen commit tehtäisiin suoraan pääkehityshaaraan. Yleinen käytäntö on käyttää _lyhytikäisiä_ haaroja: muutos tehdään omaan haaraansa, siitä avataan pull request katselmointia varten, ja haara mergetään päähaaraan viimeistään vuorokauden kuluessa. Näin pull requestien tarjoama katselmointi ja jatkuva integraatio sopivat yhteen. [DORA-tutkimuksen](https://dora.dev/capabilities/trunk-based-development/) mukaan parempaan toimituskykyyn liittyy, että haarat mergetään päähaaraan vähintään kerran päivässä. Tämä edellyttää, että työ pilkotaan pieniksi muutoksiksi ja että katselmointi tapahtuu nopeasti.

Trunk-pohjainen kehitysmalli edellyttää sovelluskehittäjiltä erityistä kuria ja systemaattisuutta. Feature brancheihin perustuva työskentely onkin aloittelijoiden tai vähemmän kurinalaisten kehittäjien kanssa turvallisempi toimintatapa kaikista ongelmistaan huolimatta. Feature flagien holtiton käyttö voi johtaa feature flag -helvettiin, joten suunnittelua ja systemaattisuutta todellakin tarvitaan.

Trunk-pohjaista kehitysmallia noudattavat monet maailman suurimmista internetpalveluista, esim. Google, Meta ja Netflix.

## DevOps

Jatkuvan toimitusvalmiuden (Continuous delivery), jatkuvan toimittamisen (Continuous deployment) ja tuotannossa testaamisen soveltaminen ei useimmiten ole ollenkaan suoraviivaista.

Perinteisesti yrityksissä on ollut tarkka erottelu sovelluskehittäjien (developers, dev) ja palvelinympäristöistä vastaavien järjestelmäylläpitäjien (operations, ops) välillä. On erittäin tavallista, että sovelluskehittäjät eivät pääse edes kirjautumaan tuotantopalvelimille ja sovellusten tuotantoon vieminen sekä esim. tuotantotietokantaan tehtävät skeeman päivitykset tapahtuvat ainoastaan ylläpitäjien toimesta.

Tällaisessa ympäristössä esim. jatkuvan toimittamisen harjoittaminen on lähes mahdotonta, tilanne ajautuu helposti siihen, että uusia versioita voidaan viedä tuotantopalvelimelle vain harvoin, esimerkiksi ainoastaan 4 kertaa vuodessa.

Joustavammat toimintamallit uusien ominaisuuksien tuotantoon viemisessä vaativatkin täysin erilaista kulttuuria, sellaista, missä kehittäjät (dev) ja ylläpito (ops) työskentelevät tiiviissä yhteistyössä. Esim. sovelluskehittäjille tulee antaa tarvittava pääsy tuotantopalvelimelle tai Scrum-tiimiin tulee sijoittaa palvelinten ylläpidosta ja operoinnista huolehtivia ihmisiä. Toimintamallista, jossa kehittäjät ja ylläpitäjät, eli _dev-_ ja _ops-ihmiset_, työskentelevät tiiviisti yhdessä käytetään nimitystä [DevOps](https://en.wikipedia.org/wiki/DevOps).

DevOps on termi, joka on nykyään laajalti esillä. Esimerkiksi työpaikkailmoituksissa voidaan arvostaa DevOps-taitoja tai etsiä ihmistä DevOps-tiimiin. On myös myynnissä mitä erilaisimpia DevOps-työkaluja. On kuitenkin jossain määrin epäselvää mitä kukin tarkoittaa termillä DevOps.

Suurin osa (järkevistä) määritelmistä tarkoittaa DevOpsilla nimenomaan kehittäjien ja järjestelmäylläpidon yhteistä työnteon ja kommunikaation tapaa, jonka pyrkimyksenä on tehdä sovelluskehityksen aikaansaannosten käyttöönotto mahdollisimman sujuvaksi. Tämän takia onkin hyvä puhua DevOps-kulttuurista.

On olemassa joukko käsitteellisiä ja teknisiä työkaluja, jotka usein liitetään DevOps-tyyliseen työskentelyyn, esim.

- automatisoitu testaus
- jatkuva toimittaminen (continuous deployment)
- laskenta- ja tallennuskapasiteetin virtualisointi
- kontainerisointi (docker)
- infrastructure as code
- pilvipalveluna toimivat palvelimet ja sovellusympäristöt (PaaS, IaaS, SaaS)

Monet edellisistä ovat kypsyneet 2010-luvulla ja tehneet DevOpsin soveltamisesta helpompaa.

Eräs tärkeimmistä DevOps:ia mahdollistavista asioista on ollut siirtyminen yhä enenevässä määrin käyttämään fyysisten palvelinten sijaan virtuaalisia ja pilvessä toimivia palvelimia. Pikkuhiljaa myös "palvelinrautaa" on ruvettu määrittelemään koodin avulla käsiteltävien konfiguraatiotiedostojen kautta. Englanniksi tästä ilmiöstä käytetään nimitystä [infrastructure as code](https://en.wikipedia.org/wiki/Infrastructure_as_code).

Palvelinten, tallennuskapasiteetin ja verkon konfiguraatioiden automatisoitu ohjelmallisesti tapahtuva hallinnointi on siis yleistynyt koko ajan. Palvelinten konfiguraatioita voidaan tallettaa versionhallintaan ja jopa testata. Sovelluskehitys ja ylläpito ovat alkaneet muistuttaa enemmän toisiaan kuin vanhoina (huonoina) aikoina. Tämä suuntaus on johtanut siihen, että sovelluskehittäjiltä on ruvettu pikkuhiljaa vaatimaan sellaisia taitoja, jotka olivat aiemmin selkeästi järjestelmäylläpitäjien vastuulla.

Työkalujen käyttöönotto ei kuitenkaan riitä, DevOps:in soveltaminen lähtee pohjimmiltaan kulttuurisista tekijöistä, tiimirakenteista sekä asioiden sallimisesta.

DevOpsin rinnalla puhutaan usein Googlen kehittämästä _Site Reliability Engineeringistä_ (SRE). [Googlen määritelmän](https://sre.google/sre-book/introduction/) mukaan SRE:ssä ylläpitoa tehdään ohjelmistokehityksen keinoin: toistuva manuaalinen työ (engl. toil) automatisoidaan, ja SRE-tiimin työajasta enintään puolet saa kulua operointiin, loppu käytetään järjestelmän luotettavuutta parantavaan kehitystyöhön. SRE:n keskeiset käytännöt, palvelutasotavoitteet, virhebudjetti ja syyllistämättömät jälkianalyysit, esiteltiin jo [canary releasen](#canary-release) yhteydessä. SRE:tä voi pitää yhtenä konkreettisena tapana toteuttaa DevOps-ajattelua, Google itse [kuvaa](https://sre.google/workbook/how-sre-relates/) suhdetta ohjelmoijan termein: _class SRE implements interface DevOps_.

Scrumin ja ketterien menetelmien eräs tärkeimmistä periaatteista on tehdä kehitystiimeistä _cross functional_, eli sellaisia, että ne sisältävät kaiken tietotaidon, joka tarvitaan saamaan user storyt valmiiksi definition of donen määrittelemällä laatutasolla. DevOps onkin eräs keino viedä ketteryyttä vielä askel pitemmälle, mahdollistaa se, että ketterät tiimit ovat todella monitaitoisia ja pystyvät viemään vaivattomasti toteuttamansa uudet toiminnallisuudet tuotantoympäristöön asti sekä jopa testaamaan ja operoimaan niitä tuotannossa.

Eräs parhaista DevOpsin määritelmistä on [Daniel Storin](https://turnoff.us/geek/devops-explained/) käsialaa:

![]({{ "/images/3-19.png" | relative_url }}){:height="750px" }

## Yhteenveto - ketterän testauksen nelikenttä

Ketterän testauksen kenttää voidaan jäsentää ns. testauksen nelikentän (engl. agile testing quadrants) avulla. Kaavio on alun perin Brian Marickin vuonna 2003 esittämä, ja sen ovat tehneet tunnetuksi Lisa Crispin ja Janet Gregory kirjoissaan [Agile Testing](https://agiletester.ca/) ja More Agile Testing (2014). Seuraava kuva on tähän päivään päivitetty versio, joka noudattaa Crispinin ja Gregoryn [uudempaa](https://lisacrispin.com/2024/10/11/the-agile-testing-quadrants/) jäsennystä ja jonka esimerkit on valittu tällä kurssilla käsitellyistä asioista.

![Ketterän testauksen nelikenttä: Q1 yksikkö- ja integraatiotestit, Q2 hyväksymis- ja end-to-end-testit, Q3 tutkiva ja käytettävyystestaus, Q4 suorituskyky- ja tietoturvatestaus]({{ "/images/3-33.svg" | relative_url }})

Testauksen menetelmät jaetaan neljään luokkaan (Q1...Q4) kahden dimension suhteen:

- _liiketoimintanäkökulma vs. teknologianäkökulma_ (engl. business facing vs. technology facing): kohdistuuko testaus käyttäjän kokemaan toiminnallisuuteen vai ohjelmiston sisäisen toiminnan yksityiskohtiin
- _kehitystä ohjaavat vs. tuotetta arvioivat_ (engl. guide development vs. critique the product): ovatko testit sovelluskehittäjien tukena ohjelmointityön aikana vai arvioivatko ne valmista tai lähes valmista tuotetta

Neljännekset vastaavat tämän osan lukuja:

- Q1: [yksikkötestaus](/osa3/#yksikkötestaus), [integraatiotestaus](/osa3/#integraatiotestaus) ja [staattinen analyysi](/osa3/#staattinen-analyysi-pilvessä)
- Q2: [user storyjen testaaminen](/osa3/#user-storyjen-testaaminen), esim. [Robot Framework](/osa3/#robot-framework)
- Q3: [tutkiva testaaminen](/osa3/#tutkiva-testaaminen) ja [vaatimusten validointi](/osa3/#vaatimusten-validointi) käyttäjien kanssa
- Q4: ei-toiminnallisten vaatimusten testaus, esim. suorituskyky, tietoturva ja saavutettavuus

Q1:n ja Q2:n testit ovat pääosin automatisoitavissa, ja ne ajetaan jatkuvan integraation yhteydessä. Q3 on luonteeltaan manuaalista työtä edellyttävää, ja Q4:ssä taas tarvitaan yleensä erikoistuneita työkaluja. Jako ei kuitenkaan ole jyrkkä: esimerkiksi saavutettavuutta voidaan tarkastaa osin automaattisesti, mutta osa ongelmista löytyy vain kokeilemalla.

Kaikilla neljänneksillä on oma roolinsa ja paikkansa ketterässä ohjelmistokehityksessä, ja on pitkälti kontekstisidonnaista missä suhteessa testaukseen ja laadunhallintaan käytettävissä olevat resurssit kannattaa kuhunkin neljännekseen kohdentaa.

Nelikenttä ei kuitenkaan sano mitään siitä, _milloin_ testataan, eikä se tunne [tuotannossa testaamista](/osa3/#tuotannossa-tapahtuva-testaaminen-ja-laadunhallinta). Tähän pyrkii vastaamaan Janet Gregoryn ja Lisa Crispinin uudempi [Holistic Testing](https://agiletester.ca/holistic-testing/) -malli, jossa testaus kulkee mukana koko jatkuvan kehityksen silmukan ajan: ideoinnista ja suunnittelusta toteutukseen, tuotantoon vientiin, tuotannossa olevan sovelluksen havainnointiin ja siitä oppimiseen. Nelikenttä on edelleen käyttökelpoinen työkalu sen jäsentämiseen, _minkälaista_ testausta tarvitaan, ja Holistic Testing taas sen, missä kehityksen vaiheessa testausta tehdään.

## Tieteellinen evidenssi

Edellä esitellyistä jatkuvan toimittamisen ja laadunhallinnan käytänteiden toimivuudesta on runsaasti anekdotaalista evidenssiä ja monista osa-alueista on tehty myös akateemista tutkimusta. Myös se, että erinomaisesti menestyneet organisaatiot kuten Google, Netflix, Amazon ja Meta luottavat näihin käytänteisiin, ja ovat jopa paikoin kehittäneet ne, puhuu niiden puolesta.

Laajimman ja parhaiten dokumentoidun näkemyksen tarjoaa tässä osassa jo useaan otteeseen mainittu [DORA](https://dora.dev/)-tutkimusohjelma (DevOps Research and Assessment). Sen ensimmäisten vuosien 2013–2017 tuloksia, yli 20 000 vastaukseen perustuvaa kyselytutkimusta, raportoi Nicole Forsgrenin, Jez Humblen ja Gene Kimin vuonna 2018 julkaistu kirja
[Accelerate: The Science of Lean Software and DevOps: Building and Scaling High Performing Technology Organizations](https://itrevolution.com/product/accelerate/).

Tutkimustuloksia on julkaistu myös vertaisarvioiduissa julkaisuissa. Tämän osan kannalta oleellisia tuloksia käsittelee esimerkiksi Forsgrenin ja Humblen artikkeli [The Role of Continuous Delivery in IT and Organizational Performance](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=2681909) (2016).

Tutkimuksen tuloksia summaa seuraava kaavio:

![]({{ "/images/3-24.png" | relative_url }}){:height="400px" }

Tutkimuksen ytimessä on selvittää mitkä tekijät vaikuttavat edesauttavasti yrityksen tehokkaaseen toimintaan, kuvassa _organizational performance_. Sitä mitattiin pyytämällä vastaajia arvioimaan asteikolla 1–7, miten organisaatio oli edellisen vuoden aikana suoriutunut tavoitteisiinsa nähden mm. kannattavuuden, markkinaosuuden, tuottavuuden, asiakasmäärän kasvun ja sovellusten laadun osalta.

Kuvan vasemmassa reunassa taas on yrityksien harjoittamia käytänteitä: versionhallinta, testiautomaatio, jatkuva integraatio ja tuotantoonviennin automatisointi, siis "DevOps"-käytänteet, jotka muodostavat [jatkuvan toimitusvalmiuden](/osa3/#jatkuva-toimittaminen-ja-toimitusvalmius) (continuous delivery) ytimen. Myös näiden käyttöä vastaajaorganisaatioissa on mitattu kyselytutkimuksessa asteikolla 1-7.

Kuvan nuolet kertovat, mitkä tekijät tutkimuksessa olivat tilastollisesti yhteydessä toisiinsa. Nuolen vieressä oleva luku (polkukerroin) kertoo yhteyden voimakkuuden: mitä suurempi luvun itseisarvo, sitä vahvempi yhteys. Negatiivinen luku tarkoittaa käänteistä yhteyttä, eli kun toinen kasvaa, toinen pienenee. Tähdet kertovat tuloksen tilastollisesta merkitsevyydestä (\*\*\* tarkoittaa, että p < 0,001). R²-arvo kertoo, kuinka suuren osan tekijän vaihtelusta siihen osoittavat nuolet selittävät.

Kuvasta voi lukea esimerkiksi seuraavat havainnot:

- Testiautomaatio (0,465) ja jatkuva integraatio (0,421) ovat vahvimmin yhteydessä siihen, missä määrin organisaatio pystyy harjoittamaan jatkuvaa toimitusvalmiutta. Tuotantoonviennin automatisoinnin yhteys (0,054) on tässä mallissa yllättävän heikko.
- Jatkuva toimitusvalmius on vahvasti yhteydessä IT-suorituskykyyn (0,507), eli siihen, kuinka nopeasti ja luotettavasti muutoksia saadaan tuotantoon. IT-suorituskyky taas on yhteydessä koko organisaation menestykseen (0,192). Yhteys yrityksen menestykseen on siis välillinen.
- Jatkuva toimitusvalmius vähentää tuotantoonviennin aiheuttamaa tuskaa (engl. deployment pain, −0,681), mikä on kuvan vahvin yhteys. Se vähentää myös epäonnistuneiden muutosten määrää (change failure, −0,243) ja työntekijöiden loppuunpalamista (burnout, −0,180).
- Organisaatiokulttuuri on yhteydessä organisaation menestykseen (0,274) jopa voimakkaammin kuin IT-suorituskyky, ja se on myös vahvimmin loppuunpalamista vähentävä tekijä (−0,463).

Tekniset käytänteet eivät siis ole pelkästään kehittäjien työkaluja, vaan niillä on yhteys sekä organisaation menestykseen että työntekijöiden jaksamiseen. On kuitenkin hyvä huomata, että organisaation menestyksen vaihtelusta malli selittää vain noin 14 % (R² = 0,141). Yrityksen menestykseen vaikuttavat luonnollisesti monet muutkin seikat kuin ohjelmistokehityksen käytänteet.

Yllä oleva kuva on vuonna 2016 ilmestyneestä artikkelista. Tässä vaiheessa Forsgrenin ja kumppaneiden tutkimus keskittyi siihen, miten tekniset DevOps-käytänteet vaikuttavat yrityksen tehokkuuteen.

Sittemmin tutkimuksen fokus on laajennettu myös firman johtamiskäytänteisiin, useimmat näistä liittyvät Lean-filosofiaan, joka on aiheenamme [osassa 5](/osa5/).

On myös identifioitu lisää organisaatioiden tehokkuuteen liittyviä käytänteitä, mm. [trunk based development](/osa3/#trunk-based-development) ja tuotannossa olevan sovelluksen monitorointi. DORA ylläpitää tutkimuksessa tunnistetuista käytänteistä ja kyvykkyyksistä [luetteloa](https://dora.dev/capabilities/), jossa kunkin vaikutukset ja käyttöönotto on kuvattu.

Seuraavassa Accelerate-kirjasta lainattu kuva, joka kokoaa yhteen tutkimuksen tulokset siitä, miten eri käytänteet edesauttavat yrityksen tehokkuutta:

![Accelerate-kirjan tutkimusmalli: lean-tuotekehitys, lean-johtaminen ja jatkuvan toimitusvalmiuden tekniset käytänteet ennustavat ohjelmistotoimituksen suorituskykyä, organisaatiokulttuuria, työtyytyväisyyttä ja organisaation menestystä]({{ "/images/3-26.png" | relative_url }}){:height="500px" }

Nuoli kuvassa tarkoittaa, että tekijä _ennustaa_ (engl. predicts) nuolen kärjessä olevaa tekijää: tutkimusaineistossa havaittiin tilastollisesti merkitsevä yhteys, jonka suunta on kirjoittajien mallin mukainen. Esimerkiksi nuoli jatkuvasta toimitusvalmiudesta (continuous delivery) loppuunpalamiseen (less burnout) tarkoittaa, että organisaatioissa, joissa jatkuvaa toimitusvalmiutta harjoitettiin enemmän, loppuunpalamista esiintyi vähemmän. Kyse ei ole kokeellisesti todistetusta syy-seuraussuhteesta, vaan kyselyaineistoon perustuvasta tilastollisesta mallista. Toisin kuin aiemmassa kuvassa, nuolissa ei ole yhteyden voimakkuutta kertovia lukuja.

Kuva luetaan vasemmalta oikealle. Vasemmalla ovat käytänteet: [lean](/osa5/)-tuotekehitys (esim. työskentely pienissä erissä ja asiakaspalautteen hyödyntäminen), lean-johtaminen (esim. keskeneräisen työn rajoittaminen ja kevyet muutosten hyväksymiskäytännöt) sekä alimpana tässä osassa käsitellyt tekniset käytänteet, kuten testiautomaatio, jatkuva integraatio ja trunk based development. Tekniset käytänteet ennustavat jatkuvaa toimitusvalmiutta, joka puolestaan ennustaa vähäisempää loppuunpalamista, kivuttomampia tuotantoonvientejä ja vähäisempää korjaustyötä (less rework), sekä parempaa organisaatiokulttuuria ja työtyytyväisyyttä. Oikealla ovat lopputulokset: ohjelmistotoimituksen suorituskyky (software delivery performance) ennustaa sekä organisaation taloudellista menestystä (organizational performance) että ei-kaupallisia tavoitteita (noncommercial performance), kuten asiakastyytyväisyyttä ja toiminnan laatua.

Kuvassa on myös yksi taaksepäin osoittava nuoli: ohjelmistotoimituksen suorituskyky ennustaa lean-tuotekehitystä. Vaikutus on siis molempiin suuntiin: kun muutoksia saadaan tuotantoon nopeasti, on helpompi työskennellä pienissä erissä ja kokeilla asioita asiakkaiden kanssa, mikä taas parantaa toimituskykyä.

Kuvan oikeassa yläkulmassa on myös _organisaatiokulttuuri_. Tutkimuksessa kulttuuria mitattiin sosiologi Ron Westrumin mallilla, joka jakaa organisaatiot kolmeen tyyppiin sen mukaan, miten niissä suhtaudutaan tietoon ja epäonnistumisiin:

- _Valtaan perustuvassa_ (engl. pathological) kulttuurissa vallitsee pelko. Tietoa panttaillaan tai vääristellään oman aseman suojaamiseksi, huonojen uutisten tuojia rangaistaan, ja epäonnistumisen jälkeen etsitään syyllistä.
- _Sääntöihin perustuvassa_ (engl. bureaucratic) kulttuurissa osastot suojelevat omaa reviiriään ja toimivat omien sääntöjensä mukaan. Huonoja uutisia ei rangaista, mutta niistä ei myöskään välitetä, ja epäonnistumiset käsitellään sääntöjen mukaisesti.
- _Tavoitteisiin perustuvassa_ (engl. generative) kulttuurissa kaikki keskittyy yhteiseen tavoitteeseen. Tieto kulkee avoimesti, riskit jaetaan, ja epäonnistuminen johtaa sen syiden selvittämiseen.

Tutkimuksessa nimenomaan tavoitteisiin perustuva kulttuuri ennusti sekä parempaa toimituskykyä että työtyytyväisyyttä. Kiinnostavaa on myös se, että kuvan mukaan lean-käytänteet ja jatkuva toimittaminen puolestaan ennustavat parempaa kulttuuria.

Tutkimusta on jatkettu vuosittain, nykyään Googlen yhteydessä toimivan DORA-ryhmän [raportteina](https://dora.dev/research/). Ohjelmistotoimituksen suorituskykyä mitataan ns. [DORA-mittareilla](https://dora.dev/guides/dora-metrics-four-keys/). Alkuperäisiä mittareita oli neljä, ja vuonna 2024 niihin lisättiin viides.

Nopeutta (throughput) kuvaavat

- tuotantoonvientien tiheys (deployment frequency)
- muutoksen läpimenoaika versionhallinnasta tuotantoon (change lead time)
- palautumisaika epäonnistuneesta tuotantoonviennistä (failed deployment recovery time)

Vakautta (instability) kuvaavat

- välitöntä korjausta vaativien tuotantoonvientien osuus (change fail rate)
- tuotannon ongelmien takia tehtyjen suunnittelemattomien tuotantoonvientien osuus (deployment rework rate)

Tutkimuksen keskeinen havainto on, että nopeus ja vakaus eivät ole toistensa vastakohtia: parhaiten suoriutuvat organisaatiot ovat molemmissa hyviä.

Vuoden 2025 raportti [State of AI-assisted Software Development](https://dora.dev/research/2025/dora-report/) keskittyi tekoälyn vaikutuksiin. Siinä luovuttiin aiemmasta organisaatioiden jaosta neljään suoritustasoon (elite, high, medium, low), ja tiimejä kuvataan sen sijaan seitsemänä tiimityyppinä, joiden muodostamisessa on toimituskyvyn lisäksi huomioitu mm. työn kitka ja kuormittuneisuus. Raportin keskeinen johtopäätös on, että tekoäly toimii _vahvistimena_: se korostaa organisaation olemassa olevia vahvuuksia ja heikkouksia. Tekoälyn vaikutuksia käsitellään tarkemmin materiaalissa [Tekoäly ja ohjelmistotuotantoprosessi](/genai/#tekoäly-ja-ohjelmistotuotantoprosessi).

DORA-mittarit kuvaavat ohjelmistotoimituksen suorituskykyä, mutta eivät suoraan sitä, kuinka tuottavia sovelluskehittäjät ovat. Kehittäjien tuottavuutta on usein yritetty mitata yksittäisillä luvuilla, kuten commitien tai koodirivien määrällä, mikä johtaa helposti harhaan. Forsgrenin ja Microsoftin tutkijoiden [SPACE-viitekehys](https://queue.acm.org/detail.cfm?id=3454124) (2021) korostaa, ettei tuottavuutta voi mitata yhdellä mittarilla. Se jakaa tuottavuuden viiteen ulottuvuuteen:

- tyytyväisyys ja hyvinvointi (satisfaction and well-being)
- suorituskyky eli työn tulokset (performance)
- aktiivisuus (activity)
- kommunikaatio ja yhteistyö (communication and collaboration)
- tehokkuus ja työn sujuvuus (efficiency and flow)

Tuottavuuden arvioinnissa suositellaan käytettäväksi useampaa ulottuvuutta yhtä aikaa ja yhdistämään mittausdataan myös kehittäjien omat arviot.

SPACE-viitekehyksen tekijöihin kuuluvat tutkijat ovat myöhemmin tiivistäneet kehittäjien tuottavuuteen vaikuttavat tekijät _kehittäjäkokemukseksi_ (engl. [developer experience, DevEx](https://queue.acm.org/detail.cfm?id=3595878), 2023). Sen kolme ulottuvuutta ovat

- _palautesilmukat_ (engl. feedback loops): kuinka nopeasti kehittäjä saa palautetta esim. testeiltä, CI-palvelimelta ja katselmoinnista
- _kognitiivinen kuorma_ (engl. cognitive load): kuinka paljon ylimääräistä ajattelua työ vaatii esimerkiksi huonosti dokumentoidun koodin tai monimutkaisten työkalujen takia
- _flow-tila_ (engl. flow state): kuinka hyvin kehittäjä pystyy keskittymään työhönsä ilman keskeytyksiä

Ajatus on, että parantamalla näitä kehittäjien kokemia asioita parannetaan samalla tuottavuutta. Moni tämän osan käytänne, kuten nopea CI ja automatisoitu testaus, vaikuttaa suoraan palautesilmukoihin.

Tuloksia tulkittaessa on hyvä muistaa, että ne perustuvat vastaajien omiin arvioihin, ja havaitut yhteydet ovat tilastollisia riippuvuuksia eivätkä suoraan todistettuja syy-seuraussuhteita. Esimerkiksi menestyvillä organisaatioilla voi olla muutenkin paremmat edellytykset ottaa käyttöön hyviä käytäntöjä.

## Loppupäätelmiä testauksesta ja laadunhallinnasta

Tässä luvussa esitettävät asiat ovat osin omia, kokemuksen ja kirjallisuuden perusteella syntyneitä laadunhallintaan liittyviä mielipiteitä.

Ketterissä menetelmissä kantavana teemana on arvon tuottaminen asiakkaalle ja tätä kannattaa käyttää ohjenuorana myös arvioitaessa mitä ja miten paljon projektissa tulisi testata. Testauksella ei ole itseisarvoista merkitystä, mutta testaamattomuus alkaa pian heikentää tuotteen laatua ja hidastaa kehitysnopeutta radikaalisti. Joka tapauksessa testausta ja laadunhallintaa on tehtävä paljon ja toistuvasti, tämän takia testauksen automatisointi on yleensä pidemmällä tähtäimellä kannattavaa.

Testauksen automatisointi ei ole halpaa eikä helppoa. Väärin, väärään aikaan tai väärälle "tasolle" tehdyt automatisoidut testit voivat tuottaa enemmän harmia ja kustannuksia kuin hyötyä, erityisen suuri riski on käyttöliittymän kautta tehtävillä testeillä.

Jos ohjelmistossa on komponentteja, jotka tullaan ehkä poistamaan tai korvaamaan pian, on useimmiten järkevintä olla automatisoimatta niiden testejä. Esimerkiksi osassa 2 esitelty [MVP eli Minimum Viable Product](/osa2/#kokeileva-vaatimusmäärittely-lean-startup) on karsittu toteutus, jonka avulla halutaan nopeasti selvittää, onko jokin ominaisuus ylipäätään käyttäjien kannalta arvokas. Jos MVP:n toteuttama ominaisuus osoittautuu tarpeettomaksi, se poistetaan järjestelmästä. MVP-periaatteella tehty ominaisuus on siis useimmiten viisasta tehdä ilman testien automatisointia.

Ongelmallista kuitenkin usein on, että kertakäyttöiseksi tarkoitettu komponentti voi jäädä järjestelmään pitkäksikin aikaa, joskus jopa pysyvästi koska sitä "ei ole aikaa" toteuttaa kunnolla.

Kokonaan uutta ohjelmistoa tai komponenttia kehitettäessä on yleensä järkevää antaa ohjelman rakenteen ensin stabiloitua ja tehdä kattavammat testit vasta myöhemmin. Komponenttien testattavuus kannattaa kuitenkin pitää koko ajan mielessä, vaikka niille ei heti testejä tehtäisikään.

Oppikirjamääritelmän mukaista TDD:tä sovelletaan melko harvoin. Välillä kuitenkin TDD on hyödyllinen väline, esim. kehitettäessä rajapintoja, joita käyttäviä komponentteja ei ole vielä olemassa. Testit voi tehdä samalla vaivalla kuin koodia käyttävän "pääohjelman".

Kattavia yksikkötestejä ei kannata tehdä ohjelman kaikille luokille, usein vaihtoehto on tehdä integraatiotason testejä ohjelman isompien komponenttien rajapintoja vasten. Tällaiset testit pysyvät todennäköisemmin valideina komponenttien sisäisen rakenteen muuttuessa. Yksikkötestaus on hyödyllisimmillään kompleksista logiikkaa sisältävien luokkien testauksessa.

Vaikka käyttöliittymän läpi tehtävät järjestelmätason testit ovatkin riskialttiita käyttöliittymän mahdollisten muutosten takia, ovat ne usein hyödyllisin testien muoto, sillä toisin kuin esim. yksikkötestit, ne testaavat sovellusta kokonaisuudessaan (eli end to end).

Automaattisia testejä kannattaa kirjoittaa mahdollisimman paljon etenkin niiden järjestelmän komponenttien rajapintoihin, joita muokataan usein. Liian aikaisessa vaiheessa projektia tehtävät käyttöliittymän läpi suoritettavat testit saattavat aiheuttaa kohtuuttoman paljon ylläpitovaivaa, sillä testit hajoavat helposti pienistäkin käyttöliittymään tehtävistä muutoksista. Eli on syytä olla tarkkana sen suhteen missä vaiheessa käyttöliittymän läpi tapahtuva automatisoitu testaaminen kannattaa aloittaa.

Testitapausten kannattaa olla mahdollisimman paljon testattavan komponentin oikeiden käyttöskenaarioiden kaltaisia. Pelkkiä testauskattavuutta kasvattavia testejä on turha tehdä.

Testitapauksissa kannattaa käyttää mahdollisimman oikean kaltaista dataa, erityisesti järjestelmätason testeissä. Koodissa nimittäin lähes aina hajoaa jokin kun käytetään oikeaa dataa riippumatta siitä, miten hyvin testaus on suoritettu. Parasta onkin, jos staging-ympäristössä on käytössä mahdollisimman tuotantodatan kaltaista dataa. Henkilötietoja sisältävä tuotantodata on tällöin anonymisoitava, sillä sen kopioiminen sellaisenaan testiympäristöön on ristiriidassa GDPR:n kanssa.

Oma näkemykseni testaukseen on hieman poikkeava ja jopa jossain määrin vastakkainen kuin niin sanottu [testauspyramidi](https://martinfowler.com/articles/practical-test-pyramid.html#TheTestPyramid), eli Mike Cohnin ajatus, siitä että pääosan testeistä tulisi olla yksikkötestejä, sillä niitä on helppo tehdä, ja ne ovat nopeita suorittaa. Järjestelmää kokonaisuudessaan testaavat end to end -testit taas ovat hitaita, niitä on hankala tehdä ja ne ovat alttiita hajoamaan pienistä muutoksista, joten niiden määrän tulisi olla mahdollisimman vähäinen:

![Testauspyramidi: alimpana paljon yksikkötestejä, keskellä integraatiotestejä ja huipulla vähän end to end -testejä]({{ "/images/3-23.svg" | relative_url }})

Cohnin pyramidi-idea on jo aika vanha, ja läheskään kaikki eivät ole siitä samaa mieltä. Mielipiteitä löytyy [laidasta laitaan](https://martinfowler.com/articles/2021-test-shapes.html). Tunnetuimpia vaihtoehtoja ovat Kent C. Doddsin [testauspokaali](https://kentcdodds.com/blog/the-testing-trophy-and-testing-classifications) (engl. testing trophy) ja Spotifyn [testauskenno](https://engineering.atspotify.com/2018/01/testing-of-microservices) (engl. testing honeycomb), joissa painopiste on yksikkötestien sijaan integraatiotesteissä.

![Testauspyramidi, testauspokaali ja testauskenno rinnakkain: pokaalissa ja kennossa suurin osa testeistä on integraatiotestejä]({{ "/images/3-34.svg" | relative_url }})

Kuvioissa kunkin kerroksen leveys kuvaa sitä, kuinka paljon kyseisen tason testejä kannattaa tehdä. Pokaalin pohjana on lisäksi staattinen analyysi, eli esimerkiksi lint ja tyyppitarkistus, jotka löytävät osan virheistä ilman testien suorittamista. Kennossa alimpana ovat koodin toteutuksen yksityiskohtia testaavat testit, joita kannattaa tehdä vain vähän, sillä ne hajoavat helposti koodin rakennetta muutettaessa. Kennon "integroitu" kerros tarkoittaa testejä, joiden lopputulos riippuu jonkin toisen järjestelmän toiminnasta.

Varmasti onkin niin, että yhtä totuutta asiasta ei ole. Kuten jo aiemminkin totesin, väärälle "tasolle" väärään aikaan tehdyt automatisoidut testit ovat suuri riski, ja koska järjestelmätason testien tekeminen on todella työlästä, piilee niissä aina hukkainvestoinnin vaara.

Ehdottomasti kaikkein tärkein asia sovelluksen laadunhallinnan kannalta on mahdollisimman usein tapahtuva tuotantoonvienti. Se taas edellyttää hyvin rakennettua CI/CD-pipelineä, riittävän kattavaa testauksen automatisointia ja helpottuu oleellisesti, jos feature branchien sijaan käytetään trunk based development -periaatetta. Suosittelen lämpimästi että tuotantoonvienti tapahtuu niin usein kuin mahdollista, jopa useita kertoja päivässä. Tämä takaa yleensä sen, että pahoja integrointiongelmia ei synny, ja sovellukseen syntyvät regressiot havaitaan ja pystytään korjaamaan mahdollisimman nopeasti.

Tekoälyavusteinen ohjelmointi muuttaa kuvaa monin tavoin. Edellä todettiin, että testauksen automatisointi ei ole halpaa eikä helppoa. Tämä ei enää pidä samalla tavalla paikkaansa, sillä koodausagentit kirjoittavat testejä nopeasti ja vaivattomasti. Kun testien tekeminen on halpaa, niitä kannattaa tehdä paljon ja kaikille tasoille yksikkötesteistä end to end -testeihin. Kattava testisarja toimii myös koodausagentin turvaverkkona: kun agentti muuttaa koodia, testit paljastavat heti, jos se rikkoo jotain jo toiminutta, eikä regressioita pääse syntymään. Agenttien kirjoittamien testien laatua on kuitenkin pidettävä silmällä. Agentti saattaa esimerkiksi kirjoittaa testejä, jotka eivät oikeasti testaa mitään olennaista, tai muuttaa epäonnistuvaa testiä niin, että se menee läpi, sen sijaan että korjaisi koodin.

Tekoälyn avulla on mahdollista tehdä myös kokonaan uudenlaisia testejä, joiden tekeminen käsin olisi ollut liian työlästä. Esimerkiksi aika ajoin suoritettava skripti voi verrata systemaattisesti tietokannan tilaa siihen, mitä käyttöliittymän kautta näkyy, ja raportoida havaitut ristiriidat.

Tekoälyn kirjoittamaa koodia ei välttämättä ehdi aina katselmoimaan rivi riviltä, eikä se ehkä edes ole aina järkevää. Tällöin varmuus koodin toimivuudesta on kuitenkin saavutettava muilla keinoin, eli ennen kaikkea vahvistamalla automatisoitua testausta.

Tekoälystä on myös [koodikatselmoinnissa](/osa3/#ain-hyödyntäminen-koodin-katselmoinnissa) todella paljon apua, ja katselmointia kannattaa pyytää siltä usein. Promptissa kannattaa kertoa, minkälaisiin asioihin katselmoinnissa tulee kiinnittää huomiota, esimerkiksi tietoturvaan. Uskon, että olemme pian tilanteessa, jossa sellaisen koodin julkaiseminen, jota tekoäly ei ole katselmoinut, on liian suuri riski.

Ihmisen rooliksi laadunhallinnassa jää tekoälyn aikanakin pitkälti [tutkivalla testaamisella](/osa3/#tutkiva-testaaminen) tehtävät "terveen järjen" tarkastukset: toimiiko sovellus kokonaisuutena niin kuin sen pitäisi, ja onko se ylipäätään sitä mitä käyttäjät tarvitsevat.
