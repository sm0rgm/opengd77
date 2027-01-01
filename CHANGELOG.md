# Changelog

## 2027-01-01 (SM0RGM) 

* Fixade bug som gjorde att long och lat saknades.

## 2027-01-01 (SM0RGM)

* Uppdaterad mot SK6BA/SSA repeaterdatabas 2026-12-22 04:08:55
* DigitalContacList.CSV tvättad från skandinaviska tecken
* Ändrade kanaler per zon:
    * LA
        * Arendal V ändrad till Arendal 1 V
        * \+ Valer VE 145.6625 MHz FM
        * \- Moss VE 145.66250 MHz 
    * OZ
        * \+ Helsingor 3 V 145.75 MHz FM
        * \- Helsingor 1 V 145.61250 MHz 
        * \- Helsingor 2 U 434.63750 MHz 
    * Simplex
        * \+ 145.5000 MHz FM
    * SM0
        * \+ Haninge 6 V 145.6875 MHz FM
        * \+ Nynashamn VS 145.7875 MHz FM
        * \+ Stockholm 4 US 434.95 MHz FM
        * \- Botkyrka 2 U 434.87500 MHz 
        * \- Haninge 1 VS 145.60000 MHz 
        * Johanneshov U ändrad till Soder U 434.92500 MHz 
        * \- Kopparmora UL 434.48750 MHz 
        * \- Sandhamn UL 434.37500 MHz 
        * \- Tyreso U+ 434.51250 MHz 
    * SM2
        * Pitea 1 V ändrad till Pitea 1 VS
        * Pitea 2 U ändrad till Pitea 2 US
        * \+ Kiruna 4 VLS 145.2875 MHz FM
    * SM3
        * \+ Arendal 2 V 145.725 MHz FM
        * \+ Forsa 4 VS 145.675 MHz FM
        * \+ Vemdalen V 145.625 MHz FM
        * \+ Sundsvall 2 U 434.8 MHz DMR / D-Star
        * \+ Alfta VS 145.725 MHz FM
        * \- Solleftea 2 U 434.92500 MHz 
        * \- Soderhamn 4 U 434.75000 MHz 
        * \- Arsunda U 434.65000 MHz 
    * SM4
        * Lindesberg 1 V ändrad till Lindesberg 1 VS
        * \+ Arvika 2 U 434.975 MHz DMR
        * \+ Ludvika 4 V 145.575 MHz FM / DMR
        * Eksharad UHI ändrad till Eksharad 1 UHI
        * \+ Eksharad 2 VS 145.7625 MHz FM
        * \- Ludvika 3 V 145.66250 MHz 
        * \- Malung VH 144.83750 MHz 
        * \- Torsby 1 VL 145.28750 MHz 
    * SM5
        * \+ Uppsala 10 U 434.75 MHz FM
        * \+ Linkoping 7 V 145.625 MHz FM
        * Linkoping 6 US ändrad till Linkoping 6 U
        * \+ Norrkopin 8 VLSE 145.2375 MHz FM
        * \- Finspang 1 U 434.92500 MHz 
        * \- Jarlasa 2 V 145.57500 MHz 
        * \- Linkoping 3 VS 145.78750 MHz 
        * \- Nykoping 2 U 434.63750 MHz 
        * \- Uppsala 3 UH 434.37500 MHz 
        * \- Stallarholmen US 434.95000 MHz 
    * SM6
        * \+ Guldheden 7 US 434.65 MHz FM
        * \+ Falkoping V 145.725 MHz FM
        * Falkoping V ändrad till Falkoping 1 V
        * \+ Falkoping 2 U 434.725 MHz FM
    * SM6 Gbg
        * \- Angered U 434.92500 MHz 
    * SM6 Nord
        * \- Dingle U 434.88750 MHz 
        * \- Ulricehamn 1 V 145.67500 MHz 
        * \- Ulricehamn 2 U 434.67500 MHz 
        * \- Vedum VS 145.78750 MHz 
    * SM6 Syd
        * \- Orby 3 VLS 144.85000 MHz 
    * SM7
        * \+ Vaxjo 5 VLSE 145.2875 MHz FM
    * SM7 Ovriga
        * \- Farjestaden VLSE 145.23750 MHz 
        * \- Vaxjo 4 VLA 145.23750 MHz 
    * SM7 Skane
        * \- Tomelilla U 434.63750 MHz 

codeplugadmin 1.1 (2025-07-26)

## 2026-12-22 (SM0RGM)

Lagt till kanal i Simplex-zonen med kanalnamn som indikerar kodpluggens releasedatum. På så sätt kan man lätt kontrollera direkt ifrån radion vilken version av kodplugg man har installerad. Tack till SA0BUX/Lars för förslaget!

## 2026-07-19 (SM0RGM)

* Uppdaterad mot SK6BA/SSA repeaterdatabas 2026-07-19 12:26:05
* SM6 Övriga är ersatt av SM6 Norr och SM6 Syd (norr resp syd om Göteborg)
* Ändrade kanaler per zon:

    * LA
        * \- Mosjoen 1 434.82500 MHz 
    * OZ
        * Roret V ändrad till Roret 1 V
        * \+ Roret 2 U 434.8375 MHz FM
    * SM0
        * Vastberga 1 VS ändrad till Vastberga 1 V
        * Haninge 1 V ändrad till Haninge 1 VS
        * \+ Vallentuna 8 U 434.825 MHz FM
        * \+ Arlanda U 434.9125 MHz DMR
        * \- Nynashamn 1 V 145.71250 MHz 
        * \- Nynashamn 2 U 434.61250 MHz 
        * \- Vallentuna 3 U 434.55000 MHz 
        * \- Nynashamn 7 V 145.58750 MHz 
        * \- Vallentuna 7 U 434.92500 MHz 
    * SM2
        * \+ Aspliden V 145.675 MHz FM
        * \- Vindeln 145.62500 MHz 
    * SM3
        * Forsa 2 VS ändrad till Forsa 2 V
        * \- Forsa 4 V 145.60000 MHz 
    * SM4
        * \- Leksand 3 U 434.61250 MHz 
    * SM5
        * \+ Stallarholmen US 434.95 MHz FM
        * \- Norrkopin 6 VLSE 145.23750 MHz 
        * \- Norrkoping 5 U 434.66250 MHz 
    * SM6
        * \+ Hemsjo U 434.825 MHz FM / DMR
        * \+ Karlsborg 2 UL 433.7625 MHz DMR
        * \+ Orby 3 VLS 144.85 MHz FM
    * SM6 Gbg
        * Molndal 1 VEI ändrad till Molndal 1 VE
        * Molndal 2 UEI ändrad till Molndal 2 UE
        * Guldheden 4 US ändrad till Guldheden 4 U
        * \- Floda 2 U 434.82500 MHz 
        * \- Guldheden 7 U 434.60000 MHz 
        * \- Kungalv 1 V 145.61250 MHz 
        * \- Kungalv 3 U 434.90000 MHz 
    * SM6 Ovriga
        * Skene 1 VEI ändrad till Skene 1 VSEI
        * Skene 3 UEI ändrad till Skene 3 USEI
        * Karlsborg V ändrad till Karlsborg 1 V
        * \- Trollhattan 3 434.87500 MHz 
    * SM7
        * \+ Soderasen 3 VLA 145.2375 MHz FM
        * \+ Blentarp 3 V 145.675 MHz FM / C4FM
        * \+ Farjestaden VLSE 145.2375 MHz FM
        * \+ Horja V 145.7625 MHz FM
        * \+ Vaxjo 4 VLA 145.2375 MHz FM
    * SM7 Ovriga
        * \- Vaxjo 3 VA 145.57500 MHz 

codeplugadmin 1.1 (2025-07-26)

## 2025\-12\-30 (SM0RGM)

* Lade till två kanaler i SM5 som saknades i zonen.

## 2025\-12\-28 (SM0RGM)

* Uppdaterad mot SK6BA/SSA repeaterdatabas 2025-12-28 10:26:26
* Ändrade kanaler per zon:
    * SM0
        * \+ Vallentuna 7 U 434.9250 MHz FM
        * \+ Varmdo U 434.9750 MHz FM / DMR
        * \+ Djuro U 434.5875 MHz FM / DMR
        * \+ Sodertalje 5 V 145.6500 MHz FM
        * \- Brottby 1 V 145.65000 MHz 
        * \- Hagsatra UL 434.42500 MHz 
        * \- Kista 7 VS 145.78750 MHz 
    * SM1
        * \+ Visby VS 145.6500 MHz FM
    * SM2
        * \- Kalix 4 U 434.98750 MHz 
        * \- Kiruna 4 ULS 434.40000 MHz 
    * SM3
        * \- Sundsvall 3 U 434.80000 MHz 
        * \- Sundsvall 4 U 434.98750 MHz 
    * SM4
        * Orebro 1 V ändrad till Orebro 1 VS
        * \+ Ludvika 3 V 145.6625 MHz FM / DMR
        * \- Arvika 2 U 434.97500 MHz 
        * \- Smedjebacken U 434.63750 MHz 
    * SM5
        * Linkoping 6 U ändrad till Linkoping 6 US
        * Jarlasa V ändrad till Jarlasa 1 V
        * \+ Jarlasa 2 V 145.5750 MHz FM / DMR / D-Star
        * \- Linkoping 1 VS 145.62500 MHz 
        * \- Linkoping 4 U 434.51250 MHz 
        * \- Linkoping 5 U 434.80000 MHz 
        * \- Linkoping 7 U 434.87500 MHz 
        * \- Jarlasa 1 V 145.62500 MHz 
        * \+ Norrkoping 7 U 434.53750 MHz 

    * SM6 Ovriga
        * \+ Boras 5 VLS 145.2875 MHz FM
        * \+ Kullavik VLS 145.2875 MHz FM
        * \+ Lerum U 434.7750 MHz FM
        * \- Skara 1 V 145.72500 MHz 
        * \- Skara 2 U 434.56250 MHz 

    * SM7 Skane
        * \+ Lund 4 V 145.7750 MHz FM
 
    * SM7 Ovriga
        * Huskvarna U ändrad till Huskvarna 1 U
        * \- Jonkoping 2 V 145.75000 MHz 
        * \+ Huskvarna 2 V 145.7500 MHz FM

    * TF
        * \+ Thrandarhlidha V 145.7750 MHz FM

codeplugadmin 1.1 (2025-07-26)

## 2025\-10\-11 (SM0RGM)

* Uppdaterad mot SK6BA/SSA repeaterdatabas 2025-10-11 02:01:46
* Ändrade kanaler per zon:
    * SM0
        * Vastberga 1 VS ändrad till Vastberga 1 V
        * \+ Mariefred VS 145.7000 MHz FM
        * Vastberga 1 V ändrad till Vastberga 1 VS
        * \- Vasterhaninge V 145.70000 MHz 
    * SM4
        * Borlange 1 U ändrad till Borlange 1 US
    * SM5
        * \+ Norrkopin 6 VLSE 145.2375 MHz FM
    * SM7 Ovriga
        * \- Farjestaden VLSE 145.23750 MHz 
    * SM7 Skane
        * \- Lund 1 V 145.77500 MHz 

codeplugadmin 1.1 (2025-07-26)


## 2025-09-20 (SM0RGM)

* Uppdaterad mot SK6BA/SSA repeaterdatabas 2025-09-20 04:55:34
* DigitalContacList.CSV tvättad från skandinaviska tecken
* Ändrade kanaler per zon:
    * JW
        * Svalbard ändrad till Svalbard V
    * LA
        * Sandnessjoen 2 ändrad till Sandnessjoen 2 V
        * Kristianstad 3 ändrad till Kristianstad 3 V
        * Haugesund 1 ändrad till Haugesund 1 U
        * Sandnessjoen 1 ändrad till Sandnessjoen 1 U
        * Mo_i_Rana 1 ändrad till Mo_i_Rana 1 U
        * Meloy LE ändrad till Meloy VLE
        * Grimstad I ändrad till Grimstad UI
        * Bodo I ändrad till Bodo VI
        * Nesna LI ändrad till Nesna ULI
        * Rodoy LI ändrad till Rodoy VLI
        * Verdal 2 L ändrad till Verdal 2 VL
        * Oppdal ändrad till Oppdal V
        * Skotterud L ändrad till Skotterud VL
        * Hokasen 1 ändrad till Hokasen 1 V
        * Alvdalen 2 ändrad till Alvdalen 2 V
        * Torseterkampen ändrad till Torseterkampen U
        * Notodden 1 ändrad till Notodden 1 U
        * Ralingen 1 ändrad till Ralingen 1 U
        * Drammen 2 ändrad till Drammen 2 V
        * Drammen 3 ändrad till Drammen 3 U
        * Kongsberg 2 ändrad till Kongsberg 2 V
        * Kongsberg 3 ändrad till Kongsberg 3 U
        * Notodden 2 L ändrad till Notodden 2 VL
        * Larvik L ändrad till Larvik VL
        * Oslo 1 E ändrad till Oslo 1 UE
        * Vangsasen ändrad till Vangsasen U
        * Hokasen 2 ändrad till Hokasen 2 U
        * Hokasen 3 ändrad till Hokasen 3 U
        * Eidsvoll ändrad till Eidsvoll U
        * Follo 2 ändrad till Follo 2 V
        * Fredrikstad 1 ändrad till Fredrikstad 1 V
        * Fredrikstad 2 ändrad till Fredrikstad 2 U
        * Kongsvinger 3 ändrad till Kongsvinger 3 V
        * Sunnhordland ändrad till Sunnhordland V
        * Kirkenes ändrad till Kirkenes V
        * Kristianstad 4 ändrad till Kristianstad 4 V
        * Mo_i_Rana 2 E ändrad till Mo_i_Rana 2 VE
        * Vesteralen ändrad till Vesteralen V
        * Tromso 2 ändrad till Tromso 2 U
        * S._Sunnmore E ändrad till S._Sunnmore VE
        * Tromso 3 ändrad till Tromso 3 V
        * Mo_i_Rana 3 LI ändrad till Mo_i_Rana 3 VLI
        * Mosjoen 2 LI ändrad till Mosjoen 2 VLI
        * Kongsvinger 1 ändrad till Kongsvinger 1 U
        * Fosen ändrad till Fosen U
        * Fredrikstad 3 L ändrad till Fredrikstad 3 VL
        * Arendal ändrad till Arendal V
        * Bjerkreim ändrad till Bjerkreim V
        * Harpefoss ändrad till Harpefoss V
        * Moss E ändrad till Moss VE
        * Risor ändrad till Risor V
        * Gardermoen ändrad till Gardermoen V
        * Ralingen 2 E ändrad till Ralingen 2 VE
        * Oslo 2 ändrad till Oslo 2 U
        * Oslo 3 ändrad till Oslo 3 V
        * Bergen 2 E ändrad till Bergen 2 VE
        * Stavanger 2 ändrad till Stavanger 2 V
        * Egersund 2 ändrad till Egersund 2 V
        * Haugesund 2 ändrad till Haugesund 2 U
        * Bergen 3 ändrad till Bergen 3 V
        * Follo 1 ändrad till Follo 1 U
        * Drammen 1 ändrad till Drammen 1 U
        * Follo 3 ändrad till Follo 3 U
        * Sandefjord 1 ändrad till Sandefjord 1 U
        * Tonsberg ändrad till Tonsberg U
        * Kvelde ändrad till Kvelde U
        * Holmestrand ändrad till Holmestrand U
        * Skien 1 ändrad till Skien 1 U
        * Sandefjord 2 ändrad till Sandefjord 2 V
        * Skien 2 ändrad till Skien 2 V
        * Horten ändrad till Horten V
        * Gaustatoppen ändrad till Gaustatoppen V
        * Skien 3 ändrad till Skien 3 U
        * Barum ändrad till Barum U
        * Hovassfjell ändrad till Hovassfjell V
        * Kongsberg 1 ändrad till Kongsberg 1 U
        * Nesodden ändrad till Nesodden V
        * Kragero ändrad till Kragero U
        * Eirefjell ändrad till Eirefjell V
        * Skien 4 ändrad till Skien 4 U
        * Tromso 4 ändrad till Tromso 4 V
        * Tromso 5 ändrad till Tromso 5 U
    * OH0
        * Dalkarby ändrad till Dalkarby V
        * Jomala ändrad till Jomala U
    * OH1
        * Salo 1 ändrad till Salo 1 V
        * Turku ändrad till Turku V
        * Kiukainen ändrad till Kiukainen V
        * Kankaanpaa ändrad till Kankaanpaa V
        * Kaarina ändrad till Kaarina V
        * Uusikaupunki ändrad till Uusikaupunki U
        * Rauma ändrad till Rauma U
        * Kokemaki ändrad till Kokemaki U
        * Jamijarvi ändrad till Jamijarvi U
        * Salo 2 ändrad till Salo 2 U
        * Parainen ändrad till Parainen U
        * Koski ändrad till Koski U
    * OH2
        * Loviisa 1 ändrad till Loviisa 1 V
        * Helsinki 2 ändrad till Helsinki 2 V
        * Lohja 2 ändrad till Lohja 2 V
        * Porvoo 2 ändrad till Porvoo 2 U
        * Loviisa 2 ändrad till Loviisa 2 U
        * Artjarvi ändrad till Artjarvi U
        * Vantaa 2 ändrad till Vantaa 2 U
        * Jarvenpaa ändrad till Jarvenpaa U
        * Lohja 3 ändrad till Lohja 3 U
        * Espoo 2 ändrad till Espoo 2 V
        * Espoo 3 ändrad till Espoo 3 V
        * Espoo 4 ändrad till Espoo 4 U
        * Helsinki 1 ändrad till Helsinki 1 U
        * Espoo 1 ändrad till Espoo 1 U
    * OH3
        * Lahti 2 ändrad till Lahti 2 V
        * Erkyla ändrad till Erkyla V
        * Virrat ändrad till Virrat U
        * Vesijako ändrad till Vesijako U
        * Riihimaki ändrad till Riihimaki U
        * Hameenlinna 2 ändrad till Hameenlinna 2 V
        * Hameenlinna 3 ändrad till Hameenlinna 3 U
        * Forssa ändrad till Forssa V
        * Lahti 3 ändrad till Lahti 3 U
        * Tampere 4 ändrad till Tampere 4 V
        * Tampere 5 ändrad till Tampere 5 U
        * Lahti 1 ändrad till Lahti 1 U
        * Tampere 2 F ändrad till Tampere 2 UF
        * Tampere 3 F ändrad till Tampere 3 UF
    * OH4
        * Mikkeli 2 ändrad till Mikkeli 2 V
        * Mikkeli 1 ändrad till Mikkeli 1 U
        * Pieksamaki 1 ändrad till Pieksamaki 1 U
        * Pieksamaki 2 ändrad till Pieksamaki 2 V
        * Savonlinna ändrad till Savonlinna V
    * OH5
        * Kotka 2 ändrad till Kotka 2 V
        * Kuusankoski ändrad till Kuusankoski V
        * Lappeenranta 2 ändrad till Lappeenranta 2 U
        * Kouvola 2 ändrad till Kouvola 2 U
        * Hamina ändrad till Hamina U
        * Joutseno ändrad till Joutseno V
    * OH6
        * Narpio 1 ändrad till Narpio 1 V
        * Jyvaskyla 2 ändrad till Jyvaskyla 2 V
        * Jakobstad 1 E ändrad till Jakobstad 1 VE
        * Jamsa 2 ändrad till Jamsa 2 V
        * Kokkola 2 ändrad till Kokkola 2 V
        * Jamsankoski ändrad till Jamsankoski U
        * Seinajoki 1 ändrad till Seinajoki 1 U
        * Jyvaskyla 3 ändrad till Jyvaskyla 3 U
        * Kauhajoki ändrad till Kauhajoki U
        * Teuva ändrad till Teuva U
        * Vaasa 1 ändrad till Vaasa 1 U
        * Narpio 2 ändrad till Narpio 2 U
        * Jyvaskyla 4 ändrad till Jyvaskyla 4 U
        * Kokkola 3 ändrad till Kokkola 3 U
        * Kaustinen ändrad till Kaustinen U
        * Jakobstad 2 ändrad till Jakobstad 2 U
        * Saarijarvi F ändrad till Saarijarvi UF
        * Vaasa 2 ändrad till Vaasa 2 V
        * Pihtipudas ändrad till Pihtipudas V
        * Seinajoki 2 ändrad till Seinajoki 2 V
        * Lapua ändrad till Lapua V
    * OH7
        * Nurmes ändrad till Nurmes V
        * Joensuu 1 ändrad till Joensuu 1 V
        * Iisalmi 1 ändrad till Iisalmi 1 V
        * Joensuu 2 ändrad till Joensuu 2 U
        * Iisalmi 2 ändrad till Iisalmi 2 U
        * Kuopio ändrad till Kuopio V
        * Joensuu 3 ändrad till Joensuu 3 V
    * OH8
        * Oulu 3 ändrad till Oulu 3 V
        * Nivala ändrad till Nivala V
        * Kajaani 1 ändrad till Kajaani 1 V
        * Kajaani 2 ändrad till Kajaani 2 U
        * Oulu 4 ändrad till Oulu 4 U
        * Pattijoki ändrad till Pattijoki U
        * Ylivieska 2 ändrad till Ylivieska 2 U
        * Kuusamo 1 ändrad till Kuusamo 1 V
        * Kuusamo 2 ändrad till Kuusamo 2 U
        * Oulu 5 ändrad till Oulu 5 U
    * OH9
        * Kemijarvi ändrad till Kemijarvi V
        * Rovaniemi 1 ändrad till Rovaniemi 1 V
        * Rovaniemi 2 ändrad till Rovaniemi 2 U
        * Kolari ändrad till Kolari V
        * Tervola 2 ändrad till Tervola 2 V
        * Tornio ändrad till Tornio U
        * Yllastunturi ändrad till Yllastunturi U
    * OZ
        * Roret ändrad till Roret V
        * Maribo ändrad till Maribo U
        * Vejle ändrad till Vejle U
        * Ringsted 1 ändrad till Ringsted 1 U
        * Roskilde ändrad till Roskilde U
        * Frederikshavn 2 ändrad till Frederikshav 2 U
        * Gilleleje ändrad till Gilleleje U
        * Knivsbjerg 1 ändrad till Knivsbjerg 1 U
        * Eskebjerg ändrad till Eskebjerg U
        * Vejrhoj ändrad till Vejrhoj V
        * Hjorring ändrad till Hjorring V
        * Vongshoj ändrad till Vongshoj V
        * Herning 2 ändrad till Herning 2 V
        * Ringsted 2 ändrad till Ringsted 2 V
        * Them ändrad till Them V
        * Odense ändrad till Odense V
        * Esbjerg 1 ändrad till Esbjerg 1 V
        * Ostermarie ändrad till Ostermarie V
        * Bandholm ändrad till Bandholm V
        * Randers ändrad till Randers V
        * Hanstholm ändrad till Hanstholm V
        * Nykobing LI ändrad till Nykobing ULI
        * Svendborg 1 ändrad till Svendborg 1 V
        * Skive ändrad till Skive V
        * Helsingor 1 ändrad till Helsingor 1 V
        * Hundborg ändrad till Hundborg V
        * Aarhus ändrad till Aarhus U
        * Knivsbjerg 2 ändrad till Knivsbjerg 2 V
        * Saby ändrad till Saby V
        * Vissenbjerg ändrad till Vissenbjerg V
        * Svendborg 2 E ändrad till Svendborg 2 UE
        * Yding 2 ändrad till Yding 2 U
        * Yding 3 ändrad till Yding 3 V
        * Dutterhoj ändrad till Dutterhoj U
        * Grenaa ändrad till Grenaa V
        * Vejby ändrad till Vejby V
        * Hobro ändrad till Hobro U
        * Skjoldbjerg ändrad till Skjoldbjerg V
        * Vestjylland ändrad till Vestjylland V
        * Helsingor 2 ändrad till Helsingor 2 U
        * Herlev ändrad till Herlev U
        * Aalborg 1 ändrad till Aalborg 1 V
        * Aalborg 2 ändrad till Aalborg 2 U
        * Vodskov ändrad till Vodskov U
        * Fredrikstad 4 ändrad till Fredrikstad 4 U
        * Frederikshavn 3 ändrad till Frederikshav 3 U
        * Aalborg 3 + ändrad till Aalborg 3 U+
        * Ringsted 3 ändrad till Ringsted 3 U
        * Soerup ändrad till Soerup V
        * Ydby ändrad till Ydby V
        * Torphoej ändrad till Torphoej V
        * Fredericia ändrad till Fredericia V
        * Yding 4 ändrad till Yding 4 U
        * Esbjerg 2 ändrad till Esbjerg 2 U
        * Fredrikstad 5 ändrad till Fredrikstad 5 U
        * Gorlose ändrad till Gorlose U
        * Regnemark ändrad till Regnemark U
        * \- Yding 434.67500 MHz 
        * \- Herning 434.71250 MHz 
    * SM0
        * Haninge 3 ändrad till Haninge 3 U
        * Sandhamn L ändrad till Sandhamn UL
        * Kopparmora L ändrad till Kopparmora UL
        * Vastberga 1 S ändrad till Vastberga 1 V
        * Vastberga 2 ändrad till Vastberga 2 U
        * Brottby 1 ändrad till Brottby 1 V
        * Brottby 2 ändrad till Brottby 2 U
        * Kista 3 S ändrad till Kista 3 US
        * Soder ändrad till Soder U
        * Vallentuna 5 ändrad till Vallentuna 5 U
        * Haninge 1 ändrad till Haninge 1 V
        * Haninge 2 ändrad till Haninge 2 U
        * Taby 2 I ändrad till Taby 2 U
        * Stockholm 3 ändrad till Stockholm 3 U
        * Nynashamn 2 ändrad till Nynashamn 2 U
        * Botkyrka 2 ändrad till Botkyrka 2 U
        * Tyreso + ändrad till Tyreso U+
        * Hogdalen ändrad till Hogdalen V
        * \+ Vasterhaninge V 145.7000 MHz FM
        * Stockholm 1 S ändrad till Stockholm 1 VS
        * Rimbo ändrad till Rimbo U
        * Upplands_Vasby 2 ändrad till Upplands_Vas 2 U
        * Sigtuna ändrad till Sigtuna U
        * Johanneshov ändrad till Johanneshov U
        * Dalaro ändrad till Dalaro U
        * Stockholm 2 S ändrad till Stockholm 2 VS
        * Kista 7 S ändrad till Kista 7 VS
        * Upplands_Vasby 1 ändrad till Upplands_Vas 1 U
        * Hagsatra L ändrad till Hagsatra UL
        * Almsta 2 ändrad till Almsta 2 U
        * Nynashamn 1 ändrad till Nynashamn 1 V
        * Haninge 5 ändrad till Haninge 5 U
        * Ingaro 2 SE ändrad till Ingaro 2 VSE
        * Vallentuna 3 ändrad till Vallentuna 3 U
        * Vastberga 1 V ändrad till Vastberga 1 VS
        * Sodertalje 4 ändrad till Sodertalje 4 U
        * Vallentuna 4 ändrad till Vallentuna 4 U
        * Haninge 4 ändrad till Haninge 4 U
        * Vallentuna 6 ändrad till Vallentuna 6 V
        * Almsta 1 ändrad till Almsta 1 V
        * \+ Nynashamn 7 V 145.5875 MHz DMR
        * \- Huddinge 434.60000 MHz 
        * \- Kista 5 434.95000 MHz 
        * \- Kista 6 434.98750 MHz 
        * \- Norrtalje 434.81250 MHz 
        * \- Nynashamn 3 434.65000 MHz 
        * \- Nynashamn 4 434.71250 MHz 
        * \- Nynashamn 6 434.91250 MHz 
        * \- Solna 1 145.76250 MHz 
        * \- Solna 2 434.85000 MHz 
        * \- Sodertalje 2 434.82500 MHz 
        * \- Sodertalje 3 434.78750 MHz 
        * \- Varmdo 434.97500 MHz 
    * SM1
        * Slite ändrad till Slite U
        * Endre ändrad till Endre V
    * SM2
        * Arjeplog ändrad till Arjeplog V
        * Skelleftea 1 ändrad till Skelleftea 1 V
        * Vannas 1 ändrad till Vannas 1 V
        * Vannas 2 SE ändrad till Vannas 2 USE
        * Umea ändrad till Umea V
        * Storuman 1 ändrad till Storuman 1 V
        * Skelleftea 4 ändrad till Skelleftea 4 V
        * \+ Lycksele V 145.7750 MHz FM
        * Kiruna 1 ändrad till Kiruna 1 V
        * Kiruna 3 ändrad till Kiruna 3 U
        * Lulea 1 ändrad till Lulea 1 V
        * Pitea 1 ändrad till Pitea 1 V
        * Alvsbyn S ändrad till Alvsbyn VS
        * Storuman 2 S ändrad till Storuman 2 US
        * Pitea 2 ändrad till Pitea 2 U
        * Kiruna 2 ändrad till Kiruna 2 U
        * Lulea 2 ändrad till Lulea 2 U
        * Kalix 3 ändrad till Kalix 3 U
        * Seskaro ändrad till Seskaro V
        * Kalix 1 ändrad till Kalix 1 V
        * Kalix-Vattentorn ändrad till Kalix-Vattento U
        * Vannas 3 ändrad till Vannas 3 U
        * Boden 1 ändrad till Boden 1 V
        * Pitea 3 ändrad till Pitea 3 U
        * Boden 2 ändrad till Boden 2 U
        * Kalix 4 ändrad till Kalix 4 U
        * Skelleftea 2 ändrad till Skelleftea 2 V
        * Skelleftea 3 S ändrad till Skelleftea 3 US
        * Kiruna 4 LS ändrad till Kiruna 4 ULS
        * Burtrask S ändrad till Burtrask US
    * SM3
        * Nordingra 1 ändrad till Nordingra 1 V
        * Nordingra 2 ändrad till Nordingra 2 U
        * Sundsvall 1 SE ändrad till Sundsvall 1 VSE
        * Ostersund 4 E ändrad till Ostersund 4 UE
        * Borgsjo S ändrad till Borgsjo VS
        * Ornskoldsvik 2 S ändrad till Ornskoldsvi 2 VS
        * Hoting ändrad till Hoting V
        * Soderhamn 2 ändrad till Soderhamn 2 V
        * Soderhamn 4 ändrad till Soderhamn 4 U
        * Ornskoldsvik 3 S ändrad till Ornskoldsvi 3 US
        * Kramfors ändrad till Kramfors U
        * Harnosand ändrad till Harnosand U
        * Solleftea 1 ändrad till Solleftea 1 V
        * Ostersund 1 ändrad till Ostersund 1 V
        * Sandviken 1 S ändrad till Sandviken 1 VS
        * Nyland 1 ändrad till Nyland 1 V
        * Nyland 2 ändrad till Nyland 2 U
        * Forsa 3 ändrad till Forsa 3 U
        * Forsa 2 S ändrad till Forsa 2 VS
        * Gavle 2 S ändrad till Gavle 2 US
        * Sandviken 3 S ändrad till Sandviken 3 US
        * Arsunda ändrad till Arsunda U
        * Gavle 1 ändrad till Gavle 1 U
        * Sundsvall 3 ändrad till Sundsvall 3 U
        * Follinge ändrad till Follinge U
        * Hudiksvall 1 ändrad till Hudiksvall 1 V
        * Hudiksvall 2 ändrad till Hudiksvall 2 U
        * Ostersund 2 S ändrad till Ostersund 2 VS
        * Krokom L ändrad till Krokom UL
        * Bollnas 2 ändrad till Bollnas 2 V
        * Ostersund 3 ändrad till Ostersund 3 U
        * Sundsvall 4 ändrad till Sundsvall 4 U
        * Forsa 4 ändrad till Forsa 4 V
        * Solleftea 2 ändrad till Solleftea 2 U
        * Osterfarnebo 2 S ändrad till Osterfarneb 2 US
        * Raftsjohojden ändrad till Raftsjohojden V
        * Ornskoldsvik 4 ändrad till Ornskoldsvik 4 U
    * SM4
        * Ludvika 1 ändrad till Ludvika 1 V
        * Ludvika 2 ändrad till Ludvika 2 U
        * Orsa 2 S ändrad till Orsa 2 US
        * Torsby 2 ändrad till Torsby 2 U
        * Arjang ändrad till Arjang V
        * Mora 3 ändrad till Mora 3 U
        * Nyhammar L ändrad till Nyhammar VL
        * Grangesberg L ändrad till Grangesberg VL
        * Torsby 1 L ändrad till Torsby 1 VL
        * Grums ändrad till Grums U
        * Vansbro 1 ändrad till Vansbro 1 V
        * \+ Vansbro 4 U 434.6500 MHz FM
        * Orebro 1 ändrad till Orebro 1 V
        * Orsa 1 E ändrad till Orsa 1 VE
        * Eksharad HI ändrad till Eksharad UHI
        * Sunne 2 HI ändrad till Sunne 2 UHI
        * Borlange 1 ändrad till Borlange 1 U
        * Hagfors 2 E ändrad till Hagfors 2 VE
        * Lindesberg 1 ändrad till Lindesberg 1 V
        * Arvika 1 ändrad till Arvika 1 U
        * Sunne 1 ändrad till Sunne 1 V
        * Garphyttan ändrad till Garphyttan V
        * Leksand 2 I ändrad till Leksand 2 VI
        * Borlange 2 ändrad till Borlange 2 U
        * Vansbro 3 ändrad till Vansbro 3 U
        * Kopparberg 1 ändrad till Kopparberg 1 V
        * Arvika 2 ändrad till Arvika 2 U
        * Karlskoga 2 ändrad till Karlskoga 2 U
        * Falun 2 ändrad till Falun 2 U
        * Falun 1 S ändrad till Falun 1 VS
        * Karlskoga 1 ändrad till Karlskoga 1 V
        * Leksand 3 ändrad till Leksand 3 U
        * Orebro 2 ändrad till Orebro 2 U
        * Malung H ändrad till Malung VH
        * Salen S ändrad till Salen VS
        * Alvdalen 1 LS ändrad till Alvdalen 1 ULS
        * Nybble LS ändrad till Nybble VLS
        * Lindesberg 2 LS ändrad till Lindesberg 2 VLS
        * Orsa 3 LS ändrad till Orsa 3 VLS
        * Smedjebacken ändrad till Smedjebacken U
        * Karlstad S ändrad till Karlstad VS
        * \- Nusnas 434.92500 MHz 
    * SM5
        * Linkoping 2 ändrad till Linkoping 2 V
        * Finspang 1 ändrad till Finspang 1 U
        * Kisa ändrad till Kisa V
        * Eskilstuna 3 S ändrad till Eskilstuna 3 US
        * Norrkoping 2 ändrad till Norrkoping 2 V
        * Norrkoping 3 S ändrad till Norrkoping 3 US
        * Linkoping 6 ändrad till Linkoping 6 U
        * Uppsala 4 ändrad till Uppsala 4 U
        * Uppsala 2 ändrad till Uppsala 2 V
        * Vasteras 1 S ändrad till Vasteras 1 VS
        * Vasteras 3 S ändrad till Vasteras 3 US
        * Linkoping 3 S ändrad till Linkoping 3 VS
        * Sala 1 E ändrad till Sala 1 VE
        * Linkoping 4 ändrad till Linkoping 4 U
        * Linkoping 1 ändrad till Linkoping 1 VS
        * Uppsala 3 H ändrad till Uppsala 3 UH
        * Norrkoping 4 ändrad till Norrkoping 4 U
        * Knivsta ändrad till Knivsta U
        * Linkoping 7 ändrad till Linkoping 7 U
        * Arboga 2 ändrad till Arboga 2 U
        * Arboga 1 ändrad till Arboga 1 V
        * Uppsala 5 ändrad till Uppsala 5 U
        * Uppsala 1 S ändrad till Uppsala 1 VS
        * Eskilstuna 4 ändrad till Eskilstuna 4 U
        * Eskilstuna 2 SE ändrad till Eskilstuna 2 VSE
        * Flen 3 S ändrad till Flen 3 US
        * Flen 1 ändrad till Flen 1 V
        * Atvidaberg SE ändrad till Atvidaberg VSE
        * Linkoping 5 ändrad till Linkoping 5 U
        * Uppsala 6 ändrad till Uppsala 6 U
        * Finspang 3 ändrad till Finspang 3 U
        * Nykoping 2 ändrad till Nykoping 2 U
        * Stigtomta LF ändrad till Stigtomta VLF
        * Norrkoping 5 ändrad till Norrkoping 5 U
        * Uppsala 8 LS ändrad till Uppsala 8 VLS
        * Uppsala 9 LS ändrad till Uppsala 9 ULS
        * Flen 2 ändrad till Flen 2 V
        * Motala ändrad till Motala V
        * Jarlasa ändrad till Jarlasa V
        * \- Trosa 434.88750 MHz 
    * SM6
        * \+ Falkenberg VS 145.6250 MHz FM
        * \+ Vedum VS 145.7875 MHz FM
    * SM6 Gbg
        * Angered ändrad till Angered U
        * Floda 1 LI ändrad till Floda 1 ULI
        * Amal ändrad till Amal U
        * Kungalv 2 ändrad till Kungalv 2 U
        * Kungalv 1 ändrad till Kungalv 1 V
        * Kungalv 3 ändrad till Kungalv 3 U
        * Molndal 1 EI ändrad till Molndal 1 VEI
        * Molndal 2 EI ändrad till Molndal 2 UEI
        * Guldheden 1 ändrad till Guldheden 1 U
        * Kungsbacka 2 ändrad till Kungsbacka 2 V
        * Kortedala 1 LE ändrad till Kortedala 1 VLE
        * Langedrag LE ändrad till Langedrag VLE
        * Hono 1 LE ändrad till Hono 1 VLE
        * Guldheden 2 LE ändrad till Guldheden 2 VLE
        * Molnlycke LE ändrad till Molnlycke VLE
        * Guldheden 3 ändrad till Guldheden 3 U
        * Floda 2 ändrad till Floda 2 U
        * Kortedala 2 ändrad till Kortedala 2 V
        * Kungsbacka 3 ändrad till Kungsbacka 3 U
        * Guldheden 4 S ändrad till Guldheden 4 US
        * Guldheden 5 S ändrad till Guldheden 5 VS
        * Ockero 2 ändrad till Ockero 2 U
        * Ockero 1 S ändrad till Ockero 1 VS
        * Kungsbacka 1 LE ändrad till Kungsbacka 1 VLE
        * Guldheden 6 LE ändrad till Guldheden 6 VLE
        * Guldheden 7 ändrad till Guldheden 7 U
    * SM6 Ovriga
        * Mariestad E ändrad till Mariestad UE
        * Varberg 2 ändrad till Varberg 2 U
        * Varberg 1 ändrad till Varberg 1 V
        * Kinnekulle 2 ändrad till Kinnekulle 2 U
        * Alvangen ändrad till Alvangen U
        * Tidaholm ändrad till Tidaholm V
        * Ulricehamn 2 ändrad till Ulricehamn 2 U
        * Halmstad 3 ändrad till Halmstad 3 U
        * Skovde 2 ändrad till Skovde 2 U
        * Boras 4 ändrad till Boras 4 U
        * Skovde 1 ändrad till Skovde 1 V
        * Ulricehamn 1 ändrad till Ulricehamn 1 V
        * Trollhattan 1 ändrad till Trollhattan 1 V
        * Halmstad 2 ändrad till Halmstad 2 U
        * Kinnekulle 1 ändrad till Kinnekulle 1 V
        * Boras 2 ändrad till Boras 2 V
        * Alingsas 2 ändrad till Alingsas 2 V
        * Alingsas 4 S ändrad till Alingsas 4 US
        * Bengtsfors 1 ändrad till Bengtsfors 1 V
        * Bengtsfors 2 ändrad till Bengtsfors 2 U
        * Skarsjon LE ändrad till Skarsjon VLE
        * Boras 1 LE ändrad till Boras 1 VLE
        * Bokenas S ändrad till Bokenas VS
        * Lysekil S ändrad till Lysekil US
        * Skara 3 ändrad till Skara 3 U
        * Boras 3 ändrad till Boras 3 U
        * Alingsas 3 ändrad till Alingsas 3 U
        * Tanumshede S ändrad till Tanumshede VS
        * Halmstad 1 S ändrad till Halmstad 1 VS
        * Skene 1 EI ändrad till Skene 1 VEI
        * Skene 3 EI ändrad till Skene 3 UEI
        * Skene 2 HI ändrad till Skene 2 UHI
        * Stenungsund 2 SE ändrad till Stenungsun 2 VSE
        * Kungshamn S ändrad till Kungshamn VS
        * Skara 1 ändrad till Skara 1 V
        * Myggenas LE ändrad till Myggenas VLE
        * Skara 2 ändrad till Skara 2 U
        * Torup S ändrad till Torup US
        * Hjo LS ändrad till Hjo VLS
        * Uddevalla 1 S ändrad till Uddevalla 1 VS
        * Orby 1 LSE ändrad till Orby 1 VLSE
        * Karlsborg ändrad till Karlsborg V
        * Dingle ändrad till Dingle U
        * Orby 2 LA ändrad till Orby 2 ULA
        * Vargarda ändrad till Vargarda U
        * \- Trollhattan 2 434.72500 MHz 
        * \- Uddevalla 2 S 434.77500 MHz 
    * SM7
        * \+ Vaxjo 3 VA 145.5750 MHz FM
        * \+ Solvesborg 2 U 434.6250 MHz FM
    * SM7 Ovriga
        * Borgholm 1 SE ändrad till Borgholm 1 VSE
        * Morbylanga SE ändrad till Morbylanga VSE
        * Boda SE ändrad till Boda VSE
        * Karlskrona 1 ändrad till Karlskrona 1 V
        * Karlskrona 2 ändrad till Karlskrona 2 U
        * Vaxjo 2 ändrad till Vaxjo 2 U
        * Olofstrom 2 I ändrad till Olofstrom 2 UI
        * Olofstrom 1 E ändrad till Olofstrom 1 VE
        * Vetlanda 2 ändrad till Vetlanda 2 U
        * Ljungby SE ändrad till Ljungby VSE
        * Nassjo 3 ändrad till Nassjo 3 U
        * Oskarshamn 1 ändrad till Oskarshamn 1 V
        * Oskarshamn 2 ändrad till Oskarshamn 2 U
        * Hultsfred ändrad till Hultsfred V
        * Bredaryd ändrad till Bredaryd V
        * Emmaboda 1 ändrad till Emmaboda 1 V
        * Nybro ändrad till Nybro V
        * Vaxjo 1 SE ändrad till Vaxjo 1 VSE
        * Vetlanda 1 ändrad till Vetlanda 1 V
        * Huskvarna ändrad till Huskvarna U
        * Jonkoping 2 ändrad till Jonkoping 2 V
        * Algutsrum 3 SE ändrad till Algutsrum 3 USE
        * Nassjo 2 ändrad till Nassjo 2 V
        * Nassjo 4 ändrad till Nassjo 4 U
        * Bruzaholm ändrad till Bruzaholm U
        * Nassjo 1 ändrad till Nassjo 1 V
        * Hillerstorp ändrad till Hillerstorp U
        * Karlshamn ändrad till Karlshamn U
        * Eksjo ändrad till Eksjo U
        * Vastervik 1 ändrad till Vastervik 1 V
        * Algutsrum 1 SE ändrad till Algutsrum 1 VSE
        * Jonkoping 3 ändrad till Jonkoping 3 U
        * Algutsrum 2 I ändrad till Algutsrum 2 UI
        * Varnamo 1 ändrad till Varnamo 1 V
        * Sodra_Vi 1 ändrad till Sodra_Vi 1 U
        * Vastervik 2 ändrad till Vastervik 2 U
        * Ekenassjon 2 ändrad till Ekenassjon 2 V
        * Ekenassjon 1 H ändrad till Ekenassjon 1 VH
        * Emmaboda 2 ändrad till Emmaboda 2 U
        * Spjutsbygd 1 S ändrad till Spjutsbygd 1 VS
        * Linderod I ändrad till Linderod VI
        * Farjestaden LSE ändrad till Farjestaden VLSE
        * Moheda SE ändrad till Moheda VSE
        * Borgholm 2 SE ändrad till Borgholm 2 USE
        * Borgholm 3 LS ändrad till Borgholm 3 VLS
        * Jonkoping 4 S ändrad till Jonkoping 4 VS
        * Sodra_Vi 2 LAE ändrad till Sodra_Vi 2 ULAE
        * Solvesborg L ändrad till Solvesborg 1 L
        * \- Solvesborg 1 L 434.40000 MHz 
    * SM7 Skane
        * Sjobo ändrad till Sjobo U
        * Lund 1 ändrad till Lund 1 V
        * Vitaby ändrad till Vitaby V
        * Gladsax 2 ändrad till Gladsax 2 U
        * Soderasen 1 S ändrad till Soderasen 1 VS
        * Gladsax 1 I ändrad till Gladsax 1 VI
        * Kristianstad 1 S ändrad till Kristiansta 1 VS
        * Blentarp 2 ändrad till Blentarp 2 U
        * Hallandsas 1 S ändrad till Hallandsas 1 VS
        * Lund 3 ändrad till Lund 3 U
        * Lund 2 ändrad till Lund 2 U
        * Soderasen 2 ändrad till Soderasen 2 U
        * Orkelljunga ändrad till Orkelljunga U
        * Kristianstad 2 ändrad till Kristianstad 2 U
        * Hoor ändrad till Hoor U
        * Helsingborg 2 ändrad till Helsingborg 2 U
        * Malmo 2 ändrad till Malmo 2 U
        * Tomelilla ändrad till Tomelilla U
        * Everod LS ändrad till Everod VLS
        * Malmo 1 I ändrad till Malmo 1 UI
        * Eslov 2 ändrad till Eslov 2 U
        * Hallandsas 2 S ändrad till Hallandsas 2 US
        * Lonsboda 2 ändrad till Lonsboda 2 U
    * TF
        * Bruaras ändrad till Bruaras V
        * Reykjavik 1 ändrad till Reykjavik 1 V
        * Reykjavik 2 ändrad till Reykjavik 2 V
        * Akureyri ändrad till Akureyri V
        * Burfell ändrad till Burfell V

codeplugadmin 1.1 (2025-07-26)

## 2025\-05\-12 (SM0RGM)

* Större uppdatering av kodpluggen som nu innehåller över 800 kanaler och zoner för SM, LA, OH, OZ, TK, JW, PA och DL (nordväst). I en sådan stor uppdatering kan det smyga sig in fel så felrapporter och förslag mottas tacksamt.
* En del repeaternamn har ändrats för att överensstämma med ortsnamnen i SK6BA:s repeaterkarta, t ex har repeatrar i Göteborg bytt namn till Guldheden och två av repeatrarna i Helsingborg heter numera Soderasen.
* P g a namnhamteringen mot SK6BA har repeatrar som kräver mellanslag i namnet istället ett understrykningstecken. T ex heter Upplands Väsby "Upplands\_Vasby".
* Kanaler i LA och OZ ligger i en enda zon vilket innebär att scanningslistorna innehåller för många kanaler. Hjälp med att dela in repeatrarna i dessa länder i zoner, t ex distriktsvis mottages tacksamt.
* Kanalnamnet har en eller flera bokstäver som suffix vilket anger vilken typ av funktioner som finns (om inget anges är repeatern antingen DMR via Brandmeister eller lokal FM\-repeater utan reflektorkoppling):  
  L = Link (simplex)  
  A = AllstarLink  
  S = SVXlink  
  E = EchoLink  
  H = Hotspot (DMR)  
  F = FreeDMR / FinDMR  
  \+ = DMR\+ / DMR Plus  
  I = IRLP / ircDDB  
  P = HAMphone

## 2025\-05\-08 (SM0RGM)

* Anpassad för CPS/FW R2025.03.23.01

## 2025\-05\-04 (SM0RGM)

* Ändrade kanaler per zon:
    * Simplex
        * \+APRS ISS 145.825 MHz FM

## 2025\-04\-28 (SM0RGM)

* Uppdaterad mot SK6BA/SSA repeaterdatabas 2025\-04\-28 01:28:11
* DigitalContacList.CSV tvättad från skandinaviska tecken
* Ändrade kanaler per zon:
    * JW
        * \+ Svalbard 145.6000 MHz FM
    * LA
        * Sandnessjoen ändrad till Sandnessjoen 1
        * \+ Sandnessjoen 2 145.7250 MHz FM
        * \+ Kristianstad 3 145.7500 MHz FM
        * \+ Haugesund 434.7500 MHz DMR
        * \+ Meloy LE 145.2875 MHz FM
        * Grimstad ändrad till Grimstad I
        * \+ Bodo I 145.7500 MHz FM
        * \+ Nesna LI 433.9500 MHz FM
        * \+ Rodoy LI 145.3125 MHz FM
        * Verdal ändrad till Verdal 1
        * \+ Verdal 2 L 145.4500 MHz FM
        * \+ Oppdal 145.7750 MHz FM
        * \+ Skotterud L 144.6625 MHz FM
        * \+ Hokasen 145.7125 MHz FM
        * \+ Alvdalen 2 145.6000 MHz FM
        * \+ Torseterkampen 434.7500 MHz FM
        * \+ Notodden 434.9250 MHz FM
        * \+ Ralingen 434.8250 MHz FM
        * Drammen ändrad till Drammen 1
        * \+ Drammen 2 145.7250 MHz FM
        * \+ Drammen 3 434.7250 MHz FM
        * Kongsberg ändrad till Kongsberg 1
        * \+ Kongsberg 2 145.7000 MHz FM
        * \+ Kongsberg 3 434.6250 MHz FM
        * Notodden ändrad till Notodden 1
        * \+ Notodden 2 L 144.6750 MHz FM
        * \+ Larvik L 144.6500 MHz FM
        * \+ Oslo E 434.9750 MHz FM
        * \+ Vangsasen 434.7000 MHz DMR / D\-Star / C4FM
        * Hokasen ändrad till Hokasen 1
        * \+ Hokasen 2 434.6500 MHz FM / C4FM
        * \+ Hokasen 3 434.5625 MHz FM / C4FM
        * \+ Eidsvoll 434.8750 MHz FM / C4FM
        * Follo ändrad till Follo 1
        * \+ Follo 2 145.7875 MHz FM / C4FM
        * \+ Fredrikstad 145.6875 MHz FM / C4FM
        * Fredrikstad ändrad till Fredrikstad 1
        * \+ Fredrikstad 2 434.7000 MHz FM / C4FM
        * \+ Kongsvinger 3 145.6500 MHz FM
        * \+ Sunnhordland 145.6250 MHz FM
        * \+ Kirkenes 145.7500 MHz FM
        * \+ Kristianstad 4 145.6000 MHz FM / C4FM
        * Mo\_i\_Rana ändrad till Mo\_i\_Rana 1
        * \+ Mo\_i\_Rana 2 E 145.6750 MHz FM
        * \+ Vesteralen 145.6000 MHz FM / C4FM
        * Tromso ändrad till Tromso 1
        * \+ Tromso 2 434.7500 MHz FM
        * \+ S.\_Sunnmore E 145.7250 MHz FM
        * \+ Tromso 3 145.6250 MHz FM
        * \+ Mo\_i\_Rana 3 LI 145.3375 MHz FM
        * Mosjoen ändrad till Mosjoen 1
        * \+ Mosjoen 2 LI 145.2875 MHz FM
        * \+ Fosen 434.6250 MHz FM
        * \+ Fredrikstad 3 L 145.2500 MHz FM
        * \+ Arendal 145.7000 MHz FM
        * \+ Bjerkreim 145.7125 MHz FM
        * \+ Harpefoss 145.7250 MHz FM
        * \+ Moss E 145.6625 MHz FM
        * \+ Risor 145.7750 MHz FM
        * \+ Gardermoen 145.7375 MHz FM
        * Ralingen ändrad till Ralingen 1
        * \+ Ralingen 2 E 145.7625 MHz FM
        * Oslo E ändrad till Oslo 1 E
        * \+ Oslo 2 434.7750 MHz FM / C4FM
        * \+ Oslo 3 145.6000 MHz FM
        * Bergen ändrad till Bergen 1
        * \+ Bergen 2 E 145.7500 MHz FM
        * Stavanger ändrad till Stavanger 1
        * \+ Stavanger 2 145.7750 MHz FM
        * Egersund ändrad till Egersund 1
        * \+ Egersund 2 145.7250 MHz FM / C4FM
        * Haugesund ändrad till Haugesund 1
        * \+ Haugesund 2 434.6750 MHz FM
        * \+ Bergen 3 145.7750 MHz FM
        * \+ Follo 3 434.7500 MHz DMR / D\-Star / C4FM
        * \+ Sandefjord 434.8000 MHz FM
        * \+ Tonsberg 434.9500 MHz FM
        * \+ Kvelde 434.6750 MHz FM
        * \+ Holmestrand 434.6500 MHz FM / DMR
        * Sandefjord ändrad till Sandefjord 1
        * \+ Sandefjord 2 145.7500 MHz FM
        * Skien ändrad till Skien 1
        * \+ Skien 2 145.6500 MHz FM
        * \+ Horten 145.6250 MHz FM
        * \+ Gaustatoppen 145.6125 MHz FM
        * \+ Skien 3 434.6125 MHz FM / C4FM
        * \+ Barum 434.9250 MHz FM / DMR
        * \+ Hovassfjell 145.6000 MHz FM
        * \+ Nesodden 145.6750 MHz FM
        * \+ Kragero 434.8500 MHz FM
        * \+ Eirefjell 145.7125 MHz FM
        * \+ Skien 4 434.5875 MHz FM
        * \+ Tromso 4 145.7500 MHz FM
        * \+ Tromso 5 434.7250 MHz FM
        * \- Aalgaard 434.95000 MHz 
        * \- Aamot 434.70000 MHz 
        * \- Aasbygda 434.81250 MHz 
        * \- Bardufoss 434.65000 MHz 
        * \- Bergen 1 434.82500 MHz 
        * \- Bronnoysund 434.97500 MHz 
        * \- Egersund 1 145.58750 MHz 
        * \- Fauske 434.95000 MHz 
        * \- Geilo 434.65000 MHz 
        * \- Harstad 434.80000 MHz 
        * \- Haueheia 145.16250 MHz 
        * \- Hurdal 434.87500 MHz 
        * \- Hvittingen 434.65000 MHz 
        * \- Kolsas 434.92500 MHz 
        * \- Kongsvinger 2 434.71250 MHz 
        * \- Moi 434.86250 MHz 
        * \- Narvik 434.75000 MHz 
        * \- Oppegaard 434.75000 MHz 
        * \- Raufoss 434.97500 MHz 
        * \- Roverkollen 434.88750 MHz 
        * \- Sarpsborg 434.81250 MHz 
        * \- Stavanger 1 434.97500 MHz 
        * \- Stokke 434.55000 MHz 
        * \- Tromso 1 434.80000 MHz 
        * \- Verdal 1 434.60000 MHz 
    * OH
        * Helsinki ändrad till Helsinki 1
        * Lohja ändrad till Lohja 1
        * Lahti ändrad till Lahti 1
        * Mikkeli ändrad till Mikkeli 1
        * Kotka ändrad till Kotka 1
        * Jyvaskyla ändrad till Jyvaskyla 1
        * Jamsa Himos ändrad till Jamsa 1 Himos
        * Kokkola ändrad till Kokkola 1
        * Porvoo ändrad till Porvoo 1
        * Vantaa ändrad till Vantaa 1
        * Lappeenranta ändrad till Lappeenranta 1
        * Kouvola ändrad till Kouvola 1
        * Ylivieska ändrad till Ylivieska 1
        * Kuusamo ändrad till Kuusamo 1
        * Espoo ändrad till Espoo 1
        * Hameenlinna ändrad till Hameenlinna 1
        * Tervola ändrad till Tervola 1
        * Tampere 2 ändrad till Tampere 2 F
        * Tampere 3 ändrad till Tampere 3 F
    * OH0
        * \+ Dalkarby 145.6750 MHz FM
        * \+ Jomala 434.5500 MHz DMR
    * OH1
        * \+ Salo 145.7000 MHz FM
        * \+ Turku 145.7750 MHz FM
        * \+ Kiukainen 145.7250 MHz FM
        * \+ Kankaanpaa 145.6250 MHz FM
        * \+ Kaarina 145.6500 MHz FM
        * \+ Uusikaupunki 434.8250 MHz FM
        * \+ Rauma 434.6750 MHz FM
        * \+ Kokemaki 434.6500 MHz FM
        * \+ Jamijarvi 434.9750 MHz FM
        * Salo ändrad till Salo 1
        * \+ Salo 2 434.7000 MHz FM
        * \+ Parainen 434.8500 MHz FM
        * \+ Koski 434.9250 MHz FM
    * OH2
        * \+ Loviisa 145.6000 MHz FM
        * \+ Helsinki 2 145.7500 MHz FM
        * \+ Lohja 2 145.6000 MHz FM
        * \+ Porvoo 2 434.8750 MHz FM
        * Loviisa ändrad till Loviisa 1
        * \+ Loviisa 2 434.7000 MHz FM
        * \+ Artjarvi 434.7750 MHz FM
        * \+ Vantaa 2 434.9000 MHz FM
        * \+ Jarvenpaa 434.6500 MHz FM
        * \+ Lohja 3 434.7250 MHz FM
        * \+ Espoo 2 145.7875 MHz FM
        * \+ Espoo 3 145.6250 MHz FM / P25
        * \+ Espoo 4 434.8250 MHz FM / P25
    * OH3
        * \+ Lahti 2 145.7750 MHz FM
        * \+ Erkyla 145.7250 MHz FM
        * \+ Vesijako 434.8000 MHz FM
        * \+ Riihimaki 434.6750 MHz FM
        * \+ Hameenlinna 2 145.6750 MHz FM
        * \+ Hameenlinna 3 434.6250 MHz FM
        * \+ Forssa 145.6500 MHz FM
        * \+ Lahti 3 434.6000 MHz FM / C4FM
        * \+ Tampere 4 145.7500 MHz FM
        * \+ Tampere 5 434.8500 MHz FM
    * OH4
        * \+ Mikkeli 2 145.7500 MHz FM
        * \+ Pieksamaki 434.8000 MHz FM
        * Pieksamaki ändrad till Pieksamaki 1
        * \+ Pieksamaki 2 145.6750 MHz FM
        * \+ Savonlinna 145.6250 MHz FM
    * OH5
        * \+ Kotka 2 145.6500 MHz FM
        * \+ Kuusankoski 145.7000 MHz FM
        * \+ Lappeenranta 2 434.7750 MHz FM
        * \+ Kouvola 2 434.8500 MHz FM
        * \+ Hamina 434.9250 MHz FM
        * \+ Joutseno 145.7750 MHz FM
    * OH6
        * \+ Narpio 145.7000 MHz FM
        * \+ Jyvaskyla 2 145.7000 MHz FM
        * \+ Jakobstad E 145.6250 MHz FM
        * \+ Jamsa 2 145.6000 MHz FM
        * \+ Kokkola 2 145.7000 MHz FM
        * \+ Jamsankoski 434.7000 MHz FM
        * \+ Seinajoki 434.6750 MHz FM / C4FM / D\-Star
        * \+ Jyvaskyla 3 434.6500 MHz FM
        * \+ Kauhajoki 434.8750 MHz FM
        * \+ Teuva 434.9250 MHz FM
        * \+ Vaasa 434.7500 MHz FM
        * Narpio ändrad till Narpio 1
        * \+ Narpio 2 434.8000 MHz FM
        * \+ Jyvaskyla 4 434.7250 MHz FM
        * \+ Kokkola 3 434.8000 MHz FM
        * \+ Kaustinen 434.9000 MHz FM
        * Jakobstad E ändrad till Jakobstad 1 E
        * \+ Jakobstad 2 434.7000 MHz FM
        * \+ Saarijarvi F 434.5125 MHz DMR
        * Vaasa ändrad till Vaasa 1
        * \+ Vaasa 2 145.7500 MHz FM
        * \+ Pihtipudas 145.7750 MHz FM
        * Seinajoki ändrad till Seinajoki 1
        * \+ Seinajoki 2 145.6750 MHz FM / C4FM
        * \+ Lapua 145.6500 MHz FM
    * OH7
        * \+ Nurmes 145.6750 MHz FM
        * \+ Joensuu 145.7500 MHz FM
        * \+ Iisalmi 145.6500 MHz FM
        * Joensuu ändrad till Joensuu 1
        * \+ Joensuu 2 434.6500 MHz FM
        * Iisalmi ändrad till Iisalmi 1
        * \+ Iisalmi 2 434.7500 MHz FM
        * \+ Kuopio 145.6000 MHz FM
        * \+ Joensuu 3 145.7250 MHz FM
    * OH8
        * \+ Oulu 3 145.7500 MHz FM
        * \+ Nivala 145.6000 MHz FM
        * \+ Kajaani 145.7000 MHz FM
        * Kajaani ändrad till Kajaani 1
        * \+ Kajaani 2 434.6750 MHz FM
        * \+ Oulu 4 434.7500 MHz FM
        * \+ Pattijoki 434.9250 MHz FM
        * \+ Ylivieska 2 434.6000 MHz FM
        * \+ Kuusamo 2 434.7250 MHz FM
        * \+ Oulu 5 434.9750 MHz FM
    * OH9
        * \+ Kemijarvi 145.6500 MHz FM
        * \+ Rovaniemi 145.7000 MHz FM
        * Rovaniemi ändrad till Rovaniemi 1
        * \+ Rovaniemi 2 434.7000 MHz FM
        * \+ Kolari 145.6000 MHz FM
        * \+ Tervola 2 145.7750 MHz FM
        * \+ Tornio 434.7750 MHz FM
        * \+ Yllastunturi 434.6500 MHz FM
    * OZ
        * \+ Roret 145.7000 MHz FM
        * \+ Maribo 434.8250 MHz FM
        * \+ Vejle 434.9250 MHz FM
        * \+ Ringsted 434.6250 MHz FM
        * \+ Roskilde 434.8750 MHz FM
        * Frederikshavn ändrad till Frederikshavn 1
        * \+ Frederikshavn 2 434.9750 MHz FM
        * \+ Gilleleje 434.8500 MHz DMR
        * \+ Knivsbjerg 434.7250 MHz FM
        * \+ Eskebjerg 434.8000 MHz FM
        * \+ Vejrhoj 145.6000 MHz FM
        * \+ Hjorring 145.6125 MHz FM
        * \+ Vongshoj 145.6125 MHz FM
        * Herning ändrad till Herning 1
        * \+ Herning 2 145.6250 MHz FM
        * Ringsted ändrad till Ringsted 1
        * \+ Ringsted 2 145.6250 MHz FM
        * \+ Them 145.6375 MHz FM
        * \+ Odense 145.6500 MHz FM
        * \+ Esbjerg 145.6500 MHz FM
        * \+ Ostermarie 145.6500 MHz FM
        * \+ Bandholm 145.6500 MHz FM
        * \+ Randers 145.7250 MHz FM
        * \+ Hanstholm 145.7375 MHz FM
        * \+ Nykobing LI 433.5000 MHz FM
        * \+ Svendborg 145.7500 MHz FM
        * \+ Skive 145.7500 MHz FM
        * \+ Helsingor 145.6125 MHz FM / C4FM
        * \+ Hundborg 145.7875 MHz FM
        * Knivsbjerg ändrad till Knivsbjerg 1
        * \+ Knivsbjerg 2 145.7250 MHz FM
        * \+ Saby 145.7750 MHz FM
        * \+ Vissenbjerg 145.7000 MHz FM
        * Svendborg ändrad till Svendborg 1
        * \+ Svendborg 2 E 434.8750 MHz FM
        * Yding ändrad till Yding 1
        * \+ Yding 2 434.7500 MHz FM
        * \+ Yding 3 145.6750 MHz FM
        * \+ Dutterhoj 434.9250 MHz FM
        * \+ Grenaa 145.6625 MHz FM
        * \+ Vejby 145.7250 MHz FM
        * \+ Hobro 434.7250 MHz FM
        * \+ Skjoldbjerg 145.7375 MHz FM
        * \+ Vestjylland 145.6000 MHz FM
        * Helsingor ändrad till Helsingor 1
        * \+ Helsingor 2 434.6375 MHz DMR
        * \+ Aalborg 145.6500 MHz FM
        * Aalborg ändrad till Aalborg 1
        * \+ Aalborg 2 434.9625 MHz FM
        * \+ Vodskov 434.6750 MHz DMR
        * \+ Fredrikstad 4 434.6250 MHz DMR
        * \+ Frederikshavn 3 434.8250 MHz FM
        * \+ Aalborg 3 \+ 434.6875 MHz DMR
        * \+ Ringsted 3 434.8625 MHz FM
        * \+ Soerup 145.6875 MHz FM
        * \+ Ydby 145.7000 MHz FM
        * \+ Torphoej 145.7750 MHz FM
        * \+ Fredericia 145.7875 MHz FM
        * \+ Yding 4 434.5125 MHz DMR / D\-Star
        * Esbjerg ändrad till Esbjerg 1
        * \+ Esbjerg 2 434.9625 MHz FM
        * \+ Fredrikstad 5 434.7125 MHz DMR
        * \- Frederikshavn 1 434.71250 MHz 
        * \- Herning 1 434.71250 MHz 
        * \- Hillerod 434.68750 MHz 
        * \- Naestved 434.60000 MHz 
        * \- Skjern 434.77500 MHz 
        * \- Yding 1 434.67500 MHz 
    * SM0
        * Sandhamn ändrad till Sandhamn L
        * Kopparmora ändrad till Kopparmora L
        * Taby 2 ändrad till Taby 2 I
        * Stockholm City ändrad till Stockholm
        * Tyreso ändrad till Tyreso \+
        * \+ Kista 7 S 145.7875 MHz FM
        * \+ Hagsatra L 434.4250 MHz FM
        * \+ Haninge 5 434.5625 MHz DMR
        * Ingaro 2 S ändrad till Ingaro 2 E
        * Vastberga 1 ändrad till Vastberga 1 S
        * \+ Vallentuna 4 434.7000 MHz FM
        * \- Brandbergen 434.56250 MHz 
        * \- Ingaro 1 145.22500 MHz 
        * \- Nynashamn 5 145.73750 MHz 
        * \- Stockholm Norr S 145.78750 MHz 
        * \- Tullinge 145.66250 MHz 
        * \- Taby 1 434.70000 MHz 
    * SM2
        * Vannas 2 S ändrad till Vannas 2 SE
        * \+ Kalix\-Vattentorn 434.7250 MHz FM / DMR
        * Kiruna 4 S ändrad till Kiruna 4 LS
        * \- Kristineberg 145.67500 MHz 
    * SM3
        * Sundsvall 1 S ändrad till Sundsvall 1 SE
        * Ostersund 4 ändrad till Ostersund 4 E
        * Forsa 2 ändrad till Forsa 2 S
        * Krokom ändrad till Krokom L
        * \+ Forsa 4 145.6000 MHz FM
        * Osterfarnebo S ändrad till Osterfarnebo 1 S
        * \+ Osterfarnebo 2 S 434.8500 MHz FM
        * \- Forsa 1 145.61250 MHz 
        * \- Svedja S 145.60000 MHz 
        * \- Areskutan 145.72500 MHz 
        * \- Osterfarnebo 1 S 434.65000 MHz 
    * SM4
        * Filipstad 1 ändrad till Filipstad 1 L
        * Nyhammar ändrad till Nyhammar L
        * Grangesberg ändrad till Grangesberg L
        * Torsby 1 ändrad till Torsby 1 L
        * Orsa 1 ändrad till Orsa 1 E
        * Alvdalen S ändrad till Alvdalen 1 S
        * \+ Eksharad HI 433.2000 MHz DMR
        * Sunne 2 ändrad till Sunne 2 HI
        * Hagfors 2 ändrad till Hagfors 2 E
        * Leksand 2 ändrad till Leksand 2 I
        * Falun 1 S ändrad till Falun 1 SE
        * Malung ändrad till Malung H
        * Alvdalen 1 S ändrad till Alvdalen 1 LS
        * Nybble S ändrad till Nybble LS
        * Lindesberg 2 S ändrad till Lindesberg 2 LS
        * Orsa 3 S ändrad till Orsa 3 LS
        * \+ Karlstad S 145.5750 MHz FM
        * \- Vansbro 2 434.65000 MHz 
    * SM5
        * Sala 1 ändrad till Sala 1 E
        * Uppsala 3 ändrad till Uppsala 3 H
        * Eskilstuna 2 S ändrad till Eskilstuna 2 SE
        * Atvidaberg S ändrad till Atvidaberg SE
        * Norrkoping 1 S ändrad till Norrkoping 1 LSE
        * \+ Finspang 3 434.7000 MHz DMR
        * Stigtomta ändrad till Stigtomta LF
        * Uppsala 8 S ändrad till Uppsala 8 LS
        * Uppsala 9 S ändrad till Uppsala 9 LS
        * \- Eskilstuna 1 145.58750 MHz 
        * \- Finspang 2 434.81250 MHz 
        * \- Nykoping 1 145.47500 MHz 
    * SM6
        * \+ Guldheden 434.9750 MHz FM
        * Guldheden ändrad till Guldheden 1
        * \+ Guldheden 2 LE 144.5750 MHz FM
        * \+ Guldheden 3 434.7875 MHz DMR
        * \+ Guldheden 4 S 434.6500 MHz FM
        * \+ Guldheden 5 S 145.6500 MHz FM
        * \+ Guldheden 6 LE 144.6750 MHz FM
        * \+ Guldheden 7 434.6000 MHz FM / C4FM
        * \+ Orby 2 LA 434.2250 MHz FM
        * \+ Vargarda 434.8500 MHz FM
    * SM6 Gbg
        * Floda 1 ändrad till Floda 1 LI
        * Molndal 1 ändrad till Molndal 1 EI
        * Molndal 2 ändrad till Molndal 2 EI
        * Kortedala 1 ändrad till Kortedala 1 LE
        * Langedrag ändrad till Langedrag LE
        * Hono 1 ändrad till Hono 1 LE
        * Molnlycke ändrad till Molnlycke LE
        * Kungsbacka 1 ändrad till Kungsbacka 1 LE
        * \- Goteborg 1 144.57500 MHz 
        * \- Goteborg 2 144.67500 MHz 
        * \- Goteborg 3 S 145.65000 MHz 
        * \- Goteborg 4 S 434.65000 MHz 
        * \- Goteborg 5 434.67500 MHz 
        * \- Goteborg 6 434.78750 MHz 
        * \- Goteborg 7 434.97500 MHz 
        * \- Lunden 145.78750 MHz 
        * \- Ytterby S 145.78750 MHz 
    * SM6 Ovriga
        * Mariestad ändrad till Mariestad E
        * Boras 4 S ändrad till Boras 4
        * Skarsjon ändrad till Skarsjon LE
        * Boras 1 ändrad till Boras 1 LE
        * Halmstad 1 ändrad till Halmstad 1 S
        * Skene 1 ändrad till Skene 1 EI
        * Skene 3 ändrad till Skene 3 EI
        * Skene 2 ändrad till Skene 2 HI
        * Stenungsund 2 S ändrad till Stenungsund 2 SE
        * Myggenas ändrad till Myggenas LE
        * Hjo S ändrad till Hjo LS
        * Orby S ändrad till Orby LSE
        * Orby LSE ändrad till Orby 1 LSE
        * \- Falkenberg S 145.62500 MHz 
        * \- Hajom S 145.40000 MHz 
        * \- Istorp S 145.28750 MHz 
        * \- Stenungsund 3 S 434.56250 MHz 
    * SM7
        * \+ Soderasen S 145.6500 MHz FM
        * \+ Olofstrom 2 I 434.7125 MHz DMR / D\-Star
        * \+ Bredaryd 145.6875 MHz FM
        * Soderasen S ändrad till Soderasen 1 S
        * \+ Soderasen 2 434.6500 MHz FM / DMR
        * \+ Hillerstorp 434.6000 MHz FM
        * \+ Karlshamn 434.9250 MHz FM
        * \+ Farjestaden LSE 145.2375 MHz FM
        * \+ Borgholm 3 LS 145.3125 MHz FM
        * \+ Jonkoping 4 S 145.7000 MHz FM
        * \+ Sodra\_Vi 2 LAE 433.5000 MHz FM
        * \+ Hallandsas 2 S 434.6625 MHz FM
        * \+ Lonsboda 2 434.9500 MHz DMR / D\-Star
    * SM7 Ovriga
        * Borgholm 1 S ändrad till Borgholm 1 SE
        * Morbylanga S ändrad till Morbylanga SE
        * Boda S ändrad till Boda SE
        * Olofstrom ändrad till Olofstrom 1
        * Olofstrom 1 ändrad till Olofstrom 1 E
        * Ljungby S ändrad till Ljungby SE
        * Vaxjo 1 S ändrad till Vaxjo 1 SE
        * Algutsrum 3 S ändrad till Algutsrum 3 SE
        * Solvesborg ändrad till Solvesborg L
        * Algutsrum 1 S ändrad till Algutsrum 1 SE
        * Algutsrum 2 ändrad till Algutsrum 2 I
        * Ekenassjon 1 ändrad till Ekenassjon 1 H
        * Linderod ändrad till Linderod I
        * Moheda S ändrad till Moheda SE
        * Borgholm 2 S ändrad till Borgholm 2 SE
        * Sodra\_Vi ändrad till Sodra\_Vi 1
        * \- Aneby 1 145.77500 MHz 
        * \- Aneby 2 434.72500 MHz 
        * \- Aneby 3 434.92500 MHz 
        * \- Linneryd S 145.40000 MHz 
        * \- Svangsta 434.92500 MHz 
        * \- Varnamo 2 434.60000 MHz 
    * SM7 Skane
        * Gladsax 1 ändrad till Gladsax 1 I
        * Hallandsas ändrad till Hallandsas S
        * Everod S ändrad till Everod LS
        * Malmo 1 ändrad till Malmo 1 I
        * Hallandsas S ändrad till Hallandsas 1 S
        * Lonsboda ändrad till Lonsboda 1
        * \- Blentarp 1 145.67500 MHz 
        * \- Eslov 1 434.70000 MHz 
        * \- Helsingborg 1 S 145.65000 MHz 
        * \- Helsingborg 3 434.65000 MHz 
        * \- Hassleholm 145.76250 MHz 
        * \- Lonsboda 1 434.90000 MHz 
    * TF
        * \+ Bruaras 145.7500 MHz FM
        * \+ Reykjavik 145.6000 MHz FM
        * Reykjavik ändrad till Reykjavik 1
        * \+ Reykjavik 2 145.6500 MHz FM
        * \+ Akureyri 145.6250 MHz FM
        * \+ Burfell 145.7000 MHz FM

codeplugadmin 1.0 (2025\-04\-28)

## 2025\-03\-09 (SM0RGM)

SM0RUX/Pontus är silent key. Tänk gärna på Cancerfonden tel. 010\-199 10 10

## 2024\-10\-04 (SM0RGM)

* Ändrade kanaler per zon:
    * SM0
        * \+Haninge 4 434.6375 MHz SK0NN\-2

## 2024\-04\-15 (SM0RGM)

Release som "BETA 4". Ändringar:

* Alla kanaler har nu effektläge "Master" utom kanalerna för hotspots.
* Latitude och Longitude hämtade för de flesta repeatrar från SK6BA.
* APRS 1, APRS 2 och APRS US har nu APRS1 aktiverad.
* För radioapparater som har stöd för teman finns nu temat SM0RGM.gtm.

## 2024\-04\-07 (SM0RGM)

Release som "BETA 3". Ändringar:

* Effektlägen följer nu kodpluggen till Anytone:
    * Low \-> P1
    * Mid \-> P3
    * High \-> P5
    * Turbo \-> P9
* TG list = Default, Contact = None för alla kanaler (man kan antingen ha TG List eller Contact vald, inte både och)
* TalkerAlias = Text för både TS1 och TS2 för samtliga digitala kanaler (hämtar Line 1 och Line från Boot screen).
* Longitude och Latitude satt till 0 och 0 för samtliga kanaler för att förhindra att radion rapporterar avstånd till repeatern (i framtida versioner kommer verkliga positioner att läggas in för repeatrar om dessa är kända).
* Brottby 2 434.800 FM 77 Hz subton

Stort tack till SA0BUX Lars och SM0IKR Göran för tester, synpunkter, tips och rapporter.

## 2024\-04\-06 (SM0RGM)

Release som "BETA 2".

* Boot screen \-> Line 1 satt till N0CALL och Line 2 till Myname då dessa används som Talker Alias

## 2024\-04\-05 (SM0RGM)

Release som "BETA 1"

## 2024\-04\-03 (SM0RGM)

Första version för OpenGD77.

