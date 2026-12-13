+++
title = "Optimalizační seminář: Vybrané aplikace semidefinitního programování"
slug = "sdp-apl"
date = "2026-11-25"
template = "article.html"

[extra]
lang = "cs"
+++

# Optimalizační seminář: Vybrané aplikace SDP
Příprava k přednášce, kterou jsem prezentoval na [optimalizačním semináři](https://kam.mff.cuni.cz/~hladik/OS/), může obsahovat chyby.

## Opakování: Semidefinitní programování obecně
Pro parametry $B, A_k\in\mathbb{S}^{n\times n}, c\in\mathbb{R}^n$ a proměnné $x_k\in\mathbb{R}$
$$
\begin{aligned}
\min&\ c^Tx \\\\
\sum_{k=1}^n x_kA_k &\succeq B
\end{aligned}
$$
Duál má proměnné $Y\in\mathbb{S}^{n\times n}$
$$
\begin{aligned}
\max \text{tr}(BY)& \\\\
\forall k: \text{tr}(A_kY) = c_k \\\\
Y \succeq 0
\end{aligned}
$$
Lineární podmínky $Ax \leq b$ můžeme přepsat takto: 
$$\begin{pmatrix}
b_1 - A_{1*}x&  & 0 \\\\
 & \ddots &  \\\\
0 &  & b_m - A_{m*}x
\end{pmatrix} \succeq 0.$$

## Strukturální optimalizace
(Volně převzato z článku [Vandenberghe, Boyd – Applications of Semidefinite Programming](https://www.seas.ucla.edu/~vandenbe/publications/sdp-apps.pdf))

Uvažujme nosník s $N$ body propojenými $n$ pruty. Na nosník působí vnější síly, které mohou způsobit vychýlení jeho bodů.

Vzpomeňme si na pár známých ze středoškolské fyziky. Newtonův zákon $F = ma$ a Hookeův zákon $F = -kd$, což nám pro chování jedné pružiny za působení konstantní síly (třeba gravitační) dává $F = m\ddot{d} + kd$. Náš případ bude vlastně analogický, avšak pro celý systém pružin, ne pouze jednu.
(Poznámka: Ze středoškolské fyziky se nám později bude hodit i $k = \frac{EA}{L}$)

Nechť $f \in \mathbb{R}^{k}$ je vektor působících zátěžových sil, kde $k$ je počet stupňů volnosti našich bodů (pro zcela volné dvě dimenze platí $k = 2N$).

Pak lze chování nosníku popsat následující diferenciální rovnicí:
$$
M\ddot{d} + Kd = f
$$
kde $M = M^T\succ 0$ a $K = K^T\succ 0$ jsou matice hmotnosti a matice tuhosti, 
přičemž jsou obě sestavené součtem matic pro jednotlivé tyčky, přičemž v našem problému nastavujeme obsahy průřezů tyček. Tedy
$$
M = x_1M_1 + x_2M_2 + \dots + x_nM_n, M_i = M_i^T \succeq 0
$$
$$
K = x_1K_1 + x_2K_2 + \dots + x_nK_n, K_i = K_i^T \succeq 0
$$
Celková váha nosníku lze vyjádřit jako $W_\text{celk.} = w_1x_1 + \dots w_nx_n$. Kde $w_i = \rho \ell_i$, kde $\rho$ je hustota materiálu a $\ell_i$ je délka $i$-té tyčky.

### Příklad: Štafle
Zcela obecná matice $K_i$ pro jednu pružinu (s tím že uvažujeme jen dva relevantní body) by pro $c = \cos{\theta}$ a $s = \sin{\theta}$ vypadala ve dvou dimenzích takto
$$
K_i = \frac{E}{L}\begin{pmatrix}
c^2	& cs	& -c^2	& -cs \\\\
cs	& s^2	& -cs	& -s^2 \\\\
-c^2	& -cs &	c^2 &	cs \\\\
-cs	& -s^2	& cs	& s^2
\end{pmatrix}
$$
kde $E$ je Youngův modul a $L$ je délka pružiny, s tím že jí ještě musíme vynásobit plochou průřezu, abychom získali skutečnou matici tuhosti.

Pokud zvolíme velmi jednoduchý model hmotnosti, tak bude obecná matice $M_i$ analogicky pro dva body vypadat takto:
$$M_i = \frac{\rho L}{2} \begin{pmatrix} 1 & 0 & 0 & 0 \\\\ 0 & 1 & 0 & 0 \\\\ 0 & 0 & 1 & 0 \\\\ 0 & 0 & 0 & 1 \end{pmatrix}$$

Máme tři body, jedna noha štaflí je pevně ukotvená v $[0, 0]$, vrchol štaflí je v $[3, 4]$ a pohybuje se volně, a druhá noha leží pevně na zemi v bodě $[6, 0]$, ale může po ní klouzat. Nohy s horním bodem spojují žebřiny, a obě nohy spojuje provaz. Máme tedy tři stupně volnosti. Pro náš příklad tedy máme stav $(x_v, y_v, x_l)$:
$$
K(x) = x_1\frac{E_\text{tyč}}{5}\begin{pmatrix}9/25 & 12/25 & 0 \\\\ 12/25 & 16/25 & 0 \\\\ 0 & 0 & 0\end{pmatrix} + 
x_2\frac{E_\text{tyč}}{5}\begin{pmatrix}9/25 & -12/25 & -9/25 \\\\ -12/25 & 16/25 & 12/25 \\\\ -9/25 & 12/25 & 9/25\end{pmatrix} +
x_3\frac{E_\text{provaz}}{6}\begin{pmatrix}0 & 0 & 0 \\\\ 0 & 0 & 0 \\\\ 0 & 0 & 1\end{pmatrix}
$$

$$
M(x) = x_1\frac{5\rho_\text{tyč}}{2}\begin{pmatrix}1 & 0 & 0\\\\ 0 & 1 & 0 \\\\ 0 & 0 & 0\end{pmatrix} + 
x_2\frac{5\rho_\text{tyč}}{2}\begin{pmatrix}1 & 0 & 0\\\\ 0 & 1 & 0 \\\\ 0 & 0 & 1\end{pmatrix} +
x_3\frac{6\rho_\text{provaz}}{2}\begin{pmatrix}0 & 0 & 0\\\\ 0 & 0 & 0 \\\\ 0 & 0 & 1\end{pmatrix}
$$

### Podproblém: Statická tuhost
V ekvilibriu nic nezrychluje, tedy máme $\ddot{d} = 0$, takže
$$
Kd = f
$$
Jak je nosník tuhý budeme měřit pomocí úložené elastické energie $\mathcal{E}(x, f) = \frac{1}{2}f^TK(x)^{-1}f$. 
Čím méně elastické energie nosník uloží, tím ho budeme považovat za tužší – avšak není to jediný způsob jak tuhost vyhodnocovat.

Pokud chceme počítat s dopředu známou konstantní zátěží $f$, tak máme optimalizační problém:
$$
\begin{aligned}
\min &\frac{1}{2}f^TK^{-1}f \\\\
W_\text{celk.} &\leq W \\\\
l \leq x_i &\leq u
\end{aligned}
$$
což lze vyjádřit následujícím semidefinitním programem:
$$
\begin{aligned}
&\min t \\\\
\begin{pmatrix}K(x) & f \\\\ f^T & t\end{pmatrix} &\succeq 0 \\\\
W_\text{celk.} &\leq W \\\\
l \leq x_i &\leq u
\end{aligned}
$$
Proč je to ekvivalentní? Pomocí *symetrických* řádkových a sloupcových úprav:
$$
\begin{pmatrix}K(x) & f \\\\ f^T & t\end{pmatrix}\sim\begin{pmatrix}K(x) & 0 \\\\ 0 & t - f^TK^{-1}(x)f\end{pmatrix} 
$$

### Podproblém: Dynamická tuhost
#### Intermezzo: Generalizovaná vlastní čísla

Pro dvojici matic $(A, M)$ je $\lambda$ generalizované vlastní číslo, pokud $\exists v: Av = \lambda Mv \iff \exists v: (A-\lambda M)v = 0 \iff \det(A-\lambda M) = 0$.

Generalizované vlastní číslo lze hledat pomocí klasických vlastních čísel. Začněme s
$$
\begin{aligned}
Av &= \lambda Mv \\\\
M^{-1/2}Av &= \lambda M^{1/2}v \\\\
M^{-1/2}AM^{-1/2}M^{1/2}v &= \lambda M^{1/2}v \\\\
(M^{-1/2}AM^{-1/2})(M^{1/2}v) &= \lambda (M^{1/2}v) \\\\
\tilde{A}y &= \lambda y \\\\
\end{aligned}
$$
tedy $y = M^{1/2}v$ je vlastní vektor matice $\tilde{A} = M^{-1/2}AM^{-1/2}$ odpovídající vlastnímu číslu $\lambda$.

### Fundamentální frekvence
Naším cílem nyní bude zabránit problematickým rezonančním frekvencím. Uvažujme tedy na chvilku vývoj pružin samotných v čase.
$$
M\ddot{d}(t) + Kd(t) = 0
$$
Budeme hledat řešení ve stylu $d(t) = v\cos(\omega t)$, dosazením:
$$
\begin{aligned}
-M\omega^2\cos(\omega t)v + K\cos(\omega t)v &= 0 \\\\
(K-M\omega^2)\cos(\omega t)v &= 0 \\\\
\end{aligned}
$$
Aby tedy $d$ bylo řešení, tak $\omega^2$ musí být generalizované vlastní číslo páru $(K, M)$.
K tomu nás bude zajímat nejmenší taková frekvence $\omega_1$, zvaná fundamentální, tedy
$$
\omega_1 = \lambda^{1/2}\_{\min}(K, M)
$$
Nyní si zvolíme dolní mez $\Omega$ frekvence pod kterou se nechceme dostat, aby se struktura nedostala do rezonance působením běžných jevů jako je vítr nebo chůze.
$$
\begin{aligned}
\omega_1&\geq\Omega \\\\
\omega_1^2&\geq\Omega^2 \\\\
\lambda\_{\min}(K, M)&\geq\Omega^2 \\\\
\lambda\_{\min}(\tilde{K})&\geq\Omega^2 \\\\
\end{aligned}
$$
Jestliže má být nejmenší vlastní číslo větší než $\Omega^2$, znamená to, že
$$
\begin{aligned}
\tilde{K}-\Omega^2I &\succeq 0 \\\\
M^{-1/2}KM^{-1/2}-\Omega^2I &\succeq 0 \\\\
K-\Omega^2M &\succeq 0
\end{aligned}
$$
Chceme tedy splnit tuto *lineární maticovou nerovnost* ($\Omega^2M - K \preceq 0$).

Následně tedy můžeme řešit různé semidefinitní programy s touto podmínkou, například můžeme minimalizovat celkovou hmotnost:
$$
\begin{aligned}
&\min W_\text{celk.} \\\\
\Omega^2M - K &\preceq 0 \\\\
l_i \leq x_i &\leq u_i
\end{aligned}
$$

## Ljapunovská stabilita a řízení lineárního diskrétního dynamického systému
(Volně převzato z učebnice [Heng Yang – Semidefinite Optimization and Relaxation](https://hankyang.seas.harvard.edu/Semidefinite/sdp.html#LyapunovLinearSystem))

Budeme studovat stabilitu systému:
$$
x_{t+1} = Ax_t
$$
ve smyslu $\lim_{k\to\infty} x_k = 0$, což platí právě tehdy když $\rho(A) < 1$ (Neumannovy řady).

### Lemma o Ljapunovské stabilitě (certifikát stability)
Ekvivalentně lze certifikovat stabilitu pomocí existence Ljapunovské funkce $V(x_k) = x_k^TPx_k$, která splňuje následující
$$
P \succ 0\qquad A^TPA - P \prec 0
$$
(Pojmenovaná podle Alexandra Michajloviče Ljapunova, průkopníka teorie stability dynamických systémů.)

Důkaz $\impliedby$

Nechť máme $\lambda\in\mathbb{C}$ a $0\neq v\in\mathbb{C}^n$ takové, že $Av = \lambda v$. Ježto $A^TPA - P \prec 0$, máme
$$
\begin{aligned}
v^\*(A^TPA - P)v &< 0 \\\\
(\bar{\lambda} v^\*)P(\lambda v) - v^\*Pv &< 0 \\\\
(|\lambda|^2-1)v^\*Pv &< 0 \\\\
\end{aligned}
$$
Víme, že $P\succ 0$, tedy $x^\*Px > 0$. Takže $|\lambda|^2 - 1 < 0$, tedy $|\lambda| < 1$, ekvivalentně $\rho(A) < 1$.

Důkaz $\implies$
Zkonstruujeme
$$
P := \sum_{k=0}^\infty(A^k)^TA^k
$$
Existence: Protože $\rho(A) < 1$, tak víme, že existuje norma taková, že $\\|A\\| < 1$ (Podobně jako v důkazu Neumannových řad). Pak s použitím ekvivalence norem získáváme 
$\sum_{k=0}^\infty\\|(A^k)^TA^k\\| \leq \sum_{k=0}^\infty \\|(A^k)^T\\|\\|A^k\\| \leq \sum_{k=0}^\infty c\\|A^k\\|\\|A^k\\| \leq c\sum_{k=0}^\infty(r^2)^k = \frac{c}{1-r^2} < \infty$.

Positivní definitnost: Pro $k=0$ máme jednotkovou matici a zbytek jsou matice ve tvaru $X^TX\succeq 0$.

Nakonec tedy
$$
A^TPA - P = \sum_{k=1}^\infty(A^k)^TA^k - \sum_{k=0}^\infty(A^k)^TA^k = -I \prec 0
$$

$\square$

Ljapunovskou funkci lze chápat jako určitou energii. $P\succ 0$ implikuje $V(0) = 0$ a $V(x) > 0$ pro $x \neq 0$.
Podmínka $A^TPA - P \prec 0$ pak garantuje, že se v každém případě energie snižuje, konkrétněji
$$
V(x_{k+1})-V(x_k) = V(Ax_k) - V(x_k) = (Ax_k)^TPAx_k - x_k^TPx_k = x_k^T(A^TPA - P)x_k < 0 \qquad\forall x_k \neq 0
$$

### Pomocné tvrzení
$$
P \succ 0 \qquad A^TPA - P \prec 0
$$
lze vyjádřit ekvivalentně jako
$$
\begin{pmatrix}
P & A^TP \\\\
PA & P
\end{pmatrix} \succ 0
$$

Zdůvodnění:
$$
\begin{aligned}
\begin{pmatrix}x^T&y^T\end{pmatrix}
\begin{pmatrix}
P & A^TP \\\\
PA & P
\end{pmatrix}
\begin{pmatrix}x\\\\y\end{pmatrix} &= x^TPx + x^TA^TPy + y^TPAx + y^TPy \\\\
&= (y+Ax)^TP(y+Ax) - x^TA^TPAx + x^TPx \\\\
&= (y+Ax)^TP(y+Ax) - x^T(A^TPA-P)x 
\end{aligned}
$$

$\implies$ Jasné (součet dvou kladných čísel + vyřešíme nulu).

$\impliedby$ 
Zvolíme $x = 0$ a libovolné $y\neq 0$, pak musí platit $y^TPy > 0$, tedy $P \succ 0$.
Zvolíme libovolné $x \neq 0$ a $y = -Ax$, pak $-x^T(A^TPA-P)x > 0$, tedy $A^TPA-P\prec 0$.

### Řízení
Nyní uvažujme, že systém stabilní není a my ho stabilizovat chceme a můžeme k tomu použít lineární zpětnovazební regulátor (linear feedback controller).
$$
u_k = Kx_k \qquad x_{k+1} = Ax_k + Bu_k = (A + BK)x_k
$$
kde volíme $K\in\mathbb{R}^{m\times n}$ pro $A\in\mathbb{R}^{n\times n}$ a $B\in\mathbb{R}^{n\times m}$.

Využitím předchozího lemmatu získáváme, že ekvivalentním problémem je nalezení certifikátu $P$ splňujícího
$$
P \succ 0 \qquad (A+BK)^TP(A+BK) - P \prec 0
$$
což lze ekvivalentně formulovat jako
$$
\begin{pmatrix}
P & (A+BK)^TP \\\\
P(A+BK) & P
\end{pmatrix} \succ 0
$$

To ale není konvexní (máme dvě neznámé, $K$ a $P$), to však můžeme opravit. Vynásobíme-li matici zleva i zprava maticí $\begin{pmatrix}P^{-1} & 0 \\\\ 0 & P^{-1}\end{pmatrix}$, bude mít podle Sylvestrova zákona setrvačnosti stejnou znaménkovou matici a tudíž se také zachová positivní definitnost.
$$
\begin{pmatrix}P^{-1} & 0 \\\\ 0 & P^{-1}\end{pmatrix}
\begin{pmatrix}
P & (A+BK)^TP \\\\
P(A+BK) & P
\end{pmatrix}
\begin{pmatrix}P^{-1} & 0 \\\\ 0 & P^{-1}\end{pmatrix} = \begin{pmatrix}
P^{-1} & P^{-1}(A+BK)^T \\\\
(A+BK)P^{-1} & P^{-1}
\end{pmatrix}
$$
Učiníme-li substituci $Q := P^{-1}$, $Y := KP^{-1}$, získáváme
$$
\begin{pmatrix}
Q & QA^T+Y^TB^T \\\\
AQ + BY & Q
\end{pmatrix} \succ 0
$$

Zbývá jen dořešit ostrou pozitivní definitnost. Mohli bychom zvolit velmi malé $\varepsilon > 0$ a nahradit ostrou podmínku $\succ 0$ podmínkou $\succeq \varepsilon I$, avšak v tomto případě si můžeme pomoct ještě jedním trikem.

Pro matici která je řešením nerovnice totiž platí, že její kladné přeškálování naší také bude řešením (jedná se o homogenní nerovnice). Tedy můžeme zvolit například $\varepsilon = 1$ a máme jistotu, že splnitelnost zůstane zachovaná.

Navíc ani nijak nevyužíváme účelovou funkci a tedy si můžeme nějakou přidat a mezi maticemi splňujícími podmínky vybrat ještě nějakou s dobrými vlastnostmi, můžeme například pro lepší podmíněnost maximalizovat nejmenší vlastní číslo nebo minimalizovat stopu matice, nebo nějakým způsobem minimalizovat $K$.

Na závěr můžeme zpět získat $P$ a $K$ pomocí $P = Q^{-1}$ a $K = YQ^{-1}$.

## Problém fázové synchronizace
(Volně převzato z článku [Zhong, Boumal – Near-Optimal Bounds for Phase Synchronization](https://epubs.siam.org/doi/10.1137/17M1122025))

Uvažujme skupinu $n$ bodů, které mají navíc nějaké natočení (kamer, molekul, trafostanic). Zajímají nás jejich absolutní natočení $\theta_1\dots\theta_n\in[0, 2\pi)$, ale umíme pouze provést nepřesná měření relativních úhlů ($\theta_i - \theta_j \mod 2\pi$).

S úhly se nám bude snadněji pracovat jako s komplexními čísly, definujeme si tedy $z_k = e^{i\theta_k}$. Naměřené úhly uložíme do matice
$$
C_{kl} = z_k\overline{z_l} + \sigma W_{kl}
$$
kde $\sigma\geq0$ je úroveň šumu, $W_{kk} = 0$ a $\overline{W_{kl}} = W_{lk} \sim \mathcal{N_C}(0, 1)$. Kompaktněji to tedy můžeme zapsat jako
$$
C = zz^\* + \sigma W
$$
s tím, že $C$ i $W$ jsou hermitovské matice. Platí $\text{Re}(W_{kl}), \text{Im}(W_{kl})\sim\mathcal{N}(0, 1/2)$ (nezávisle).

Budeme hledat řešení maximální věrohodnosti $x$.
$$
\mathcal{L}(x|C) \propto \exp\left(-\frac{1}{\sigma^2} \sum_{k < l} |C_{kl} - x_k \bar{x}_l|^2 \right) = \exp\left( -\frac{1}{2\sigma^2} \\|C - xx^\*\\|_F^2 \right)
$$
Takže řešíme problém
$$
\begin{aligned}
& \min \\|C - xx^\*\\|_F^2 \\\\
& |x_k| = 1 \quad \forall k \\\\
& x \in \mathbb{C}^n
\end{aligned}
$$
Platí, že $$\\|C - xx^\*\\|_F^2 = \text{tr}((C-xx^\*)^\*(C-xx^\*)) = \\|C\\|_F^2 + \\|xx^\*\\|_F^2 - 2x^\*Cx,$$
ekvivalentní formulace tedy zní
$$
\begin{aligned}
& \max x^\*Cx \\\\
& |x_k| = 1 \quad \forall k \\\\
& x \in \mathbb{C}^n
\end{aligned}
$$
Nyní definujeme $X := xx^\*$. Pak $x^\*Cx = \text{tr}(x^\*Cx) = \text{tr}(Cxx^\*) = \text{tr}(CX)$. Můžeme tedy získat následující semidefinitní relaxaci:
$$
\begin{aligned}
& \max\text{tr}(CX)\\\\
& \text{diag}(X) = \mathbf{1} \\\\
& X \succeq 0 \\\\
& X \in \mathbb{H}^n
\end{aligned}
$$
Relaxace je to kvůli tomu, že nám chybí podmínka $\text{rank }X = 1$.

Zhong a Boumal v roce 2018 ukázali, že pro velká $n$ a $\sigma\in\mathcal{O}\left(\sqrt{n/\log n}\right)$ má tato relaxace s velkou pravděpodobností (limita pravděpodobnosti jde k jedné) až na fázi jednoznačně určené řešení, které je také globálním optimem původního problému.

Komplexní semidefinitní program lze převést na reálný a to tímto způsobem:
$$
A\succeq 0 \iff \begin{pmatrix}\text{Re}(A) & -\text{Im}(A)\\\\\text{Im}(A) & \text{Re}(A)\end{pmatrix}\succeq 0
$$

## Další čtení
Pro mnoho dalších zajímavých aplikací SDP včetně optimálního návrhu experimentu, modelování RC obvodů (používaného jako aproximace velkých integrovaných obvodů) či do kvazi-Newtonských metod doporučuji volně dostupný článek [Vandenberghe, Boyd – Applications of Semidefinite Programming](https://www.seas.ucla.edu/~vandenbe/publications/sdp-apps.pdf).
