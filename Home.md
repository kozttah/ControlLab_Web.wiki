# ControlLab Web

Bancada de identificação, análise e projeto de sistemas de controle no navegador. O motor científico roda no dispositivo, e o Workspace reúne modelos, dados e controladores para uso nas sete bancadas.

[Abrir a versão estável 1.x](https://kozttah.github.io/ControlLab_Web/) · [Abrir a prévia 2.0](https://kozttah.github.io/ControlLab_Web/preview/) · [Repositório](https://github.com/kozttah/ControlLab_Web)

## Usar em aula

- [[Manual didático]] reúne percursos de laboratório e resultados de referência para Nyquist, síntese H∞, ANFIS e controle PDC. Veja também o [roteiro de ensaios A/B da Fase 16](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.md#13-fase-16--comparar-controladores-em-um-ensaio-reproduzível).
- [Manual ilustrado completo](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.md) · [PDF A4](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.pdf) · [CSV para o ensaio ANFIS](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/assets/anfis_multi_saida.csv).

- [Fase 17: inspecionar, sintonizar e comparar](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Manual_de_Uso_ControlLab_Web.md#14-fase-17--inspecionar-a-malha-sintonizar-e-comparar) inclui PI/PID discreto e comparação SISO contínua.

## Desenvolver e auditar

A linha `main` alimenta a prévia pública; a `stable` mantém a edição 1.x. Consulte a [fila da série 2.0](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_2.0_Fases_WorkPackages.md) e o [fluxo de publicação](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/PAGES_CANAIS.md).

- [[Documentos diretores]] reúne as especificações, as decisões de arquitetura e a governança das frentes F1–F9.
- [Estado do projeto](https://github.com/kozttah/ControlLab_Web/blob/main/PROJECT_STATE.json) · [Parecer de encerramento da Fase 11](https://github.com/kozttah/ControlLab_Web/blob/main/docs/audits/handoffs/WP-UX11-06-F9-PHASE11-UX-MULTIIO-AUDIT.md).

## Controle ótimo na prévia 2.0

Roteiro em validação na prévia 2.0: reproduza o tempo mínimo de um integrador e observe a mesma política com dois tempos de simulação.

[Suplemento em Markdown](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.md) · [Suplemento em PDF A4](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Controle_Otimo_2.0.pdf) · [Abrir a prévia 2.0](https://kozttah.github.io/ControlLab_Web/preview/)

## Robustez MIMO na prévia 2.0

Compare a síntese H∞ nominal com a análise e a síntese para uma família de plantas. O roteiro troca a topologia da incerteza e compara bloco cheio com blocos independentes no mesmo exemplo 2×2.

[Roteiro em Markdown](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Robustez_MIMO_2.0.md) · [PDF A4](https://github.com/kozttah/ControlLab_Web/blob/main/docs/manual/Suplemento_Robustez_MIMO_2.0.pdf) · [Abrir a prévia](https://kozttah.github.io/ControlLab_Web/preview/)

No [ensaio de Nyquist MIMO, estabilidade e desempenho robusto](https://github.com/kozttah/ControlLab_Web/wiki/Nyquist-MIMO,-estabilidade-e-desempenho-robusto), mantenha o mesmo controlador e compare o Nyquist nominal, a tolerância à incerteza e uma meta robusta. Inclui o seletor de ordem máxima do D e a comparação com e sem escala.
