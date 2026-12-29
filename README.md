# Točna – keramická dílna

Točna je **smyšlená značka**, ukázkový web YAKU design. Jedna stránka postavená podle brand manuálu Točny.

Web: https://yakudesign.github.io/Tocna/

- Hrnčířský kruh je živé 3D ve WebGL (`lib/kruh.js`), tvar řídí scroll a dá se roztočit tažením.
- Animace: GSAP 3 (ScrollTrigger, SplitText) a Lenis, uložené ve složce `lib/`.
- Písma: Fraunces a Schibsted Grotesk (licence OFL), uložená ve složce `fonts/`.
- Obrázky výrobků, krabic a razítka jsou vlastní 3D vizualizace. Fotka rukou na kruhu: Unsplash, licence Unsplash.
- Výrobky, ceny a kurzy jsou ukázkové, formulář nic neodesílá.

Po každé změně v `main` se web sám nasadí na GitHub Pages (`.github/workflows/deploy.yml`).
