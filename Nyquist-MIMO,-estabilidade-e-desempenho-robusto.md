O mesmo controlador pode ser nominalmente estável, estabilizar toda a família de plantas e ainda falhar numa meta de desempenho. Este ensaio separa as três afirmações sem ressintetizar o controlador.

## 1. Com um controlador projetado na bancada

Na [prévia 2.0](https://kozttah.github.io/ControlLab_Web/preview/#mimo_frequency), abra **4. Frequência MIMO** e carregue o exemplo de destilação 2×2. Em **Projeto H∞ · Sensibilidade mista**, comece com meta 1,5, peso de esforço 1, peso de sensibilidade com ganho DC 2, canto 1 rad/s e pico 2, e peso de sensibilidade complementar com canto 10 rad/s e pico 1,5. Registre e **selecione** o controlador no painel de análise. Se preferir, use um LQG compatível, também já registrado.

Em **Nyquist MIMO da malha nominal**, escolha realimentação negativa, retorno de saída $L=GK$, e calcule. O gráfico é de $\det(I+L)$ em torno de **zero**, e não da transferência já fechada. Leia os giros junto com as contagens de polos abertos e fechados. A curva nominal, sozinha, não certifica uma família incerta.

Sem trocar $K$, vá a **Robustez a incerteza de modelo**, escolha **Multiplicativa na entrada**, **Bloco cheio**, $W=0{,}30$ e analise o controlador selecionado. Compare uma meta de desempenho larga com uma mais estrita, mantendo os pesos. O raio de estabilidade e a meta de desempenho são respostas distintas.

## 2. Ensaio reproduzível com resposta conhecida

Registre uma planta **contínua** no Workspace, com as matrizes abaixo, selecione-a para Frequência MIMO e use **Realimentação unitária (K = I)** e sinal negativo.

    A = [[-1, 0], [0, -1]]
    B = [[ 1, 0], [0,  1]]
    C = [[-1, 0], [0, -1]]
    D = [[ 2, 0], [0,  3]]

Logo $G_1=(2s+1)/(s+1)$ e $G_2=(3s+2)/(s+1)$, sem acoplamento nominal. Configure incerteza **multiplicativa na entrada**, bloco complexo **cheio**, $W=0{,}25$. Use $u=e=r-y$, $d=\Delta u$ e $y=G(u+0{,}25d)$.

### A. Estabilidade interna nominal

O determinante é $(3s+2)(4s+3)/(s+1)^2$. O Nyquist deve indicar **P = 0, N = 0, Z = 0**. Os polos fechados são $-2/3$ e $-3/4$. O determinante começa em 6 (DC) e tende a 12 em alta frequência, não a 1, porque a malha tem termo direto.

### B. Estabilidade robusta

Zere a referência e abra a porta de $\Delta$. A transferência de $d$ para $u$ é $-0{,}25G(I+G)^{-1}$. Sua norma $H_\infty$ é **0,1875**, no limite de alta frequência do segundo canal. O ganho pequeno então garante estabilidade interna para toda a bola complexa declarada. O raio exato é $16/3$; a bancada apresenta um limite inferior verificado. Este teste é sobre a porta de incerteza, não sobre o gráfico nominal.

### C. Desempenho robusto

Na seção de síntese robusta, marque **Testar também o desempenho do controlador selecionado ao analisar**, use $W_e=1$ e $W_u=0{,}1$ e clique em **Analisar exemplo K = I** para cada meta. Assim $z=[e;0{,}1u]$ e não se troca o controlador entre os testes.

| Teste | Resultado de referência |
| --- | --- |
| Nominal com $\Delta=0$ | Ganho de $r$ para $z$ igual a **0,502494**. |
| Meta 0,55 | A incerteza admissível $\Delta=-I$ produz **0,574279** em DC. A meta é violada apesar da estabilidade robusta. |
| Meta 0,59, mapa aumentado sem escala | **1,018001**, acima de 1: o teste sem escala não certifica. |
| Mesma meta, mapa aumentado com escala | **0,976784**, abaixo de 1: a escala analítica certifica. A busca da bancada pode obter uma cota ligeiramente menor. |

A análise de desempenho adiciona um bloco fictício de $z/\gamma$ para $r$. Esse bloco e o de incerteza física são independentes. Fundir os dois num bloco cheio único aumenta a família testada. Por isso o máximo valor singular do mapa aumentado abaixo de 1 é suficiente, mas pode ser conservador. Uma cota superior acima de 1 **não é** contraexemplo; quem refuta a meta 0,55 neste exemplo é $\Delta=-I$.

## 3. O que muda com a ordem de D

Em **Escala D**, escolha **Dinâmica com inversa estável**. O máximo configurável vai de 1 a 4 (padrão 3). A busca começa em primeira ordem por bloco e só sobe se a meta não for certificada ou o pico do ajuste na grade ficar mais de 10% acima do guia ponto a ponto. A grade orienta a busca; a verificação de faixa inteira é que sustenta a cota. A bancada mostra a ordem retida e a maior tentada. Blocos independentes podem ter filtros distintos; os canais dentro de um bloco cheio compartilham a escala.

[Derivação completa e escala analítica](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Nyquist_MIMO_Estabilidade_Desempenho.md) · [Oráculo em Python, sem o solver da bancada](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/assets/reproduzir_nyquist_mu.py) · [Packard e Doyle (1993), ganho pequeno estruturado](https://doi.org/10.1016/0005-1098(93)90175-S) · [MacFarlane e Postlethwaite (1977), Nyquist multivariável](https://doi.org/10.1080/00207177708922217)
