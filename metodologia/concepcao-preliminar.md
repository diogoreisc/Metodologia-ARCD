> **DOCUMENTO EM REVISÃO — versão preliminar 0.1.0 — 7 de dezembro de 2026.**

# Concepção preliminar

## Problema
A geração rápida de conteúdo e código por IA amplia a produção, mas não assegura utilidade, correção, segurança ou continuidade. A gestão tradicional precisa incorporar engenharia de contexto, validação, rastreabilidade e supervisão humana.

## Solução proposta
Metodologia modular, transversal e pública. Concepção por pensamento de projeto; desenvolvimento por especificação; evolução por PDCA. Kanban controla fluxo; matriz FOFA apoia estratégia; cronograma representa tempo e dependências; fluxogramas explicitam decisões; indicadores orientam melhoria.

## Fundamentos e apropriações
Design Thinking: investigar, definir, idealizar, prototipar e testar. SDD é fundamento obrigatório; Spec Kit e OpenSpec são implementações candidatas. BMAD inspira equipes de especialistas e fluxos adaptáveis. Urdume é referência de ferramenta de apoio à codificação, não fundamento metodológico independente; sua instalação e estrutura interna ainda não foram verificadas. Quadro Vivo é referência de gestão visual leve. PDCA fundamenta evolução contínua. Registro de decisão arquitetural (ADR) preserva alternativas e justificativas; testes orientados por requisitos e, quando pertinentes, TDD verificam produção.

## Decisões consolidadas
Nome em português; documentação pública e dados particulares segregados; CC BY-SA para textos, GPL v3 para ferramentas próprias, licença independente dos produtos; aprovação humana; glossário final e dicionário; biblioteca aplicada; especializações ajustáveis; validação por camadas e reaproveitamento fundamentado; gestão visual automatizável; versão adotada registrada; soberania e portabilidade.

## Propostas em avaliação
Base em arquivos YAML/Markdown, índice SQLite reconstruível, scripts Python, GitHub Projects e visualizações Mermaid; integração manual antes de APIs; níveis de maturidade 0 informal, 1 documentado, 2 estruturado, 3 controlado, 4 integrado, 5 adaptativo. Não confundir maturidade com qualidade ou autorização de reduzir controles. Ferramentas candidatas: Git, GitHub, Quadro Vivo, Kanboard, Obsidian, Mermaid, LiteLLM, OpenRouter, Ollama, n8n. Não se pressupõe gratuidade, compatibilidade ou privacidade sem teste.

## Glossário
- **Engenharia de contexto:** seleção e organização de informações que orientam uma IA.
- **SDD:** desenvolvimento orientado por especificações.
- **PDCA:** planejar, executar, verificar e agir.
- **FOFA:** forças, oportunidades, fraquezas e ameaças.
- **ADR:** registro de decisão arquitetural.
- **TDD:** desenvolvimento orientado por testes.
- **API:** interface de programação de aplicações.
- **Kanban:** gestão visual do fluxo.
- **YAML:** formato de dados estruturados.
- **Markdown:** marcação textual leve.
- **SQLite:** banco de dados incorporado.
