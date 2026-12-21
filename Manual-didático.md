[Início do Wiki](https://github.com/kozttah/ControlLab_Web/wiki) · [[Documentos diretores]]

Abra o [ControlLab Web](https://kozttah.github.io/ControlLab_Web/) e aguarde **Motor: ready**. Use o Workspace para selecionar e registrar os modelos e controladores de cada ensaio. Ao terminar, exporte o projeto como **.ctrlab** para reabrir a sessão em outra aula.

[Manual ilustrado completo](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.md) · [PDF A4](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.pdf)

## Nyquist e Lugar das Raízes

1. Na Aba 2, avalie o sistema contínuo com numerador [-2, 2] e denominador [1, 1, 0], com compensador e ganho unitários. Observe a indentação do integrador e obtenha **P = 0, N = 2, Z = 2**, com voltas horárias positivas.
2. Repita com numerador [0.5], denominador [1, -1] e período de amostragem de **0,2 s**. Em Nyquist, identifique a indentação em z = 1 e confira **P = N = Z = 0**. No Lugar das Raízes, use **K máx = 3** para visualizar o círculo unitário e a posição do polo fechado de ganho unitário, **z = 0,5**.

## Projeto H∞ nominal na bancada MIMO

Na Aba 4, carregue a planta **MIMO 2×2** de exemplo e faça a síntese H∞. Confira o γ obtido e leia as quatro matrizes do controlador **K∞**. Registre-o no Workspace para reutilizá-lo em outra operação.

## Robustez a incerteza de modelo (prévia 2.0)

Na Aba 4, abra **Robustez a incerteza de modelo**. Os diagramas mudam com a topologia. O ensaio de destilação 2×2 mantém planta, peso e controlador e compara o raio certificado para bloco cheio e diagonal. Veja também como configurar a meta de desempenho e registrar apenas um controlador com certificado conjunto.

[Roteiro em Markdown](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Robustez_MIMO_2.0.md) · [PDF A4](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Robustez_MIMO_2.0.pdf) · [Proposta técnica](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_2.0_Robustez_MIMO.md)

## ANFIS com duas saídas

1. Na Aba 5, importe o [CSV de exemplo](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/assets/anfis_multi_saida.csv). Marque x1 e x2 como entradas, ya e yb como saídas e ignore a coluna auxiliar.
2. Use três pertinências **Sino** para x2, duas **Gaussianas** para x1, fração de validação de **0,2** e **3 épocas**. Confira **6 regras, 65 amostras de treino e 16 de validação**.
3. Compare o RMSE agregado de treino e validação. Em **Avaliar Ponto**, para x1 = −0,12 e x2 = 0,37, compare com **ya = −0,61** e **yb = 0,99**.

## Modelagem TS e controle PDC

Na Aba 6, compare **setor, TPMT e FEMT** para uma planta qLPV. Registre o modelo escolhido e abra a Aba 7 para sintetizar um PDC. Confira o diagnóstico de viabilidade e as matrizes recuperadas. O manual ilustra a exportação do script de simulação para o PathSim, e a importação de diagramas .pvm compatíveis no PathView.

## Regulação TS/PDC setorial no PathView

Na Aba 6, escolha o **Pêndulo Mecânico Amortecido 2D** pela via **Setor** e registre o modelo. Na Aba 7, resolva a LMI **Takagi-Sugeno PDC Relaxado**, registre o controlador e gere a prévia do .pvm com condição inicial **0.35 0**, duração de **2 s** e passo de **0,002 s**.

O ControlLab mostra o Python da exportação como texto. Abra o .pvm com **Open/Import** no PathView **0.21.0** com PathSim **0.31.0** e inicie a simulação com **Run**. Para repetir a grade regular no editor, selecione **Simulation → Fixed → RK4**. Para TPMT e FEMT compatíveis, use a exportação do script PathSim da Aba 7.

[Roteiro ilustrado](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.md#9-regulação-tspdc-setorial-no-pathview) · [PDF A4](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.pdf) · [Projeto de exemplo](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/assets/pendulo_pdc_setor.ctrlab) · [Diagrama .pvm](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/assets/pendulo_pdc_setor.pvm) · [Referência CSV](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/assets/pendulo_pdc_setor_referencia.csv)

## Ensaios comparáveis e reproduzíveis (Fase 16)

Use **Comparar controladores** no Workspace para executar dois P/PIs discretos nos mesmos cenários. O [roteiro ilustrado ARX → ensaio → relatório](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.md#13-fase-16--comparar-controladores-em-um-ensaio-reproduzível) mostra como separar treino e holdout, registrar a planta validada, comparar e reabrir os resultados no projeto `.ctrlab`. Veja nele os valores de conferência, os limites do perfil e como exportar CSV e relatório.

## Inspeção de malha e projeto SISO (Fase 17)

O [roteiro ilustrado da Fase 17](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.md#14-fase-17--inspecionar-a-malha-sintonizar-e-comparar) começa na Aba 2, mostra a malha e a trajetória no Workspace e compara dois controladores contínuos. Também orienta sobre sintonia discreta, regulação PDC com observador e perfis que podem ser exportados para o PathView.

## Controle ótimo na prévia 2.0

Roteiro em validação na prévia 2.0: reproduza o tempo mínimo de um integrador e observe a mesma política com dois tempos de simulação.

[Suplemento em Markdown](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.md) · [Suplemento em PDF A4](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.pdf) · [Abrir a prévia 2.0](https://kozttah.github.io/ControlLab_Web/preview/)


### Motor de cálculo no controle ótimo

Em **Controle ótimo → Malha e cálculo → Motor de cálculo**, escolha **Python (referência)**, **Rust/WASM** ou **Automático**. O painel distingue a escolha para a próxima operação do motor efetivo na última síntese, treino ou simulação. **Híbrido** significa que parte da operação foi executada em Python e parte em Rust/WASM. Trocar a opção de motor não altera a procedência de um resultado salvo.

Nos perfis auditados, **Automático** usou Rust/WASM na síntese em malha uniforme, e o modo híbrido na adaptativa e no treino da VI compatível. Os GPIs e o diagnóstico separado executaram em Python no Automático. **Rust/WASM** explícito não troca de motor silenciosamente: quando uma rota não está disponível, o painel informa o motivo. Veja a [auditoria por perfil, métodos e dados de desempenho](https://github.com/kozttah/ControlLab_Web/blob/main/docs/audits/FASE_13_COV15_RUST.md), também para os casos que não chegaram ao ganho esperado. Os tempos medidos no Chromium em desktop não representam necessariamente o seu dispositivo.

#### Alvo por ponto e estabilização local

Em **Alvo e custo instantâneo**, selecione **Ponto com estabilização local** e informe o ponto e, se houver, as referências constantes. A bancada procura um comando de equilíbrio admissível e constrói uma região terminal em torno dele. Ela recusa o ponto quando não consegue verificar um equilíbrio admissível, sem substituir o alvo. Em **Referências constantes e comparação local**, alterne **Aplicar LQR local dentro da região** e repita o ensaio sem resolver de novo, mantendo a mesma política até o primeiro contato. Compare a chegada e, separadamente, a permanência após o contato. Os testes feitos na região são verificações numéricas por amostragem, não um certificado de estabilidade do sistema não linear. Leia o [roteiro e os limites do alvo por ponto](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.md#informar-um-ponto-e-comparar-a-estabiliza%C3%A7%C3%A3o-local).

### Controle ótimo sem malha (experimental)

A rota em malha de 1 a 5 estados não muda. Para 6 a 20 estados, carregue **Rede térmica não linear 6D · aproximação sem malha** na galeria de Controle ótimo. Só as zonas 1 e 4 recebem comandos diretamente; as demais respondem pela troca de calor. Em **Arquitetura das redes**, escolha separadamente as camadas e larguras do ator e do crítico; o diagrama distingue pesos treináveis de ativações e escalas fixas. O modo treina um ator e um crítico. Em **Partidas e janela da bateria obrigatória**, escolha **MLP (ator)** ou **Enumeração (crítico)**. A enumeração prevê um passo por comando e admite até 81 combinações; a MLP não faz essa busca. Em ambos os casos, a regra escolhida continua após o primeiro contato. Gauss–Newton começa desligado e só atua no treino. Para comparar com os mesmos pesos e partidas, troque a regra e use **Repetir testes sem retreinar**.

A bateria em malha fechada separa chegada, permanência, saídas com retorno e falhas. O limite de dimensão não garante que toda configuração caiba no dispositivo, e os resultados não certificam estabilidade, alcance ou otimalidade. Veja o [roteiro sem malha](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.md#6-modo-experimental-sem-malha).

#### GPI direta por diferenciação reversa

Na Fase 9, para problemas sem malha, **Método de treino → GPI direto (experimental)** é uma alternativa optativa ao legado. Ela usa a dinâmica e o custo para diferenciar a atualização harmônica através da integração RK4, sem ensinar o ator com rótulos de uma busca. O crítico fica congelado enquanto o ator melhora. Compare blocos B1 e B5 mantendo as mesmas 40 épocas do crítico, 80 do ator, sementes e partidas. Na rota direta o Gauss–Newton e o aquecimento supervisionado ficam desligados; o treino admite até oito entradas, mas a enumeração para comparar políticas continua limitada a 81 comandos conjuntos. Compare chegada, permanência, falhas e tempo de treino, não só o escore. Veja os [passos e limites do ensaio sem malha](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.md#6-modo-experimental-sem-malha).

#### VI harmônica e perda do ator (Fase 10)

No modo **Experimental · sem malha, 6 a 20 estados**, escolha **VI harmônica + refinamento do ator**. A VI usa busca gulosa aproximada no modelo e alvos de Bellman congelados, sem consultar o ator. Configure o crítico, clique em **Verificar orçamento do crítico** e em **Treinar crítico**. Só depois de concluído o treino a bancada libera a arquitetura e a perda do ator. Nessa primeira etapa o crítico fica apenas na sessão da aba; mantenha-a aberta.

Em **Personalizar perda do ator**, escolha um atalho descritivo, como **D16 · Regressão e Bellman + trajetória de 16 passos**, ou edite os termos e pesos. Use **Verificar orçamento do ator** e **Treinar e refinar o ator**. Cada treino tem seu próprio limite de 15 minutos. O ator reutiliza o crítico congelado e roda uma nova bateria em malha fechada. Depois de treinar o ator, guarde o ensaio completo em **.ctrlab** para reabrir com os pesos. A GPI legada não muda; projetos anteriores conservam o método salvo.

D16 é uma sugestão, não uma garantia de desempenho ou de que o treino caiba no dispositivo. A redução de épocas por orçamento depende de escolha do usuário e preserva o horizonte e os pesos. Veja o [roteiro do painel](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.md#configurar-a-vi-harm%C3%B4nica-e-a-perda-do-ator) e a [comparação por semente no VANT 6D](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Ensaio_VANT_VI_Fase_10.md), um ensaio em Python nativo, sem certificado de estabilidade.

### Nyquist MIMO e desempenho robusto (prévia 2.0)

[Ensaio com o mesmo K: Nyquist nominal, estabilidade e desempenho robusto](https://github.com/kozttah/ControlLab_Web/wiki/Nyquist-MIMO,-estabilidade-e-desempenho-robusto). Compare as metas 0,55 e 0,59 e explique por que a cota com estrutura pode certificar quando o teste sem escala não certifica.
