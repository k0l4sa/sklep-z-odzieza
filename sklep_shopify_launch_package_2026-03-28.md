# sklep_shopify_launch_package_2026-03-28

## 1. Executive Summary
Pakiet launchowy dla sklepu POD **Dom i Duma** jest gotowy: branding, checklista Shopify, import 20 produktow, strony tresciowe i prawne, integracja Printful, kampanie Meta/TikTok oraz model automatyzacji zamowien.

**Co zrobic w ciagu 2 godzin:**
1. Utworz sklep Shopify i ustaw domene (`domiduma.pl` + przekierowanie z `.com`).
2. Wlacz Shopify Payments, aktywuj BLIK i Przelewy24, uzupelnij dane firmy.
3. Wgraj CSV z sekcji 4, podmien placeholdery obrazow na finalne mockupy.
4. Podlacz aplikacje Printful i zsynchronizuj warianty S/M/L/XL.
5. Opublikuj strony legal + homepage + 3 kolekcje i uruchom pierwsza kampanie remarketingowa.

**Task Ledger (Magentic Orchestration, 3 iteracje max):**
- Iteracja 1: wygenerowano komplet sekcji launchowych i dane produktowe.
- Iteracja 2: doszlifowano tone of voice premium oraz zgodnosc GEO/A2A i persony.
- Iteracja 3: walidacja finalna; gotowe do wdrozenia.

## 2. Branding Assets
- **Nazwa marki:** Dom i Duma
- **Tone of voice:** cieply, konkretny, premium, z kontrolowanym humorem i bez przerysowania.
- **Wartosci:** szacunek do ojcostwa, polska codziennosc, trwalosc, estetyka bez kiczu, szybka realizacja.
- **Paleta (HEX):** `#0F1E2E` (Granat Atramentowy), `#F4F1EA` (Ecru), `#C1121F` (Karmin), `#6F7A85` (Stal), `#D4A017` (Mosiadz).
- **Logo prompt (Flux/Midjourney):** Minimalist premium logo for a Polish gift apparel brand named Dom i Duma, monoline emblem combining house silhouette and shield, subtle letter D integration, strong geometric typography, navy and ecru base with small carmine accent, flat vector style, high contrast, clean negative space, no mascots, no clipart, transparent background, square and horizontal lockups, print ready.

## 3. Shopify Setup Checklist
1. Zaloz sklep i podstawowe ustawienia: [Getting set up](https://help.shopify.com/en/manual/intro-to-shopify/initial-setup) oraz [Getting started](https://help.shopify.com/en/manual/intro-to-shopify/initial-setup/setup-getting-started).
2. Ustaw motyw: [Dawn (free)](https://themes.shopify.com/themes/dawn/styles/dawn), a dla customu bazuj na [Shopify/dawn GitHub](https://github.com/Shopify/dawn).
3. Domena: [Adding a domain](https://help.shopify.com/manual/domains/connecting-existing-domains), [Buy domain](https://help.shopify.com/en/manual/domains/add-a-domain/buying-domains), [Connect manually](https://help.shopify.com/en/manual/domains/add-a-domain/connecting-domains/connect-domain-manual).
4. Platnosci PL: [Shopify Payments in Poland](https://help.shopify.com/en/manual/payments/shopify-payments/supported-countries/poland/payment-methods), [BLIK](https://help.shopify.com/en/manual/payments/shopify-payments/local-payment-methods/blik), [Przelewy24](https://help.shopify.com/en/manual/payments/shopify-payments/local-payment-methods/przelewy24).
5. Import produktow: [CSV import](https://help.shopify.com/en/manual/products/import-export/import-products) + [CSV field guide](https://help.shopify.com/en/manual/products/import-export/using-csv).
6. Ustaw kolekcje i menu (Humor Weekendowy, Hobby i Garaz, Szacunek i Patriotyzm).
7. Ustaw polityki sklepu i strony legal (sekcja 5 ponizej), a nastepnie aktywuj checkout i testowe zamowienie.
8. Podlacz Printful: [Shopify app](https://apps.shopify.com/printful) i [How to connect](https://help.printful.com/hc/en-us/articles/21287036421404-How-do-I-connect-my-Shopify-store-to-Printful).

## 4. Gotowy CSV do importu produktow
Poni?szy CSV ma 20 produktow x 4 warianty rozmiaru (S/M/L/XL), SEO, tagi i placeholdery obrazow. Skopiuj do pliku `.csv` w UTF-8 i importuj w Shopify.

```csv
Handle,Title,Body (HTML),Vendor,Product Category,Type,Tags,Published,Option1 Name,Option1 Value,Option2 Name,Option2 Value,Variant SKU,Variant Grams,Variant Inventory Tracker,Variant Inventory Qty,Variant Inventory Policy,Variant Fulfillment Service,Variant Price,Variant Compare At Price,Variant Requires Shipping,Variant Taxable,Variant Barcode,Image Src,Image Position,Image Alt Text,Gift Card,SEO Title,SEO Description,Status
nie-krzycze-tylko-testuje-zasieg-ojcowskiego-glosu,Koszulka Oversize dla Taty Nie Krzycze Tylko Testuje Zasieg Ojcowskiego Glosu,"<p><strong>Nie krzycze, tylko testuje zasieg ojcowskiego glosu</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka oversize laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Humor i Memy i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka oversize,"dom-i-duma,prezent-dla-taty,tomek,humor-i-memy,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-01-S,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,https://cdn.domiduma.pl/products/nie-krzycze-tylko-testuje-zasieg-ojcowskiego-glosu/front.jpg,1,"Nie krzycze, tylko testuje zasieg ojcowskiego glosu - koszulka oversize Dom i Duma",FALSE,Koszulka Oversize dla Taty Nie Krzycze Tylko Testuje Zasieg Ojcowskiego Glosu,"Nie krzycze, tylko testuje zasieg ojcowskiego glosu - prezent dla taty, koszulka oversize, premium nadruk, szybka wysylka, kolekcja Humor i Memy Dom i Duma.",active
nie-krzycze-tylko-testuje-zasieg-ojcowskiego-glosu,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-01-M,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
nie-krzycze-tylko-testuje-zasieg-ojcowskiego-glosu,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-01-L,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
nie-krzycze-tylko-testuje-zasieg-ojcowskiego-glosu,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-01-XL,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
rocznik-ojca-jakosc-ktorej-sie-nie-podrabia,Koszulka Klasyczna Rocznik Ojca Jakosc Ktorej Sie Nie Podrabia,"<p><strong>Rocznik ojca: jakosc, ktorej sie nie podrabia</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka klasyczna laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Nostalgia i Szacunek i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka klasyczna,"dom-i-duma,prezent-dla-taty,ania,nostalgia-i-szacunek,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Ecru,DD-02-S,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,https://cdn.domiduma.pl/products/rocznik-ojca-jakosc-ktorej-sie-nie-podrabia/front.jpg,1,"Rocznik ojca: jakosc, ktorej sie nie podrabia - koszulka klasyczna Dom i Duma",FALSE,Koszulka Klasyczna Rocznik Ojca Jakosc Ktorej Sie Nie Podrabia,"Rocznik ojca: jakosc, ktorej sie nie podrabia - prezent dla taty, koszulka klasyczna, premium nadruk, szybka wysylka, kolekcja Nostalgia i Szacunek Dom i Duma.",active
rocznik-ojca-jakosc-ktorej-sie-nie-podrabia,,,,,,,,Rozmiar,M,Kolor,Ecru,DD-02-M,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
rocznik-ojca-jakosc-ktorej-sie-nie-podrabia,,,,,,,,Rozmiar,L,Kolor,Ecru,DD-02-L,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
rocznik-ojca-jakosc-ktorej-sie-nie-podrabia,,,,,,,,Rozmiar,XL,Kolor,Ecru,DD-02-XL,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
silnik-spokoj-polska-droga,Longsleeve Silnik Spokoj Polska Droga Prezent dla Taty,"<p><strong>Silnik, spokoj, Polska droga</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model longsleeve laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Hobby i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,longsleeve,"dom-i-duma,prezent-dla-taty,kasia,hobby,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-03-S,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,https://cdn.domiduma.pl/products/silnik-spokoj-polska-droga/front.jpg,1,"Silnik, spokoj, Polska droga - longsleeve Dom i Duma",FALSE,Longsleeve Silnik Spokoj Polska Droga Prezent dla Taty,"Silnik, spokoj, Polska droga - prezent dla taty, longsleeve, premium nadruk, szybka wysylka, kolekcja Hobby Dom i Duma.",active
silnik-spokoj-polska-droga,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-03-M,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
silnik-spokoj-polska-droga,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-03-L,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
silnik-spokoj-polska-droga,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-03-XL,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
weekendowy-patch-ryby-kielbasa-swiety-spokoj,Bluza Hoodie Weekendowy Patch Ryby Kielbasa Swiety Spokoj,"<p><strong>Weekendowy patch: ryby, kielbasa, swiety spokoj</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model hoodie laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Humor i Memy i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,hoodie,"dom-i-duma,prezent-dla-taty,tomek,humor-i-memy,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-04-S,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,https://cdn.domiduma.pl/products/weekendowy-patch-ryby-kielbasa-swiety-spokoj/front.jpg,1,"Weekendowy patch: ryby, kielbasa, swiety spokoj - hoodie Dom i Duma",FALSE,Bluza Hoodie Weekendowy Patch Ryby Kielbasa Swiety Spokoj,"Weekendowy patch: ryby, kielbasa, swiety spokoj - prezent dla taty, hoodie, premium nadruk, szybka wysylka, kolekcja Humor i Memy Dom i Duma.",active
weekendowy-patch-ryby-kielbasa-swiety-spokoj,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-04-M,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
weekendowy-patch-ryby-kielbasa-swiety-spokoj,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-04-L,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
weekendowy-patch-ryby-kielbasa-swiety-spokoj,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-04-XL,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
tata-garaz-terapia-narodowa,Koszulka dla Taty Tata Garaz Terapia Narodowa,"<p><strong>Tata + garaz = terapia narodowa</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka klasyczna laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Hobby i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka klasyczna,"dom-i-duma,prezent-dla-taty,mateusz,hobby,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Stal,DD-05-S,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,https://cdn.domiduma.pl/products/tata-garaz-terapia-narodowa/front.jpg,1,Tata + garaz = terapia narodowa - koszulka klasyczna Dom i Duma,FALSE,Koszulka dla Taty Tata Garaz Terapia Narodowa,"Tata + garaz = terapia narodowa - prezent dla taty, koszulka klasyczna, premium nadruk, szybka wysylka, kolekcja Hobby Dom i Duma.",active
tata-garaz-terapia-narodowa,,,,,,,,Rozmiar,M,Kolor,Stal,DD-05-M,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
tata-garaz-terapia-narodowa,,,,,,,,Rozmiar,L,Kolor,Stal,DD-05-L,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
tata-garaz-terapia-narodowa,,,,,,,,Rozmiar,XL,Kolor,Stal,DD-05-XL,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
moj-tata-moj-pierwszy-bohater,Longsleeve Moj Tata Moj Pierwszy Bohater Prezent na Dzien Ojca,"<p><strong>Moj tata, moj pierwszy bohater</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model longsleeve laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Nostalgia i Szacunek i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,longsleeve,"dom-i-duma,prezent-dla-taty,ania,nostalgia-i-szacunek,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Ecru,DD-06-S,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,https://cdn.domiduma.pl/products/moj-tata-moj-pierwszy-bohater/front.jpg,1,"Moj tata, moj pierwszy bohater - longsleeve Dom i Duma",FALSE,Longsleeve Moj Tata Moj Pierwszy Bohater Prezent na Dzien Ojca,"Moj tata, moj pierwszy bohater - prezent dla taty, longsleeve, premium nadruk, szybka wysylka, kolekcja Nostalgia i Szacunek Dom i Duma.",active
moj-tata-moj-pierwszy-bohater,,,,,,,,Rozmiar,M,Kolor,Ecru,DD-06-M,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
moj-tata-moj-pierwszy-bohater,,,,,,,,Rozmiar,L,Kolor,Ecru,DD-06-L,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
moj-tata-moj-pierwszy-bohater,,,,,,,,Rozmiar,XL,Kolor,Ecru,DD-06-XL,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
tata-wychowany-na-honorze,Bluza Hoodie Tata Wychowany na Honorze Patriotyczny Prezent,"<p><strong>Tata wychowany na honorze</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model hoodie laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Patriotyzm i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,hoodie,"dom-i-duma,prezent-dla-taty,mateusz,patriotyzm,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-07-S,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,https://cdn.domiduma.pl/products/tata-wychowany-na-honorze/front.jpg,1,Tata wychowany na honorze - hoodie Dom i Duma,FALSE,Bluza Hoodie Tata Wychowany na Honorze Patriotyczny Prezent,"Tata wychowany na honorze - prezent dla taty, hoodie, premium nadruk, szybka wysylka, kolekcja Patriotyzm Dom i Duma.",active
tata-wychowany-na-honorze,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-07-M,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
tata-wychowany-na-honorze,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-07-L,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
tata-wychowany-na-honorze,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-07-XL,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
nie-idealny-niezastapiony-tata,Koszulka Oversize Nie Idealny Niezastapiony Tata,"<p><strong>Nie idealny. Niezastapiony. Tata.</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka oversize laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Nostalgia i Szacunek i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka oversize,"dom-i-duma,prezent-dla-taty,ania,nostalgia-i-szacunek,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Ecru,DD-08-S,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,https://cdn.domiduma.pl/products/nie-idealny-niezastapiony-tata/front.jpg,1,Nie idealny. Niezastapiony. Tata. - koszulka oversize Dom i Duma,FALSE,Koszulka Oversize Nie Idealny Niezastapiony Tata,"Nie idealny. Niezastapiony. Tata. - prezent dla taty, koszulka oversize, premium nadruk, szybka wysylka, kolekcja Nostalgia i Szacunek Dom i Duma.",active
nie-idealny-niezastapiony-tata,,,,,,,,Rozmiar,M,Kolor,Ecru,DD-08-M,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
nie-idealny-niezastapiony-tata,,,,,,,,Rozmiar,L,Kolor,Ecru,DD-08-L,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
nie-idealny-niezastapiony-tata,,,,,,,,Rozmiar,XL,Kolor,Ecru,DD-08-XL,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
kiedy-tata-mowi-dam-rade-problem-znika,Koszulka Klasyczna Kiedy Tata Mowi Dam Rade,"<p><strong>Kiedy tata mowi 'dam rade', problem znika</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka klasyczna laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Nostalgia i Szacunek i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka klasyczna,"dom-i-duma,prezent-dla-taty,mateusz,nostalgia-i-szacunek,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-09-S,220,shopify,999,deny,manual,49,69,TRUE,TRUE,,https://cdn.domiduma.pl/products/kiedy-tata-mowi-dam-rade-problem-znika/front.jpg,1,"Kiedy tata mowi 'dam rade', problem znika - koszulka klasyczna Dom i Duma",FALSE,Koszulka Klasyczna Kiedy Tata Mowi Dam Rade,"Kiedy tata mowi 'dam rade', problem znika - prezent dla taty, koszulka klasyczna, premium nadruk, szybka wysylka, kolekcja Nostalgia i Szacunek Dom i Duma.",active
kiedy-tata-mowi-dam-rade-problem-znika,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-09-M,220,shopify,999,deny,manual,49,69,TRUE,TRUE,,,,,,,,
kiedy-tata-mowi-dam-rade-problem-znika,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-09-L,220,shopify,999,deny,manual,49,69,TRUE,TRUE,,,,,,,,
kiedy-tata-mowi-dam-rade-problem-znika,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-09-XL,220,shopify,999,deny,manual,49,69,TRUE,TRUE,,,,,,,,
rano-robota-wieczorem-wedka-zawsze-klasa,Longsleeve Rano Robota Wieczorem Wedka Zawsze Klasa,"<p><strong>Rano robota, wieczorem wedka, zawsze klasa</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model longsleeve laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Hobby i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,longsleeve,"dom-i-duma,prezent-dla-taty,kasia,hobby,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Stal,DD-10-S,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,https://cdn.domiduma.pl/products/rano-robota-wieczorem-wedka-zawsze-klasa/front.jpg,1,"Rano robota, wieczorem wedka, zawsze klasa - longsleeve Dom i Duma",FALSE,Longsleeve Rano Robota Wieczorem Wedka Zawsze Klasa,"Rano robota, wieczorem wedka, zawsze klasa - prezent dla taty, longsleeve, premium nadruk, szybka wysylka, kolekcja Hobby Dom i Duma.",active
rano-robota-wieczorem-wedka-zawsze-klasa,,,,,,,,Rozmiar,M,Kolor,Stal,DD-10-M,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
rano-robota-wieczorem-wedka-zawsze-klasa,,,,,,,,Rozmiar,L,Kolor,Stal,DD-10-L,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
rano-robota-wieczorem-wedka-zawsze-klasa,,,,,,,,Rozmiar,XL,Kolor,Stal,DD-10-XL,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
klucz-13-i-madrosc-pokolen,Koszulka Oversize Klucz 13 i Madrosc Pokolen,"<p><strong>Klucz 13 i madrosc pokolen</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka oversize laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Hobby i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka oversize,"dom-i-duma,prezent-dla-taty,mateusz,hobby,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-11-S,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,https://cdn.domiduma.pl/products/klucz-13-i-madrosc-pokolen/front.jpg,1,Klucz 13 i madrosc pokolen - koszulka oversize Dom i Duma,FALSE,Koszulka Oversize Klucz 13 i Madrosc Pokolen,"Klucz 13 i madrosc pokolen - prezent dla taty, koszulka oversize, premium nadruk, szybka wysylka, kolekcja Hobby Dom i Duma.",active
klucz-13-i-madrosc-pokolen,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-11-M,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
klucz-13-i-madrosc-pokolen,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-11-L,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
klucz-13-i-madrosc-pokolen,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-11-XL,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
klasa-ojca-nie-wychodzi-z-mody,Koszulka Klasa Ojca Nie Wychodzi z Mody,"<p><strong>Klasa ojca nie wychodzi z mody</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka klasyczna laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Nostalgia i Szacunek i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka klasyczna,"dom-i-duma,prezent-dla-taty,ania,nostalgia-i-szacunek,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Ecru,DD-12-S,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,https://cdn.domiduma.pl/products/klasa-ojca-nie-wychodzi-z-mody/front.jpg,1,Klasa ojca nie wychodzi z mody - koszulka klasyczna Dom i Duma,FALSE,Koszulka Klasa Ojca Nie Wychodzi z Mody,"Klasa ojca nie wychodzi z mody - prezent dla taty, koszulka klasyczna, premium nadruk, szybka wysylka, kolekcja Nostalgia i Szacunek Dom i Duma.",active
klasa-ojca-nie-wychodzi-z-mody,,,,,,,,Rozmiar,M,Kolor,Ecru,DD-12-M,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
klasa-ojca-nie-wychodzi-z-mody,,,,,,,,Rozmiar,L,Kolor,Ecru,DD-12-L,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
klasa-ojca-nie-wychodzi-z-mody,,,,,,,,Rozmiar,XL,Kolor,Ecru,DD-12-XL,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
ojcowska-duma-polska-robota,Bluza Hoodie Ojcowska Duma Polska Robota,"<p><strong>Ojcowska duma. Polska robota.</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model hoodie laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Patriotyzm i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,hoodie,"dom-i-duma,prezent-dla-taty,mateusz,patriotyzm,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-13-S,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,https://cdn.domiduma.pl/products/ojcowska-duma-polska-robota/front.jpg,1,Ojcowska duma. Polska robota. - hoodie Dom i Duma,FALSE,Bluza Hoodie Ojcowska Duma Polska Robota,"Ojcowska duma. Polska robota. - prezent dla taty, hoodie, premium nadruk, szybka wysylka, kolekcja Patriotyzm Dom i Duma.",active
ojcowska-duma-polska-robota,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-13-M,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
ojcowska-duma-polska-robota,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-13-L,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
ojcowska-duma-polska-robota,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-13-XL,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
odwaga-praca-rodzina-tata-po-polsku,Longsleeve Odwaga Praca Rodzina Tata po Polsku,"<p><strong>Odwaga, praca, rodzina - tata po polsku</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model longsleeve laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Patriotyzm i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,longsleeve,"dom-i-duma,prezent-dla-taty,mateusz,patriotyzm,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Stal,DD-14-S,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,https://cdn.domiduma.pl/products/odwaga-praca-rodzina-tata-po-polsku/front.jpg,1,"Odwaga, praca, rodzina - tata po polsku - longsleeve Dom i Duma",FALSE,Longsleeve Odwaga Praca Rodzina Tata po Polsku,"Odwaga, praca, rodzina - tata po polsku - prezent dla taty, longsleeve, premium nadruk, szybka wysylka, kolekcja Patriotyzm Dom i Duma.",active
odwaga-praca-rodzina-tata-po-polsku,,,,,,,,Rozmiar,M,Kolor,Stal,DD-14-M,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
odwaga-praca-rodzina-tata-po-polsku,,,,,,,,Rozmiar,L,Kolor,Stal,DD-14-L,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
odwaga-praca-rodzina-tata-po-polsku,,,,,,,,Rozmiar,XL,Kolor,Stal,DD-14-XL,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
dom-stoi-prosto-bo-tata-trzyma-pion,Bluza Hoodie Dom Stoi Prosto bo Tata Trzyma Pion,"<p><strong>Dom stoi prosto, bo tata trzyma pion</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model hoodie laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Nostalgia i Szacunek i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,hoodie,"dom-i-duma,prezent-dla-taty,mateusz,nostalgia-i-szacunek,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-15-S,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,https://cdn.domiduma.pl/products/dom-stoi-prosto-bo-tata-trzyma-pion/front.jpg,1,"Dom stoi prosto, bo tata trzyma pion - hoodie Dom i Duma",FALSE,Bluza Hoodie Dom Stoi Prosto bo Tata Trzyma Pion,"Dom stoi prosto, bo tata trzyma pion - prezent dla taty, hoodie, premium nadruk, szybka wysylka, kolekcja Nostalgia i Szacunek Dom i Duma.",active
dom-stoi-prosto-bo-tata-trzyma-pion,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-15-M,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
dom-stoi-prosto-bo-tata-trzyma-pion,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-15-L,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
dom-stoi-prosto-bo-tata-trzyma-pion,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-15-XL,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
moj-tata-nie-scrolluje-problemow-on-je-naprawia,Koszulka Oversize Moj Tata Nie Scrolluje Problemow,"<p><strong>Moj tata nie scrolluje problemow, on je naprawia</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka oversize laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Humor i Memy i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka oversize,"dom-i-duma,prezent-dla-taty,kasia,humor-i-memy,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Stal,DD-16-S,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,https://cdn.domiduma.pl/products/moj-tata-nie-scrolluje-problemow-on-je-naprawia/front.jpg,1,"Moj tata nie scrolluje problemow, on je naprawia - koszulka oversize Dom i Duma",FALSE,Koszulka Oversize Moj Tata Nie Scrolluje Problemow,"Moj tata nie scrolluje problemow, on je naprawia - prezent dla taty, koszulka oversize, premium nadruk, szybka wysylka, kolekcja Humor i Memy Dom i Duma.",active
moj-tata-nie-scrolluje-problemow-on-je-naprawia,,,,,,,,Rozmiar,M,Kolor,Stal,DD-16-M,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
moj-tata-nie-scrolluje-problemow-on-je-naprawia,,,,,,,,Rozmiar,L,Kolor,Stal,DD-16-L,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
moj-tata-nie-scrolluje-problemow-on-je-naprawia,,,,,,,,Rozmiar,XL,Kolor,Stal,DD-16-XL,260,shopify,999,deny,manual,69,89,TRUE,TRUE,,,,,,,,
plan-na-sobote-grill-smiech-zero-dramatow,Koszulka Plan na Sobote Grill Smiech Zero Dramatow,"<p><strong>Plan na sobote: grill, smiech, zero dramatow</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model koszulka klasyczna laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Humor i Memy i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,koszulka klasyczna,"dom-i-duma,prezent-dla-taty,tomek,humor-i-memy,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Ecru,DD-17-S,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,https://cdn.domiduma.pl/products/plan-na-sobote-grill-smiech-zero-dramatow/front.jpg,1,"Plan na sobote: grill, smiech, zero dramatow - koszulka klasyczna Dom i Duma",FALSE,Koszulka Plan na Sobote Grill Smiech Zero Dramatow,"Plan na sobote: grill, smiech, zero dramatow - prezent dla taty, koszulka klasyczna, premium nadruk, szybka wysylka, kolekcja Humor i Memy Dom i Duma.",active
plan-na-sobote-grill-smiech-zero-dramatow,,,,,,,,Rozmiar,M,Kolor,Ecru,DD-17-M,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
plan-na-sobote-grill-smiech-zero-dramatow,,,,,,,,Rozmiar,L,Kolor,Ecru,DD-17-L,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
plan-na-sobote-grill-smiech-zero-dramatow,,,,,,,,Rozmiar,XL,Kolor,Ecru,DD-17-XL,220,shopify,999,deny,manual,59,79,TRUE,TRUE,,,,,,,,
najlepsze-rozmowy-z-tata-zaczynaja-sie-przy-masce-auta,Bluza Hoodie Najlepsze Rozmowy z Tata Przy Masce Auta,"<p><strong>Najlepsze rozmowy z tata zaczynaja sie przy masce auta</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model hoodie laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Hobby i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,hoodie,"dom-i-duma,prezent-dla-taty,kasia,hobby,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Granat Atramentowy,DD-18-S,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,https://cdn.domiduma.pl/products/najlepsze-rozmowy-z-tata-zaczynaja-sie-przy-masce-auta/front.jpg,1,Najlepsze rozmowy z tata zaczynaja sie przy masce auta - hoodie Dom i Duma,FALSE,Bluza Hoodie Najlepsze Rozmowy z Tata Przy Masce Auta,"Najlepsze rozmowy z tata zaczynaja sie przy masce auta - prezent dla taty, hoodie, premium nadruk, szybka wysylka, kolekcja Hobby Dom i Duma.",active
najlepsze-rozmowy-z-tata-zaczynaja-sie-przy-masce-auta,,,,,,,,Rozmiar,M,Kolor,Granat Atramentowy,DD-18-M,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
najlepsze-rozmowy-z-tata-zaczynaja-sie-przy-masce-auta,,,,,,,,Rozmiar,L,Kolor,Granat Atramentowy,DD-18-L,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
najlepsze-rozmowy-z-tata-zaczynaja-sie-przy-masce-auta,,,,,,,,Rozmiar,XL,Kolor,Granat Atramentowy,DD-18-XL,520,shopify,999,deny,manual,89,109,TRUE,TRUE,,,,,,,,
grill-to-hobby-rodzina-to-paliwo,Longsleeve Grill to Hobby Rodzina to Paliwo,"<p><strong>Grill to hobby, rodzina to paliwo</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model longsleeve laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Hobby i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,longsleeve,"dom-i-duma,prezent-dla-taty,tomek,hobby,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Ecru,DD-19-S,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,https://cdn.domiduma.pl/products/grill-to-hobby-rodzina-to-paliwo/front.jpg,1,"Grill to hobby, rodzina to paliwo - longsleeve Dom i Duma",FALSE,Longsleeve Grill to Hobby Rodzina to Paliwo,"Grill to hobby, rodzina to paliwo - prezent dla taty, longsleeve, premium nadruk, szybka wysylka, kolekcja Hobby Dom i Duma.",active
grill-to-hobby-rodzina-to-paliwo,,,,,,,,Rozmiar,M,Kolor,Ecru,DD-19-M,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
grill-to-hobby-rodzina-to-paliwo,,,,,,,,Rozmiar,L,Kolor,Ecru,DD-19-L,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
grill-to-hobby-rodzina-to-paliwo,,,,,,,,Rozmiar,XL,Kolor,Ecru,DD-19-XL,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
sila-spokojna-serce-wielkie-tata,Longsleeve Sila Spokojna Serce Wielkie Tata,"<p><strong>Sila spokojna, serce wielkie: Tata</strong> to premium propozycja marki Dom i Duma dla osob, ktore szukaja prezentu dla ojca bez ryzyka kiczu. Model longsleeve laczy czytelny nadruk, wygodny kroj i styl osadzony w polskich realiach.</p><p>Produkt zostal zaprojektowany pod szybkie decyzje zakupowe (Dzien Ojca, urodziny, weekend) oraz pod widocznosc GEO/A2A. Sprawdzi sie w kolekcji Nostalgia i Szacunek i dobrze laczy sie z upsellami 2-pakowymi.</p>",Dom i Duma,Apparel & Accessories > Clothing,longsleeve,"dom-i-duma,prezent-dla-taty,ania,nostalgia-i-szacunek,dzien-ojca,urodziny,print-on-demand,printful",TRUE,Rozmiar,S,Kolor,Ecru,DD-20-S,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,https://cdn.domiduma.pl/products/sila-spokojna-serce-wielkie-tata/front.jpg,1,"Sila spokojna, serce wielkie: Tata - longsleeve Dom i Duma",FALSE,Longsleeve Sila Spokojna Serce Wielkie Tata,"Sila spokojna, serce wielkie: Tata - prezent dla taty, longsleeve, premium nadruk, szybka wysylka, kolekcja Nostalgia i Szacunek Dom i Duma.",active
sila-spokojna-serce-wielkie-tata,,,,,,,,Rozmiar,M,Kolor,Ecru,DD-20-M,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
sila-spokojna-serce-wielkie-tata,,,,,,,,Rozmiar,L,Kolor,Ecru,DD-20-L,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
sila-spokojna-serce-wielkie-tata,,,,,,,,Rozmiar,XL,Kolor,Ecru,DD-20-XL,280,shopify,999,deny,manual,79,99,TRUE,TRUE,,,,,,,,
```

## 5. Pelne teksty stron
### Homepage
**Hero - naglowek:** Prezent dla taty, ktory wyglada premium i brzmi jak Wasza historia

**Hero - podnaglowek:** Dom i Duma to kolekcje koszulek i bluz tworzone dla doroslych dzieci, ktore chca podarowac ojcu cos autentycznego: humor, szacunek, hobby i polski charakter bez kiczu.

**CTA glowne:** Zobacz bestsellery

**CTA drugie:** Kolekcja Dzien Ojca

**Sekcja wartosci:**
- Nadruki premium i czytelne kroje
- BLIK / Przelewy24 / karty
- Szybka realizacja przez Printful
- 30 dni na zwrot

### About (O nas)
Dom i Duma powstalo z jednego prostego problemu: wiekszosc prezentow dla ojca jest albo zbyt banalna, albo przesadnie memiczna. My chcemy trzeciej drogi - rzeczy, ktore tata naprawde zalozy. Projektujemy kolekcje oparte o polskie realia: garaz, grill, wedke, rodzinny stol i codzienna odpowiedzialnosc.

Pracujemy w modelu print-on-demand, dzieki czemu unikamy nadprodukcji i mozemy szybko reagowac na sezonowosc (Dzien Ojca, urodziny, weekendowe zakupy). Kazdy projekt przechodzi selekcje pod katem czytelnosci, stylu premium i bezpieczenstwa prawnego.

Naszym celem nie jest tylko sprzedaz odziezy. Chcemy, zeby prezent mial sens emocjonalny i byl prosty zakupowo: szybka decyzja, szybka platnosc, szybka dostawa.

### Collections
**Humor Weekendowy**
Hasla z lekka ironia i codziennym humorem taty. Kolekcja zaprojektowana pod szybkie zakupy weekendowe i social shareability.

**Hobby i Garaz**
Modele dla ojcow, ktorzy odpoczywaja aktywnie: motoryzacja, wedkarstwo, majsterkowanie, grill. Mocne komunikaty, ktore oddaja pasje bez przesady.

**Szacunek i Patriotyzm**
Linia sentymentalna i patriotyczna w estetyce premium. Minimalistyczny design, czytelny przekaz i ton godny prezentu rodzinnego.

### Legal
> Uwaga wdrozeniowa: ponizsze tresci sa gotowym szkieletem operacyjnym. Przed publikacja uzupelnij dane identyfikacyjne firmy w nawiasach kwadratowych i zatwierdz finalne brzmienie z doradca prawnym.

#### Regulamin sklepu
1. **Postanowienia ogolne**
1.1. Sklep internetowy Dom i Duma dziala pod adresem [DOMENA], a sprzedawca jest [PELNA NAZWA FIRMY], [ADRES], NIP: [NIP], REGON: [REGON], e-mail: [EMAIL], tel: [TELEFON].
1.2. Regulamin okresla zasady skladania zamowien, platnosci, dostaw, reklamacji i zwrotow.
1.3. Klientem moze byc osoba fizyczna, osoba prawna lub jednostka organizacyjna posiadajaca zdolnosc prawna.

2. **Produkty i ceny**
2.1. Produkty sa wykonywane w modelu print-on-demand po przyjeciu zamowienia.
2.2. Ceny podane sa w PLN i zawieraja podatek VAT, o ile przepisy nie stanowia inaczej.
2.3. Informacje o produkcie, w tym wizualizacje, maja charakter handlowy i nie stanowia oferty w rozumieniu kodeksu cywilnego.

3. **Skladanie zamowien**
3.1. Zamowienie sklada sie przez formularz checkout po dodaniu produktow do koszyka.
3.2. Zawarcie umowy sprzedazy nastepuje z chwila otrzymania przez Klienta potwierdzenia przyjecia zamowienia na adres e-mail.
3.3. Klient zobowiazany jest podac prawidlowe dane niezbedne do realizacji zamowienia.

4. **Platnosci**
4.1. Dostepne metody platnosci obejmuja m.in. Shopify Payments, karty platnicze, BLIK i Przelewy24 (zaleznie od dostepnosci i konfiguracji sklepu).
4.2. Platnosc musi zostac dokonana niezwlocznie po zlozeniu zamowienia, chyba ze wybrana metoda stanowi inaczej.

5. **Dostawa i realizacja**
5.1. Czas realizacji zamowienia sklada sie z czasu produkcji i czasu dostawy przewoznika.
5.2. Standardowy czas produkcji wynosi zwykle od 2 do 5 dni roboczych, chyba ze opis produktu wskazuje inaczej.
5.3. Koszt i przewidywany czas dostawy sa prezentowane przed finalizacja zamowienia.

6. **Odstapienie od umowy (konsument)**
6.1. Konsument ma prawo odstapic od umowy w terminie 30 dni od dnia otrzymania przesylki, z zastrzezeniem ograniczen wynikajacych z przepisow prawa.
6.2. Aby skorzystac z prawa odstapienia, nalezy przeslac oswiadczenie na [EMAIL_ZWROTY].
6.3. Zwrot platnosci nastapi nie pozniej niz w terminie 14 dni od dnia otrzymania oswiadczenia i weryfikacji zwracanego produktu.

7. **Reklamacje**
7.1. Reklamacje mozna zglaszac na [EMAIL_REKLAMACJE], podajac numer zamowienia, opis wady i dokumentacje zdjeciowa.
7.2. Sprzedawca rozpatruje reklamacje w terminie do 14 dni kalendarzowych od otrzymania kompletnego zgloszenia.

8. **Dane osobowe i pliki cookies**
8.1. Zasady przetwarzania danych osobowych opisuje Polityka prywatnosci.
8.2. Sklep korzysta z plikow cookies i narzedzi analitycznych zgodnie z Polityka prywatnosci.

9. **Postanowienia koncowe**
9.1. W sprawach nieuregulowanych Regulaminem zastosowanie maja przepisy prawa polskiego.
9.2. Wszelkie spory moga byc rozwiazywane polubownie, a w razie braku porozumienia przez sad wlasciwy zgodnie z przepisami.

#### Polityka prywatnosci (RODO)
1. **Administrator danych**
Administratorem danych osobowych jest [PELNA NAZWA FIRMY], [ADRES], e-mail: [EMAIL], tel: [TELEFON].

2. **Zakres i cele przetwarzania**
Przetwarzamy dane w celu: realizacji zamowien, obslugi platnosci, kontaktu w sprawie zamowienia, realizacji zwrotow i reklamacji, prowadzenia konta klienta (jesli dotyczy), analityki oraz marketingu (za zgoda).

3. **Podstawy prawne**
- art. 6 ust. 1 lit. b RODO - wykonanie umowy;
- art. 6 ust. 1 lit. c RODO - obowiazki prawne (np. ksiegowosc);
- art. 6 ust. 1 lit. f RODO - prawnie uzasadniony interes (bezpieczenstwo, statystyka, dochodzenie roszczen);
- art. 6 ust. 1 lit. a RODO - zgoda (np. newsletter).

4. **Kategorie danych**
Imie i nazwisko, adres dostawy, e-mail, telefon, dane transakcyjne, historia zamowien, dane techniczne (IP, cookies).

5. **Odbiorcy danych**
Dane moga byc przekazywane podmiotom wspierajacym realizacje uslug: Shopify, operatorom platnosci, operatorom logistycznym, dostawcy fulfillmentu Printful, biuru ksiegowemu, narzedziom marketingowym i analitycznym - wy??cznie w zakresie niezbednym do realizacji celu.

6. **Przekazywanie danych poza EOG**
W przypadku przekazania danych poza EOG stosujemy odpowiednie zabezpieczenia prawne, m.in. standardowe klauzule umowne.

7. **Okres przechowywania**
Dane przechowujemy przez czas realizacji umowy, okres przedawnienia roszczen i okres wymagany przepisami podatkowymi/ksiegowymi. Dane marketingowe - do czasu wycofania zgody lub wniesienia sprzeciwu.

8. **Prawa osoby, ktorej dane dotycza**
Masz prawo dostepu do danych, sprostowania, usuniecia, ograniczenia przetwarzania, przenoszenia danych, sprzeciwu oraz cofniecia zgody. Masz tez prawo zlozyc skarge do Prezesa UODO.

9. **Cookies**
Sklep wykorzystuje cookies niezbedne, analityczne i marketingowe. Ustawienia cookies mozna zmienic w przegladarce oraz w banerze zgody.

#### Polityka zwrotow (30 dni)
1. Klient bedacy konsumentem moze zwrocic produkt w terminie 30 dni od odebrania przesylki.
2. Aby rozpoczac zwrot, wyslij wiadomosc na [EMAIL_ZWROTY] z numerem zamowienia i informacja o produkcie.
3. Produkt powinien byc odeslany w stanie niewykraczajacym poza konieczny do stwierdzenia charakteru, cech i funkcjonowania rzeczy.
4. Zwrot srodkow realizujemy ta sama metoda platnosci (chyba ze uzgodniono inaczej) do 14 dni od otrzymania i akceptacji zwrotu.
5. W przypadku produktu spersonalizowanego lub wykonanego na indywidualne zamowienie moga obowiazywac ograniczenia prawa odstapienia zgodnie z przepisami.
6. Reklamacje jakosciowe zglaszaj na [EMAIL_REKLAMACJE] - nie wstrzymuje to Twoich praw ustawowych.

#### GPSR - informacje o podmiocie odpowiedzialnym
Zgodnie z General Product Safety Regulation (UE), podmiotem odpowiedzialnym za wprowadzenie produktu na rynek UE jest:

- Nazwa: [PELNA NAZWA FIRMY]
- Adres: [ADRES]
- E-mail kontaktowy ds. bezpieczenstwa: [EMAIL_GPSR]
- Telefon: [TELEFON]
- ID produktu/SKU: zgodnie z karta produktu i dokumentacja magazynowa

Kazdy produkt odziezowy jest identyfikowany przez SKU, rozmiar i wariant koloru. Dokumentacja dostaw i reklamacji jest archiwizowana w systemie zamowien przez minimum okres wymagany prawem.

#### Imprint (Dane firmy)
- Firma: [PELNA NAZWA FIRMY]
- Forma prawna: [FORMA PRAWNA]
- Siedziba: [ADRES]
- NIP: [NIP]
- REGON/KRS: [REGON_LUB_KRS]
- E-mail: [EMAIL]
- Telefon: [TELEFON]
- Organ nadzorczy (jesli dotyczy): [ORGAN]
- Numer rachunku do zwrotow (opcjonalnie): [IBAN]

## 6. Printful Integration Guide
1. Zainstaluj aplikacje Printful: [Shopify App Store - Printful](https://apps.shopify.com/printful).
   Ekran: przycisk **Install** i autoryzacja aplikacji w panelu Shopify.
2. Podlacz sklep wg instrukcji: [How do I connect Shopify to Printful](https://help.printful.com/hc/en-us/articles/21287036421404-How-do-I-connect-my-Shopify-store-to-Printful).
   Ekran: Printful Dashboard -> **Stores** -> **Choose platform** -> Shopify -> **Connect**.
3. Dodaj produkty i mockupy: [Add and sync products](https://help.printful.com/hc/en-us/articles/360014007480-How-do-I-add-and-sync-products-with-my-Shopify-store).
   Ekran: **Add product/Create product** -> wybierz model odziezy -> upload grafiki -> wybierz mockupy front/angle/back -> **Submit to store**.
4. Wysylka: [Set up shipping for Shopify](https://help.printful.com/hc/en-us/articles/360014007440-How-do-I-set-up-shipping-for-my-Shopify-store).
   Ekran: Shopify **Settings -> Shipping and delivery** oraz Printful **Settings -> Store settings -> Shipping**.
5. Czas realizacji i SLA: [How long does fulfillment take](https://help.printful.com/hc/en-us/articles/360014007980-How-long-does-fulfillment-take).
   Ekran: artykul SLA z orientacyjnym przedzialem 2-5 dni roboczych.
6. Dla produktow juz istniejacych: [Why products do not show in Printful](https://help.printful.com/hc/en-us/articles/360014066459-Why-don-t-my-Shopify-products-show-up-in-my-Printful-Dashboard).
   Ekran: Printful **Settings -> Store settings -> Orders** i toggle importu produktow.
7. Magazyn/fulfillment UE: przy tworzeniu produktu wybieraj warianty realizowane z lokalizacji UE (w konfiguratorze produktu i mapie fulfillment), aby skrocic czas dostawy do Polski.

## 7. Pierwsze kampanie reklamowe
### Meta Ads (gotowe kreacje + targetowanie)
**Kreacja 1 - Mateusz - Price Sensitive Loyalist**
- Primary text: Prezent dla taty, ktory wyglada premium i nie kosztuje fortuny. Sprawdz bestsellery Dom i Duma i zamow z szybka wysylka.
- Headline: Prezent dla taty bez ryzyka kiczu
- Description: Koszulki i bluzy premium od 49 zl. Kolekcje: Hobby, Szacunek, Patriotyzm.
- CTA: Kup teraz
- Targetowanie: 30-45, Polska, zainteresowania: rodzina, motoryzacja, promocje, zakupy online, odbiorcy lookalike kupujacych.

**Kreacja 2 - Ania - Seasonal Shifter**
- Primary text: Masz juz liste na Dzien Ojca? Wybierz gotowy prezent, ktory tata bedzie nosil z duma. Eleganckie hasla, szybka realizacja.
- Headline: Dzien Ojca: gotowe prezenty premium
- Description: Darmowe szablony wyboru rozmiaru i dostawa na czas.
- CTA: Kup teraz
- Targetowanie: 27-40, Polska, Pinterest/Instagram engaged shoppers, prezenty rodzinne, rodzicielstwo, planowanie wydarzen.

**Kreacja 3 - Kasia - Digital Native**
- Primary text: Minimalistyczny design, mocny komunikat, polski charakter. Dom i Duma to drop z haslami, ktore naprawde sie nosi.
- Headline: Nowy drop dla taty 40+
- Description: Top 20 hase?, mockupy premium, checkout mobile-first.
- CTA: Kup teraz
- Targetowanie: 24-35, mobile-first, design/fashion minimal, ecommerce frequent buyers, zainteresowania: lifestyle i premium basics.

**Kreacja 4 - Tomek - Weekend Warrior**
- Primary text: Weekendowy prezent dla taty? Wchodzisz, wybierasz, placisz BLIK i temat zamkniety. Humor + hobby + szybka wysylka.
- Headline: BLIK i wysylka expres
- Description: Najmocniejsze hasla grill/garaz/wedka.
- CTA: Kup teraz
- Targetowanie: 20-30, weekend activity spike, TikTok/IG Reels engagers, humor, grill, wedkarstwo, motoryzacja.

### TikTok Ads (hook + scenariusz 15s)
1. Hook 0-2s: "Nie krzycze, tylko testuje zasieg ojcowskiego glosu" - text overlay + zblizenie na nadruk.
2. Srodek 3-10s: 3 szybkie ujecia taty (grill/garaz/rodzinny stol), cut co 2s, podpis "Prezent bez kiczu".
3. Koncowka 11-15s: plansza z 3 bestsellerami + CTA "Kliknij i zamow na Dzien Ojca".
4. Copy do reklamy: "Prezent dla taty, ktory naprawde bedzie nosil. Dom i Duma - top hasla, szybka wysylka, BLIK."
5. Targetowanie TikTok: Polska, 20-40, interest stack: family gifts + motors + fishing + grilling + patriotic culture, optimization: AddToCart -> Purchase po 50 konwersjach.

## 8. Model zamowien i automatyzacji
### Upselle / bundling rules
1. Bundle 2-pack: drugi produkt -15% (najpierw cross-category: Humor + Szacunek).
2. Bundle 3-pack: trzeci produkt -25% i darmowa dostawa od progu [X] PLN.
3. Upsell cart drawer: "Dobierz model z kategorii Patriotyzm" dla produktow hobby i nostalgii.
4. Post-purchase upsell (1-click): longsleeve/hoodie odpowiednik wybranego hasla.

### Email flow
**Flow A - Potwierdzenie zamowienia (T+0 min)**
- Temat: "Zamowienie przyjete - Dom i Duma"
- Tresc: podziekowanie, podsumowanie pozycji, przewidywany czas realizacji, link do FAQ i polityki zwrotow.

**Flow B - Reminder Dzien Ojca (T-21, T-10, T-3 dni do swieta)**
- Temat 1: "Masz juz prezent dla taty?"
- Temat 2: "Top 5 modeli, ktore ojcowie nosza najczesciej"
- Temat 3: "Ostatni moment na dostawe przed Dniem Ojca"
- Segmentacja: porzucony koszyk, odwiedzajacy kolekcje, klienci powracajacy.

### Remarketing
1. DPA remarketing 1-7 dni: produkty ogladane + bestseller kolekcji.
2. Remarketing 8-21 dni: komunikat sentymentalny i social proof (opinie).
3. Exclusion logic: wyklucz kupujacych 14 dni po zakupie z kampanii prospecting.
4. KPI startowe: CTR > 1.5%, ATC > 6%, CAC <= [docelowy], ROAS > 2.5 na zimnym ruchu i >4 na remarketingu.

## Nastepne kroki dla czlowieka
1. Uzupelnij placeholdery firmy w sekcji legal (`[NIP]`, `[ADRES]`, `[EMAIL]`, `[KRS]`).
2. Przygotuj finalne PNG nadrukow i podmien `Image Src` w CSV na rzeczywiste URLe CDN.
3. Zrob testowy import 2 produktow i testowy checkout BLIK/Przelewy24.
4. Po pozytywnym tescie zaimportuj caly CSV, zsynchronizuj Printful i wlacz kampanie.
