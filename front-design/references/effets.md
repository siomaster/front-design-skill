# Effets « waouh », sobres

Un effet sert le propos ou ne sert à rien. Un seul temps fort par écran. Tout ce qui suit marche dans une page systeme.io traduite par Front Design.

Deux familles :
- **Sur les éléments natifs** (titres, textes, images, cartes, boutons) : uniquement du CSS (`@keyframes`, `transition`, `:hover`, `animation-timeline`). L'élément reste modifiable dans l'éditeur.
- **Dans un décor** `<div class="deco">` : tout est permis (SVG, CSS, canvas, et même un petit script). Le décor devient un bloc Code. On n'y met jamais un texte que l'utilisateur voudra modifier.

## 1. Apparitions au défilement (sans JavaScript)

L'état de base est l'état **visible** ; l'animation part de l'état caché. Ainsi la page reste lisible partout.

```css
@keyframes monte{from{opacity:0;transform:translateY(24px);filter:blur(6px)}}
.apparait{animation:monte linear both;animation-timeline:view();animation-range:entry 0% cover 30%}
@media (prefers-reduced-motion:reduce){.apparait{animation:none}}
```
- Sur les titres, les cartes, les images. Décaler les cartes d'une rangée avec des plages différentes (`cover 25%`, `cover 32%`, `cover 39%`).
- Image qui s'ouvre : `@keyframes ouvre{from{clip-path:inset(14% 18% round 28px)}to{clip-path:inset(0 round 24px)}}` (toujours deux formes complètes du même format).

## 2. Composition en calques (le sujet devant un mot géant)

Très fort pour une personne ou un produit : un mot géant très léger en fond, la photo détourée (PNG transparent fourni par l'utilisateur) devant, la promesse à côté.
- Le mot géant est un décor : un SVG `<text>` ou un titre dans `.deco`, couleur à 6-10 % d'opacité.
- La photo est une vraie image (bloc natif), la promesse un vrai titre.

## 3. Le visuel produit en héros

- Capture de la formation ou de l'app dans un cadre arrondi (16 à 28 px) avec une ombre longue et douce : `box-shadow:0 40px 80px -40px rgba(0,0,0,.45)`.
- Légère inclinaison en perspective possible : `transform:perspective(1600px) rotateX(8deg)`, qui se redresse au défilement avec `animation-timeline:view()`.
- Un petit badge posé sur l'image (« 6 modules », « accès à vie ») si l'information est fournie.

## 4. Mini-interfaces qui vivent dans les cartes (décors)

Elles montrent le produit au lieu de le décrire. Une ou deux par page, dans la couleur d'accent, en boucle lente (4 à 8 s), avec une pause.

Notification qui arrive :
```html
<div class="deco notif"><div class="n"><i></i><p><b>Nouvelle inscription</b><span>il y a 2 min</span></p></div></div>
```
```css
.notif{position:relative;height:96px}
.notif .n{position:absolute;inset:auto 0 0;display:flex;gap:12px;align-items:center;padding:14px 16px;border-radius:16px;background:#fff;box-shadow:0 18px 40px -24px rgba(0,0,0,.35);animation:arrive 6s cubic-bezier(.22,1,.36,1) infinite}
.notif i{width:34px;height:34px;border-radius:10px;background:var(--accent);flex:none}
.notif p{margin:0;display:grid;font:500 14px/1.3 var(--police)}.notif span{font-weight:400;opacity:.6;font-size:12px}
@keyframes arrive{0%,8%{opacity:0;transform:translateY(16px) scale(.98)}16%,80%{opacity:1;transform:none}92%,100%{opacity:0;transform:translateY(-8px)}}
```

Graphique qui se dessine (trading, résultats, croissance) :
```html
<div class="deco courbe"><svg viewBox="0 0 320 120"><path d="M0 100 L40 86 L80 92 L120 60 L160 68 L200 40 L240 48 L280 18 L320 24"/></svg></div>
```
```css
.courbe path{fill:none;stroke:var(--accent);stroke-width:2.5;stroke-linecap:round;stroke-dasharray:420;stroke-dashoffset:420;animation:trace 5s ease-in-out infinite}
@keyframes trace{0%{stroke-dashoffset:420}45%,85%{stroke-dashoffset:0}100%{stroke-dashoffset:-420}}
```
Pour des bougies : des `<rect>` fins vert et rouge qui montent un par un (`animation-delay` en escalier de 80 ms).

Autres idées dans le même esprit : barre de progression qui se remplit, checklist qui se coche (trait de la coche dessiné avec `stroke-dashoffset`), texte qui se tape (`steps()` sur la largeur), messages qui arrivent l'un après l'autre, créneau d'agenda qui se réserve, chiffres qui défilent comme une roulette, bannières qui s'empilent, ligne « en cours… » avec un reflet qui passe (`background-clip:text` et un dégradé animé).

## 5. Bande de logos qui défile

Pour les médias ou les clients **fournis** : un décor avec deux copies de la liste qui glissent en boucle (`translateX(-50%)` en 30 à 40 s, linéaire), un fondu sur les bords avec `mask-image:linear-gradient(90deg,transparent,#000 12%,#000 88%,transparent)`, et une pause au survol.

## 6. Survols délicats

- Carte qui se soulève : `transition:transform .25s cubic-bezier(.22,1,.36,1),box-shadow .25s` puis `translateY(-4px)` au survol.
- Lien « en savoir plus » dont la flèche avance de 4 px.
- Bouton qui fonce légèrement (jamais de halo).

## 7. Fonds d'ambiance (un seul par page)

- Grain très léger, grille de points à 4-6 % d'opacité, nuages flous très doux, ou un dégradé subtil d'une seule teinte.
- Pour un domaine qui s'y prête (trading, tech) : une grille fine qui s'estompe vers le bas, ou une lueur très diffuse de la couleur d'accent derrière le visuel principal (pas derrière un bouton).

## 8. Effets plus ambitieux (avec retenue)

- Une scène en `canvas` (particules lentes, nuages, vagues) dans un décor d'accroche, avec un script léger. Une seule par page, arrêtée si `prefers-reduced-motion`, jamais derrière un texte sans voile.
- Une bibliothèque depuis un CDN public (par exemple GSAP ou Three.js sur cdnjs) seulement à l'intérieur d'un décor, jamais pour animer les textes natifs.
- Préférer toujours une image ou une vidéo bien intégrée à une 3D fragile : une vidéo en boucle discrète suffit souvent.
