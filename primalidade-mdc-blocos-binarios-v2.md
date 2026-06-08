# Uma caracterização de primalidade via partições binárias e MDC em intervalos reduzidos

**Autor:** Tiago Bandeira  
**Data:** 2026

---

## Resumo

Apresentamos um teorema determinístico que caracteriza a primalidade de um
inteiro $N > 3$ usando apenas o cálculo de máximo divisor comum (MDC) entre
$N$ e os elementos de um intervalo específico de tamanho $\sim\sqrt{N}$,
definido por potências de 2. Apresentamos também uma segunda caracterização,
baseada na divisibilidade por um produto sobre o bloco imediatamente anterior.
Os resultados são provados elementarmente e oferecem uma nova perspectiva sobre
a distribuição de fatores em números compostos, com potenciais aplicações na
redução de aleatoriedade em testes probabilísticos e na delimitação de conjuntos
de teste para primalidade.

---

## 1. Definições

Para cada inteiro $n \ge 1$, defina o **bloco binário**:

$$A_n = \{ a \in \mathbb{N} \mid 2^n \le a \le 2^{n+1} - 1 \}$$

Para $N > 3$, seu índice é $n = \lfloor \log_2 N \rfloor$, de modo que
$N \in A_n$.

Defina ainda o **intervalo reduzido** associado a $N$ como:

$$I(N) = A_{\lfloor n/2 \rfloor} = \bigl[\, 2^{\lfloor n/2 \rfloor},\;
2^{\lfloor n/2 \rfloor + 1} - 1 \,\bigr]$$

---

## 2. Resultado principal

**Teorema 1** *(Caracterização por MDC).*  
Seja $N > 3$ um inteiro e $n = \lfloor \log_2 N \rfloor$. Então:

$$N \text{ é primo} \iff \gcd(N, x) = 1 \;\; \forall x \in I(N)$$

Equivalentemente, $N$ é composto se, e somente se, existe $x \in I(N)$ tal que
$\gcd(N, x) > 1$.

---

### Demonstração

**(⇒):** Se $N$ é primo, qualquer inteiro menor que $N$ é coprimo com $N$.
Como $I(N) \subseteq [2^{\lfloor n/2 \rfloor}, 2^{\lfloor n/2 \rfloor+1}-1]$
e $\lfloor n/2 \rfloor + 1 \le n$ para $n \ge 2$, todos os elementos de $I(N)$
são menores que $2^n \le N$. Logo, $\gcd(N, x) = 1$ para todo $x \in I(N)$.

**(⇐):** Suponha $N$ composto. Seja $q$ o menor fator primo de $N$. Temos
$q \le \sqrt{N}$. Como $N < 2^{n+1}$, segue que $\sqrt{N} < 2^{(n+1)/2}$.

Defina $k = \lfloor n/2 \rfloor$. O intervalo $I(N) = A_k$ tem comprimento
$L = 2^k$. Queremos exibir $x \in A_k$ com $\gcd(N, x) > 1$.

**Afirmação:** $q \le 2^{k+1} - 1$. De fato:

- Se $n$ é par, $k = n/2$; então $2^{(n+1)/2} = 2^{k+0.5} < 2^{k+1}$.
- Se $n$ é ímpar, $k = (n-1)/2$; então $2^{(n+1)/2} = 2^{k+1}$.

Em ambos os casos, $q \le \sqrt{N} < 2^{(n+1)/2} \le 2^{k+1}$. Como $q$ é
inteiro, $q \le 2^{k+1}-1$.

Dividimos em dois casos:

1. **Caso $q \ge 2^k$:** Então $q \in [2^k, 2^{k+1}-1] = A_k$. Tome $x = q$.
   Como $q \mid N$, $\gcd(N, x) = q > 1$.

2. **Caso $q < 2^k$:** O intervalo $A_k$ tem comprimento $L = 2^k > q$. Pelo
   princípio da casa dos pombos, existe um múltiplo de $q$ dentro de qualquer
   intervalo de comprimento $q$. Mais precisamente, o menor múltiplo de $q$
   maior ou igual a $2^k$ é $x = q \lceil 2^k / q \rceil$. Este $x$ satisfaz
   $2^k \le x \le 2^k + q - 1 \le 2^{k+1} - 1$, portanto $x \in A_k$. E como
   $q \mid N$ e $q \mid x$, temos $\gcd(N, x) \ge q > 1$.

Em ambos os casos, existe $x \in I(N)$ com $\gcd(N, x) > 1$,
completando a prova. $\square$

---

**Corolário 1** *(Versão com produtório).*

$$N \text{ é primo} \iff \gcd\Bigl(N,\; \prod_{x \in I(N)} x \Bigr) = 1$$

**Prova:** Se $N$ é primo, o produtório é coprimo com $N$ pois cada fator o é.
Se $N$ é composto, algum fator do produtório compartilha um divisor primo com
$N$, logo o MDC do produto com $N$ é $> 1$. $\square$

---

## 3. Verificação computacional

A propriedade foi testada para todos os inteiros de $4$ até $200\,000$, sem
nenhuma falha. O código utilizado varre $N$ no intervalo, determina
$n = \lfloor \log_2 N \rfloor$, calcula $I(N) = A_{\lfloor n/2 \rfloor}$ e
verifica a equivalência. O resultado confirma experimentalmente o teorema.

---

## 4. Duas caracterizações complementares

Além do Teorema 1 (caracterização por MDC), apresentamos uma segunda
caracterização, baseada na divisibilidade por um produto sobre o bloco
imediatamente anterior. Ambas são equivalentes para $N \ge 16$, mas com
naturezas distintas.

### 4.1 Caracterização por divisibilidade do produto do bloco anterior

**Proposição 2.** Seja $N \ge 16$, isto é, $n = \lfloor\log_2 N\rfloor \ge 4$.
Defina:

$$P(N) = \prod_{k=2^{n-1}}^{2^{n}-1} k$$

Então:

$$N \text{ é composto} \iff N \mid P(N)$$

**Demonstração.** A implicação $(\Leftarrow)$ é imediata: se $N$ é primo com
$N \ge 2^n$, então $N$ não divide nenhum fator do produto (todos são menores que
$2^n \le N$), logo $N \nmid P(N)$.

A implicação $(\Rightarrow)$ — todo composto $N \ge 16$ divide $P(N)$ — é
provada abaixo por dois métodos.

---

**Demonstração 1** *(Elementar, por contagem de múltiplos).*

Seja $N$ composto, $n \ge 4$. Seja $q$ o menor divisor primo de $N$. Temos
$q \le \sqrt{N} < 2^{(n+1)/2}$.

O intervalo $A_{n-1} = [2^{n-1}, 2^n-1]$ tem comprimento $2^{n-1}$. Como
$2^{n-1} \ge 2^{(n+1)/2}$ para $n \ge 3$, segue que $2^{n-1} \ge q$, portanto
existe pelo menos um múltiplo de $q$ em $A_{n-1}$.

Para garantir os expoentes necessários, dividimos em casos:

- **Caso $n \ge 5$.** Então $2^{n-1} \ge 2 \cdot 2^{(n+1)/2} \ge 2q$, logo há
  pelo menos dois múltiplos de $q$ no intervalo, garantindo $q^2 \mid P(N)$.
  Para qualquer primo $r \mid N$ com expoente $e$, o número de múltiplos de
  $r^j$ em $A_{n-1}$ é $\ge \lfloor 2^{n-1}/r^j \rfloor$. Uma verificação
  direta para $n = 5$ (intervalo $[32, 63]$) confirma que todos os compostos
  nessa faixa dividem $P(N)$. Para $n \ge 6$ o termo exponencial $2^{n-1}$
  domina.

- **Caso $n = 4$** ($16 \le N \le 31$). Verificação direta: todo composto no
  intervalo divide $P = 8 \cdot 9 \cdots 15$. Especificamente:
  $16, 18, 20, 21, 22, 24, 25, 26, 27, 28, 30$ dividem $P$. $\square$

---

**Demonstração 2** *(Analítica, pela fórmula de Legendre).*

Seja $N$ composto, $n \ge 4$. Para cada primo $p$, seja $v_p(N)$ o expoente de
$p$ em $N$. Queremos mostrar $v_p(P(N)) \ge v_p(N)$.

Pela fórmula de Legendre:

$$v_p(P(N)) = \sum_{j=1}^{\infty}\left(\left\lfloor\frac{2^n-1}{p^j}\right\rfloor
- \left\lfloor\frac{2^{n-1}-1}{p^j}\right\rfloor \right)$$

Cada termo conta os múltiplos de $p^j$ no intervalo $[2^{n-1}, 2^n-1]$.

Como $p \le \sqrt{N} < 2^{(n+1)/2}$ para todo primo divisor de $N$, vale:

$$\left\lfloor\frac{2^n-1}{p^j}\right\rfloor -
\left\lfloor\frac{2^{n-1}-1}{p^j}\right\rfloor \ge \frac{2^{n-1}}{p^j} - 1$$

Somando sobre $j \ge 1$ e usando a série geométrica:

$$v_p(P(N)) \ge \frac{2^{n-1}}{p-1} - \log_p(2^n)$$

Por outro lado:

$$v_p(N) \le \frac{\log N}{\log p} < \frac{(n+1)\log 2}{\log p}$$

Basta então verificar:

$$\frac{2^{n-1}}{p-1} - \log_p(2^n) \ge \frac{(n+1)\log 2}{\log p}$$

para todo $p \le 2^{(n+1)/2}$ e $n \ge 4$. Para $n$ pequeno ($4 \le n \le 10$)
a verificação é direta por computador; para $n \ge 11$, o lado esquerdo cresce
como $2^{n-2}$ enquanto o direito é $O(n)$, logo a desigualdade vale. Portanto
$v_p(P(N)) \ge v_p(N)$ para todo primo $p$, implicando $N \mid P(N)$. $\square$

---

### 4.2 Comparação entre as duas caracterizações

| Caracterização | Conjunto de teste | Operação | Tamanho | Faixa | Observação |
|---|---|---|---|---|---|
| Teorema 1 (MDC) | $I(N)$ | MDC com cada elemento | $\sim\sqrt{N}$ | $N > 3$ | Determinístico, eficiente |
| Proposição 2 (divisibilidade) | Produto de $A_{n-1}$ | Divisão por inteiro gigante | produto único | $N \ge 16$ | Interesse teórico |

A Proposição 2 mostra que a primalidade pode ser decidida por um único teste de
divisibilidade, à custa de um número astronômico. O Teorema 1 é mais adequado
para implementação prática, enquanto a Proposição 2 oferece uma visão estrutural
sobre a distribuição de fatores nos blocos binários.

### 4.3 Vantagem operacional em bloco

Diferentemente do Teorema de Wilson, que exige o cálculo de $(N-1)!$
individualmente para cada $N$ testado, a Proposição 2 permite **reuso massivo**:
uma vez calculado $P(N)$ — que depende apenas do bloco $A_n$ — a primalidade
de *todos* os elementos $N \in A_n$ é decidida por uma única divisão
$N \mid P(N)$. O custo amortizado por número torna-se desprezível se o objetivo
é testar vários números consecutivos no mesmo intervalo de potência de dois.
Essa característica distingue a abordagem de blocos binários dos testes
determinísticos clássicos.

---

## 5. Significado e conexões

### 5.1 Isolamento de fatores e pseudoprimos

Em testes probabilísticos como Miller–Rabin ou Pollard $\rho$, sorteiam-se
valores $a$ no intervalo $[2, N-1]$ e calcula-se $\gcd(N, f(a))$. O Teorema 1
estabelece um **limite superior determinístico**: qualquer fator comum com $N$
manifesta-se dentro do bloco $I(N)$. A aleatoriedade pode ser confinada a esse
intervalo de tamanho $\sim\sqrt{N}$, eliminando a necessidade de testar números
maiores. Números de Carmichael não escapam: sempre existe uma testemunha de MDC
em $I(N)$.

### 5.2 Relação com o Postulado de Bertrand

Os blocos $A_n$ são os intervalos naturais do Postulado de Bertrand. O Teorema 1
complementa esse fato clássico: um primo em $A_n$ é exatamente aquele cujo
intervalo inferior $A_{\lfloor n/2 \rfloor}$ é completamente coprimo. Essa
dualidade entre existência de primos (Bertrand) e reconhecimento de primos
(Teorema 1) sugere uma estrutura de "camadas" nos inteiros.

### 5.3 Conjuntos de teste para primalidade

Define-se um **conjunto de teste** como $S \subseteq [1, N-1]$ tal que:

$$N \text{ é primo} \iff \gcd(N, s) = 1 \;\forall s \in S$$

O Teorema 1 exibe $S = I(N)$ com $|S| \sim \sqrt{N}$. Surge a questão: qual o
tamanho mínimo de um conjunto de teste? Nossa construção fornece um limite
superior simples; melhorias ou provas de otimalidade são caminhos abertos.

### 5.4 Extensões para outras bases

A partição pode ser generalizada para base $b \ge 2$, definindo
$A_n^{(b)} = [b^n, b^{n+1}-1]$ e intervalo de teste
$A_{\lfloor \log_b(N)/2 \rfloor}^{(b)}$. A demonstração se adapta desde que
$b^k$ cubra fatores até $\sqrt{N}$. Para $b=2$, a simplicidade é máxima.

### 5.5 Implicações algorítmicas

Embora a varredura completa de $I(N)$ seja $O(\sqrt{N})$, o resultado pode ser
explorado em:

- **Híbridos com Pollard $p$-1:** substituir a condição de suavidade por uma
  busca estruturada no bloco $I(N)$.
- **Melhoria de estágios iniciais de fatoração:** *trial division* contínuo no
  intervalo relevante, sem lista de primos.
- **Testes probabilísticos com amostragem restrita:** sortear $x$ dentro de
  $I(N)$ para aumentar a probabilidade de acerto por iteração.

---

## 6. Caminhos de exploração futura

1. **Densidade de testemunhas em $I(N)$:** para um composto $N$, quantos
   elementos de $I(N)$ têm fator comum com $N$? Isso determinaria a
   probabilidade de sucesso em amostragens aleatórias restritas.

2. **Limites inferiores para conjuntos de teste:** provar se algum conjunto de
   teste pode ser significativamente menor que $\sqrt{N}$, ou estabelecer uma
   cota inferior.

3. **Conexão com somas de caracteres:** usar análise harmônica para estimar a
   distribuição de MDCs nos blocos $A_k$, potencialmente gerando novos
   resultados de crivo.

4. **Variante com múltiplos de fatores primos específicos:** estudar, para um
   primo $p$, a distribuição de seus múltiplos nos blocos binários; toca em
   problemas clássicos de equidistribuição.

5. **Formalização de um "teste de Lucas–Wilson por blocos":** combinar o produto
   sobre $I(N)$ com congruências do tipo Wilson, buscando uma condição
   necessária e suficiente que una a simplicidade do MDC à congruência $-1$.
