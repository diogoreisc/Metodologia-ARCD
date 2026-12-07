> **DOCUMENTO EM REVISÃO — proposta de ampliação 0.2.0 — 7 de dezembro de 2026.**

# Governança e agentes

## Equipe
Gerente humano: direção, autorização e aprovação. Assistente de gerência: síntese, situação, decisões pendentes, alternativas, consequências, pareceres divergentes e links para registros originais; nunca aprova ou oculta discordâncias.

| Camada | Perfis candidatos | Responsabilidade |
|---|---|---|
| 0 Consulta | pesquisador | leitura e fontes, sem alteração |
| 1 Análise e planejamento | analista, planejador, arquiteto de soluções, especialista em interfaces | requisitos, viabilidade, riscos, solução |
| 2 Produção | produtor especializado | entrega delimitada |
| 3 Verificação | verificador, auditor de segurança | testes e conformidade |
| 4 Operação | operador | rotinas autorizadas |
| 5 Implantação | implantador | entrega/publicação autorizada |
Documentador atua transversalmente. PF-014 engenharia de contexto, PF-015 integração de agentes e PF-016 análise de desempenho e custos atuam na camada 1 e transversalmente; execução produtiva, operação e implantação seguem as respectivas camadas. Gerente adapta competências, cria agentes e acumula funções, sem autorrevisão. Consulte os [16 perfis](../agentes/README.md) e a [constituição de agentes](../agentes/constituicao-de-agentes.md). A amplitude do acervo não impõe tamanho de equipe.

## Validação ascendente
Camada 2 recebe parecer da 1; 3 recebe da 1 e 2; 4 recebe da 1 a 3; 5 recebe da 1 a 4. Cada camada examina sua competência pertinente, com evidência objetiva. Não se exige repetição infinita: parecer é registro, não nova cadeia de execução. Reutilizar somente se requisitos, conteúdo, dependências, ambiente e riscos relevantes permanecem válidos. Nova dúvida, conflito ou falha interrompe avanço. Dispensa excepcional de parecer não essencial exige justificativa e decisão humana. Controles críticos não são dispensáveis. Aprovação formal e autorização de impacto externo permanecem humanas.

## Registro de atividade
Identificador, tarefa, agente e modelo/versão quando conhecidos, motivação, plano, execução observável, resultado, evidências, limites, custos, alterações e pareceres. Não requer transcrição de conversas ou raciocínio privado. Assistente consolida sem substituir fontes.

## Modelos múltiplos
Agente é função; modelo é tecnologia; provedor fornece modelo; orquestrador coordena. Inicialmente transferir pacote de contexto versionado manualmente, com escopo, referências, permissões e saída exigida. Depois experimentar geração semiautomática e, por último, APIs com adaptadores, limites de gastos, privacidade, registro de falhas e troca de fornecedor. Modelos avaliados por competência, português, custo, confiabilidade, segurança e disponibilidade. Não presumir independência de erros entre modelos. Nenhum resultado consensual substitui teste.

## Glossário
- **Agente:** unidade funcional especializada de IA.
- **Modelo:** tecnologia que processa entradas e produz respostas.
- **Provedor:** fornecedor de acesso a modelo.
- **Orquestrador:** coordenador de atividades e ferramentas.
- **API:** interface de programação de aplicações.
- **Validação:** avaliação técnica de conformidade.
- **Aprovação:** decisão humana de aceitar ou autorizar avanço.
