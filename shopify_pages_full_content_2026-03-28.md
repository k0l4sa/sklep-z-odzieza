# shopify_pages_full_content_2026-03-28
# Dom i Duma – Kompletny pakiet treści Shopify

---

## 1. HOMEPAGE – Pełny kod HTML sekcji

```html
<!-- ============================================================
     DOM I DUMA – HOMEPAGE SECTION
     Wklej w: Online Store → Themes → Customize → Add section
     lub jako Custom HTML block / Page z motywem Dawn
     ============================================================ -->

<!-- SEO META (wklej w <head> motywu lub przez Shopify Settings → SEO) -->
<!--
<title>Dom i Duma – Prezenty dla Taty Premium | Koszulki i Bluzy z Nadrukiem</title>
<meta name="description" content="Dom i Duma – kolekcje koszulek i bluz z premium nadrukiem dla ojców. Humor weekendowy, hobby, szacunek i patriotyzm. BLIK, Przelewy24, 30 dni na zwrot. Szybka realizacja przez Printful." />
<meta property="og:title" content="Dom i Duma – Prezenty dla Taty Premium" />
<meta property="og:description" content="Koszulki i bluzy z nadrukiem dla ojców – premium jakość, polska codzienność, bez kiczu. Od 49 zł. Kolekcje: Humor Weekendowy, Hobby i Garaż, Szacunek i Patriotyzm." />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://domiduma.pl" />
<link rel="canonical" href="https://domiduma.pl" />
-->

<style>
  :root {
    --dd-navy:    #0F1E2E;
    --dd-ecru:    #F4F1EA;
    --dd-carmine: #C1121F;
    --dd-steel:   #6F7A85;
    --dd-brass:   #D4A017;
    --dd-font:    'Inter', system-ui, sans-serif;
  }

  .dd-section {
    font-family: var(--dd-font);
    color: var(--dd-navy);
    background: var(--dd-ecru);
  }

  /* ── HERO ── */
  .dd-hero {
    background: var(--dd-navy);
    color: var(--dd-ecru);
    padding: 80px 24px 72px;
    text-align: center;
  }
  .dd-hero__eyebrow {
    display: inline-block;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.18em;
    text-transform: uppercase;
    color: var(--dd-brass);
    margin-bottom: 20px;
  }
  .dd-hero__title {
    font-size: clamp(28px, 5vw, 52px);
    font-weight: 800;
    line-height: 1.15;
    max-width: 720px;
    margin: 0 auto 20px;
  }
  .dd-hero__subtitle {
    font-size: clamp(15px, 2vw, 18px);
    font-weight: 400;
    line-height: 1.7;
    max-width: 580px;
    margin: 0 auto 36px;
    opacity: 0.85;
  }
  .dd-hero__cta-group {
    display: flex;
    gap: 14px;
    justify-content: center;
    flex-wrap: wrap;
  }
  .dd-btn--primary {
    background: var(--dd-carmine);
    color: #fff;
    padding: 16px 36px;
    border-radius: 4px;
    font-size: 15px;
    font-weight: 700;
    text-decoration: none;
    letter-spacing: 0.04em;
    transition: opacity 0.2s;
  }
  .dd-btn--primary:hover { opacity: 0.88; }
  .dd-btn--secondary {
    background: transparent;
    color: var(--dd-ecru);
    padding: 15px 34px;
    border-radius: 4px;
    border: 2px solid var(--dd-ecru);
    font-size: 15px;
    font-weight: 600;
    text-decoration: none;
    letter-spacing: 0.04em;
    transition: background 0.2s, color 0.2s;
  }
  .dd-btn--secondary:hover { background: var(--dd-ecru); color: var(--dd-navy); }

  /* ── WARTOŚCI ── */
  .dd-values {
    background: var(--dd-ecru);
    padding: 56px 24px;
  }
  .dd-values__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 24px;
    max-width: 900px;
    margin: 0 auto;
  }
  .dd-values__item {
    text-align: center;
    padding: 28px 20px;
    border-top: 3px solid var(--dd-brass);
  }
  .dd-values__icon {
    font-size: 28px;
    margin-bottom: 12px;
    display: block;
  }
  .dd-values__label {
    font-size: 14px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: var(--dd-navy);
  }
  .dd-values__desc {
    font-size: 13px;
    color: var(--dd-steel);
    margin-top: 6px;
    line-height: 1.5;
  }

  /* ── KOLEKCJE ── */
  .dd-collections {
    background: #fff;
    padding: 64px 24px;
  }
  .dd-collections__heading {
    text-align: center;
    font-size: clamp(22px, 3.5vw, 34px);
    font-weight: 800;
    margin-bottom: 8px;
  }
  .dd-collections__subheading {
    text-align: center;
    color: var(--dd-steel);
    font-size: 15px;
    margin-bottom: 40px;
  }
  .dd-collections__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
    gap: 20px;
    max-width: 960px;
    margin: 0 auto 40px;
  }
  .dd-collection-card {
    background: var(--dd-navy);
    color: var(--dd-ecru);
    padding: 40px 28px;
    border-radius: 6px;
    text-decoration: none;
    display: block;
    transition: transform 0.2s, box-shadow 0.2s;
  }
  .dd-collection-card:hover { transform: translateY(-3px); box-shadow: 0 8px 24px rgba(15,30,46,0.18); }
  .dd-collection-card__tag {
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--dd-brass);
    margin-bottom: 10px;
  }
  .dd-collection-card__title {
    font-size: 20px;
    font-weight: 800;
    margin-bottom: 10px;
  }
  .dd-collection-card__desc {
    font-size: 13px;
    line-height: 1.6;
    opacity: 0.8;
    margin-bottom: 20px;
  }
  .dd-collection-card__link {
    font-size: 13px;
    font-weight: 700;
    color: var(--dd-brass);
    text-decoration: none;
    letter-spacing: 0.08em;
  }

  /* ── BESTSELLERY ── */
  .dd-bestsellers {
    background: var(--dd-ecru);
    padding: 64px 24px;
    text-align: center;
  }
  .dd-bestsellers__heading {
    font-size: clamp(22px, 3.5vw, 34px);
    font-weight: 800;
    margin-bottom: 8px;
  }
  .dd-bestsellers__sub {
    color: var(--dd-steel);
    font-size: 15px;
    margin-bottom: 40px;
  }
  .dd-bestsellers__grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
    max-width: 960px;
    margin: 0 auto 36px;
  }
  .dd-product-card {
    background: #fff;
    border-radius: 6px;
    padding: 24px 20px;
    text-align: left;
    border: 1px solid #E8E4DC;
  }
  .dd-product-card__type {
    font-size: 10px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.15em;
    color: var(--dd-steel);
    margin-bottom: 8px;
  }
  .dd-product-card__slogan {
    font-size: 15px;
    font-weight: 700;
    color: var(--dd-navy);
    margin-bottom: 8px;
    line-height: 1.4;
  }
  .dd-product-card__price {
    font-size: 18px;
    font-weight: 800;
    color: var(--dd-carmine);
    margin-bottom: 14px;
  }
  .dd-product-card__cta {
    display: inline-block;
    background: var(--dd-navy);
    color: var(--dd-ecru);
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.08em;
    padding: 10px 22px;
    border-radius: 3px;
    text-decoration: none;
  }

  /* ── CTA STRIP ── */
  .dd-cta-strip {
    background: var(--dd-carmine);
    color: #fff;
    padding: 48px 24px;
    text-align: center;
  }
  .dd-cta-strip__title {
    font-size: clamp(20px, 3vw, 30px);
    font-weight: 800;
    margin-bottom: 12px;
  }
  .dd-cta-strip__sub {
    font-size: 15px;
    opacity: 0.9;
    margin-bottom: 28px;
  }
  .dd-btn--white {
    background: #fff;
    color: var(--dd-carmine);
    padding: 16px 36px;
    border-radius: 4px;
    font-size: 15px;
    font-weight: 800;
    text-decoration: none;
    letter-spacing: 0.04em;
  }
</style>

<div class="dd-section">

  <!-- HERO -->
  <section class="dd-hero">
    <span class="dd-hero__eyebrow">Dom i Duma · Prezenty dla Taty</span>
    <h1 class="dd-hero__title">Prezent dla taty, który wygląda premium i brzmi jak Wasza historia</h1>
    <p class="dd-hero__subtitle">Dom i Duma to kolekcje koszulek i bluz tworzonych dla dorosłych dzieci, które chcą podarować ojcu coś autentycznego: humor, szacunek, hobby i polski charakter – bez kiczu.</p>
    <div class="dd-hero__cta-group">
      <a href="/collections/bestsellers" class="dd-btn--primary">Zobacz bestsellery →</a>
      <a href="/collections/szacunek-i-patriotyzm" class="dd-btn--secondary">Kolekcja Dzień Ojca</a>
    </div>
  </section>

  <!-- WARTOŚCI -->
  <section class="dd-values">
    <div class="dd-values__grid">
      <div class="dd-values__item">
        <span class="dd-values__icon">✦</span>
        <div class="dd-values__label">Nadruki premium</div>
        <div class="dd-values__desc">Czytelna typografia, trwały druk, estetyka bez przerysowania</div>
      </div>
      <div class="dd-values__item">
        <span class="dd-values__icon">⚡</span>
        <div class="dd-values__label">BLIK · Przelewy24 · Karty</div>
        <div class="dd-values__desc">Szybka płatność, checkout mobilny, 100% bezpieczeństwo</div>
      </div>
      <div class="dd-values__item">
        <span class="dd-values__icon">📦</span>
        <div class="dd-values__label">Szybka realizacja</div>
        <div class="dd-values__desc">Produkcja 2–5 dni roboczych przez Printful EU</div>
      </div>
      <div class="dd-values__item">
        <span class="dd-values__icon">↩</span>
        <div class="dd-values__label">30 dni na zwrot</div>
        <div class="dd-values__desc">Prosty proces, zwrot środków do 14 dni</div>
      </div>
    </div>
  </section>

  <!-- KOLEKCJE -->
  <section class="dd-collections">
    <h2 class="dd-collections__heading">Trzy kolekcje. Jeden trafiony prezent.</h2>
    <p class="dd-collections__subheading">Wybierz styl, który pasuje do Twojego taty.</p>
    <div class="dd-collections__grid">
      <a href="/collections/humor-weekendowy" class="dd-collection-card">
        <div class="dd-collection-card__tag">Kolekcja #1</div>
        <div class="dd-collection-card__title">Humor Weekendowy</div>
        <div class="dd-collection-card__desc">Hasła z lekką ironią i codziennym humorem taty. Idealne na szybki zakup i viral share w social media.</div>
        <span class="dd-collection-card__link">Sprawdź kolekcję →</span>
      </a>
      <a href="/collections/hobby-i-garaz" class="dd-collection-card">
        <div class="dd-collection-card__tag">Kolekcja #2</div>
        <div class="dd-collection-card__title">Hobby i Garaż</div>
        <div class="dd-collection-card__desc">Motoryzacja, wędkarstwo, grill, majsterkowanie. Mocny komunikat dla ojca, który odpoczynek traktuje poważnie.</div>
        <span class="dd-collection-card__link">Sprawdź kolekcję →</span>
      </a>
      <a href="/collections/szacunek-i-patriotyzm" class="dd-collection-card">
        <div class="dd-collection-card__tag">Kolekcja #3</div>
        <div class="dd-collection-card__title">Szacunek i Patriotyzm</div>
        <div class="dd-collection-card__desc">Minimalistyczny design, sentymentalny przekaz, polska duma bez przesady. Prezent godny każdej okazji.</div>
        <span class="dd-collection-card__link">Sprawdź kolekcję →</span>
      </a>
    </div>
  </section>

  <!-- BESTSELLERY -->
  <section class="dd-bestsellers">
    <h2 class="dd-bestsellers__heading">Top 6 bestsellerów</h2>
    <p class="dd-bestsellers__sub">Najczęściej wybierane przez dorosłe dzieci, najchętniej noszone przez ojców.</p>
    <div class="dd-bestsellers__grid">
      <div class="dd-product-card">
        <div class="dd-product-card__type">Koszulka Oversize</div>
        <div class="dd-product-card__slogan">Nie krzyczę, tylko testuję zasięg ojcowskiego głosu</div>
        <div class="dd-product-card__price">69 zł</div>
        <a href="/products/nie-krzycze-tylko-testuje-zasieg-ojcowskiego-glosu" class="dd-product-card__cta">Kup teraz</a>
      </div>
      <div class="dd-product-card">
        <div class="dd-product-card__type">Hoodie</div>
        <div class="dd-product-card__slogan">Weekendowy patch: ryby, kiełbasa, święty spokój</div>
        <div class="dd-product-card__price">89 zł</div>
        <a href="/products/weekendowy-patch-ryby-kielbasa-swiety-spokoj" class="dd-product-card__cta">Kup teraz</a>
      </div>
      <div class="dd-product-card">
        <div class="dd-product-card__type">Koszulka Klasyczna</div>
        <div class="dd-product-card__slogan">Rocznik ojca: jakość, której się nie podrabia</div>
        <div class="dd-product-card__price">59 zł</div>
        <a href="/products/rocznik-ojca-jakosc-ktorej-sie-nie-podrabia" class="dd-product-card__cta">Kup teraz</a>
      </div>
      <div class="dd-product-card">
        <div class="dd-product-card__type">Longsleeve</div>
        <div class="dd-product-card__slogan">Silnik, spokój, Polska droga</div>
        <div class="dd-product-card__price">79 zł</div>
        <a href="/products/silnik-spokoj-polska-droga" class="dd-product-card__cta">Kup teraz</a>
      </div>
      <div class="dd-product-card">
        <div class="dd-product-card__type">Hoodie</div>
        <div class="dd-product-card__slogan">Ojcowska duma. Polska robota.</div>
        <div class="dd-product-card__price">89 zł</div>
        <a href="/products/ojcowska-duma-polska-robota" class="dd-product-card__cta">Kup teraz</a>
      </div>
      <div class="dd-product-card">
        <div class="dd-product-card__type">Koszulka Oversize</div>
        <div class="dd-product-card__slogan">Nie idealny. Niezastąpiony. Tata.</div>
        <div class="dd-product-card__price">69 zł</div>
        <a href="/products/nie-idealny-niezastapiony-tata" class="dd-product-card__cta">Kup teraz</a>
      </div>
    </div>
    <a href="/collections/all" class="dd-btn--primary">Zobacz wszystkie produkty →</a>
  </section>

  <!-- CTA STRIP -->
  <section class="dd-cta-strip">
    <div class="dd-cta-strip__title">Dzień Ojca, urodziny, weekendowa niespodzianka.</div>
    <p class="dd-cta-strip__sub">Zamów dziś, wybierz rozmiar, zapłać BLIK-iem. Szybka realizacja – prezent trafi na czas.</p>
    <a href="/collections/bestsellers" class="dd-btn--white">Zamów teraz →</a>
  </section>

</div>
<!-- END DOM I DUMA HOMEPAGE SECTION -->
```

---

## 2. O NAS – Pełny tekst strony

**Tytuł strony:** O nas – Dom i Duma

**Meta description:** Dom i Duma to polska marka odzieżowa tworząca premium koszulki i bluzy z nadrukiem jako prezenty dla ojców. Poznaj naszą historię, wartości i filozofię projektowania bez kiczu.

---

**Dom i Duma – dlaczego to robimy**

Dom i Duma powstało z jednego prostego problemu: większość prezentów dla ojca jest albo zbyt banalna, albo przesadnie memiczna. Przeglądasz sklepy, klikasz w kolejne zdjęcia i za każdym razem masz to samo uczucie – „tata by tego nie założył". My chcieliśmy trzeciej drogi.

Projektujemy kolekcje oparte o polskie realia: garaż, grill, wędkę, rodzinny stół i codzienną odpowiedzialność. Nadruk musi być czytelny i trwały. Przekaz musi być konkretny. Estetyka musi być taka, żeby tata nosił to z dumą – nie tylko przy grillu, ale też w sobotni poranek po zakupy.

**Jak działamy**

Pracujemy w modelu print-on-demand. Dzięki temu nie robimy nadprodukcji, nie marnujemy materiału i możemy szybko reagować na sezonowość – Dzień Ojca, urodziny, weekendowe zakupy impulsowe. Każdy wzór przechodzi selekcję pod kątem czytelności na tkaninie, stylu premium i bezpieczeństwa prawnego nadruku.

Produkcja i wysyłka odbywa się przez Printful EU – co oznacza krótki czas realizacji, certyfikowaną jakość i dostawa do drzwi bez zbędnych etapów.

**Nasze wartości**

- **Szacunek do ojcostwa.** Tata jest bohaterem codzienności – nie potrzebuje przerysowania. Potrzebuje prezentu, który to zauważy.
- **Polska codzienność.** Nasze hasła powstają z obserwacji polskich rodzin – garaż, weekend, praca, rodzina, duma. Bez importowanego humoru.
- **Trwałość i estetyka.** Premium nadruk, czytelna typografia, dopracowana paleta kolorów. Granat Atramentowy, Ecru, Karmin, Stal, Mosiądz – każdy projekt przechodzi przez filtr stylu.
- **Szybka i pewna realizacja.** Zamawiasz dziś, tata dostaje na czas. Prosto, bez stresu.

**Dla kogo to tworzymy**

Tworzymy dla dorosłych dzieci w wieku 20–45 lat – córek i synów, którzy chcą trafić prezentem, nie ukraść czasu na szukanie czegoś sensownego. Wiemy, że decyzja zakupowa musi być prosta: wejść, wybrać, zapłacić BLIK-iem, temat zamknięty.

Naszym celem nie jest tylko sprzedaż odzieży. Chcemy, żeby prezent miał sens emocjonalny i był zakupowo bezproblemowy.

**Dom i Duma. Bo tata na to zasługuje.**

---

## 3. KOLEKCJE – 3 osobne sekcje

---

### 3.1 KOLEKCJA: HUMOR WEEKENDOWY

**Tytuł strony:** Humor Weekendowy – Koszulki i Bluzy z Humorem dla Taty | Dom i Duma

**Meta description:** Kolekcja Humor Weekendowy od Dom i Duma – śmieszne i premium koszulki i bluzy z nadrukiem dla taty. Idealny prezent na Dzień Ojca, urodziny i weekendowe zakupy. BLIK, szybka realizacja.

---

**Opis kolekcji:**

Są ojcowie, którzy do każdej sytuacji mają odpowiedź. Zazwyczaj jedną. I zazwyczaj działa.

Kolekcja **Humor Weekendowy** to hasła z lekką ironią i codziennym humorem ojca – bez przesady, bez przerysowania. Każdy wzór jest napisany tak, żeby tata naprawdę to założył. Nie tylko przy grillu. Też w sobotni poranek, na spacer z psem, do sklepu.

Modele z tej kolekcji trafiają w punkt, jeśli Twój tata:
- ma tekst na każdą sytuację,
- traktuje weekend poważniej niż tydzień pracy,
- robi najlepszego grilla w okolicy i wszyscy o tym wiedzą,
- nie scrolluje problemów – on je naprawia.

**Bestsellery kolekcji:**

- *Nie krzyczę, tylko testuję zasięg ojcowskiego głosu* – koszulka oversize, 69 zł
- *Weekendowy patch: ryby, kiełbasa, święty spokój* – hoodie, 89 zł
- *Mój tata nie scrolluje problemów, on je naprawia* – koszulka oversize, 69 zł
- *Plan na sobotę: grill, śmiech, zero dramatów* – koszulka klasyczna, 59 zł

Szybka płatność BLIK-iem, produkcja 2–5 dni roboczych, 30 dni na zwrot. Prezent bez ryzyka.

---

### 3.2 KOLEKCJA: HOBBY I GARAŻ

**Tytuł strony:** Hobby i Garaż – Koszulki dla Taty Pasjonata | Dom i Duma

**Meta description:** Kolekcja Hobby i Garaż od Dom i Duma – koszulki i bluzy dla ojców pasjonatów motoryzacji, wędkarstwa, grilla i majsterkowania. Premium nadruk, szybka wysyłka, BLIK. Prezent dla taty bez kiczu.

---

**Opis kolekcji:**

Dla ojców, których weekendowy plan zawsze ma tytuł i harmonogram.

Kolekcja **Hobby i Garaż** powstała dla taty, który swój odpoczynek traktuje z pełną powagą. Garaż to nie miejsce – to stan umysłu. Wędka to nie hobby – to filozofia. Grill to nie sprzęt – to rytuał.

Każdy wzór w tej kolekcji oddaje pasję bez przerysowania. Żadnego kiczu, żadnych gotowych meme'ów z internetu. Tylko czytelny nadruk, dobrze skrojony krój i komunikat, który tata rozumie bez tłumaczenia.

Modele z tej kolekcji to idealny wybór, jeśli Twój tata:
- zna czasy kluczy na pamięć,
- w garażu spędza więcej czasu niż w salonie,
- grill to jego forma medytacji,
- wędkowanie jest jedynym sportem, przy którym umie się wyłączyć.

**Bestsellery kolekcji:**

- *Silnik, spokój, Polska droga* – longsleeve, 79 zł
- *Tata + garaż = terapia narodowa* – koszulka klasyczna, 59 zł
- *Klucz 13 i mądrość pokoleń* – koszulka oversize, 69 zł
- *Rano robota, wieczorem wędka, zawsze klasa* – longsleeve, 79 zł
- *Grill to hobby, rodzina to paliwo* – longsleeve, 79 zł
- *Najlepsze rozmowy z tatą zaczynają się przy masce auta* – hoodie, 89 zł

Realizacja przez Printful EU. Płatność BLIK, Przelewy24, karta. 30 dni na zwrot.

---

### 3.3 KOLEKCJA: SZACUNEK I PATRIOTYZM

**Tytuł strony:** Szacunek i Patriotyzm – Premium Koszulki i Bluzy dla Taty | Dom i Duma

**Meta description:** Kolekcja Szacunek i Patriotyzm od Dom i Duma – minimalistyczne, premium koszulki i bluzy z patriotycznym przekazem dla ojca. Godny prezent rodzinny na Dzień Ojca i urodziny. Szybka realizacja, BLIK.

---

**Opis kolekcji:**

Są prezenty, które tata dostaje. I są prezenty, które tata zachowuje.

Kolekcja **Szacunek i Patriotyzm** to linia sentymentalna i patriotyczna w estetyce premium. Bez krzykliwości, bez tanich skojarzeń. Minimalistyczny design, czytelna typografia i przekaz, który mówi to, co czasem trudno powiedzieć wprost.

Każdy wzór w tej kolekcji to coś, co tata chętnie założy na ważną okazję – rodzinne spotkanie, odpust, wyjście do kościoła, rocznicę. I na co zostanie zapytany: *Skąd masz tę bluzę?*

Modele z tej kolekcji trafiają w punkt, jeśli Twój tata:
- wychował was na honorze i wartościach,
- jego obecność w rodzinie jest fundamentem, choć sam o tym nie mówi,
- szanuje tradycję i pamięta skąd pochodzi,
- jest bohaterem małej ojczyzny – waszej rodziny.

**Bestsellery kolekcji:**

- *Rocznik ojca: jakość, której się nie podrabia* – koszulka klasyczna, 59 zł
- *Mój tata, mój pierwszy bohater* – longsleeve, 79 zł
- *Tata wychowany na honorze* – hoodie, 89 zł
- *Ojcowska duma. Polska robota.* – hoodie, 89 zł
- *Odwaga, praca, rodzina – tata po polsku* – longsleeve, 79 zł
- *Siła spokojna, serce wielkie: Tata* – longsleeve, 79 zł
- *Dom stoi prosto, bo tata trzyma pion* – hoodie, 89 zł
- *Nie idealny. Niezastąpiony. Tata.* – koszulka oversize, 69 zł
- *Kiedy tata mówi „dam radę", problem znika* – koszulka klasyczna, 49 zł
- *Klasa ojca nie wychodzi z mody* – koszulka klasyczna, 59 zł

Realizacja przez Printful EU. Płatność BLIK, Przelewy24, karta. 30 dni na zwrot.

---

## 4. REGULAMIN SKLEPU

**Tytuł strony:** Regulamin sklepu – Dom i Duma

---

**REGULAMIN SKLEPU INTERNETOWEGO DOM I DUMA**

**§ 1. Postanowienia ogólne**

1.1. Sklep internetowy Dom i Duma prowadzony jest pod adresem [DOMENA] przez [PEŁNA NAZWA FIRMY], z siedzibą pod adresem [ADRES], NIP: [NIP], REGON: [REGON], wpisaną do [REJESTR/KRS], adres e-mail: [EMAIL], telefon: [TELEFON], zwany dalej „Sprzedawcą".

1.2. Niniejszy Regulamin określa zasady korzystania ze Sklepu, składania zamówień, realizacji płatności, dostawy, prawa do odstąpienia od umowy, procedury reklamacyjnej oraz ochrony danych osobowych.

1.3. Klientem może być osoba fizyczna posiadająca pełną zdolność do czynności prawnych, osoba prawna lub jednostka organizacyjna nieposiadająca osobowości prawnej, której przepisy prawa przyznają zdolność prawną.

1.4. Klient jest zobowiązany do zapoznania się z Regulaminem przed złożeniem zamówienia. Złożenie zamówienia jest równoznaczne z akceptacją Regulaminu.

**§ 2. Produkty i ceny**

2.1. Produkty oferowane w Sklepie są wykonywane w modelu print-on-demand (na zamówienie) po przyjęciu i opłaceniu zamówienia przez Klienta.

2.2. Wszystkie ceny podane w Sklepie wyrażone są w złotych polskich (PLN) i zawierają podatek VAT zgodnie z obowiązującymi przepisami.

2.3. Informacje o produktach, w tym opisy, wizualizacje i zdjęcia mockupów, mają charakter handlowy i informacyjny. Rzeczywiste kolory mogą nieznacznie różnić się od prezentowanych na ekranie w zależności od ustawień urządzenia.

2.4. Sprzedawca zastrzega sobie prawo do zmiany cen produktów, wprowadzania nowych produktów do oferty, przeprowadzania i odwoływania akcji promocyjnych.

**§ 3. Składanie zamówień**

3.1. Zamówienie składa się poprzez dodanie produktów do koszyka i wypełnienie formularza checkout.

3.2. Warunkiem przyjęcia zamówienia do realizacji jest podanie prawidłowych danych osobowych, adresowych i kontaktowych oraz dokonanie płatności.

3.3. Zawarcie umowy sprzedaży następuje z chwilą przesłania przez Sprzedawcę potwierdzenia przyjęcia zamówienia na adres e-mail wskazany przez Klienta.

3.4. Klient ponosi odpowiedzialność za podanie błędnych lub niepełnych danych skutkujące niemożnością realizacji zamówienia.

**§ 4. Płatności**

4.1. Dostępne metody płatności: Shopify Payments, karty płatnicze (Visa, Mastercard), BLIK, Przelewy24 – zgodnie z aktualną konfiguracją Sklepu.

4.2. Płatność za zamówienie musi zostać zrealizowana niezwłocznie po jego złożeniu. Zamówienia nieopłacone w terminie 24 godzin mogą zostać anulowane.

4.3. Operatorem płatności elektronicznych jest Shopify Payments oraz uprawnieni dostawcy usług płatniczych zgodnie z obowiązującymi regulacjami.

**§ 5. Dostawa i realizacja**

5.1. Zamówienia realizowane są za pośrednictwem dostawcy fulfillmentu Printful EU.

5.2. Standardowy czas produkcji wynosi od 2 do 5 dni roboczych od zaksięgowania płatności, o ile opis produktu nie wskazuje inaczej.

5.3. Po zakończeniu produkcji zamówienie przekazywane jest do przewoźnika. Szacowany czas dostawy do Polski wynosi 2–5 dni roboczych.

5.4. Całkowity przewidywany czas realizacji (produkcja + dostawa) oraz koszt dostawy są prezentowane Klientowi przed finalizacją zamówienia.

5.5. Sprzedawca nie ponosi odpowiedzialności za opóźnienia wynikające z działania podmiotów trzecich (przewoźnicy, dostawcy fulfillmentu) pod warunkiem niezwłocznego podjęcia działań reklamacyjnych wobec tych podmiotów.

**§ 6. Prawo odstąpienia od umowy (Konsumenci)**

6.1. Konsument, na podstawie art. 27 ustawy z dnia 30 maja 2014 r. o prawach konsumenta, ma prawo odstąpić od umowy zawartej na odległość w terminie 30 dni od dnia otrzymania przesyłki, bez podania przyczyny.

6.2. Prawo odstąpienia nie przysługuje w odniesieniu do produktów wytworzonych według specyfikacji Klienta lub wyraźnie spersonalizowanych (art. 38 pkt 3 ustawy).

6.3. Aby skorzystać z prawa odstąpienia, należy przesłać jednoznaczne oświadczenie o odstąpieniu od umowy (np. drogą elektroniczną) na adres: [EMAIL_ZWROTY].

6.4. Zwrot produktu powinien nastąpić niezwłocznie, nie później niż w terminie 14 dni od dnia przesłania oświadczenia o odstąpieniu.

6.5. Zwrot płatności, w tym kosztów dostarczenia produktu (w wysokości odpowiadającej najtańszemu dostępnemu sposobowi dostawy), nastąpi nie później niż w terminie 14 dni od dnia otrzymania oświadczenia o odstąpieniu, po weryfikacji zwróconego produktu.

6.6. Klient ponosi bezpośrednie koszty zwrotu produktu.

**§ 7. Reklamacje**

7.1. Sprzedawca odpowiada za wady produktu na zasadach określonych w Kodeksie cywilnym (rękojmia).

7.2. Reklamację należy zgłaszać na adres e-mail: [EMAIL_REKLAMACJE], podając: imię i nazwisko, numer zamówienia, opis wady oraz dokumentację fotograficzną wady.

7.3. Sprzedawca rozpatruje reklamację w terminie do 14 dni kalendarzowych od otrzymania kompletnego zgłoszenia.

7.4. W przypadku reklamacji dotyczącej jakości nadruku wykonanego przez Printful, Sprzedawca podejmuje działania wobec dostawcy fulfillmentu w imieniu Klienta.

**§ 8. Dane osobowe i pliki cookies**

8.1. Zasady przetwarzania danych osobowych Klientów opisuje Polityka Prywatności dostępna pod adresem [URL_POLITYKI_PRYWATNOSCI].

8.2. Sklep korzysta z plików cookies oraz narzędzi analitycznych i marketingowych zgodnie z Polityką Prywatności i obowiązującymi przepisami o ochronie danych.

**§ 9. Pozasądowe sposoby rozwiązywania sporów**

9.1. Konsument ma prawo skorzystać z pozasądowych sposobów rozpatrywania reklamacji i dochodzenia roszczeń, m.in. za pośrednictwem Platformy Online Dispute Resolution (ODR): [https://ec.europa.eu/consumers/odr](https://ec.europa.eu/consumers/odr).

9.2. Szczegółowe informacje dotyczące możliwości skorzystania z pozasądowych sposobów rozwiązywania sporów dostępne są na stronie Urzędu Ochrony Konkurencji i Konsumentów (www.uokik.gov.pl).

**§ 10. Postanowienia końcowe**

10.1. W sprawach nieuregulowanych niniejszym Regulaminem zastosowanie mają przepisy prawa polskiego, w szczególności Kodeksu cywilnego oraz ustawy o prawach konsumenta.

10.2. Sprzedawca zastrzega sobie prawo do zmiany Regulaminu z ważnych przyczyn prawnych lub technicznych. Zamówienia złożone przed zmianą Regulaminu realizowane są na dotychczasowych zasadach.

10.3. Regulamin obowiązuje od dnia [DATA WEJŚCIA W ŻYCIE].

---

## 5. POLITYKA PRYWATNOŚCI (RODO)

**Tytuł strony:** Polityka Prywatności – Dom i Duma

---

**POLITYKA PRYWATNOŚCI I OCHRONY DANYCH OSOBOWYCH**
**Sklep internetowy Dom i Duma**

**1. Administrator danych osobowych**

Administratorem Twoich danych osobowych jest [PEŁNA NAZWA FIRMY], z siedzibą pod adresem [ADRES], NIP: [NIP], e-mail: [EMAIL], telefon: [TELEFON], zwany dalej „Administratorem".

W sprawach dotyczących ochrony danych osobowych możesz kontaktować się z Administratorem pod adresem: [EMAIL_RODO].

**2. Zakres i cele przetwarzania danych**

Przetwarzamy Twoje dane osobowe w następujących celach:

- **Realizacja zamówienia** – przetwarzanie danych jest niezbędne do zawarcia i wykonania umowy sprzedaży (art. 6 ust. 1 lit. b RODO).
- **Obsługa płatności** – przekazanie danych operatorom płatności w celu realizacji transakcji (art. 6 ust. 1 lit. b RODO).
- **Obsługa reklamacji i zwrotów** – przetwarzanie danych w celu rozpatrzenia zgłoszeń (art. 6 ust. 1 lit. b i c RODO).
- **Prowadzenie konta klienta** – jeśli Klient zakłada konto (art. 6 ust. 1 lit. b RODO).
- **Wypełnienie obowiązków prawnych** – np. wystawianie i przechowywanie dokumentacji księgowej (art. 6 ust. 1 lit. c RODO).
- **Prawnie uzasadniony interes Administratora** – bezpieczeństwo sklepu, statystyki, dochodzenie roszczeń (art. 6 ust. 1 lit. f RODO).
- **Marketing i newsletter** – wyłącznie za uprzednią zgodą (art. 6 ust. 1 lit. a RODO).

**3. Kategorie przetwarzanych danych**

- Dane identyfikacyjne: imię, nazwisko.
- Dane adresowe: adres dostawy, kod pocztowy, kraj.
- Dane kontaktowe: adres e-mail, numer telefonu.
- Dane transakcyjne: historia zamówień, wartość zamówień.
- Dane techniczne: adres IP, pliki cookies, dane urządzenia i przeglądarki.

**4. Odbiorcy danych**

Twoje dane mogą być przekazywane:
- **Shopify Inc.** – operator platformy sklepowej (przetwarza dane poza EOG na podstawie standardowych klauzul umownych).
- **Printful** – dostawca usług fulfillmentu i produkcji print-on-demand.
- **Operatorzy płatności** – Shopify Payments, Przelewy24, operatorzy BLIK.
- **Przewoźnicy** – w zakresie niezbędnym do realizacji dostawy.
- **Biuro rachunkowe** – w zakresie wymaganym przepisami podatkowymi.
- **Narzędzia marketingowe i analityczne** – np. Meta Pixel, Google Analytics, TikTok Pixel – wyłącznie za Twoją zgodą i zgodnie z aktualną konfiguracją banera zgody.

**5. Przekazywanie danych poza Europejski Obszar Gospodarczy (EOG)**

W przypadku przekazania danych do podmiotów spoza EOG (np. Shopify Inc. z siedzibą w Kanadzie) stosujemy odpowiednie środki ochrony danych, w tym standardowe klauzule umowne zatwierdzone przez Komisję Europejską.

**6. Okres przechowywania danych**

- Dane zamówień: przez czas realizacji umowy oraz przez okres przedawnienia roszczeń cywilnych (do 6 lat).
- Dane księgowe: przez period wymagany przepisami podatkowymi (zazwyczaj 5 lat).
- Dane marketingowe (newsletter): do czasu wycofania zgody lub wniesienia sprzeciwu.
- Dane techniczne (cookies): zgodnie z ustawieniami banera zgody i polityką poszczególnych narzędzi.

**7. Twoje prawa**

Przysługują Ci następujące prawa w związku z przetwarzaniem danych osobowych:
- **Prawo dostępu** do swoich danych (art. 15 RODO).
- **Prawo do sprostowania** danych (art. 16 RODO).
- **Prawo do usunięcia** danych („prawo do bycia zapomnianym") (art. 17 RODO).
- **Prawo do ograniczenia przetwarzania** (art. 18 RODO).
- **Prawo do przenoszenia danych** (art. 20 RODO).
- **Prawo do sprzeciwu** wobec przetwarzania (art. 21 RODO).
- **Prawo do cofnięcia zgody** w dowolnym momencie bez wpływu na zgodność z prawem przetwarzania dokonanego przed jej cofnięciem.
- **Prawo do złożenia skargi** do Prezesa Urzędu Ochrony Danych Osobowych (UODO), ul. Stawki 2, 00-193 Warszawa.

Aby skorzystać z powyższych praw, skontaktuj się z nami pod adresem: [EMAIL_RODO].

**8. Pliki cookies i technologie śledzące**

Sklep wykorzystuje następujące kategorie plików cookies:
- **Niezbędne** – wymagane do prawidłowego działania sklepu i koszyka (brak możliwości wyłączenia).
- **Analityczne** – służą do analizy ruchu i zachowań użytkowników (np. Google Analytics) – za zgodą.
- **Marketingowe** – używane do wyświetlania spersonalizowanych reklam (Meta Pixel, TikTok Pixel) – za zgodą.

Możesz zarządzać ustawieniami cookies poprzez baner zgody wyświetlany przy pierwszym wejściu na stronę oraz w ustawieniach swojej przeglądarki.

**9. Zmiany polityki prywatności**

Administrator zastrzega sobie prawo do zmiany niniejszej Polityki Prywatności w przypadku zmian przepisów prawa lub sposobu przetwarzania danych. O istotnych zmianach Klienci zostaną poinformowani za pośrednictwem e-mail lub komunikatu w Sklepie.

Polityka obowiązuje od dnia [DATA].

---

## 6. POLITYKA ZWROTÓW

**Tytuł strony:** Polityka zwrotów – 30 dni | Dom i Duma

---

**POLITYKA ZWROTÓW I ODSTĄPIENIA OD UMOWY**
**Dom i Duma**

**Zwroty: 30 dni bez pytania**

Zależy nam na tym, żebyś był/a zadowolony/a z zakupu. Dlatego dajesz sobie 30 dni od dnia otrzymania przesyłki na decyzję o zwrocie – bez podania przyczyny.

**Jak zgłosić zwrot?**

1. Wyślij wiadomość na: [EMAIL_ZWROTY]
2. W wiadomości podaj:
   - numer zamówienia,
   - imię i nazwisko,
   - nazwę i rozmiar zwracanego produktu,
   - informację o preferowanej formie rozliczenia (zwrot na konto / wymiana).
3. W odpowiedzi otrzymasz adres zwrotny oraz instrukcję pakowania.
4. Wyślij produkt w ciągu 14 dni od zgłoszenia zwrotu na wskazany adres.

**Warunki zwrotu**

- Produkt musi być nieużywany, nieprany, z oryginalną metką.
- Stan produktu nie może wykraczać poza konieczny do stwierdzenia jego charakteru, cech i funkcjonowania.
- Klient ponosi bezpośrednie koszty przesyłki zwrotnej.

**Zwrot środków**

Po otrzymaniu i pozytywnej weryfikacji przesyłki, zwracamy środki w ciągu **14 dni roboczych** tą samą metodą płatności, którą wybrałeś/aś przy zakupie (chyba że uzgodniliśmy inaczej).

Zwrot obejmuje cenę produktu oraz koszt pierwotnej dostawy (w wysokości najtańszego dostępnego sposobu dostawy).

**Wymiana rozmiaru**

Chcesz wymienić rozmiar? Zgłoś to w wiadomości e-mail. Zrobimy co możemy, żeby ułatwić Ci wymianę – w przypadku dostępności produktu w nowym rozmiarze wystarczy jedno zgłoszenie.

**Produkty wykluczone ze zwrotu**

Prawo odstąpienia nie przysługuje w przypadku produktów:
- wykonanych na specjalne zamówienie z indywidualnym nadrukiem/personalizacją,
- w wyraźnie zepsutym stanie z winy Klienta (mechaniczne uszkodzenia, zabrudzenia).

Dotyczy art. 38 pkt 3 Ustawy z dnia 30 maja 2014 r. o prawach konsumenta.

**Reklamacja jakościowa**

Jeżeli produkt ma wadę (błędny nadruk, uszkodzenie, wada produkcyjna), skontaktuj się z nami pod adresem: [EMAIL_REKLAMACJE]. Reklamacje jakościowe nie wstrzymują Twoich ustawowych praw i są rozpatrywane w pierwszej kolejności.

Masz pytania? Napisz: [EMAIL] – odpowiadamy w ciągu 1 dnia roboczego.

---

## 7. GPSR – INFORMACJE O PODMIOCIE ODPOWIEDZIALNYM

**Tytuł strony:** Informacje GPSR – Dom i Duma

---

**INFORMACJE O PODMIOCIE ODPOWIEDZIALNYM**
**Zgodnie z Rozporządzeniem UE 2023/988 (General Product Safety Regulation – GPSR)**

Podmiotem odpowiedzialnym za wprowadzanie produktów odzieżowych marki **Dom i Duma** na rynek Unii Europejskiej jest:

| Pole | Dane |
|---|---|
| **Nazwa podmiotu** | [PEŁNA NAZWA FIRMY] |
| **Forma prawna** | [FORMA PRAWNA] |
| **Adres siedziby** | [ULICA, KOD POCZTOWY, MIASTO, POLSKA] |
| **NIP** | [NIP] |
| **REGON / KRS** | [REGON lub KRS] |
| **E-mail kontaktowy (bezpieczeństwo produktów)** | [EMAIL_GPSR] |
| **Telefon kontaktowy** | [TELEFON] |

**Identyfikacja produktów**

Każdy produkt odzieżowy oferowany w sklepie Dom i Duma jest identyfikowany przez:
- unikalny numer SKU zgodny z formatem `DD-[numer]-[rozmiar]` (np. DD-01-M),
- wariant rozmiaru: S / M / L / XL,
- wariant koloru zgodny z kartą produktu.

Dokumentacja produkcyjna i dostawcza przechowywana jest przez dostawcę fulfillmentu Printful oraz przez Sprzedawcę przez okres wymagany przepisami prawa.

**Producent / Fulfillment**

Produkcja fizyczna produktów realizowana jest przez:

**Printful, Inc.**
11025 Westlake Dr, Charlotte, NC 28273, USA
(Centrum fulfillmentu EU: Riga, Łotwa)
Kontakt: [https://www.printful.com/contact](https://www.printful.com/contact)

**Procedura zgłaszania problemów bezpieczeństwa**

W przypadku stwierdzenia wady produktu mogącej stanowić zagrożenie bezpieczeństwa, prosimy o niezwłoczny kontakt na adres: [EMAIL_GPSR] lub [EMAIL_REKLAMACJE].

Każde takie zgłoszenie jest dokumentowane i przekazywane do analizy przez dostawcę produkcji. W razie potrzeby podjęte zostaną działania korekcyjne zgodnie z art. 9 i 10 Rozporządzenia GPSR.

**Znak CE / Deklaracja zgodności**

Produkty odzieżowe z nadrukiem (koszulki, bluzy) należą do kategorii odzieży ogólnego zastosowania. Materiały i farby drukarskie stosowane przez Printful spełniają wymagania dyrektywy REACH oraz norm EN dotyczących bezpieczeństwa materiałów włókienniczych. Dokumentacja dostępna na żądanie pod adresem: [EMAIL_GPSR].

---

## 8. INSTRUKCJA WKLEJENIA W SHOPIFY

### Krok po kroku – gdzie wkleić każdy fragment

---

#### 8.1 HOMEPAGE (sekcja HTML)

**Opcja A – Dawn Theme (rekomendowana):**
1. Panel Shopify → **Online Store → Themes → Customize** (przy motywie Dawn lub innym).
2. Kliknij **Add section** (u dołu listy sekcji po lewej).
3. Wybierz **Custom HTML** lub **Custom Liquid**.
4. Wklej cały blok `<style>...</style>` + `<div class="dd-section">...</div>` z sekcji 1.
5. Zapisz i opublikuj.

**Opcja B – jako Page:**
1. Panel Shopify → **Online Store → Pages → Add page**.
2. W polu Content przełącz na widok HTML (`<>` w edytorze).
3. Wklej kod HTML wraz ze stylami.
4. Ustaw stronę jako Homepage: **Online Store → Preferences → Homepage** → wybierz tę stronę.

---

#### 8.2 O NAS

1. Panel Shopify → **Online Store → Pages → Add page**.
2. Tytuł: `O nas`
3. W edytorze tekstu wklej treść z sekcji 2 (tryb wizualny lub HTML).
4. SEO: uzupełnij pole **Meta title** i **Meta description** zgodnie z wartościami podanymi w nagłówku sekcji 2.
5. W menu: **Online Store → Navigation → Main menu → Add menu item** → link do nowej strony `/pages/o-nas`.

---

#### 8.3 KOLEKCJE

1. Panel Shopify → **Products → Collections → Add collection**.
2. Utwórz 3 kolekcje:
   - Tytuł: `Humor Weekendowy` | Handle: `humor-weekendowy`
   - Tytuł: `Hobby i Garaż` | Handle: `hobby-i-garaz`
   - Tytuł: `Szacunek i Patriotyzm` | Handle: `szacunek-i-patriotyzm`
3. Dla każdej kolekcji:
   - Wklej opis z odpowiedniej podsekcji (3.1 / 3.2 / 3.3) w pole **Description**.
   - Uzupełnij SEO title i SEO description zgodnie z nagłówkiem każdej podsekcji.
4. Przypisz produkty do kolekcji ręcznie lub za pomocą tagów (tagi przypisane w CSV: `humor-i-memy`, `hobby`, `nostalgia-i-szacunek`, `patriotyzm`).
5. W menu: **Online Store → Navigation → Main menu → Add menu item** → linki do kolekcji.

---

#### 8.4 REGULAMIN SKLEPU

**Opcja A – Shopify Policies (rekomendowana):**
1. Panel Shopify → **Settings → Policies**.
2. W polu **Refund policy**, **Terms of service** – wklej odpowiednie teksty z sekcji 4 i 6.
3. Kliknij **Save**. Shopify automatycznie linkuje te strony w stopce checkout.

**Opcja B – jako Page:**
1. Panel Shopify → **Online Store → Pages → Add page**.
2. Tytuł: `Regulamin sklepu`
3. Wklej treść z sekcji 4.
4. Dodaj do menu stopki: **Online Store → Navigation → Footer menu**.

---

#### 8.5 POLITYKA PRYWATNOŚCI (RODO)

1. Panel Shopify → **Settings → Policies → Privacy policy**.
2. Wklej treść z sekcji 5. Shopify automatycznie linkuje w stopce checkout.
3. Alternatywnie utwórz Page i dodaj do stopki.
4. **Pamiętaj:** skonfiguruj baner zgody na cookies w **Settings → Customer Privacy → Cookie banner**.

---

#### 8.6 POLITYKA ZWROTÓW

1. Panel Shopify → **Settings → Policies → Refund policy**.
2. Wklej treść z sekcji 6.
3. Shopify automatycznie wyświetla link do polityki zwrotów na stronie produktu i w checkout.

---

#### 8.7 GPSR

1. Panel Shopify → **Online Store → Pages → Add page**.
2. Tytuł: `Informacje GPSR`
3. Wklej treść z sekcji 7 (możesz użyć widoku HTML żeby zachować formatowanie tabeli).
4. Dodaj do menu stopki: **Online Store → Navigation → Footer menu → Add menu item** → `/pages/informacje-gpsr`.
5. Na każdej stronie produktu zalecane jest dodanie krótkiej notatki z linkiem do tej strony (np. w opisie produktu lub w zakładce informacyjnej motywu).

---

#### 8.8 UZUPEŁNIENIE PLACEHOLDERÓW – LISTA KONTROLNA

Przed publikacją stron uzupełnij wszystkie pola w nawiasach kwadratowych:

| Placeholder | Gdzie uzupełnić |
|---|---|
| `[DOMENA]` | Adres sklepu, np. `domiduma.pl` |
| `[PEŁNA NAZWA FIRMY]` | Pełna nazwa prawna firmy |
| `[ADRES]` | Adres siedziby firmy |
| `[NIP]` | Numer Identyfikacji Podatkowej |
| `[REGON]` | Numer REGON |
| `[KRS]` | Numer KRS (jeśli dotyczy) |
| `[FORMA PRAWNA]` | np. jednoosobowa działalność gospodarcza |
| `[EMAIL]` | Główny adres e-mail kontaktowy |
| `[EMAIL_ZWROTY]` | Adres e-mail do obsługi zwrotów |
| `[EMAIL_REKLAMACJE]` | Adres e-mail do reklamacji |
| `[EMAIL_RODO]` | Adres e-mail ds. ochrony danych |
| `[EMAIL_GPSR]` | Adres e-mail ds. bezpieczeństwa produktów |
| `[TELEFON]` | Numer telefonu kontaktowego |
| `[DATA]` / `[DATA WEJŚCIA W ŻYCIE]` | Data wejścia w życie dokumentu |
| `[URL_POLITYKI_PRYWATNOSCI]` | URL strony polityki prywatności |
| `[IBAN]` | Numer rachunku bankowego (opcjonalnie) |
| `[ORGAN]` | Organ nadzorczy (jeśli dotyczy) |

> **UWAGA:** Przed publikacją finalnych tekstów prawnych (Regulamin, RODO, Polityka zwrotów, GPSR) zaleca się konsultację z doradcą prawnym lub kancelarią specjalizującą się w e-commerce, aby dostosować brzmienie dokumentów do konkretnej formy prawnej i specyfiki działalności.

---

*Plik wygenerowany: 2026-03-29 | Dom i Duma – shopify_pages_full_content_2026-03-28.md*
