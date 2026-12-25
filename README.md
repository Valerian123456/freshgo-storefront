# FreshGo Storefront

FreshGo Storefront este un proiect E-commerce creat prin **HTML5 semantic** si **CSS3 modern** fara framework-uri

## Problema de produs

Utilizatorii care caută fructe și legume proaspete de la fermieri locali au nevoie să înțeleagă rapid oferta, beneficiile reale și condițiile de livrare sau anulare, mai ales de pe telefon. O pagină încărcată, greu de parcurs sau fără răspunsuri clare la obiecțiile de bază crește fricțiunea și duce la abandon înainte de comandă.

## Solutia in cod

- **Navigare clară fără pierderea contextului:** `<header>` sticky cu ancore interne (`#beneficii`, `#intrebari`, `#comanda`) și `scroll-margin-top: 90px` pe `<section>`, astfel încât titlurile să nu fie acoperite la scroll.
- **FAQ nativ fără JavaScript:** Secțiunea `#intrebari` folosește `<details>` și `<summary>` pentru a răspunde rapid la obiecții, cu feedback vizual pe starea `[open]` printr-o nuanță deschisă de verde.
- **Accesibilitate (a11y) din construcție:** `.skip-link` pentru navigarea cu tastatura (`Tab`), inel global `:focus-visible`, contrast WCAG AA (`#15803d`) pe elementele interactive și `@media (prefers-reduced-motion: reduce)` pentru dezactivarea `scroll-behavior: smooth`.
- **Layout Mobile-First:** Cardurile din `.benefits__grid` sunt așezate pe o singură coloană (`1fr`) pe mobil și trec la `repeat(3, 1fr)` de la `768px`.

## Arhitectura tehnica

### Organizarea CSS (5 straturi)
1. **Design Tokens (`:root`):** variabile globale pentru culori (`--color-primary`, `--color-surface`) și rotunjiri (`--radius-md`).
2. **Reset & Base:** `box-sizing: border-box`, tipografie pe `body`, `scroll-margin-top` și inelul global `:focus-visible`.
3. **Layout:** structura principală a paginii (`.site-header`, `.container`, `.section`, `.site-footer`).
4. **Componente:** `.site-nav__list` cu (`flex-wrap: wrap` pe mobil), `.skip-link` ( `z-index: 1000`), `.hero`, `.benefits__grid` / `.benefit-card`, `.faq__item` și sistemul de butoane `.btn` / `.btn--primary` cu stare `:hover`.
5. **Responsive & Preferinte sistem:** `@media (min-width: 768px)` pentru tableta si desktop si `@media (prefers-reduced-motion: reduce)` pentru dezactivarea scroll-ului animat pentru utilizatorii care preferă mișcare redusă.

### Audit Lighthouse (Mobile)
- **Performance:** 100 / 100
- **Accessibility:** 100 / 100 (contrast WCAG AA prin `--color-primary: #15803d`)
- **Best Practices:** 100 / 100 (favicon SVG inline pentru eliminarea erorii `404`)
- **SEO:** 100 / 100

## Structura proiectului

```text
freshgo-storefront/
├── index.html
├── style.css
└── README.md
```

## Demo live & Rulare locală

- **Demo live:** [Deschide FreshGo Storefront](https://valerian123456.github.io/freshgo-storefront/)

Pentru rulare locală (fără instalări sau dependențe):
1. Descarcă sau clonează acest repository pe calculator.
2. Deschide fișierul `index.html` direct în browser.
