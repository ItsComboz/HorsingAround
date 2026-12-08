# Näkökulma: Tekoälyn käyttö pelinkehityksessä

Kehitimme Turun ammattikorkeakoulun kahden kuukauden Low-Code/No-Code-kurssilla Horsing Around -pelin, jossa lekoilla aseistautuneet villihevoset taistelevat rakennustyömaan työntekijöitä vastaan. Hyödynsimme projektissa aktiivisesti ChatGPT:tä, Codexia ja GitHub Copilotia aina ideoinnista pelin julkaisemiseen asti.

Projektin aikana tuli hyvin esiin tekoälyn kyky ratkaista monimutkaisia ongelmia, mutta myös sen hämmästyttävä kyvyttömyys suoriutua toisinaan hyvinkin yksinkertaisista tehtävistä. Siinä missä kokonaisen moninpelijärjestelmän ohjelmointi onnistui suhteellisen vaivattomasti, saattoi kävelevän hahmon jalkojen saaminen liikkumaan vuorotellen osoittautua lähes mahdottomaksi.

## Ideasta toteutukseen

Kuvagenerointi on erinomainen työkalu ideointiin. Itse asiassa koko pelimme sai alkunsa tekoälyllä generoidusta absurdista kuvasta, jonka pohjalta lähdimme kehittämään pelin konseptia.

Erilaisten hahmojen, ympäristöjen, esineiden ja käyttöliittymäelementtien luonnosteleminen oli nopeaa. Pystyimme kokeilemaan erilaisia visuaalisia tyylejä ja ideoita ilman, että jokaista vaihtoehtoa tarvitsi piirtää käsin. Tämä madalsi huomattavasti kynnystä kokeilla asioita, joiden toteuttamiseen ei muuten välttämättä olisi ollut aikaa tai osaamista.

Ongelmat alkoivat kuitenkin siinä vaiheessa, kun emme enää halunneet tekoälyn keksivän jotain uutta, vaan toteuttavan täsmällisesti sen, mitä olimme suunnitelleet.

## Kun luovuudesta tulee ongelma

Yksittäisen näyttävän kuvan generoiminen ja käyttökelpoisen peligrafiikan tuottaminen ovat kaksi hyvin erilaista tehtävää.

Pelihahmon täytyy näyttää samalta riippumatta siitä, mihin suuntaan se katsoo, kävelee tai hyökkää. Vaatteiden, mittasuhteiden, värien ja varusteiden tulee säilyä yhtenäisinä animaatioruudusta toiseen.

Kuvagenerointimallit olivat tässä yllättävän surkeita.

Esimerkiksi pelimme ensimmäisen pomovihollisen, Slab Mihailin, aseena on betonista ja harjateräksestä valmistettu moukari. Animaatioita generoidessa moukarin varren pituus vaihteli, betonipää muutti muotoaan ja harjateräkset osoittivat milloin mihinkin suuntaan. 

Toisena esimerkkinä hahmon pää tai jalat saattoi kasvaa ja pienentyä kesken animaation, jolloin animaatio näytti siltä kuin hahmo sykkisi.

Erityisen vaikeiksi osoittautuivat hyökkäysanimaatiot. Esimerkiksi, kun hahmo seisoo selkä kameraan päin ja lyö eteensä, moukarin pitäisi luonnollisesti jäädä osittain tai kokonaan hahmon kehon peittoon. Kuvamalli kuitenkin piirsi moukarin toistuvasti näkyviin hahmon selän taakse, jolloin koko hyökkäysliike menetti merkityksensä.

Myöskään ohjeiden tarkentaminen ei aina auttanut. Tekoäly saattoi sanallisesti selittää täysin oikein, miltä animaation pitäisi näyttää, mutta generoida silti kuvan, jossa toistuivat täsmälleen samat virheet.

Lopulta tehokkaimmaksi tavaksi osoittautui usein suuren kuvamäärän generoiminen ja käyttökelpoisten animaatioruutujen poimiminen niiden joukosta. Toivottu lopputulos saavutettiin toisinaan pikemminkin sattumalta kuin onnistuneen ohjeistuksen ansiosta.

## Tekoäly korjaamassa tekoälyn jälkiä

Mielenkiintoista oli, että siinä missä kuvagenerointimallit epäonnistuivat kuvien yhtenäistämisessä, ohjelmointiagentti Codex onnistui siinä huomattavasti paremmin.

Sen avulla kehitettiin Python-työkaluja, joilla animaatioruutujen mittasuhteita, väripaletteja, ääriviivoja ja hahmojen sijoittelua pystyttiin yhtenäistämään ohjelmallisesti. Codex pystyi myös hyödyntämään olemassa olevia animaatioruutuja puuttuvien välivaiheiden itsenäiseen generointiin kuvanluonti mallilla.

Kaikki automaattiset korjaukset eivät tietenkään onnistuneet. Toisinaan kuvankäsittely poisti hahmosta tarpeellisia osia tai vääristi sen mittasuhteita entisestään.

Menetelmän etuna oli kuitenkin se, että onnistuneen työkalun avulla voitiin käsitellä useita epäyhtenäisiä kuvia ilman, että jokaista kuvaa tarvitsi korjata erikseen.

Tekoälyn hyödyntämisessä kannattaakin joskus pohtia, olisiko järkevämpää pyytää sitä tekemään työkalu tehtävän suorittamiseen sen sijaan, että pyytäisi sitä suorittamaan saman tehtävän yhä uudelleen.

## Ohjelmointi oli tekoälyn vahvinta aluetta

Ohjelmoinnissa kokemuksemme olivat pääosin huomattavasti positiivisempia. Pelaajan liikkumisen, vihollisten hyökkäysten, karttageneroinnin ja erilaisten pelimekaniikkojen ensimmäisiä toteutuksia saatiin aikaan nopeasti.

Tekoäly oli hyödyllinen myös ohjelmoinnin opettelussa. Se pystyi selittämään koodin toimintaa, tulkitsemaan virheilmoituksia ja antamaan vaiheittaisia ohjeita Unityn käyttämiseen.

Erityisen tehokkaiksi osoittautuivat Codexin ja GitHub Copilotin kaltaiset ohjelmointiagentit, jotka pystyivät tutkimaan olemassa olevaa projektia ja tekemään muutoksia suoraan sen lähdekoodiin.

Niiden avulla pystyttiin toteuttamaan suhteellisen lyhyessä ajassa kokonaisuuksia, joiden ohjelmoimiseen käsin olisi kulunut huomattavasti enemmän aikaa.

Yksi vaikuttavimmista esimerkeistä oli pelimme WebRTC-pohjainen kaksinpeli. Codexin avulla toteutettiin oma verkkokerros, joka huolehtii muun muassa pelaajien, vihollisten, ammusten, animaatioiden ja pelitapahtumien synkronoinnista kahden tietokoneen välillä.

Vaikka toteutus vaati myöhemmin useita korjauksia ja hienosäätöä, oli ensimmäisen toteutuksen laajuus ja toimivuus vaikuttavaa.

## Uusi ominaisuus, vanha ongelma

Ohjelmointiagenttien tehokkuudella oli myös kääntöpuolensa. Uuden ominaisuuden lisääminen saattoi samalla rikkoa jotain, mikä oli jo aikaisemmin toiminut.

Esimerkiksi pelaajan liikkumista jouduttiin korjaamaan useita kertoja muiden ominaisuuksien kehittämisen seurauksena. Tekoäly saattoi myös kirjoittaa kokonaisen skriptin uudelleen, vaikka haluttu muutos olisi vaatinut vain muutaman rivin muokkaamista.

Ryhmäprojektissa ongelmia aiheutti lisäksi se, ettei tekoäly tietenkään ollut tietoinen ryhmän sisäisestä työnjaosta tai siitä, mitä muut ryhmäläiset olivat toteuttamassa. Se saattoi ehdottaa tai oma-aloitteisesti toteuttaa ja muokata toiminnallisuuksia, jotka kuuluivat toisen ryhmäläisen vastuualueeseen, ja siten sotkea muiden tekemää työtä.

Tekoälyn tuottama koodi ei myöskään aina ollut erityisen helppolukuista. Toimivan ominaisuuden nopea toteuttaminen on arvokasta, mutta jos kukaan ei myöhemmin ymmärrä sen toimintaa, voi saavutettu ajansäästö kääntyä itseään vastaan.

## Tilallisen hahmottamisen vaikeus

Tekoälyn heikko tilallinen hahmottaminen tuli esiin muuallakin kuin kuvageneroinnissa.

Rakennustyömaan aitojen, rakennusten ja muiden esineiden sijoittelu sekä niiden törmäysalueiden ja piirtojärjestyksen määrittäminen osoittautuivat ajoittain yllättävän työläiksi.

Ihmiselle on melko itsestään selvää, että hahmon pitäisi voida kävellä korkean esineen takana siten, että esine peittää hahmon näkyvistä, mutta hahmo ei saa kävellä esineen läpi.

Tekoälylle ei ollut...

Tällaisten tilanteiden korjaaminen saattoi vaatia tekoälyltä lukuisia yrityksiä. Kuvakaappauksista, yksityiskohtaisista sanallisista ohjeista ja jopa käsin tehdyistä visuaalisista esimerkeistä huolimatta lopputulos ei aina vastannut haluttua.

Oli erikoista huomata, että sama ohjelmointiagentti, joka pystyi toteuttamaan monimutkaisen verkkoprotokollan, saattoi kamppailla pitkään kahden aidanpätkän yhdistämisessä.

## Optimointi ja testaaminen

Yksi tekoälyn hyödyllisimmistä käyttökohteista oli pelin suorituskyvyn tutkiminen ja optimointi.

Erityisesti kaksinpelissä oli aluksi suorituskykyongelmia. Codexin avulla pystyttiin tutkimaan pelin suorituskykyä, tunnistamaan pullonkauloja ja tekemään niiden perusteella optimointeja. Testikoneella päästiin aktiivisissa pelitilanteissa lähelle 60 kuvaa sekunnissa Full HD -resoluutiolla.

Tekoälyn avulla rakennettiin myös automaattisia testejä, joilla voitiin tarkistaa  ettei tehdyt muutokset riko aiemmin saavutettua haluttua käytöstä, joka teki tekoälyllä kehityksestä turvallisempaa.

Myös manuaalisen testaamisen ja tarkistamisen merkitys korostui projektin aikana, sillä tekoäly ilmoitti toisinaan tehtävän olevan valmis, vaikka toteutus ei todellisuudessa vastannut vaatimuksia.

## Entä oppiminen?

Tekoäly mahdollisti sen, että pystyimme toteuttamaan ominaisuuksia, joiden kehittämiseen oma osaamisemme tai käytettävissä oleva aika ei välttämättä olisi muuten riittänyt.

Samalla tämä herättää kysymyksen siitä, kuinka paljon tekoälyn avulla tekemisestä lopulta oppii.

Jos tekoälyltä pyytää valmista toteutusta perehtymättä sen toimintaan, voi saada aikaan monimutkaisenkin ohjelmiston ymmärtämättä itse, miten se toimii. Toisaalta tekoäly voi toimia erinomaisena henkilökohtaisena opettajana, joka selittää asioita, vastaa kysymyksiin ja auttaa ymmärtämään virheitä.

Paljon riippuu siis siitä, käytetäänkö tekoälyä oman osaamisen kehittämiseen vai sen korvaamiseen. Ryhmämme kokemuksissa korostuivat molemmat näkökulmat, ja osalla heräsi projektin aikana halu opetella jatkossa ohjelmoimaan enemmän itse.

## Lopuksi

Tekoäly mahdollisti projektissamme huomattavasti kunnianhimoisemman lopputuloksen kuin mihin kahden kuukauden aikana olisi muuten ollut mahdollista päästä.

Parhaimmillaan se nopeutti kehitystyötä valtavasti, ratkaisi monimutkaisia teknisiä ongelmia ja automatisoi työläitä työvaiheita. Huonoimmillaan yksinkertaisen asian korjaamiseen kului kymmeniä yrityksiä, ja lopputulos saattoi olla huonompi kuin lähtötilanne.

Paikallisesti pelattavan pelin kehityksessä, jossa suuri osa toiminnallisuuksista voidaan varmistaa visuaalisesti ja pelaamalla, tekoälylle voidaan antaa hyvinkin suuri rooli. Tuotantokäyttöön tarkoitetuissa järjestelmissä, joilla on ulkopuolisia käyttäjiä ja joissa korostuvat esimerkiksi tietoturva, tietosuoja ja toimintavarmuus, tekoälylle annettavaa vastuuta on kuitenkin harkittava huomattavasti tarkemmin. Toimivalta vaikuttava lopputulos ei vielä takaa, että järjestelmä on turvallinen tai luotettava.

Projektimme perusteella tekoälyn tehokas hyödyntäminen ei ole pelkästään hyvien kehotteiden kirjoittamista. Se on myös kykyä tunnistaa, milloin tekoälylle kannattaa antaa vapaat kädet, milloin sen toimintaa täytyy rajata tarkasti ja milloin koko ongelmaa kannattaa lähestyä toisella tavalla.

Tekoäly voi kirjoittaa koodia, generoida grafiikkaa ja rakentaa monimutkaisia järjestelmiä, mutta vastuu siitä, että lopputulos toimii ja vastaa alkuperäistä visiota, jää edelleen kehittäjälle.
