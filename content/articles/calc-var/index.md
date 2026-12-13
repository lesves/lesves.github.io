+++
title = "Optimalizační seminář: Variační počet"
slug = "calc-var"
date = "2026-04-01"
template = "article.html"

[extra]
lang = "cs"
+++

# Optimalizační seminář: Variační počet 
Příprava k přednášce, kterou jsem prezentoval na [optimalizačním semináři](https://kam.mff.cuni.cz/~hladik/OS/), může obsahovat chyby.

## Motivační příklad
Natáhneme-li řetěz mezi dvěma sloupy, propne se do určitého tvaru. Jaká křivka to bude?

![Jak vypadá řetěz?](poles.png)

**Pozorování:** řetěz se propne tak, aby minimalizoval potenciální energii.
Tu známe z fyziky, $E = mgh$, pro případ spojitého řetězu budeme mít
$$
E[h(\cdot)] = \int \mathrm{d} E = \int gh(x) \mathrm{d} m = \int gh(x) \rho \mathrm{d} l = g\rho\int h(x) \sqrt{1 + \left(\frac{\mathrm{d} h(x)}{\mathrm{d} x}\right)^2} \mathrm{d} x,
$$
kde hledáme funkci $h$ minimalizující $E[h(\cdot)]$. Při sestavování integrálu musíme myslet na to, že hmotnost je úměrná délce kousíčku.

Tuto úlohu za chvilku vyřešíme, ale nejprve se zaměříme na obecnější úlohu a vybudujeme si způsob, jak podobné úlohy řešit.

***

## Variační počet
Nejprve si pro dané $a < b$ a $y_a, y_b\in\mathbb{R}$ definujeme množinu $\mathcal{A}$ přípustných funkcí.
$$
\mathcal{A} = \lbrace y: [a,b]\to\mathbb{R}\mid y \text{ je diferencovatelná}, y(a) = y_a, y(b) = y_b\rbrace
$$

V úloze variačního počtu máme funkci zvanou lagrangián $L: [a, b]\times \mathbb{R} \times \mathbb{R} \to \mathbb{R}$ a funkcionál $I: \mathcal{A}\to\mathbb{R}$ definovaný jako
$$
I[y(\cdot)] = \int_a^b L(x, y(x), y'(x)) \mathrm{d} x.
$$
Cílem je nalézt funkci $y_0 \in \mathcal{A}$ takovou, že $I[y_0(\cdot)] = \min_{y\in\mathcal{A}} I[y(\cdot)]$

Způsob, kterým se tato úloha řeší, je Eulerova-Lagrangeova věta, ke které se brzy dostaneme. Ještě ale budeme potřebovat následující lemma.

### Základní lemma variačního počtu
Pokud je funkce $f: [a,b]\to\mathbb{R}$ spojitá a platí, že
$$
\int_a^b f(x)w(x) = 0
$$
pro každou spojitě diferencovatelnou funkci $w: [a,b]\to\mathbb{R}$ takovou, že $w(a) = w(b) = 0$, pak
$$
\forall x\in[a,b]: f(x) = 0
$$
**Důkaz:** Pokud to platí pro všechny spojitě diferencovatelné funkce, tak to platí i pro všechny spojité funkce, protože spojité funkce je možné pomocí spojitě diferencovatelných libovolně aproximovat. (Tuto část vynecháme, takže je to trošku podvod:))

Mějme $\phi: [a,b]\to\mathbb{R}$ takovou, že $\forall x\in(a,b): \phi(x) > 0$ a $\phi(a) = \phi(b) = 0$. Zvolme $w(x) = \phi(x)f(x)$, pak
$$
\int_a^b f^2(x)\phi(x) \mathrm{d} x = 0
$$
A protože $f^2(x)\phi(x) \geq 0$, dostáváme
$$
f^2(x)\phi(x) = 0
$$
Ježto $\forall x\in(a,b): \phi(x) > 0$, tak musí platit $\forall x\in(a,b): f(x) = 0$. Díky spojitosti to pak platí i pro krajní body.
$\square$

### Eulerova-Lagrangeova rovnice 
**Věta:** Pokud funkce $y_0$ minimalizuje funkcionál $I$ úlohy variačního počtu s lagrangiánem $L = L(x, y, z)$, tak pro každé $x\in[a,b]$ platí *Eulerova-Lagrangeova rovnice*:
$$
-\frac{\mathrm{d}}{\mathrm{d} x}\left(\frac{\partial L}{\partial z}(x, y_0, y'_0)\right) + \frac{\partial L}{\partial y}(x, y_0, y'_0) = 0.
$$
Jedná se tedy o nutnou podmínku minimality.

**Důkaz:** Mějme $w: [a,b]\to\mathbb{R}$ spojitě diferencovatelnou funkci takovou, že $w(a) = w(b) = 0$. Pro každé $\tau\in[-1,1]$ definujeme $y_\tau(x) = y_0(x) + \tau w(x)$. Platí, že $y_\tau\in\mathcal{A}$, protože $y_\tau(a) = y_a$ a $y_\tau(b) = y_b$. Z čehož
$$
I[y_0(\cdot)] \leq I[y_\tau(\cdot)],
$$
protože $y_0$ minimalizuje $I[\cdot]$.

Definujeme
$$
i(\tau) = I[y_\tau(\cdot)]
$$
a můžeme tedy reformulovat předchozí výraz jako
$$
i(0) \leq i(\tau)
$$
Protože tedy má $i$ minimum v nule, tak 
$$
\frac{\partial i}{\partial\tau}(0) = 0.
$$
Vraťme se k definici $i(\tau)$:
$$
\begin{aligned}
i(\tau) 
&= I[y_\tau(\cdot)] \\\\
&= \int_a^b L(x, y_\tau(x), y'_\tau(x)) \mathrm{d} x \\\\
&= \int_a^b L(x, y_0(x) + \tau w(x), y'_0(x) + \tau w'(x)) \mathrm{d} x.
\end{aligned}
$$
Takže
$$
\begin{aligned}
\frac{\partial i}{\partial\tau}(\tau) 
&= \frac{\partial}{\partial\tau}\int_a^b L(x, y_0 + \tau w, y'_0 + \tau w') \mathrm{d} x. \\\\
&= \int_a^b \frac{\partial L(x, y_0 + \tau w, y'_0 + \tau w')}{\partial\tau} \mathrm{d} x. \\\\
&= \int_a^b 
\frac{\partial L}{\partial y}(x, y_0 + \tau w, y'_0 + \tau w')w + 
\frac{\partial L}{\partial z}(x, y_0 + \tau w, y'_0 + \tau w')w'
\mathrm{d} x.
\end{aligned}
$$
Pro $\tau = 0$ máme
$$
0 = \frac{\partial i}{\partial\tau}(0) = \int_a^b 
\frac{\partial L}{\partial y}(x, y_0, y'_0)w + 
\frac{\partial L}{\partial z}(x, y_0, y'_0)w'
\mathrm{d} x.
$$
Protože $w(a) = w(b) = 0$, můžeme použít integraci per partes a dostaneme
$$
0 = \int_a^b \left(\frac{\partial L}{\partial y}(x, y_0, y'_0) - \frac{\mathrm{d}}{\mathrm{d} t}\frac{\partial L}{\partial z}(x, y_0, y'_0)\right)w\mathrm{d} x.
$$
S použitím základního lemmatu variačního počtu dostáváme
$$
0 = \frac{\partial L}{\partial y}(x, y_0, y'_0) - \frac{\mathrm{d}}{\mathrm{d} x}\frac{\partial L}{\partial z}(x, y_0, y'_0),
$$
což je Eulerova-Lagrangeova rovnice.
$\square$

***

## Příklad: Řetězovka (catenaria)
![Řetěz ([Wikipedia](https://en.wikipedia.org/wiki/Catenary#/media/File:Kette_Kettenkurve_Catenary_2008_PD.JPG))](retez.jpg)

S nově vybudovanou teorií se tedy vraťme k našemu motivačnímu příkladu. 
$$
E[h(\cdot)] = g\rho\int h(x) \sqrt{1 + \left(\frac{\mathrm{d} h(x)}{\mathrm{d} x}\right)^2} \mathrm{d} x
$$
Tedy máme lagrangián
$$
\begin{aligned}
L(x, y, z) &= y \sqrt{1 + z^2} \\\\
\frac{\partial L}{\partial y} &= \sqrt{1 + z^2} \\\\
\frac{\partial L}{\partial z} &= y\frac{z}{\sqrt{1+z^2}}.
\end{aligned}
$$
Sestavme a upravme Eulerovu-Lagrangeovu rovnici.
$$
\begin{aligned}
-\frac{\mathrm{d}}{\mathrm{d} x}\left(h(x)\frac{h'(x)}{\sqrt{1+h'(x)^2}}\right) + \sqrt{1 + h'(x)^2} &= 0 \\\\
-h'(x)\frac{h'(x)}{\sqrt{1+h'(x)^2}} - h(x)\frac{h''(x)\sqrt{1+h'(x)^2} - h'(x)\frac{1}{2\sqrt{1+h'(x)^2}}(2h'(x))h''(x)}{1+h'(x)^2} + \sqrt{1 + h'(x)^2} &= 0 \\\\
-h'(x)^2 - h(x)\frac{h''(x)(1+h'(x)^2) - h'^2(x)h''(x)}{1+h'(x)^2} + 1 + h'(x)^2 &= 0 \\\\
-h(x)\frac{h''(x)(1+h'(x)^2) - h'^2(x)h''(x)}{1+h'(x)^2} + 1 &= 0 \\\\
-h(x)h''(x)(1+h'(x)^2) + h(x)h'^2(x)h''(x) + 1+h'(x)^2 &= 0 \\\\
-h(x)h''(x) - h(x)h''(x)h'(x)^2 + h(x)h'^2(x)h''(x) + 1 + h'(x)^2 &= 0 \\\\
h'(x)^2 - h(x)h''(x) + 1 &= 0
\end{aligned}
$$
Tím získáváme nelineární diferenciální rovnici druhého řádu, kterou je potřeba vyřešit. To obecně vůbec nemusí být možné (nepočítáme-li numerické řešení), ale v našem případě to možné je. Samozřejmě s pomocí magických triků, na které není úplně snadné přijít.

**Pozorování:** $\frac{\mathrm{d}\ln(y(x))}{\mathrm{d} x} = \frac{\mathrm{d}\ln(y(x))}{\mathrm{d} y}\frac{\mathrm{d} y(x)}{\mathrm{d} x} = \frac{y'(x)}{y(x)}.$

Zpět k naší dif. rovnici:
$$
\begin{aligned}
h'^2 - hh'' + 1 &= 0 \\\\
hh'' &= 1 + h'^2 \\\\
\frac{h''}{1 + h'^2} &= \frac{1}{h} \\\\
\frac{h'h''}{1 + h'^2} &= \frac{h'}{h} \\\\
\int\frac{h'h''}{1 + h'^2}\mathrm{d} x &= \int\frac{h'}{h}\mathrm{d} x \\\\
\frac{1}{2}\ln(1+(h')^2) &= \ln h + c \\\\
\ln(1+(h')^2) &= 2\ln h + 2c \\\\
\ln(1+(h')^2) &= \ln(h^2) + 2c \\\\
1+(h')^2 &= h^2e^{2c} \\\\
\end{aligned}
$$

***

**Fakt:** Pro funkce hyperbolického sinu a kosinu, platí následující vlastnosti:
$$
1 + \sinh^2 = \cosh^2
$$
a
$$
\begin{aligned}
\sinh' &= \cosh \\\\
\cosh' &= \sinh.
\end{aligned}
$$

***

Díky tomu můžeme uhodnout, že naší diferenciální rovnice má řešení ve tvaru
$$
h(x) = \frac{1}{\alpha}\cosh(\alpha(x+\beta))
$$
Ověříme:
$$
1 + \sinh^2(\alpha(x+\beta)) = \frac{1}{\alpha^2}\cosh^2(\alpha(x+\beta))e^{2c}
$$
Pro $\alpha^2 = e^{2c}$ máme
$$
1 + \sinh^2(\alpha(x+\beta)) = \cosh^2(\alpha(x+\beta))
$$
což platí (uděláme substituci $z = \alpha(x+\beta)$).

### Námitky
Oprávněně vás asi napadají nějaké námitky. Pojďme si rozebrat problémy s naším přístupem.

Ve skutečnosti je zde několik problémů – nalezli jsme pouze stacionární bod, ani nevíme, jestli to je minimum. K rozseknutí této otázky lze využít tzv. "druhou variaci", což je analogie druhé derivace. My se zde však věnujeme pouze úplným základům variačního počtu, takže tuto otázku ponecháme nevyřešenou.

Ale je zde ještě palčivější problém – platí, že lze funkcionál udělat libovolně malý, pokud řetěz libovolně natáhneme směrem dolů. To lze vyřešit použitím Lagrangeových multiplikátorů. Přidáme podmínku, která nám přidá omezení na délku, tedy pokud řetěz má délku $\ell$, pak musí platit $\ell = \int\sqrt{1+h'(x)^2}\mathrm{d} x$. Což se nám ve výsledném funkcionálu projeví takto:

$$
E[h(\cdot)] = g\rho\int h(x) \sqrt{1 + h'(x)^2} \mathrm{d} x + \lambda\left(\ell - \int\sqrt{1+h'(x)^2}\mathrm{d} x\right).
$$

Vynecháme-li člen, který nezávisí na funkci $h$ a odstraníme konstanty (což bod minima nemění), získáváme:

$$
E[h(\cdot)] = \int (h(x)+\lambda)\sqrt{1 + h'(x)^2} \mathrm{d} x.
$$

Budeme-li postupovat zcela stejným způsobem, získáme diferenciální rovnici

$$
h'^2 - (h+\lambda)h'' + 1 = 0,
$$

kterou lze vyřešit identickým způsobem, protože $\lambda$ nakonec pouze určuje posun výšky řetězu, ale nemění, jak se propne.

## Aplikace do pravděpodobnosti/strojového učení
Víme, že nějaké pravděpodobnostní rozdělení má fixní střední hodnotou $\mu$ a rozptyl $\sigma^2$. Chceme, aby bylo co nejobecnější a neměli jsme žádné další předpoklady. Princip maximální entropie nám říká, že máme v takovém případě hledat rozdělení, které maximalizuje entropii, tedy úroveň překvapení, které získáme z odhalení hodnoty dané náhodné veličiny.

Problém je tedy zadán takto:
$$
\max_f H[f] = \max_f -\mathbb{E}[\log f(x)] = \max_f -\int_{-\infty}^{\infty}f(x)\log f(x)\mathrm{d} x
$$
A k tomu podmínky
$$
\int_{-\infty}^{\infty} f(x) \mathrm{d} x = 1,
$$
$$
\int_{-\infty}^{\infty} x f(x) \mathrm{d} x = \mu
$$
a
$$
\int_{-\infty}^{\infty} (x-\mu)^2f(x) \mathrm{d} x = \sigma^2.
$$
Otočíme znaménko, abychom mohli minimalizovat místo maximalizace a pro zahrnutí podmínek využijeme Lagrangeovy multiplikátory. Odstraníme-li výrazy nezávisející na $f$, získáváme funkcionál:
$$
\begin{aligned}
I[f(\cdot)] &= 
\int_{-\infty}^{\infty}f(x)\log f(x)\mathrm{d} x + 
\lambda_0\int_{-\infty}^{\infty} f(x) \mathrm{d} x) +
\lambda_1\int_{-\infty}^{\infty} xf(x) \mathrm{d} x) +
\lambda_2\int_{-\infty}^{\infty} (x-\mu)^2f(x) \mathrm{d} x) \\\\
&= \int_{-\infty}^{\infty}f(x)\log f(x) + 
\lambda_0f(x) +
\lambda_1xf(x) +
\lambda_2(x-\mu)^2f(x) \mathrm{d} x \\\\
\end{aligned}
$$
Lagrangián tedy bude
$$
L(x, y, z) = y\log y + \lambda_0y + \lambda_1xy + \lambda_2(x-\mu)^2y
$$
Použijeme Eulerovu-Lagrangeovu rovnici pro nalezení stacionárních bodů:
$$
\begin{aligned}
\frac{\partial L}{\partial y}(x, y_0, y_0') &= 0 \\\\
y_0\frac{1}{y_0} + \log{y_0} + \lambda_0 + \lambda_1x + \lambda_2(x-\mu)^2 &= 0 \\\\
\log{y_0} &= -\lambda_1x - \lambda_2(x-\mu)^2 - \lambda_0 - 1 \\\\
y_0 &= e^{-\lambda_1x - \lambda_2(x-\mu)^2 - \lambda_0 - 1} \\\\
\end{aligned}
$$
Zbývá nám tedy nalézt parametry $\lambda_{0\dots 2}$, což lze udělat pomocí tří výše zmíněných podmínek.

## Zdroje
- [L. C. Evans – Mathematical Methods for Optimization (lecture notes)](https://math.berkeley.edu/~evans/math%20195%20notes.pdf)
- [S. Klimenko – PHY3221 lecture notes](https://www.phys.ufl.edu/courses/phy3221/fall19/catenary.pdf)
- [Wikipedia – Catenary](https://en.wikipedia.org/wiki/Catenary)
