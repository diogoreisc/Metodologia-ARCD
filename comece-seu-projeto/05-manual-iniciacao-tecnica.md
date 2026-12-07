> **DOCUMENTO EM REVISÃO — proposta de ampliação da Metodologia ARCD 0.2.0; base oficial consultada: 0.1.0 — 7 de dezembro de 2026.**

# Manual de iniciação técnica e adoção da Metodologia ARCD

Destinado a idealizadores e gestores com algum conhecimento de gestão, documentação ou tecnologia. Não exige uma plataforma de IA específica. Abrange projetos novos, em andamento e em produção. A complexidade documental deve ser proporcional ao risco e ao tamanho do projeto.

## 1. Escolha a situação do projeto

| Situação | Primeira atividade | Resultado inicial |
|---|---|---|
| Novo | Concepção e investigação | Objetivo, alternativas, viabilidade e requisitos propostos |
| Em desenvolvimento | Diagnóstico documental e técnico, sem interromper o trabalho corrente | Inventário, linha de base e plano de adoção gradual |
| Em produção | Diagnóstico inicialmente somente leitura e plano de continuidade | Linha de base operacional, riscos, recuperação e plano de adoção isolado |

É possível começar apenas com os documentos 01 e 06. Os documentos 02 e 03 são complementares. Para projetos em curso ou produção, use o inventário do documento 06; não recomece o projeto do zero.

## Referência normativa obrigatória
- Repositório oficial: https://github.com/diogoreisc/Metodologia-ARCD
- Versão publicada em `main` na data de elaboração: 0.1.0 (documentação em revisão, não homologada).
- Revisão Git exata: `be096133c5e802d8d5f92a9d0a78c60c05d18a23`.
- Acervo desta revisão: https://github.com/diogoreisc/Metodologia-ARCD/tree/be096133c5e802d8d5f92a9d0a78c60c05d18a23
- Versão: https://raw.githubusercontent.com/diogoreisc/Metodologia-ARCD/be096133c5e802d8d5f92a9d0a78c60c05d18a23/VERSION
- Apresentação: https://raw.githubusercontent.com/diogoreisc/Metodologia-ARCD/be096133c5e802d8d5f92a9d0a78c60c05d18a23/README.md
- Constituição: https://raw.githubusercontent.com/diogoreisc/Metodologia-ARCD/be096133c5e802d8d5f92a9d0a78c60c05d18a23/CONSTITUICAO.md
- Instruções para agentes: https://raw.githubusercontent.com/diogoreisc/Metodologia-ARCD/be096133c5e802d8d5f92a9d0a78c60c05d18a23/AGENTS.md
- Governança: https://raw.githubusercontent.com/diogoreisc/Metodologia-ARCD/be096133c5e802d8d5f92a9d0a78c60c05d18a23/metodologia/governanca-e-agentes.md
- Requisitos da metodologia: https://raw.githubusercontent.com/diogoreisc/Metodologia-ARCD/be096133c5e802d8d5f92a9d0a78c60c05d18a23/ESPECIFICACAO.md
- Plano da metodologia: https://raw.githubusercontent.com/diogoreisc/Metodologia-ARCD/be096133c5e802d8d5f92a9d0a78c60c05d18a23/PLANO-DE-DESENVOLVIMENTO.md
- Modelos documentais: https://github.com/diogoreisc/Metodologia-ARCD/tree/be096133c5e802d8d5f92a9d0a78c60c05d18a23/modelos-documentais

Se o gerente indicar uma versão, confirme a revisão imutável correspondente e consulte os mesmos documentos nela. Se ainda não houver escolha, consulte o arquivo VERSION da ramificação principal (https://github.com/diogoreisc/Metodologia-ARCD/blob/main/VERSION), identifique a revisão Git exata e apresente ambas ao gerente para aceite; a base 0.1.0 acima é histórica. Não substitua silenciosamente a versão adotada pela versão mais recente. A proposta 0.2.0 (https://github.com/diogoreisc/Metodologia-ARCD/pull/1) estava em revisão na data de elaboração: verifique o estado da integração antes de tratá-la como publicada; enquanto não integrada, só a utilize como proposta experimental com aceite explícito. Se não conseguir acessar o repositório, peça os documentos essenciais da revisão escolhida ou um arquivo ZIP dessa revisão; não invente regras, não presuma leitura e não declare conformidade integral. Pode organizar a ideia provisoriamente, mas registre a falta de fundamento normativo e não avance para produção com base em regras supostas.

## 2. Preparar o acervo particular

1. Defina o gerente humano responsável, o objetivo, a situação e o ambiente autorizado. Determine dados que não podem ser enviados à IA.
2. Guarde uma cópia local do acervo metodológico escolhido. Use Git se disponível; caso contrário, mantenha arquivos datados e um histórico até poder adotar controle de versões.
3. Identifique o repositório particular do projeto e a versão/revisão de cada entrada. Se existir documentação, preserve-a e faça inventário, sem renomear ou substituir tudo de imediato. Não misture arquivos particulares com o repositório público da metodologia.
4. Preencha o documento 06; marque o desconhecido. Se utilizar IA conectada a arquivos, limite o acesso ao necessário. Não compartilhe senhas, tokens, chaves privadas ou dados pessoais desnecessários.

## 3. Projetos novos

| Etapa | Saída proposta | Condição para avançar |
|---|---|---|
| Concepção | Problema, público, objetivos, hipóteses, alternativas e referências | Direcionamento humano aprovado |
| Viabilidade | Recursos, restrições, custos, riscos e alternativas | Decisão humana de prosseguir |
| Constituição particular | Regras, limites, responsabilidades e versão ARCD | Aprovação humana |
| Especificação | Requisitos identificados, critérios de aceitação e exclusões | Escopo e critérios aprovados |
| Planejamento | Arquitetura quando pertinente, tarefas, prioridades, dependências, agentes, permissões e verificações | Plano e limites autorizados |
| Produção | Entregas, arquivos de origem, RAA e evidências | Validações aplicáveis, sem autorrevisão |
| Homologação e entrega | Pareceres, aceite humano, pacote de entrega | Autorização de implantação específica se aplicável |

Não escolha ferramentas ou agentes antes de identificar necessidades. Utilize a biblioteca de competências correspondente à versão aprovada, sem obrigatoriedade de instanciar todos os perfis. Propostas 0.2.0 podem ser avaliadas separadamente com autorização expressa.

## 4. Projetos em desenvolvimento

**Objetivo:** adotar a metodologia sem perder trabalho já realizado.

1. Inventariar documentos, arquivos de origem, requisitos conhecidos, tarefas, dependências, decisões, ambientes, testes existentes, riscos e pendências. Verificar o estado real, não apenas o declarado em conversas.
2. Registrar linha de base: revisão Git quando houver, versões dos produtos, estado dos testes e evidências, responsáveis e lacunas. Identificar alterações não registradas e preservar trabalho local; não descartar arquivos ou forçar atualizações.
3. Relacionar o material existente aos documentos ARCD: concepção, constituição particular, requisitos, plano, tarefas, decisões, BCA, evidências, validações. Não reescrever o que já está válido. Marcar informação histórica sem evidência como não confirmada, sem fabricar aprovações retroativas.
4. Classificar o que está concluído com evidência, em desenvolvimento, bloqueado, pendente ou desconhecido. Priorizar riscos e lacunas que impedem continuidade. Propor requisitos e critérios faltantes; submeter mudanças ao gerente.
5. Planejar adoção incremental em ambiente ou ramificação autorizada. Preservar a arquitetura existente até aprovação de mudanças. Escolher agentes e competências conforme trabalho restante, sem duplicar funções. Verificar tarefas já executadas somente quando pertinente; reutilizar pareceres válidos.
6. Aprovar plano de transição, registrar versão da metodologia, validar uma entrega pequena e incorporar os procedimentos às próximas atividades. Não declarar homologação global por ter organizado documentos.

## 5. Projetos já em produção

**Objetivo:** preservar a continuidade, a segurança e a integridade do produto enquanto se introduz a metodologia. Produção significa ambiente real ou produto disponibilizado aos destinatários, não apenas software em desenvolvimento.

### 5.1 Diagnóstico somente leitura
- Identificar versão efetivamente implantada/publicada, ambiente, componentes, dependências, responsáveis, dados, rotinas, integrações, usuários e serviços externos. Se não houver controle de versões, registrar identificação disponível e lacunas.
- Levantar condições operacionais, incidentes, limitações conhecidas, procedimentos de suporte, segurança e recuperação. Consultar somente registros autorizados, sem divulgar dados privados.
- Distinguir comportamento observado, requisito aprovado, hipótese e falha. Documentar origem e data de cada evidência. Não inferir que o funcionamento observado foi autorizado ou homologado.
- Não alterar arquivos, configurações, bancos de dados, permissões, agendas, publicações ou serviços reais durante o diagnóstico. Não executar testes ativos, envio de mensagens, migrações ou compras sem autorização específica.

### 5.2 Preservação e recuperação
- Verificar existência, abrangência, data e acesso às cópias de segurança de dados, configurações, fontes e artefatos. Se ausentes, propor sua criação, sem executar automaticamente.
- Planejar e, após autorização, testar recuperação em ambiente isolado. Sincronização ou cópia não testada não comprova recuperação. Definir tolerâncias de indisponibilidade e perda de dados quando aplicáveis.
- Criar ambiente de teste separado, com credenciais e dados próprios, preferencialmente fictícios ou minimizados. Evitar integrações reais involuntárias. Registrar diferenças entre teste e produção.

### 5.3 Adoção e mudanças
- Consolidar requisitos existentes, estado operacional, riscos e plano de manutenção. Priorizar continuidade, vulnerabilidades, perdas de dados, falhas recorrentes e documentação indispensável. Se risco crítico for identificado, interromper a atividade afetada quando seguro e escalar ao humano; não desligar serviços unilateralmente.
- Planejar mudanças em ramificação ou cópia autorizada, com testes de regressão e critérios de aceitação. Identificar versão exata a ser implantada e plano de reversão. Se a reversão não for viável, registrar estratégia de recuperação e risco para decisão humana.
- Obter pareceres das camadas pertinentes e autorização explícita para implantação, delimitando versão, janela, destino, procedimento, condições de interrupção e recuperação.
- Verificar funcionamento após implantação, registrar evidências, acompanhar incidentes e atualizar a documentação. Se houver falha, seguir somente recuperação previamente autorizada ou encaminhar ao gerente.

A adoção da metodologia não exige parada do serviço nem refatoração generalizada. Alterações operacionais devem seguir as condições acordadas. A aprovação da documentação não autoriza alterações em produção.

## 6. Documentação inicial proporcional

| Registro | O que deve conter |
|---|---|
| Adoção da metodologia | Versão, revisão exata, gerente, especialização e adaptações |
| Concepção e situação atual | Objetivo, escopo, público, contexto, fatos, hipóteses, lacunas |
| Constituição particular | Limites, aprovações, responsabilidades, segurança, idioma e portabilidade |
| Requisitos | ID, descrição, fonte, critérios verificáveis, situação e evidências |
| Plano e tarefas | Entregas, prioridade, dependências, responsáveis e validações |
| Agentes | Perfil, competências, modelo, ferramentas, permissões, orçamento e teste de capacidade |
| Conhecimento aplicado | Assunto, referência, contribuição, aplicação e limitações |
| RAA e decisões | Motivação, plano, execução, resultado, evidências, limitações e decisão humana |
| Operação e implantação (se aplicável) | Inventário, versão real, recuperação, autorização, verificação e incidentes |

Aproveite os [modelos oficiais da revisão indicada](https://github.com/diogoreisc/Metodologia-ARCD/tree/be096133c5e802d8d5f92a9d0a78c60c05d18a23/modelos-documentais). O projeto pequeno pode agrupar seções em poucos arquivos, mantendo identificadores e rastreabilidade. Não duplicar registros apenas para atender uma estrutura de pastas.

## 7. Estrutura de referência do repositório particular

```text
projeto/
  README.md
  AGENTS.md
  gestao/             # adoção, constituição particular, plano e riscos
  requisitos/         # especificações e critérios
  tarefas/            # prioridades, dependências e situação
  agentes/            # configurações particulares sem segredos
  conhecimento/       # fichas pertinentes ao projeto
  registros/          # atividades, decisões, validações e evidências
  documentacao/       # guias, arquitetura e glossário
  produto/            # arquivos de origem, conforme a organização existente
  operacao/           # inventário, manutenção, implantação e recuperação, se aplicável
```

Estrutura orientativa; preserve pastas e convenções válidas do projeto. Evidências sensíveis permanecem em armazenamento autorizado, referenciadas com controle de acesso. Git não substitui cópias de segurança independentes.

## 8. Instrução técnica pronta para copiar

Quero adotar a Metodologia ARCD em um projeto [novo / em desenvolvimento / em produção]. Atue inicialmente como assistente de gerência. Eu mantenho autoridade decisória. Consulte o repositório oficial https://github.com/diogoreisc/Metodologia-ARCD na versão e revisão exata registradas no documento 06; se não houver escolha, identifique a versão publicada na ramificação principal e sua revisão exata para aceite humano; a base histórica 0.1.0 (be096133c5e802d8d5f92a9d0a78c60c05d18a23) permanece disponível. Consulte a Constituição, AGENTS.md, governança e modelos da revisão escolhida. Se não tiver acesso, declare a limitação e peça os documentos indispensáveis; não alegue conformidade sem leitura. Não use propostas ainda não aprovadas como normas oficiais.

Leia os documentos que forneci. Classifique a situação do projeto; produza diagnóstico de informações, requisitos, recursos, riscos e lacunas. Se existente, preserve o acervo e registre linha de base e correspondência com a documentação ARCD. Se em produção, comece somente com leitura autorizada e proponha inventário, preservação, recuperação e ambiente de teste; não altere o produto nem execute efeitos externos. Não invente evidências ou aprovações retroativas. Proponha plano de adoção gradual e apresente as decisões humanas necessárias. Use português brasileiro, explique termos técnicos e apresente fontes verificáveis. Aguarde minha autorização para executar atividades. Após autorização, registre motivação, plano, execução, resultado, evidências e limites; aplique validações por competências, sem autorrevisão, e mantenha aprovação e implantação sob controle humano. Organize toda informação particular no próprio projeto.

## 9. Critérios para considerar a iniciação técnica concluída

- Versão/revisão ARCD registrada; documentos consultados ou lacunas declaradas.
- Situação, objetivo, escopo, linha de base (quando existente) e riscos conhecidos documentados.
- Plano de adoção e composição proporcional da equipe aprovados pelo gerente.
- Requisitos, tarefas e validações iniciais rastreáveis; responsáveis e limites claros.
- Para produção: estratégia de continuidade, recuperação e ambiente de testes definida, com pendências explícitas e nenhuma mudança não autorizada.
- Próxima atividade definida. Iniciação concluída não equivale a homologação do produto ou autorização de implantação.

## Fundamentação
BCA-001 (pensamento de projeto), BCA-002 (Spec Kit), BCA-003 (OpenSpec), BCA-005 (Kanban), BCA-006 (PDCA), BCA-009 (Git e governança). Referências complementares propostas para 0.2.0: BCA-015 (NIST SSDF), BCA-018 (engenharia de confiabilidade do Google), BCA-019 (Diátaxis), BCA-021 (engenharia de contexto). A adequação destas práticas ao projeto depende de análise e evidência.


Licença do modelo autoral: CC BY-SA 4.0 — https://creativecommons.org/licenses/by-sa/4.0/deed.pt-br. Informações preenchidas pertencem ao projeto particular.

## Glossário
- Adoção: incorporação controlada da metodologia a um projeto.
- Linha de base (Baseline): estado identificado de referência para comparação e mudanças.
- Ambiente de produção: contexto real de uso ou disponibilização do produto.
- Ambiente de testes: contexto isolado para verificar funcionamento.
- Ramificação (Branch): linha de desenvolvimento versionado.
- Regressão: perda de comportamento anteriormente funcional.
- Reversão (Rollback): retorno controlado a uma versão ou condição anterior.
- BCA: Biblioteca de Conhecimento Aplicado.
- RAA: registro de atividade do agente.
- Homologação: aceitação formal humana com evidências.
- PDCA: planejar, executar, verificar e agir.
