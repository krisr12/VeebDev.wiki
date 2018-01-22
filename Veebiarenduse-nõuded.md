# Veebiarenduse nõuded: 

* ## HTTPS
HTTPS sai lisatud let encrypti abil, tõestuseks lehele [link.](webdevblog.me)
* ## Saidil on näidissisu
Saidile lisatud paar blogipostitust, näitamaks mis teemasi leht haldab: 
![](https://user-images.githubusercontent.com/22071460/34962371-17768c06-fa4c-11e7-8678-a06b8de0ef7a.png)
* ## Post Type
Loomaks post type-i kasutati antud õpetust: [Õpetus](http://www.wpbeginner.com/wp-tutorials/how-to-create-custom-post-types-in-wordpress/)
<br>
Ja Custom Post Type UI pluginat. Antud plugina abil loodi kaks post type: Arvustused ja Üritused.
* ## Saidil saab lisada kommentaare postitustele või e-poe puhul toodetele.
Selleks, et lisada postitustele kommentaare, paigaldati DISQUS plugin, mis on ka mobiilsel seadmel töötav (kuigi Wordpress võimaldab ka kohe automaatselt kommentaaride lisamine). Admini lehel pluginate alt otsides, leiab DISQUS-i vaevata üles. Seejärel tuleb lihtsalt see allalaadida ja aktiveerimise nuppu vajutada. Järgmiseks oleks vaja DISQUS lehel oma kasutaja luua, et saaks muuta kommentaaride sätteid. Sellel lehel saab ka kommentaare hallata, ehk kui valida, et kommenteerimisel, tuleb kõigepealt admin need approve-ima, siis see käib läbi DISQUS lehe. Kasutaja loomine on lihtne, nagu ikka. Tuleb ära märkida oma veebilehe aadress, ning plugin ongi valmis kasutamiseks. Wordpress pluginate alt DISQUS-ile vajutades, saab ligi selle Moderation lehele. Samuti saab ka Wordpressis plugina sätteid muuta.
![](https://user-images.githubusercontent.com/22071460/34962619-24999cec-fa4d-11e7-9215-b29393f56922.png)
* ## Saidil on kontaktivorm, mis kasutab spämmitõrjeks reCAPTCHA‘t või muud alternatiivi.
Kontaktivormi loomiseks kasutati Contact Form 7 pluginat, ja spämmitõrje aktiveerimiseks kasutasin google recaptcha saiti kus pidi lehe ühendama reCAPTCHA-ga. 
![](https://user-images.githubusercontent.com/22071460/34918637-81b2a0da-f95e-11e7-906e-424f0f11e096.png)
* ## Saidile on lisatud Google Analytics või alternatiiv.
Integreerisime lehele Google Analyticsi läbi MonsterInsight pluginni.
https://www.monsterinsights.com 
![](https://user-images.githubusercontent.com/22071460/34963131-8ef25f00-fa4f-11e7-861a-d361e8b4246c.png)
* ## Saidil on galerii (piltide vahetus töötab ka mobiilsel seadmel).
Kuna antud veebilehel ei ole põhirõhk piltidel, siis eraldi galerii selle jaoks ei olnud esmatähtis. Siiski loodi galerii kasutades pluginat NextGEN Gallery. Laadides plugin alla ilmub Wordpressi admini lehel menüüsse kõige alla eraldi Gallery valik. Saab lisada nii palju pilte kui soovid ja lisada galeriile nimi. Seejärel tuleb loodud galeriid lisada postitustele või lehtedele. Selleks ilmub postitust või lehte luues tekstiväljale iseenesest Attach Gallery nupp millel on roheline ruut ikooniks (enda katsetuse põhjal soovitan valida seda nuppu mis asub tekstiväljas, mitte seda mis on Add Media kõrval). Sealt saab valida juba valmis tehtud galerii:
![](https://user-images.githubusercontent.com/22071462/34963151-ac0eae72-fa4f-11e7-9e61-f88f6f9244b7.png)
![](https://user-images.githubusercontent.com/22071460/34963215-0e00a1d0-fa50-11e7-99c1-0dec10e68a5f.jpg)
* ## Saidil on erilahendusena ilus ja huvitav Not Found 404 leht.
Kasutatud õpetus:
https://codex.wordpress.org/Creating_an_Error_404_Page
<br>
Ascii pärineb siit:
https://www.ascii-code.com/ascii-art/buildings-and-places/fences.php
<br>
![](https://user-images.githubusercontent.com/22045387/34963159-bd346fd4-fa4f-11e7-8a7d-6a6b5ac95d7f.png)
* ## Saidil on töötav otsing.
Otsing oli wordpressi sisseehitatud ning toimiv:
![](https://user-images.githubusercontent.com/22071460/34963393-db77343a-fa50-11e7-95f3-d58c4a777f9d.png)
* ## Saidil on töötav RSS viide.
Wordpressi sisseehitatud: webdevblog.me/feed:
![](https://user-images.githubusercontent.com/22071460/34963482-74466334-fa51-11e7-93a0-55e78a76d137.png)
* ## Saidil on saidikaart XML kujul (ingl sitemap).
Sitemapi loomiseks kasutati Google XML sitemap-i pluginat.
<br>
Sitemap nähataval [siin.](https://webdevblog.me/sitemap.xml) 
* ## Saidi kujundus töötab hästi mobiilsel seadmel.
![](https://user-images.githubusercontent.com/22071460/34919402-1062e76a-f96c-11e7-978e-b52a308a1be6.jpg)
* ## Saidil on lahendatud varundamine väljaspool serverit (andmebaas ja failid).
Varundamiseks kasutasime pluginat BackupGuard. Plugin loob faili mis sisaldab kogu Wordpressi andmeid. Seejärel saab antud faili salvestada omale sobivale väljundile vajutades loodud failist paremal asuvale sinisele allalaadimis nupule. Allalaadida saab kahte faili: Backup ja Backup log. Need tuleks siis kuhugi salvestada nt Dropbox vms. Kuna meie rühmal ei olnud kusagil enam lisa ruumi, et varunuds salvetsada, siis salvestasin failid enda välise kõvaketta peale. 
![](https://user-images.githubusercontent.com/22071462/34960369-34c6434a-fa43-11e7-880d-20c3c3584532.png)
* ## FAVICON'id
Favicon varastatud siit:
<br>
https://www.ardentcreative.com/wp-content/uploads/2013/06/color_web-design-icon-1.png
<br>
Kasutatud plugin:
Favicon by RealFaviconGenerator
![](https://user-images.githubusercontent.com/22045387/34963173-cb9113de-fa4f-11e7-926b-fec6ce8acdfd.png)
* ## Saidil on üles ühe lehe või selle osa ulatuses A-B testimine.
A/B testimise plugin: Nelio A/B Testing. Lehe testimiseks valiti Heatmap, kuna see tundus kõige huvitavam ja uuem. Testiti Ürituste lehte. Experiments lehelt tuleb valida loodud eksperimendi juures nuppu Start, et eksperiment tööle panna (vajalik vist ainult Heatmapi puhul). Edaspidi on näha testimise tulemusi Neli A/B Testing nupule vajutades, mis on menüüs kohe alguses.
![](https://user-images.githubusercontent.com/22071462/34920084-b8701d7a-f975-11e7-904c-46ce99c8fc0f.png)
Katsetasime Nelio A/B Testingu heatmapi, kuid kahjuks ei saanud seda millegipärast tööle. Seega võtsime kasutusele Hotjari (https://www.hotjar.com) heatmapi. Protsess oli üllatavalt lihtne ja mugav. Pidi kasutaja tegema, parooli looma, domeeni sisestama ja kopeerima genereeritud koodi headerisse. Kogu protsessi saatis lihtne õpetus. Järgnev pilt näitab klikkide heatmappi.
![](https://4.bp.blogspot.com/-Xeb4PKjdVmQ/WmY6pLgcW-I/AAAAAAAAGn0/-3SpRs1ovUwpSagZAy41vJz_TanGhj2GgCLcBGAs/s1600/egwergewrg.png)
* ## Saidil on vähemalt ühe sotsiaalvõrgustiku (Twitter, Instagram, Facebook) postituste voog.
Et lehele sotsiaalvõrgustiku voog lisada, kasutati Facebook Feed WD pluginat. Otsustati lehel kasutada just Facebooki voogu, et saaks lisada DigiTechi lehe postitused lehele, kuna see sobiks väga hästi lehe sisuga kokku.  Loodud voog tuleb lisada ka lehe kujunduse muutmisel Widgetite alla, et see ka lehel nähtav oleks. Siin on valitud sätted:
![](https://user-images.githubusercontent.com/22071462/34920229-11c2279a-f978-11e7-820e-8dc514c522a6.png)
<br>
![](https://user-images.githubusercontent.com/22071462/34920228-11a6e110-f978-11e7-8bd8-9f468c97171b.png)