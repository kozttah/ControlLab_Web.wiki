[Início do Wiki](https://github.com/kozttah/ControlLab_Web/wiki) · [[Manual didático]]

## Especificações vigentes

O CL-DIR-001 é a referência normativa do projeto. Os documentos complementares detalham a interface, a modelagem TS, a bancada de LMIs e os ensaios comparáveis. Os links apontam para os arquivos versionados no repositório.

| Documento | Versão | Escopo |
| --- | --- | --- |
| [CL-DIR-001](https://github.com/kozttah/ControlLab_Web/blob/main/ControlLab_Web_Documento_Diretor_v1.0.md) | 1.0.0 | Requisitos, contratos científicos, frentes F1–F9, gates e critérios de aceite. |
| [CL-UX-DIR-001](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_Design_Diretor_v1.0.md) | 1.1.0 | Workspace, acessibilidade, apresentação de resultados e revisão das sete bancadas na Fase 11. |
| [CL-TS-MOD-DIR-001](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_Modelagem_TS_qLPV_Diretor_v1.0.md) | 1.3.0 | Obtenção de modelos Takagi–Sugeno a partir de plantas LPV/qLPV por setor, TPMT e FEMT. |
| [CL-LMI-DSL-DIR-001](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_LMI_DSL_Design_Diretor_v1.0.md) | 1.0.0 | Bancada de LMIs, gramática DSL v2.0, compilação e recuperação de variáveis. |
| [CL-ENS-DIR-001](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/Phase16-Comparable-Reproducible-Experiments.md) | 1.0.0 | Comparação A/B, cenários, rastreabilidade e reexecução da Fase 16. |

## Linha 2.0

- [Plano de trabalho](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_2.0_Documento_Diretor.md) e [fases e WorkPackages](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_2.0_Fases_WorkPackages.md).
- [Proposta da bancada de controle ótimo](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_2.0_Controle_Otimo_Harmonico.md). A proposta descreve o escopo; a fila e o parecer de fechamento indicam o que foi aceito.

## Inspeção de malha e projeto SISO

- [Escopo e limites auditados da Fase 17](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/Phase17-Closed-Loop-Inspection-Proposal.md).

## Decisões de arquitetura e execução

- [ADR-009](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ADR-009-personal-repository-governance.md) e [ADR-011](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ADR-011-mit-license-and-third-party-notices.md) tratam da governança e da licença.
- [ADR-010](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ADR-010-native-sdp-and-offline-exports.md) e [ADR-015](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ADR-015-native-sdp-v2-memory-hsde-sparsity-roadmap.md) descrevem o solver SDP e os exportadores.
- [ADR-012](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ADR-012-hinf-riccati-stable-subclass.md), [ADR-013](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ADR-013-pvm-nonlinear-boundary-and-pathsim-export.md) e [ADR-014](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ADR-014-workspace-centralized-system-definition.md) cobrem síntese H∞, interoperabilidade e definição de sistemas no Workspace.
- [AGENTS.md](https://github.com/kozttah/ControlLab_Web/blob/main/AGENTS.md), [CODEOWNERS](https://github.com/kozttah/ControlLab_Web/blob/main/CODEOWNERS) e [PROJECT_STATE.json](https://github.com/kozttah/ControlLab_Web/blob/main/PROJECT_STATE.json) registram responsabilidades, WorkPackages e gates.

- [Proposta técnica da bancada de robustez MIMO da prévia 2.0](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_2.0_Robustez_MIMO.md): interconexões, classes de incerteza e critérios de análise e síntese.

- [Fase 4 da série 2.0: síntese H∞ por LMI, D–K e Nyquist MIMO](https://github.com/kozttah/ControlLab_Web/blob/main/docs/architecture/ControlLab_Web_2.0_MIMO_LMI_Nyquist.md).
