> **DOCUMENTO EM REVISÃO — versão preliminar 0.1.0 — 7 de dezembro de 2026.**

# Base estruturada e gestão visual

## Arquitetura candidata
Arquivos YAML e Markdown versionados são fonte primária; SQLite é índice reconstruível; Python valida relações e gera visualizações em HTML, SVG, Mermaid e CSV. GitHub Projects ou outro Kanban pode ser interface, mas mudanças devem retornar à fonte oficial por sincronização controlada. Não manter duas fontes concorrentes.

## Entidades
PRJ projeto, REQ requisito, TAR tarefa, AG agente, BCA conhecimento, RAA registro de atividade, DEC decisão, VAL validação, EVI evidência, RSC risco, ENT entrega. Identificadores únicos no projeto; relações explícitas; versão, autor, data, situação e origem. Arquivos de evidência com localização e verificação de integridade; dados sensíveis em armazenamento autorizado, não no repositório público.

## Fluxo
```mermaid
flowchart TD
 A[Arquivos versionados] --> B[Validador de dados e relações]
 B --> C[Índice reconstruível]
 C --> D[Kanban e prioridades]
 C --> E[Cronograma e dependências]
 C --> F[Painel e relatórios]
 C --> G[Fluxos e matriz FOFA]
```
A FOFA requer análise humana/assistida; não inferir automaticamente estratégia de estados de tarefas. Cronograma requer datas e dependências aprovadas. Tarefas sem datas permanecem sem previsão.

## Configuração
Registre versão metodológica, revisão Git, especialização, equipe, pesos de desempenho, política de risco e ferramentas. Estados: pendente, especificação, produção, verificação, aprovação humana, concluída; bloqueio é atributo separado. Prioridades P0–P4. Transições exigem critérios e registros. Validação sintática e referencial, detecção de dependências cíclicas, testes de restauração e revisão de permissões precedem automação.

## Indicadores
Pesos configuráveis iniciais 40 confiabilidade, 30 economia, 30 documentação; normalizar pela soma positiva. Nota ponderada é descritiva, nunca autorização. Definir métricas, unidades, fontes e metas por projeto; risco alto/crítico acrescenta avaliação independente e recuperação. Revisões podem ser limitadas por pertinência e reutilização demonstrada, nunca apenas pela nota.

## Glossário
- **YAML:** dados estruturados em texto.
- **Markdown:** marcação textual leve.
- **SQLite:** banco de dados incorporado.
- **CSV:** valores separados por delimitador.
- **Mermaid:** descrição textual de diagramas.
- **SVG:** formato vetorial escalável.
- **Kanban:** gestão visual do fluxo.
- **FOFA:** forças, oportunidades, fraquezas e ameaças.
- **Git:** controle de versões.
