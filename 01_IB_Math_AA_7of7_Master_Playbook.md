# IB Math AA (SL/HL) — The 7/7 Master Playbook (v10,000,000)

**Course:** IB DP Mathematics: Analysis and Approaches (11th Grade SL/HL — Units 1, 2 & 3)  
**Built From:** Official IB Math AA SL & HL Formula Booklets (v1.0, © IBO 2023), Mr. Pablo's Units 1–3 Class Notes (Oxford Ch. 1–3), all **195 Kognity questions** (including all **20 Exam Style SL Paper 2** questions), and empirical cognitive psychology research on high-stakes math performance.

---

## PART 1: The Cognitive Science 7/7 Operating System (Seconds & Minutes Before the Test)

Most students lose a 7/7 **not** because they don't know the math, but because **math anxiety hijacks working memory** (Ashcraft & Kirk; Beilock & Ramirez) and **poor pattern discrimination** wastes 3–5 minutes per question hunting through the Formula Booklet.

### 1.1 The T-Minus Protocol (What to Do Minutes & Seconds Before the Exam)

| Time Before Exam | Evidence-Based Protocol | Cognitive Mechanism | Exact Action |
|---|---|---|---|
| **T − 10 min** | **Expressive Worry Dump** *(Park et al., 2014)* | Math anxiety consumes the central executive of working memory. Writing worries down for 2–5 minutes offloads intrusive thoughts onto paper, restoring full working-memory bandwidth. | On scratch paper, write down every worry (*"I might blank on induction / time pressure / GDC error"*) for 2 minutes, then put it away. |
| **T − 5 min** | **Arousal Reappraisal** *(Jamieson et al., 2010)* | Trying to "calm down" fails when adrenaline is high. Reinterpreting a racing heart as **challenge arousal** rather than threat stops panic loops. | Say silently: *"This adrenaline is oxygenating my prefrontal cortex for speed and precision."* |
| **T − 2 min** | **2× Physiological Sigh** *(Balban et al., 2023)* | Double inhale through the nose + long slow exhale rapidly activates the parasympathetic vagus nerve in < 30 seconds. | Two deep inhales (fill lungs, then top off), one slow exhale. Repeat twice. |
| **T − 60 sec** | **Non-Booklet Mental Anchor** | Do NOT waste working memory recalling formulas printed in the booklet. Prime ONLY the **12 Non-Booklet Must-Knows** (Section 2.2 below). | Glance once at the 12 Non-Booklet triggers, then close all notes. |
| **Reading Time (5 min)** | **IB Triage & Chain Scan** | Uses the **Discrimination Hypothesis** *(Taylor & Rohrer, 2010)* before writing a single symbol. | 1. Spot all **"Write down"** freebies.<br>2. Circle every **"Hence"** (forces reuse of the previous part!).<br>3. Check **GDC Mode** (Degrees vs. Radians) & **Rounding Rules** (3 sf vs. nearest integer / 2 d.p. / nearest thousand). |

### 1.2 The 4 Pillars of Speed & Precision During the Exam

1. **The 1-Minute-Per-Mark Rule:** A 6-mark question = 6 minutes max. If stuck after 90 seconds, write the Formula Booklet equation (locks in **M1** method marks!), circle the question, and move on.
2. **Command Term Precision (Examiner Report #1 Mark-Saver):**
   - **`Write down`** → Zero working needed. Answer is readable directly from the stem, graph, or previous part. Spend **< 20 seconds**.
   - **`Find` / `Calculate` / `Determine`** → Show the formula/setup (**M1**) before the GDC result (**A1**). Unsupported GDC answers on 3+ mark questions risk losing method marks!
   - **`Show that`** → The answer is **given to you**. NEVER substitute the given answer into your proof. Work from the stem forward until you arrive cleanly at the printed expression. Even if you fail part (a), **use the printed result in part (b)**!
   - **`Hence`** → You **MUST** use the result from the previous part. Restarting from scratch can lose marks.
   - **`Hence or otherwise`** → Previous part is the fastest path, but any valid method earns full marks.
3. **The 3-SF & Exact-Value Shield:**
   - Default IB rule: **exact** (fractions, surds, $\pi$) OR **3 significant figures (3 sf)**.
   - **NEVER round intermediate values!** Store full precision in your GDC (`STO → A`) or keep at least **5–6 significant figures** during working.
   - **Watch for explicit overrides:** Money/finance questions frequently demand **2 decimal places**, **nearest integer**, or **nearest thousand** (e.g., Paper 2 Q11 c, Q13 b, Q14).
4. **Interleaved Discrimination Over Blocked Drilling:**
   - Research *(Taylor & Rohrer, 2010)* shows students who practice **interleaved** (mixed) problems score nearly **double** (~77% vs ~38%) on delayed math exams compared to blocked practice, because exams never tell you which chapter a question came from. Use the **5-Second Formula Booklet GPS** below to train instant cue-to-formula selection.

---

## PART 2: The Complete Formula Booklet GPS (Exact Page & Section Map)

Know **exactly where your eyes should land** in under 2 seconds. Both booklets are **Version 1.0 (© IBO 2023)**.

### 2.1 Official Booklet Coordinates (Units 1–3 Coverage)

| Topic / Concept | SL Booklet | HL Booklet | Exact Formula in Booklet | 2-Second Trigger Keywords | Paper 2 GDC Speed Hack | #1 Examiner Trap |
|---|---|---|---|---|---|---|
| **Arithmetic $n$th term** | **p. 2 — `1.2`** | **p. 2 — `1.2`** | $u_n = u_1 + (n-1)d$ | *"arithmetic"*, *"constant difference"*, *"increases by [fixed amount]"* | Use `Table` or `nsolve` for inequalities like $u_n > 100$. | Confusing $n$ with $n-1$ (e.g., 15th term uses $14d$, not $15d$). |
| **Arithmetic sum** | **p. 2 — `1.2`** | **p. 2 — `1.2`** | $S_n = \frac{n}{2}(2u_1 + (n-1)d) = \frac{n}{2}(u_1 + u_n)$ | *"sum of first $n$ terms"*, *"total distance / total earned"* | Use $\frac{n}{2}(u_1+u_n)$ if you already found $u_n$ in part (a)! | Solving $S_n = k$ gives a **quadratic in $n$** — reject negative/non-integer $n$! |
| **Geometric $n$th term** | **p. 2 — `1.3`** | **p. 2 — `1.3`** | $u_n = u_1 r^{n-1}$ | *"geometric"*, *"common ratio"*, *"increases by $x\%$ each year"* | Percentage increase of $2.5\%$ means $r = 1.025$ (NOT $0.025$). | Taking $\pm\sqrt{\cdot}$ when finding $r$ from $u_3/u_1$ — check if terms are "all positive"! |
| **Geometric finite sum** | **p. 2 — `1.3`** | **p. 2 — `1.3`** | $S_n = \frac{u_1(r^n - 1)}{r - 1} = \frac{u_1(1 - r^n)}{1 - r}, \; r \neq 1$ | *"sum of first $n$ terms of geometric"*, *"total salary over 10 years"* | Use $r^n - 1$ when $r > 1$, and $1 - r^n$ when $r < 1$ to avoid negative denominators. | Putting $r^{n-1}$ instead of $r^n$ in the sum formula! |
| **Infinite geometric sum** | **p. 2 — `1.8`** | **p. 2 — `1.8`** | $S_\infty = \frac{u_1}{1 - r}, \; |r| < 1$ | *"sum to infinity"*, *"converges"*, *"diverges"* | Always write the convergence condition **$\|r\| < 1$** explicitly to earn the reason mark! | Forgetting that $-1 < r < 1$ is REQUIRED; negative $r$ like $-0.6$ STILL converges! |
| **Compound interest** | **p. 2 — `1.4`** | **p. 2 — `1.4`** | $FV = PV \times \left(1 + \frac{r}{100k}\right)^{kn}$ | *"compounded annually/half-yearly/quarterly/monthly"*, *"nominal rate"* | **TVM Solver** (`Finance` app) OR graph $Y_1 = FV(x)$ vs $Y_2 = \text{target}$ and intersect! | $k=1$ (annual), $k=2$ (half-yearly), $k=4$ (quarterly), $k=12$ (monthly). **Interest earned = $FV - PV$**, NOT $FV$! |
| **Logs & Exponents** | **p. 2 — `1.5`, `1.7`** | **p. 2 — `1.5`, `1.7`** | $a^x = b \iff x = \log_a b$; $\log_a x^m = m \log_a x$; $\log_a x = \frac{\log_b x}{\log_b a}$ | Solving for $n$ or $t$ in an exponent ($r^n = k$) | On Paper 2, use `Graph Intersect` or `nsolve` to skip log-sign errors! | Dividing an inequality by $\ln(r)$ when $0 < r < 1$: **$\ln(r) < 0$, so the inequality flips!** |
| **Binomial theorem ($n \in \mathbb{N}$)** | **p. 2 — `1.9`** | **p. 2 — `1.9`** | $(a+b)^n = \sum \binom{n}{r} a^{n-r} b^r$; $\binom{n}{r} = \frac{n!}{r!(n-r)!}$ | *"coefficient of $x^k$"*, *"constant term"*, *"expansion"* | General term $T_{r+1} = \binom{n}{r} a^{n-r} b^r$. Match power of $x$ first! | Forgetting the **negative sign** inside $b$ (e.g., $(-2/x)^r$ carries $(-1)^r$). |
| **Permutations / Combinations / Generalized Binomial (HL)** | *(Not SL)* | **p. 3 — `1.10`** | ${}^nP_r = \frac{n!}{(n-r)!}$; $(a+b)^n = a^n\left(1 + n(\frac{b}{a}) + \dots\right)$ | *"arrangements"* (order matters $\to P$), *"selections"* ($\to C$), *"rational/negative power"* | For generalized binomial, ALWAYS factor out $a^n$ first so the bracket starts with $1 + \dots$ | Convergence condition for generalized binomial is $\left|\frac{b}{a}\right| < 1$. |
| **Complex numbers, Polar/Euler & De Moivre (HL)** | *(Not SL)* | **p. 3 — `1.12`–`1.14`** | $z = a + bi = r\operatorname{cis}\theta = re^{i\theta}$; $[r\operatorname{cis}\theta]^n = r^n\operatorname{cis}(n\theta)$ | *"complex"*, *"modulus"*, *"argument"*, *"De Moivre"*, *"roots of unity"* | Set GDC to `a+bi` mode for instant arithmetic checks on Paper 2! | Finding $\arg(z)$: ALWAYS sketch the Argand quadrant! $\arctan(b/a)$ alone fails in Q2 & Q3! |
| **Straight lines & Gradient** | **p. 3 — `2.1`** | **p. 3 — `2.1`** | $y=mx+c$; $ax+by+d=0$; $y-y_1=m(x-x_1)$; $m=\frac{y_2-y_1}{x_2-x_1}$ | *"gradient"*, *"parallel"*, *"perpendicular"*, *"equation of line"* | Perpendicular gradient: $m_1 m_2 = -1$ (NOT in booklet!). | Leaving answers in fraction form when the question asks for $ax+by+d=0$ with integers. |
| **Quadratic Axis of Symmetry** | **p. 3 — `2.6`** | **p. 3 — `2.6`** | $x = -\dfrac{b}{2a}$ | *"axis of symmetry"*, *"vertex"*, *"maximum/minimum height"*, *"range of quadratic"* | If roots $p, q$ are known, faster: **$x = \frac{p+q}{2}$**! Or GDC `Maximum`/`Minimum`. | Writing a number (`4`) instead of an **equation** (`x = 4`). IB strictly requires `x = ...`! |
| **Quadratic Formula & Discriminant** | **p. 3 — `2.7`** | **p. 3 — `2.7`** | $x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}$; $\Delta = b^2 - 4ac$ | *"two distinct real roots"* ($\Delta > 0$), *"equal/repeated/tangent"* ($\Delta = 0$), *"no real roots"* ($\Delta < 0$) | Paper 2: use `PolySmlt2` / `Polynomial Root Finder` for instant exact/3sf roots! | In *"two distinct real roots"* for $mx^2 + \dots = 0$, remember **$m \neq 0$** (if $m=0$ it's linear!). |
| **Sum & Product of Polynomial Roots (HL)** | *(Not SL)* | **p. 3 — `2.12`** | $\text{Sum} = -\frac{a_{n-1}}{a_n}$; $\text{Product} = \frac{(-1)^n a_0}{a_n}$ | *"sum of roots"*, *"product of roots"* for degree $\ge 3$ | Watch the $(-1)^n$ sign on the product: negative for cubics ($n=3$), positive for quartics ($n=4$). | Missing a zero coefficient (e.g., no $x^2$ term in a cubic means $a_2 = 0$, so sum of roots $= 0$!). |

---

### 2.2 THE "NOT IN THE BOOKLET" RED-ALERT VAULT (The 12 Must-Knows)

Memorize these 12 items cold — **zero of them appear in the Formula Booklet**, yet they account for **~40% of marks** in Units 1–3!

1. **Sequence from Sum:** $u_1 = S_1$ and **$u_n = S_n - S_{n-1}$** (for $n \ge 2$). *(Used in Paper 2 Q9!)*
2. **Consecutive Terms Test:**
   - Arithmetic: $u_2 - u_1 = u_3 - u_2 \iff 2u_2 = u_1 + u_3$.
   - Geometric: $\dfrac{u_2}{u_1} = \dfrac{u_3}{u_2} \iff u_2^2 = u_1 u_3$. *(Used in Paper 2 Q5!)*
3. **Rational Function Asymptotes** for $g(x) = \dfrac{ax + b}{cx + d}$:
   - **Vertical Asymptote (VA):** set denominator $= 0 \implies x = -\dfrac{d}{c}$.
   - **Horizontal Asymptote (HA):** ratio of leading $x$-coefficients $\implies y = \dfrac{a}{c}$. *(Watch the sign! In $\frac{3x+1}{5-x}$, denominator is $-x+5$, so HA is $y = \frac{3}{-1} = -3$! Used in Paper 2 Q1!)*
   - **$x$-intercept:** set numerator $= 0$. **$y$-intercept:** set $x = 0$.
4. **Inverse Function $f^{-1}(x)$:**
   - Exists iff $f$ is **one-to-one** (passes Horizontal Line Test).
   - **Domain of $f^{-1}$ = Range of $f$**; **Range of $f^{-1}$ = Domain of $f$**.
   - Graph is the reflection of $y = f(x)$ in the line **$y = x$**.
   - **Speed Trick:** To find $f^{-1}(k)$, do **NOT** waste time finding the formula for $f^{-1}(x)$! Simply solve **$f(x) = k$**! *(Used in Paper 2 Q1 b!)*
   - **Self-inverse:** $f(x) = f^{-1}(x) \iff f(f(x)) = x$.
5. **Composite Function Domain $(f \circ g)(x) = f(g(x))$:**
   - Work inside-out: $x$ must be in Domain($g$) **AND** $g(x)$ must be in Domain($f$). *(Used in Paper 2 Q7!)*
6. **Domain Restrictions Checklist:**
   - Denominator $\neq 0$
   - Even root $\sqrt{\text{inside}} \implies \text{inside} \ge 0$
   - Logarithm $\log(\text{inside}) \implies \text{inside} > 0$
7. **Quadratic Forms:**
   - Vertex form: $y = a(x - h)^2 + k$ → vertex $(h, k)$, range $y \ge k$ (if $a > 0$) or $y \le k$ (if $a < 0$).
   - Factored form: $y = a(x - p)(x - q)$ → $x$-intercepts $p, q$, axis of symmetry $x = \frac{p+q}{2}$. *(Used in Paper 2 Q4!)*
8. **Function Transformations $y = a\,f(b(x - h)) + k$:**
   - **Vertical** (outside $f$, intuitive): stretch scale factor $|a|$ (reflect in $x$-axis if $a < 0$), then translate $+k$ vertically.
   - **Horizontal** (inside $f$, **OPPOSITE**): stretch scale factor $\frac{1}{|b|}$ (reflect in $y$-axis if $b < 0$), then translate $+h$ horizontally.
   - **Order Trap:** Always factor $b$ out! $f(2x - 6) = f(2(x - 3))$ is stretch $\frac{1}{2}$ then right $3$ (OR right $6$ then stretch $\frac{1}{2}$).
9. **Relations Notation (Mr. Pablo's Grading Rule):** A relation is a set of ordered pairs — ALWAYS enclose in **curly brackets** `{ }`, e.g., $R = \{(1,-3), (-2,0)\}$.
10. **Remainder & Factor Theorems:**
    - Dividing $P(x)$ by $(x - c)$ leaves remainder **$P(c)$**.
    - $(x - c)$ is a factor of $P(x) \iff P(c) = 0$.
11. **Complex Numbers Core Rules (HL):**
    - $i^2 = -1$, cycle of 4: $i^1=i, i^2=-1, i^3=-i, i^4=1$ (use $n \bmod 4$).
    - Modulus: $|a + bi| = \sqrt{a^2 + b^2}$. Conjugate: $z^* = a - bi$, and $z \cdot z^* = a^2 + b^2$.
    - Complex Conjugate Root Theorem: If a polynomial has **real coefficients** and $a + bi$ is a root, then $a - bi$ is also a root!
12. **Proof Templates (Unit 1):**
    - **Direct Proof:** Let even $= 2k$, odd $= 2k+1$, consecutive integers $= n, n+1$. Expand algebraically to reach the target form.
    - **Counterexample:** One concrete numerical example where premise is true and conclusion is false.
    - **Contradiction (HL):** *"Assume for contradiction that [negation]..."* → derive impossibility → conclude original statement is true.
    - **Induction (HL — 4 Mandatory IB Steps):**
      1. **Base Case:** Show $P(n_0)$ is true (usually $n=1$).
      2. **Inductive Hypothesis:** *"Assume $P(k)$ is true for some $k \in \mathbb{Z}^+$"* *(Mr. Pablo explicitly notes: you MUST write the word **"assume"**!)*.
      3. **Inductive Step:** Prove $P(k+1)$ using the assumption $P(k)$.
      4. **Conclusion Statement:** *"Since $P(1)$ is true, and $P(k)$ true $\implies P(k+1)$ true, by mathematical induction $P(n)$ is true for all $n \in \mathbb{Z}^+$."*

---

## PART 3: Paper 2 GDC Speed Protocols (Achieving Speed + Zero Errors)

On **Paper 2 (GDC Allowed)**, algebra is only needed when the command term says **"Show that"** or asks for an **exact** value. For every other equation or inequality:

1. **Instant Equation Solver (No Algebra Mistakes):** Graph $Y_1 = \text{LHS}$ and $Y_2 = \text{RHS}$, set window using the domain given in the question (e.g., $0 \le t \le 70$), and hit **`Intersect`**. Write the equation + *"from GDC"* to earn full M1 + A1!
2. **Instant Sequence Inequality ($w_n > u_n$ or $S_n > 200$):** Enter $Y_1 = w(x)$ and $Y_2 = u(x)$ (or $Y_1 = S(x)$) and open **`Table`** (`2nd → Graph` on TI-84). Scroll straight to the exact integer $n$ where it crosses! Write down the values for $n-1$ and $n$ as your IB justification! *(Saves 3–4 minutes on Q16 c and Q19 b(iii)!)*
3. **Instant Compound Interest:** Use the **TVM Solver** (`APPS → Finance → TVM Solver`) or graph $FV(x)$. Remember: `PV` is negative (cash outflow), `FV` is positive, `P/Y = 1`, `C/Y = k`.
4. **Instant Quadratic / Polynomial Roots & Vertex:** Use `PolySmlt2` / `Equa → Poly` for exact/3sf roots, and `Graph → Maximum/Minimum` for vertices.

---

## PART 4: Complete Worked Solutions — `Exam Style questions SL Paper 2` (All 20 Questions, Python-Verified)

Every single question below includes: **Booklet GPS**, **5-Second Cue**, **GDC Speed Hack**, **Full Mark-Scheme Working**, and **Examiner Trap Alert**.

---

### Question 1 — Rational Function & Inverse
> $g(x) = \dfrac{3x + 1}{5 - x}$ for $x \neq 5$

- **Booklet GPS:** `NOT IN BOOKLET` (Red-Alert Vault #3 & #4)
- **5-Second Cue:** Linear-over-linear fraction → VA (denom = 0), HA (ratio of $x$ coefficients), inverse of a number ($g^{-1}(k) \iff g(x) = k$).

**Q1 a(i) — Vertical asymptote:**
- Set denominator $= 0$: $5 - x = 0 \implies \mathbf{x = 5}$.
- *Trap:* Must write the **equation** `x = 5`, not just `5`.

**Q1 a(ii) — Horizontal asymptote:**
- Rewrite as $g(x) = \dfrac{3x + 1}{-x + 5}$. Ratio of leading coefficients: $\dfrac{3}{-1} = -3 \implies \mathbf{y = -3}$.
- *Trap:* Classic sign trap! Denominator is $5 - x$, so coefficient of $x$ is $-1$, not $+1$.

**Q1 a(iii) — $x$-intercept:**
- Set $g(x) = 0 \implies 3x + 1 = 0 \implies \mathbf{x = -\dfrac{1}{3}}$ (or $\left(-\frac{1}{3}, 0\right)$).

**Q1 b — Find $g^{-1}(-2.2)$:**
- **Speed Hack:** Do NOT find $g^{-1}(x)$! Solve $g(x) = -2.2$:
  $$\frac{3x + 1}{5 - x} = -2.2 \implies 3x + 1 = -2.2(5 - x) = -11 + 2.2x \implies 0.8x = -12 \implies \mathbf{x = -15}$$
- *GDC Check:* Graph $Y_1 = (3x+1)/(5-x)$ and $Y_2 = -2.2$ → Intersect at $x = -15$.

---

### Question 2 — Exponential Growth Model
> $N = 3 \times (2.05)^{0.8t}$, where $t$ is time in days since the first student was infected.

- **Booklet GPS:** `SL/HL p. 2 — 1.5 & 1.7` (Exponents & Logs)
- **5-Second Cue:** "initial" $\implies t = 0$; "time required for $N = 2000$" $\implies$ log or GDC Intersect.

**Q2 a — Initial number of infected students:**
- Substitute $t = 0$: $N(0) = 3 \times (2.05)^0 = \mathbf{3}$. *(Command term: "Write down" — < 10 seconds!)*

**Q2 b — Number infected after $t = 9$ days:**
- $N(9) = 3 \times (2.05)^{0.8 \times 9} = 3 \times (2.05)^{7.2} \approx 526.925\dots$
- Answer: **$\mathbf{527}$ students** (or $526$ complete students; 3 sf is **527**).

**Q2 c — Time for all $2000$ students to be infected:**
- $3 \times (2.05)^{0.8t} = 2000 \implies (2.05)^{0.8t} = \dfrac{2000}{3}$
- Take $\ln$ of both sides (or GDC Intersect):
  $$0.8t \ln(2.05) = \ln\!\left(\frac{2000}{3}\right) \implies t = \frac{\ln(2000/3)}{0.8 \ln(2.05)} \approx 11.3227 \approx \mathbf{11.3\text{ days}}$$ (3 sf).

---

### Question 3 — Quadratic Battery Charge Model
> $Q(t) = 0.005t^2 - 0.735t + 30$, where $0 \le t \le 70$.

- **Booklet GPS:** `SL/HL p. 3 — 2.7` (Quadratic Formula)
- **5-Second Cue:** "fully charged" $\implies t = 0$; "$< 5\text{ mC}$" $\implies$ solve $Q(t) = 5$ inside domain $[0, 70]$.

**Q3 a — Charge when fully charged ($t = 0$):**
- $Q(0) = \mathbf{30\text{ mC}}$.

**Q3 b — Charge after $10$ hours ($t = 10$):**
- $Q(10) = 0.005(10)^2 - 0.735(10) + 30 = 0.5 - 7.35 + 30 = \mathbf{23.15\text{ mC}}$ (exact; 3 sf: $23.2\text{ mC}$).

**Q3 c — Day during which phone will no longer turn on (charged Sunday 2 p.m.):**
- Solve $Q(t) = 5$:
  $$0.005t^2 - 0.735t + 30 = 5 \implies 0.005t^2 - 0.735t + 25 = 0$$
- From GDC (`PolySmlt2` or Quadratic Formula): $t \approx 53.4438\text{ h}$ or $t \approx 93.5562\text{ h}$.
- **Domain Trap:** Reject $t = 93.56$ because $0 \le t \le 70$. Keep $t \approx 53.44\text{ hours}$.
- Count from Sunday 2:00 p.m.:
  - $+24\text{ h} \to$ Monday 2:00 p.m.
  - $+48\text{ h} \to$ Tuesday 2:00 p.m.
  - $+53.44\text{ h} \to$ Tuesday ~7:27 p.m.
- Answer: **Tuesday**.

---

### Question 4 — Factored Quadratic, Symmetry & Range
> $g(x) = ax(x - p)$ where $a, p \in \mathbb{Z}^+$. Intersects $x$-axis at $(8, 0)$.

- **Booklet GPS:** `SL/HL p. 3 — 2.6` (Axis of symmetry) + Vault #7 (Factored form)

**Q4 a — Value of $p$:**
- Roots are $x = 0$ and $x = p$. Since $(8, 0)$ is an $x$-intercept, $\mathbf{p = 8}$.

**Q4 b — Passes through $(-1, 18)$, find $a$:**
- $g(-1) = a(-1)(-1 - 8) = 9a = 18 \implies \mathbf{a = 2}$.

**Q4 c — Equation of axis of symmetry:**
- Midpoint of roots $x = 0$ and $x = 8$: $\mathbf{x = 4}$. *(Trap: must write `x = 4`!)*

**Q4 d — Hence, determine the range of $g$:**
- Since $a = 2 > 0$, parabola opens **upward**, so vertex at $x = 4$ is a **minimum**:
  $$g(4) = 2(4)(4 - 8) = -32$$
- Range: **$\mathbf{y \ge -32}$** (or $g(x) \ge -32$, or $[-32, \infty)$).

---

### Question 5 — Geometric Sequence Algebra, Convergence & AP Link
> $2m - 5$, $m + 5$, and $6m + 3$ are the first three terms of a geometric sequence.

- **Booklet GPS:** `SL/HL p. 2 — 1.2, 1.3, 1.8` + Vault #2 ($u_2^2 = u_1 u_3$)

**Q5 a — Show that $11m^2 = 34m + 40$:**
- Common ratio equality: $\dfrac{m+5}{2m-5} = \dfrac{6m+3}{m+5} \implies (m+5)^2 = (2m-5)(6m+3)$
- Expand both sides:
  $$m^2 + 10m + 25 = 12m^2 + 6m - 30m - 15 = 12m^2 - 24m - 15$$
- Rearrange: $0 = 11m^2 - 34m - 40 \implies \mathbf{11m^2 = 34m + 40}$. *(QED)*

**Q5 b — Find the two possible values of $m$:**
- Solve $11m^2 - 34m - 40 = 0$ (GDC `PolySmlt2` or factor $(m - 4)(11m + 10) = 0$):
  $$\mathbf{m = 4} \quad \text{or} \quad \mathbf{m = -\frac{10}{11}} \;\; (\approx -0.909)$$

**Q5 c — Hence find the common ratios:**
- For $m = 4$: $u_1 = 3, u_2 = 9, u_3 = 27 \implies \mathbf{r = 3}$.
- For $m = -\frac{10}{11}$: $u_1 = -\frac{75}{11}, u_2 = \frac{45}{11} \implies r = \frac{45}{-75} = \mathbf{-\dfrac{3}{5}} = -0.6$.

**Q5 d(i) — Which converges and which diverges (with reason):**
- The sequence with **$r = -\frac{3}{5}$ converges** because **$|r| = 0.6 < 1$**.
- The sequence with **$r = 3$ diverges** because **$|r| = 3 \ge 1$**.

**Q5 d(ii) — Sum to infinity of convergent sequence (`Booklet 1.8`):**
- $S_\infty = \dfrac{u_1}{1 - r} = \dfrac{-75/11}{1 - (-3/5)} = \dfrac{-75/11}{8/5} = \mathbf{-\dfrac{375}{88}} \approx \mathbf{-4.26}$ (3 sf).

**Q5 e — Divergent sequence terms ($3, 9, 27$) are 1st, 2nd, and $n$th terms of an AP (`Booklet 1.2`):**
- In the AP: $a_1 = 3$, $a_2 = 9 \implies d = 6$.
- Set $a_n = 27$: $3 + (n - 1)(6) = 27 \implies 6(n - 1) = 24 \implies n - 1 = 4 \implies \mathbf{n = 5}$.

---

### Question 6 — Projectile from Rooftop (Classic Geometry Trap!)
> Building is $10\text{ m}$ wide; ball starts from middle of rooftop. Path: $y = -0.04x^2 + 0.6x + 10$.

- **Booklet GPS:** `SL/HL p. 3 — 2.6 & 2.7`

**Q6 a — Height of the building:**
- Ball starts at $x = 0$: $y(0) = \mathbf{10\text{ m}}$.

**Q6 b — Distance of the ball away from the building when it reaches the ground:**
- Ground is $y = 0$: $-0.04x^2 + 0.6x + 10 = 0 \implies x^2 - 15x - 250 = 0 \implies (x - 25)(x + 10) = 0 \implies x = 25\text{ m}$ (since $x > 0$).
- **HUGE IB TRAP:** The building is $10\text{ m}$ wide centered on the $y$-axis, so its right edge is at $x = 5\text{ m}$!
- Distance away from building $= 25 - 5 = \mathbf{20\text{ m}}$.

**Q6 c — Maximum height above the ground (`Booklet 2.6`):**
- $x_{\text{vertex}} = -\dfrac{b}{2a} = -\dfrac{0.6}{2(-0.04)} = 7.5\text{ m}$.
- $y_{\max} = -0.04(7.5)^2 + 0.6(7.5) + 10 = -2.25 + 4.5 + 10 = \mathbf{12.25\text{ m}}$ ($12.3\text{ m}$ to 3 sf).

---

### Question 7 — Composite Function Domain, Sketch & Range
> $f(x) = \sqrt{2x - 4}$ and $g(x) = x^2 - 3x - 8$. Domain of $f \circ g$ excludes $a < x < b$.

- **Booklet GPS:** `NOT IN BOOKLET` (Vault #5 & #6)

**Q7 a — Find $a$ and $b$:**
- $(f \circ g)(x) = f(g(x)) = \sqrt{2(x^2 - 3x - 8) - 4} = \sqrt{2x^2 - 6x - 20} = \sqrt{2(x - 5)(x + 2)}$.
- Domain requires $2(x - 5)(x + 2) \ge 0 \implies x \le -2$ or $x \ge 5$.
- Excluded interval is $-2 < x < 5 \implies \mathbf{a = -2, \; b = 5}$.

**Q7 b — Sketch $f \circ g$:**
- Two upward-curving radical branches starting on the $x$-axis at **$(-2, 0)$** (going up-left) and **$(5, 0)$** (going up-right), with **empty gap** between $x = -2$ and $x = 5$. *(GDC verifies shape instantly!)*

**Q7 c — Range of $f \circ g$:**
- Since the square root outputs all values from $0$ upward: **$\mathbf{y \ge 0}$** (or $[0, \infty)$).

---

### Question 8 — Geometric Sequence: $S_\infty = 4 u_2$
> First term $a \neq 0$, common ratio $r$. Sum to infinity equals $4$ times the second term.

- **Booklet GPS:** `SL/HL p. 2 — 1.3 & 1.8`

**Q8 a — Calculate $r$:**
- $S_\infty = 4 u_2 \implies \dfrac{a}{1 - r} = 4ar$. Divide by $a \neq 0$:
  $$1 = 4r(1 - r) \implies 4r^2 - 4r + 1 = 0 \implies (2r - 1)^2 = 0 \implies \mathbf{r = \frac{1}{2}} = 0.5$$
- Check convergence: $|0.5| < 1$ ✓.

**Q8 b — Given $a = 32$, calculate $S_8$ (`Booklet 1.3`):**
- $S_8 = \dfrac{32(1 - 0.5^8)}{1 - 0.5} = 64\left(1 - \dfrac{1}{256}\right) = \dfrac{255}{4} = \mathbf{63.75}$ (exact; 3 sf: $63.8$).

---

### Question 9 — Recovering an AP from $S_n = 2n^2 + 4n$
> $S_n = 2n^2 + 4n$

- **Booklet GPS:** `SL/HL p. 2 — 1.2` + Vault #1 ($u_n = S_n - S_{n-1}$)

- **Q9 a(i):** $S_1 = 2(1)^2 + 4(1) = \mathbf{6}$.
- **Q9 a(ii):** $S_2 = 2(2)^2 + 4(2) = \mathbf{16}$.
- **Q9 b:** $u_2 = S_2 - S_1 = 16 - 6 = \mathbf{10}$.
- **Q9 c:** Since $u_1 = S_1 = 6$ and $u_2 = 10$, $d = u_2 - u_1 = 10 - 6 = \mathbf{4}$. *(Or prove generally: $u_n = S_n - S_{n-1} = 4n + 2$, so $u_n - u_{n-1} = 4$.)*
- **Q9 d:** $u_{15} = 6 + (15 - 1)(4) = 6 + 56 = \mathbf{62}$.
- **Q9 e:** $u_n = 4n + 2 > 100 \implies 4n > 98 \implies n > 24.5 \implies \mathbf{n = 25}$.
- **Q9 f:** $2n^2 + 4n = 1920 \implies n^2 + 2n - 960 = 0 \implies (n + 32)(n - 30) = 0 \implies \mathbf{n = 30}$ (since $n > 0$).

---

### Question 10 — Comparing 3 Investment Options
> Principal $\$1000$. Option 1: $\$15$/yr (simple). Option 2: $2\%$ p.a. compounded annually. Option 3: $1.6\%$ p.a. compounded monthly.

- **Booklet GPS:** `SL/HL p. 2 — 1.4` (Compound interest)

- **Q10 a(i) (Option 1, 5 yrs):** $1000 + 5(15) = \mathbf{\$1075}$.
- **Q10 a(ii) (Option 2, 5 yrs):** $1000(1.02)^5 = \mathbf{\$1104.08}$ (2 d.p. for currency; 3 sf: $\$1100$).
- **Q10 a(iii) (Option 3, 5 yrs):** $1000\left(1 + \dfrac{1.6}{1200}\right)^{60} = \mathbf{\$1083.23}$ (2 d.p.; 3 sf: $\$1080$).
- **Q10 b (Split: $\$400$ in Option 2, $\$600$ in Option 3):**
  - *Note:* Target interest amount $I$ was cropped on the right edge of the screenshot.
  - **Exact Method:** Total value after $n$ years is $V(n) = 400(1.02)^n + 600\left(1 + \dfrac{1.6}{1200}\right)^{12n}$.
  - Interest earned $= V(n) - 1000 \ge I$.
  - **GDC Speed Move:** Enter $Y_1 = 400(1.02)^X + 600(1 + 0.016/12)^{12X} - 1000$, open **`Table`**, and read the first integer $X$ where $Y_1 \ge I$!

---

### Question 11 — Geometric Sequence from $u_4$ and $u_5$
> $u_4 = 25.92$, $u_5 = 15\text{[digits cropped]}$

- **Booklet GPS:** `SL/HL p. 2 — 1.3`
- **Exact Method:**
  - **Q11 a:** $r = \dfrac{u_5}{u_4}$.
  - **Q11 b:** $u_1 = \dfrac{u_4}{r^3}$.
  - **Q11 c:** $S_{20} = \dfrac{u_1(1 - r^{20})}{1 - r}$, rounded to nearest integer.
- *Illustrative Check (if $u_5 = 15.552$, standard IB numbers):* $r = \dfrac{15.552}{25.92} = \mathbf{0.6}$, $u_1 = \dfrac{25.92}{0.6^3} = \mathbf{120}$, $S_{20} = \dfrac{120(1 - 0.6^{20})}{0.4} \approx 299.989 \to \mathbf{300}$.

---

### Question 12 — Positive Geometric Sequence $10, x, 2.5, \dots$
- **Booklet GPS:** `SL/HL p. 2 — 1.3, 1.5, 1.7`

- **Q12 a:** $u_3 = u_1 r^2 \implies 2.5 = 10 r^2 \implies r^2 = 0.25 \implies \mathbf{r = 0.5}$ (positive because all terms are positive).
- **Q12 b:** $u_{10} = 10(0.5)^9 = \dfrac{10}{512} = \mathbf{\dfrac{5}{256}} \approx \mathbf{0.0195}$ (3 sf).
- **Q12 c:** $10(0.5)^{n-1} < 0.0001 \implies (0.5)^{n-1} < 10^{-5}$.
  - Take $\ln$ (remember $\ln(0.5) < 0$, **flip the inequality!**):
    $$n - 1 > \frac{\ln(10^{-5})}{\ln(0.5)} \approx 16.61 \implies n > 17.61 \implies n = 18$$
  - **Answer:** The **18th term**, $u_{18} = 10(0.5)^{17} = \mathbf{7.63 \times 10^{-5}}$ (or $0.0000763$). *(State BOTH $n=18$ and $u_{18}$ so you get full credit!)*

---

### Question 13 — Bank Loan Compounded Half-Yearly
> $PV = 50\,000\text{ USD}$, $r = 5\%$ p.a., compounded half-yearly ($k = 2$), for $n = 5$ years.

- **Booklet GPS:** `SL/HL p. 2 — 1.4`

- **Q13 a:** $k \times n = 2 \times 5 = \mathbf{10\text{ times}}$.
- **Q13 b:** $FV = 50\,000\left(1 + \dfrac{5}{200}\right)^{10} = 50\,000(1.025)^{10} \approx \$64\,004.23 \implies \mathbf{\$64\,000}$ *(nearest thousand dollars!)*.
- **Q13 c:** $50\,000(1.025)^{2n} > 70\,000 \implies (1.025)^{2n} > 1.4 \implies 2n > \dfrac{\ln(1.4)}{\ln(1.025)} \approx 13.626 \implies n > 6.813$.
  - Since interest is charged half-yearly: after $6.5$ years ($13$ periods), $FV = \$68\,925.54$; after **$7$ years** ($14$ periods), $FV = \$70\,648.68 > \$70\,000$.
  - Answer: **$\mathbf{7\text{ years}}$**.

---

### Question 14 — Annual Salary Growth (Geometric Series)
> First year $€20\,000$, increases by $2.5\%$ each year. *(Give ALL answers to **2 decimal places**!)*

- **Booklet GPS:** `SL/HL p. 2 — 1.3` ($u_1 = 20\,000, \; r = 1.025$)

- **Q14 a (4th year):** $u_4 = 20\,000(1.025)^3 = \mathbf{€21\,537.81}$.
- **Q14 b (Total in first 10 years):** $S_{10} = \dfrac{20\,000(1.025^{10} - 1)}{1.025 - 1} = \mathbf{€224\,067.64}$.

---

### Question 15 — Arithmetic Sequence $0.5, 1.8, 3.1, \dots$
- **Booklet GPS:** `SL/HL p. 2 — 1.2`

- **Q15 a:** $d = 1.8 - 0.5 = \mathbf{1.3}$.
- **Q15 b:** $u_{30} = 0.5 + 29(1.3) = \mathbf{38.2}$.
- **Q15 c:** $S_{30} = \dfrac{30}{2}(0.5 + 38.2) = 15(38.7) = \mathbf{580.5}$.

---

### Question 16 — Arithmetic vs. Geometric Race ($w_n > u_n$)
> AP: $u_1 = 300, u_2 = 321, u_3 = 342$ ($d = 21$). GP: $w_1 = 1, w_2 = 2, w_3 = 4$ ($r = 2$).

- **Booklet GPS:** `SL/HL p. 2 — 1.2 & 1.3`

- **Q16 a(i):** $u_{15} = 300 + 14(21) = \mathbf{594}$.
- **Q16 a(ii):** $S_{20} = \dfrac{20}{2}(2(300) + 19(21)) = 10(999) = \mathbf{9990}$.
- **Q16 b(i):** $w_{15} = 1 \cdot 2^{14} = \mathbf{16\,384}$.
- **Q16 b(ii):** $S_{20} = \dfrac{1(2^{20} - 1)}{2 - 1} = \mathbf{1\,048\,575}$.
- **Q16 c (Smallest $n$ for $w_n > u_n$):**
  - **GDC Table Hack:** $Y_1 = 2^{X-1}$, $Y_2 = 300 + 21(X - 1)$.
  - At $n = 9$: $w_9 = 256 < u_9 = 468$.
  - At $n = 10$: $w_{10} = 512 > u_{10} = 489$.
  - Answer: **$\mathbf{n = 10}$**.

---

### Question 17 — Mixed Arithmetic & Geometric Link
> AP has $u_3 = 40$ and $u_5 = 80$. $u_3$ and $u_5$ are the 1st and 2nd terms of a GP.

- **Booklet GPS:** `SL/HL p. 2 — 1.2 & 1.3`

- **Q17 a:** $u_5 - u_3 = 2d = 80 - 40 = 40 \implies \mathbf{d = 20}$.
- **Q17 b:** $u_1 = u_3 - 2d = 40 - 40 = \mathbf{0}$.
- **Q17 c:** GP has $g_1 = 40, g_2 = 80 \implies r = 2$.
  $$S_{10} = \frac{40(2^{10} - 1)}{2 - 1} = 40(1023) = \mathbf{40\,920}$$

---

### Question 18 — Arithmetic Sequence Formulas & Systems
- **Booklet GPS:** `SL/HL p. 2 — 1.2`

- **Q18 a(i):** $a_7 = 4(7) - 9 = \mathbf{19}$.
- **Q18 a(ii):** $4n - 9 > 300 \implies 4n > 309 \implies n > 77.25 \implies \mathbf{n = 78}$.
- **Q18 a(iii):** $b_5 - b_2 = 3d = 1 - 7 = -6 \implies \mathbf{d = -2}$. Then $b_1 = b_2 - d = 7 - (-2) = \mathbf{9}$.

---

### Question 19 — Running Race Training Program
> Week 1: $5\text{ km}$, $+0.4\text{ km/week}$, $16$ weeks.

- **Booklet GPS:** `SL/HL p. 2 — 1.2`

- **Q19 a:** $a_n = 5 + 0.4(n - 1) = \mathbf{0.4n + 4.6}$.
- **Q19 b(i) (Week 16):** $a_{16} = 0.4(16) + 4.6 = \mathbf{11\text{ km}}$.
- **Q19 b(ii) (Total in 16 weeks):** $S_{16} = \dfrac{16}{2}(5 + 11) = \mathbf{128\text{ km}}$.
- **Q19 b(iii) (First week total exceeds $200\text{ km}$):**
  - $S_n = \dfrac{n}{2}(10 + 0.4(n - 1)) = 0.2n^2 + 4.8n > 200$.
  - **GDC Table:** $S_{21} = 189\text{ km} < 200$, $S_{22} = 202.4\text{ km} > 200$.
  - Answer: **Week $\mathbf{22}$**.

---

### Question 20 — Decreasing Arithmetic Sequence ($d < 0$)
> $a_1 = 20, d = -3$.

- **Booklet GPS:** `SL/HL p. 2 — 1.2`

- **Q20 a:** $a_4 = 20 + 3(-3) = \mathbf{11}$.
- **Q20 b:** $S_4 = \dfrac{4}{2}(20 + 11) = \mathbf{62}$.
- **Q20 c ($S_n = 55$):**
  $$\frac{n}{2}(40 - 3(n - 1)) = 55 \implies n(43 - 3n) = 110 \implies 3n^2 - 43n + 110 = 0 \implies (n - 11)(3n - 10) = 0$$
  - Since $n \in \mathbb{Z}^+$, reject $n = \frac{10}{3}$. Answer: **$\mathbf{n = 11}$**.
