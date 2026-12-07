> **DOCUMENTO EM REVISÃO — versão preliminar 0.1.0 — 7 de dezembro de 2026.**

# Gestão visual

Visões candidatas: Kanban, cronograma de Gantt, matriz FOFA, fluxogramas, ciclos de concepção e evolução, painel de indicadores. Fonte primária versionada, sem duplicação manual. Exemplo de fluxo:

```mermaid
flowchart LR
 A[Especificação] --> B[Produção]
 B --> C[Verificação]
 C --> D{Aprovação humana}
 D -->|Aceite| E[Concluído]
 D -->|Correção| B
```

A representação não substitui critérios e evidências. Prioridade P0–P4 independente de estado. Limites de trabalho simultâneo ajustáveis.

## Glossário
- **Kanban:** gestão visual do fluxo.
- **FOFA:** forças, oportunidades, fraquezas e ameaças.
- **Mermaid:** linguagem textual de diagramas.
