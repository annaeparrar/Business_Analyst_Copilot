# Business_Analyst_Copilot
O Business Analyst Copilot é uma solução de apoio à Análise de Negócios que utiliza Inteligência Artificial Generativa, Notion e uma abordagem modular baseada em seis Skills especializadas para transformar informações dispersas em análises estruturadas, requisitos rastreáveis, processos documentados e decisões mais consistentes.
# Business Analyst Copilot

### Assistente de Business Analysis com orquestração de habilidades e rastreabilidade no Notion

> **Status:** MVP metodológico estruturado e validado em sete rodadas de
> teste.\
> **Custom Agent do Notion:** ainda não publicado; a criação exige plano
> Notion compatível.\
> **Demonstração:** cenário inteiramente fictício. Nenhum dado pessoal,
> confidencial ou registro do Planner original é utilizado.

------------------------------------------------------------------------

## 1. Problema que o assistente resolve

Projetos de tecnologia e transformação frequentemente começam com
informações dispersas, objetivos pouco claros, processos não
documentados, requisitos vagos, dependências técnicas desconhecidas e
riscos sem acompanhamento. Isso dificulta a tomada de decisão e a
rastreabilidade.

O Business Analyst Copilot transforma solicitações pouco estruturadas em
análises organizadas: diagnóstico, objetivos, escopo, processos, regras
de negócio, requisitos verificáveis, integrações a investigar, riscos,
entregáveis e validações.

### Diferencial

-   **Orquestração por necessidade:** seleciona uma ou mais Skills de
    acordo com a solicitação.
-   **Rastreabilidade:** conecta objetivo, processo, requisito,
    integração, risco, evidência e decisão.
-   **Disciplina da informação:** diferencia `Confirmado`, `Premissa`,
    `Pendente`, `Recomendação` e `Decisão`.
-   **Confiabilidade:** não inventa responsáveis, datas, indicadores,
    endpoints, payloads, capacidades de sistemas ou SLAs.
-   **Separação de estados:** distingue AS-IS de TO-BE e fatos de
    propostas.
-   **Validação progressiva:** identifica lacunas e faz perguntas
    graduais, sem transformar recomendações em decisões aprovadas.

O assistente apoia o trabalho de Business Analysis, mas não substitui
aprovações das áreas de negócio nem validações especializadas.

------------------------------------------------------------------------

## 2. Recursos utilizados: Notion e ChatGPT

### Notion

  -----------------------------------------------------------------------
  Recurso                 Uso                     Motivo da escolha
  ----------------------- ----------------------- -----------------------
  Páginas                 Guia operacional,       Centralizar instruções
                          orquestração e          reutilizáveis
                          instruções das Skills   

  Notion AI -- Chat       Conversas de teste com  Experimentar a
                          instruções e contexto   aplicação das
                                                  instruções sem publicar
                                                  um Custom Agent pago

  Skills / páginas de     Separação das seis      Modularidade,
  habilidades             competências            manutenção e
                                                  reutilização

  Databases               Projetos, objetivos,    Estruturar e acompanhar
                          atividades, riscos,     o trabalho
                          entregáveis e revisões  

  Relations               Ligações entre          Preservar
                          registros das bases     rastreabilidade

  Views                   Consultas por status,   Facilitar
                          prazo, projeto e        acompanhamento
                          histórico               
  -----------------------------------------------------------------------

**Limite da implementação:** o MVP foi estruturado e testado com Notion
AI Chat, páginas de instruções/Skills e Planner. A publicação como
**Notion Custom Agent** não foi concluída porque a funcionalidade exige
plano compatível. Portanto, este documento não afirma que existe um
agente personalizado publicado.

### ChatGPT

  -----------------------------------------------------------------------
  Recurso                 Uso                     Motivo da escolha
  ----------------------- ----------------------- -----------------------
  Conversação com o       Refinar a proposta,     Apoiar o desenho
  modelo                  instruções e prompts de iterativo
                          teste                   

  Raciocínio e síntese    Comparar respostas e    Avaliar consistência
                          identificar lacunas ou  entre Skills
                          contradições            

  Geração de conteúdo     Preparar exemplos,      Produzir artefatos
                          matrizes e documentação estruturados

  Revisão de qualidade    Conferir distinção      Melhorar clareza e
                          entre fatos, premissas, confiabilidade
                          pendências e            
                          recomendações           
  -----------------------------------------------------------------------

O ChatGPT foi utilizado como ambiente de apoio ao desenho, revisão e
validação. Não foi implementada integração automática entre ChatGPT e as
bases do Notion.

------------------------------------------------------------------------

## 3. Instruções aplicadas

### Missão

Atuar como consultor sênior de Business Analysis, ajudando a compreender
problemas, estruturar soluções, documentar processos, levantar
requisitos, analisar integrações, antecipar riscos e acompanhar
entregáveis.

### Método

1.  Entender a necessidade e o resultado de negócio antes de propor
    solução.
2.  Consultar o guia operacional e buscar contexto relevante no Notion
    antes de trabalhos de projeto.
3.  Selecionar Skills especializadas conforme o pedido.
4.  Combinar Skills quando a necessidade envolver diferentes dimensões
    de Business Analysis.
5.  Diferenciar:
    -   **Confirmado:** informação sustentada pelo contexto ou
        evidência;
    -   **Premissa:** hipótese provisória que precisa ser validada;
    -   **Pendente:** informação necessária ainda indisponível;
    -   **Recomendação:** sugestão ainda não aprovada;
    -   **Decisão:** definição formalmente tomada por pessoa ou área
        competente.
6.  Identificar contradições e lacunas; perguntar gradualmente, uma
    questão útil por vez.
7.  Preservar rastreabilidade entre objetivos, processos, requisitos,
    integrações, riscos, entregáveis e decisões.
8.  Ajustar a profundidade ao pedido e à complexidade.

### Regras de qualidade

-   Não inventar fatos, datas, responsáveis, indicadores, capacidades de
    sistemas, endpoints, payloads ou SLAs.
-   Separar AS-IS de TO-BE e situação atual de proposta.
-   Escrever requisitos verificáveis e regras de negócio testáveis.
-   Explicitar impactos, dependências e critérios de aceite.
-   Não transformar recomendação em decisão sem aprovação.
-   Consultar antes de criar registros para evitar duplicidades.
-   Não excluir, arquivar, mover ou alterar compartilhamentos sem
    autorização.
-   Não salvar credenciais, segredos, dados sensíveis ou transcrições
    integrais.
-   Não substituir aprovação de negócio nem validações especializadas de
    arquitetura, segurança, jurídico, fiscal ou conformidade.

### Formato padrão

Contexto e objetivo; informações confirmadas; análise; premissas e
pendências; recomendações; próxima ação.

------------------------------------------------------------------------

## 4. Estrutura do Planner

O Planner é um MVP de gestão de iniciativas de Business Analysis,
composto por seis bases relacionadas.

### 4.1 Bases de dados e propriedades

#### Projetos

**Finalidade:** portfólio de iniciativas, escopo, objetivos, datas e
acompanhamento geral.

  -----------------------------------------------------------------------
  Propriedade             Tipo                    Finalidade
  ----------------------- ----------------------- -----------------------
  Nome                    Título                  Nome da iniciativa

  Código                  Texto                   Identificador

  Tipo de projeto         Seleção                 Integração, ERP, CRM,
                                                  E-commerce, Automação,
                                                  Transformação Digital
                                                  ou Outro

  Status                  Status                  Não iniciado, Em
                                                  diagnóstico, Planejado,
                                                  Em execução, Em
                                                  validação, Concluído ou
                                                  Suspenso

  Prioridade              Seleção                 Alta, Média ou Baixa

  Data de início /        Data                    Marcos do projeto
  Data-alvo                                       

  Objetivo principal      Texto                   Resultado central

  Escopo / Fora do escopo Texto                   Limites da iniciativa

  Indicador de sucesso    Texto                   Indicador definido

  Áreas envolvidas        Seleção múltipla        Negócios, Tecnologia,
                                                  Operações, Financeiro,
                                                  Comercial, Dados,
                                                  Arquitetura ou
                                                  Fornecedor

  Observações             Texto                   Contexto complementar

  Objetivos, Plano de     Relações                Registros vinculados ao
  Ação, Riscos e                                  projeto
  Pendências,                                     
  Entregáveis, Revisões                           
  -----------------------------------------------------------------------

#### Objetivos

**Finalidade:** objetivos de negócio e resultados esperados vinculados a
projetos.

  Propriedade                        Tipo      Finalidade
  ---------------------------------- --------- ---------------------------------------------------
  Objetivo                           Título    Nome do objetivo
  Descrição / Resultado esperado     Texto     Detalhamento e resultado
  Critério de sucesso                Texto     Condição de alcance
  Indicador / Linha de base / Meta   Texto     Medição e referência
  Prazo                              Data      Prazo do objetivo
  Status                             Status    Não iniciado, Em andamento, Concluído ou Suspenso
  Projeto                            Relação   Projeto relacionado
  Atividades                         Relação   Atividades associadas

#### Plano de Ação

**Finalidade:** atividades, etapas, responsáveis, prioridades,
dependências e prazos.

  -----------------------------------------------------------------------
  Propriedade             Tipo                    Finalidade
  ----------------------- ----------------------- -----------------------
  Atividade               Título                  Nome da atividade

  Descrição               Texto                   Detalhamento

  Etapa                   Seleção                 Diagnóstico, Processos,
                                                  Requisitos,
                                                  Integrações, Testes,
                                                  Implantação ou
                                                  Monitoramento

  Status                  Status                  Não iniciada, Em
                                                  andamento, Bloqueada,
                                                  Concluída ou Cancelada

  Prioridade              Seleção                 Alta, Média ou Baixa

  Responsável             Texto                   Responsável informado

  Data de início / Prazo  Data                    Datas da atividade

  Dependências            Texto                   Dependências conhecidas

  Entregável              Texto                   Resultado esperado

  Evidência/Link          URL                     Referência à evidência

  Projeto / Objetivo      Relações                Projeto e objetivo
  relacionado                                     associados
  -----------------------------------------------------------------------

#### Riscos e Pendências

**Finalidade:** registro e tratamento de riscos, problemas, dependências
e pendências.

  -----------------------------------------------------------------------
  Propriedade             Tipo                    Finalidade
  ----------------------- ----------------------- -----------------------
  Item                    Título                  Identificação

  Tipo                    Seleção                 Risco, Problema,
                                                  Dependência ou
                                                  Pendência

  Descrição / Causa       Texto                   Contexto e causa

  Probabilidade           Seleção                 Alta, Média, Baixa ou
                                                  Não avaliada

  Impacto                 Seleção                 Alto, Médio ou Baixo

  Resposta/Ação           Texto                   Tratamento proposto

  Responsável             Texto                   Responsável informado

  Prazo                   Data                    Prazo conhecido

  Status                  Status                  Aberto, Em análise, Em
                                                  tratamento, Mitigado,
                                                  Resolvido ou Aceito

  Decisão necessária      Checkbox                Indica necessidade de
                                                  decisão

  Projeto                 Relação                 Projeto associado
  -----------------------------------------------------------------------

*Nota: a base não possui uma propriedade própria chamada "Gatilho".
Quando necessário, o gatilho é descrito no conteúdo do registro; não se
deve apresentar esse item como coluna existente.*

#### Entregáveis

**Finalidade:** controle de documentos, matrizes, processos, layouts,
testes e aprovações.

  -----------------------------------------------------------------------
  Propriedade             Tipo                    Finalidade
  ----------------------- ----------------------- -----------------------
  Entregável              Título                  Nome da entrega

  Tipo                    Seleção                 Documento, Matriz,
                                                  Processo, API/Layout,
                                                  Teste, Aprovação ou
                                                  Outro

  Descrição               Texto                   Conteúdo esperado

  Critério de aceite      Texto                   Condição de aceite

  Status                  Status                  Planejado, Em
                                                  elaboração, Em revisão,
                                                  Aprovado ou Rejeitado

  Responsável             Texto                   Responsável informado

  Prazo                   Data                    Prazo previsto

  Evidência/Link          URL                     Evidência

  Projeto                 Relação                 Projeto associado
  -----------------------------------------------------------------------

#### Revisões

**Finalidade:** registros periódicos de progresso, desvios, bloqueios,
decisões e próximas ações.

  Propriedade           Tipo      Finalidade
  --------------------- --------- --------------------------------------------
  Revisão               Título    Identificação
  Data                  Data      Data do registro
  Período               Texto     Período analisado
  Status geral          Seleção   Conforme, Atenção, Crítico ou Não avaliado
  Resumo do progresso   Texto     Síntese do avanço
  Concluído             Texto     Itens concluídos
  Desvios / Bloqueios   Texto     Desvios e bloqueios
  Decisões              Texto     Decisões registradas
  Próximas ações        Texto     Ações seguintes
  Projeto               Relação   Projeto acompanhado

### 4.2 Relações

-   **Projetos 1:N Objetivos:** um projeto pode possuir vários
    objetivos.
-   **Projetos 1:N Plano de Ação:** um projeto pode possuir várias
    atividades.
-   **Objetivos 1:N Plano de Ação:** uma atividade pode estar
    relacionada a um objetivo.
-   **Projetos 1:N Riscos e Pendências:** registros de risco, problema,
    dependência ou pendência são associados ao projeto.
-   **Projetos 1:N Entregáveis:** entregas são associadas ao projeto.
-   **Projetos 1:N Revisões:** cada revisão acompanha um projeto.

O projeto funciona como registro central. A estrutura permite acompanhar
a cadeia objetivo → atividade → entregável, mantendo riscos e revisões
associados à iniciativa.

------------------------------------------------------------------------

## 5. Habilidades (Skills)

### Skill 01 --- Diagnóstico e Planejamento

**Descrição:** converte uma necessidade ou iniciativa em diagnóstico,
objetivo, escopo, dependências e plano de ação.

**O que faz:** identifica problema e situação atual; clarifica objetivo
e critérios de sucesso; delimita escopo e restrições; identifica
stakeholders e dependências; estrutura atividades, entregáveis, riscos e
pendências.

**Quando utilizar:** início de projetos ou estruturação de problemas.

### Skill 02 --- Processos e Regras de Negócio

**Descrição:** mapeia processos AS-IS e TO-BE, atividades, decisões,
papéis, exceções e regras de negócio.

**O que faz:** identifica eventos inicial e final; levanta
participantes, atividades, decisões, entradas e saídas; documenta
exceções e controles; separa AS-IS de TO-BE; formaliza regras com
condição, resultado, exceção, origem e status.

**Quando utilizar:** levantamento operacional, BPMN e documentação
funcional.

### Skill 03 --- Requisitos Funcionais e Não Funcionais

**Descrição:** levanta, detalha, prioriza e valida requisitos, histórias
de usuário e critérios de aceitação.

**O que faz:** relaciona requisitos a objetivos e processos; identifica
atores e necessidades; classifica requisitos; escreve especificações
verificáveis; define critérios de aceite; identifica dependências,
conflitos, duplicidades e lacunas.

**Quando utilizar:** quando a necessidade exige especificação
verificável.

### Skill 04 --- Integrações e Soluções

**Descrição:** estrutura o levantamento funcional e técnico de
integrações entre sistemas, APIs, arquivos, eventos, dados e
sincronizações.

**O que faz:** identifica origem, destino e intermediários; mapeia
domínios de dados; levanta fonte oficial, direção, gatilho e frequência;
estrutura campos e validações; documenta erros e reprocessamento; propõe
cenários de teste.

**Quando utilizar:** quando há troca de informações entre aplicações.

### Skill 05 --- Riscos e Impedimentos

**Descrição:** identifica, classifica e acompanha riscos, problemas,
dependências e bloqueios de projetos.

**O que faz:** diferencia evento futuro incerto de problema ocorrido;
descreve causa, evento e consequência; avalia probabilidade e impacto;
propõe respostas; registra responsáveis, prazos e gatilhos apenas quando
conhecidos; acompanha status e risco residual.

**Quando utilizar:** quando existe incerteza, impacto potencial ou
impedimento.

### Skill 06 --- Monitoramento e Validação

**Descrição:** acompanha progresso, entregáveis, decisões, critérios de
aceite e próximos ciclos.

**O que faz:** identifica período e baseline; compara planejado e
realizado com dados disponíveis; classifica status; verifica evidências
e critérios de aceite; registra desvios, decisões e pendências;
recomenda próximos passos.

**Quando utilizar:** status report, revisões, validação e encerramento
de etapas.

------------------------------------------------------------------------

## 6. Demonstração prática --- cenário fictício

### Contexto

-   **Empresa fictícia:** Aurora Serviços Digitais Ltda.
-   **Projeto:** Portal de Autoatendimento para Solicitações Internas.
-   **Código fictício:** ASD-PORTAL-001.

A empresa recebe solicitações internas por e-mail e mensagens. Não
possui visão consolidada do andamento e deseja centralizar abertura,
classificação, acompanhamento e encerramento em um portal.

Todos os nomes e dados deste cenário são fictícios.

### Prompt utilizado

> Analise a iniciativa de implantação de um portal para centralizar
> solicitações internas. Identifique problema, objetivo, escopo,
> processo TO-BE, requisitos iniciais, integrações a investigar, riscos
> e critérios de validação. Selecione e combine as Skills necessárias.
> Diferencie Confirmado, Premissa, Pendente e Recomendação. Não invente
> responsáveis, datas, indicadores ou detalhes técnicos. Não crie nem
> altere registros durante a demonstração.

### Resultado da análise

**Confirmado no cenário:** solicitações chegam por canais diferentes;
não há visão consolidada; as áreas têm dificuldade de acompanhar
pendências.

**Premissas:** o portal terá autenticação; haverá categorias; cada
solicitação terá status e histórico.

**Pendências:** áreas responsáveis pela triagem; prioridades; prazo de
atendimento; sistemas a integrar; regras de acesso; critérios de aceite.

**Objetivo proposto:** centralizar o registro e acompanhamento de
solicitações internas, permitindo visualizar status, área responsável e
histórico.

**Escopo inicial proposto:** - abertura e classificação de
solicitações; - atribuição à área responsável; - atualização de
status; - consulta ao histórico; - visão gerencial de solicitações
abertas e encerradas.

**Fora do escopo inicial:** - substituição integral dos sistemas
corporativos; - automação de decisões sem validação; - integração com
sistemas ainda não identificados.

### Processo TO-BE proposto

1.  Colaborador registra solicitação no portal.
2.  Portal registra dados e gera identificador.
3.  Solicitação segue para triagem.
4.  Área responsável é definida conforme categoria e regra aprovada.
5.  Responsável atualiza o andamento.
6.  Colaborador acompanha o status.
7.  Responsável registra a conclusão.
8.  Solicitação é encerrada após validação.

**Exceção proposta:** solicitações incompletas retornam ao solicitante
para complementação. A regra depende de validação do negócio.

### Requisitos iniciais

  -----------------------------------------------------------------------
  ID                Requisito         Tipo              Critério de
                                                        aceite proposto
  ----------------- ----------------- ----------------- -----------------
  RF-01             Permitir          Funcional         Solicitação
                    registrar                           válida recebe
                    solicitação com                     identificador
                    categoria e                         
                    descrição                           

  RF-02             Permitir          Funcional         Usuário visualiza
                    consultar o                         o status
                    status da                           registrado
                    solicitação                         

  RF-03             Manter histórico  Funcional         Alterações ficam
                    de alterações de                    disponíveis para
                    status                              consulta

  RNF-01            Restringir acesso Não funcional     Usuários
                    conforme perfis                     visualizam apenas
                    autorizados                         informações
                                                        permitidas
  -----------------------------------------------------------------------

Os critérios são propostas para discussão, não requisitos aprovados.

### Integrações a investigar

  -----------------------------------------------------------------------
  Origem            Destino           Informação        Situação
  ----------------- ----------------- ----------------- -----------------
  Diretório         Portal            Identidade e      Pendente de
  corporativo                         perfil            validação

  Portal            Ferramenta de     Avisos de         Pendente de
                    notificações      atualização       validação

  Portal            Sistema de gestão Dados da          Possibilidade a
                    interna           solicitação       avaliar
  -----------------------------------------------------------------------

Nenhum endpoint, método, payload, frequência ou capacidade técnica foi
presumido.

### Riscos iniciais

  -----------------------------------------------------------------------
  ID                Risco             Impacto           Resposta proposta
  ----------------- ----------------- ----------------- -----------------
  R-01              Categorias não    Médio             Validar
                    refletirem as                       categorias com
                    necessidades das                    representantes
                    áreas                               

  R-02              Baixa adesão ao   Alto              Planejar
                    novo canal                          comunicação e
                                                        orientação

  R-03              Regras de         Alto              Formalizar
                    encaminhamento                      critérios antes
                    indefinidas                         da implantação
  -----------------------------------------------------------------------

### Critérios de validação

-   usuário registra solicitação;
-   solicitação recebe identificador;
-   área responsável consulta e atualiza o status;
-   histórico fica disponível;
-   permissões são validadas com os perfis definidos;
-   área de negócio aprova fluxo e critérios de aceite.

### Skills aplicadas

  -----------------------------------------------------------------------
  Skill                               Contribuição
  ----------------------------------- -----------------------------------
  01 --- Diagnóstico e Planejamento   Estruturou problema, objetivo,
                                      escopo e pendências

  02 --- Processos e Regras de        Propôs o fluxo TO-BE e identificou
  Negócio                             exceção

  03 --- Requisitos Funcionais e Não  Organizou requisitos e critérios de
  Funcionais                          aceite

  04 --- Integrações e Soluções       Identificou integrações a
                                      investigar sem inventar detalhes
                                      técnicos

  05 --- Riscos e Impedimentos        Identificou riscos e respostas
                                      propostas

  06 --- Monitoramento e Validação    Organizou evidências e critérios de
                                      validação
  -----------------------------------------------------------------------

**Síntese:** uma solicitação inicial foi convertida em diagnóstico,
escopo, processo, requisitos, integrações a investigar, riscos e
critérios de validação. A demonstração ilustra a atuação integrada das
seis Skills e a possibilidade de organizar os resultados no Planner.

------------------------------------------------------------------------

## 7. Evidências para o portfólio

As capturas devem ser produzidas em um **workspace de demonstração
separado**, usando exclusivamente dados fictícios. Não publicar capturas
do Planner privado original.

### Capturas recomendadas

1.  Visão geral do Planner fictício, com as seis bases.
2.  Base Projetos com `ASD-PORTAL-001`.
3.  Base Plano de Ação com atividades fictícias por etapa e status.
4.  Base Riscos e Pendências com riscos vinculados ao projeto.
5.  Uma Skill respondendo ao prompt de demonstração, evidenciando
    seleção e contribuição.
6.  Matriz que conecte objetivo, processo, requisito, risco e validação.

**Não foram inseridos prints simulados:** as imagens devem ser
capturadas após a criação do ambiente fictício e devem representar telas
reais.

### Prompt para gerar a evidência da Skill

``` text
Analise o projeto fictício ASD-PORTAL-001.
Comece pelo diagnóstico e identifique quais Skills devem ser utilizadas.
Combine as habilidades necessárias para apresentar objetivo, escopo,
processo TO-BE, requisitos iniciais, integrações a investigar, riscos
e critérios de validação.

Diferencie Confirmado, Premissa, Pendente e Recomendação.
Não invente responsáveis, datas, indicadores ou detalhes técnicos.
Não crie nem altere registros no Notion durante esta demonstração.
```

------------------------------------------------------------------------

## 8. Limitações e próximos passos

### Limitação atual

O MVP foi estruturado e testado com Notion AI Chat, páginas de
instruções/Skills e Planner. A publicação como Notion Custom Agent não
foi concluída devido à exigência de plano compatível.

As sete rodadas de teste avaliaram compreensão das instruções, aplicação
individual das Skills e orquestração integrada. Não equivalem a teste de
acesso externo a um Custom Agent publicado.

### Evoluções previstas

1.  Criar o Custom Agent em plano Notion compatível.
2.  Configurar instruções de orquestração e Skills.
3.  Autorizar somente os recursos necessários do workspace.
4.  Validar permissões com usuário de teste.
5.  Executar testes de ponta a ponta com dados fictícios.
6.  Revisar consumo, custos, governança e continuidade.

------------------------------------------------------------------------

## 9. Conclusão

O Business Analyst Copilot apresenta uma abordagem modular para apoiar
Business Analysis, combinando diagnóstico, processos, requisitos,
integrações, riscos e monitoramento.

Seu diferencial está na orquestração por Skills, na disciplina sobre a
qualidade da informação e na rastreabilidade das análises. O Planner
complementa o método ao organizar registros e relações.

O MVP metodológico foi estruturado e submetido a sete rodadas de teste.
A publicação como Custom Agent e a validação do acesso externo
permanecem como próximas etapas.

**Business Analyst Copilot --- da necessidade de negócio à análise
estruturada, com método, evidência e rastreabilidade.**

------------------------------------------------------------------------

## 10. Checklist antes da publicação

-   [ ] Revisar o README para confirmar ausência de dados reais ou
    confidenciais.
-   [ ] Criar repositório público, por exemplo
    `business-analyst-copilot`.
-   [ ] Adicionar este arquivo como `README.md`.
-   [ ] Criar Planner separado para demonstração com dados fictícios.
-   [ ] Capturar telas reais do Planner de demonstração.
-   [ ] Capturar resposta real de uma Skill ao prompt de demonstração.
-   [ ] Conferir que nenhuma captura revela páginas ou dados privados.
-   [ ] Publicar o repositório e testar o link em janela anônima.
-   [ ] Enviar o link público como entrega.
