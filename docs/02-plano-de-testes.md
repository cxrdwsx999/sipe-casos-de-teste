# 02 — Plano de Testes 

## 1. Objetivo:

Verificar se o site do XIV SIPE FADERGS 2026 atende aos requisitos de [01-requisitos.md](01-requisitos.md), identificando defeitos de funcionalidade, conteúdo, usabilidade, acessibilidade, desempenho e compatibilidade.

O planejamento contempla testes manuais e automatizados, com registro dos resultados, evidências e defeitos encontrados durante a execução.

## 2. Escopo:

**Dentro do escopo:**

- Navegação entre páginas, menus e links;
- Download e abertura dos modelos oficiais;
- Consistência de conteúdo entre site, edital e modelos;
- Login e autenticação;
- Regras de submissão e limites estabelecidos pelo edital;
- Responsividade em diferentes resoluções de tela;
- Compatibilidade entre navegadores;
- Acessibilidade básica;
- Desempenho de carregamento;
- Validação da estrutura HTML;
- Verificação do protocolo HTTPS.

**Modalidade escolhida:** Resumo Simples.

Os casos específicos da modalidade Resumo Expandido (CT-SUB-09 a CT-SUB-13) permanecem fora do escopo.

**Fora do escopo:**

- Testes de carga e estresse;
- Testes de segurança ofensiva, como invasão e injeção;
- Avaliação do conteúdo científico dos trabalhos;
- Infraestrutura interna do servidor;
- Processos internos de avaliação e premiação.

Os casos de submissão foram planejados com base nos requisitos do edital, porém sua execução depende de acesso autorizado à plataforma, das condições de uma submissão real e dos prazos estabelecidos pela organização.

## 3. Técnicas de teste:

| Técnica | Aplicação |
|---|---|
| Partição de equivalência | Tipos de arquivo, categorias e modalidades de submissão |
| Análise de valor limite | 349/350/500/501 palavras; limites de palavras-chave; 6/7 autores |
| Tabela de decisão | Categoria, modalidade, campos obrigatórios e prazo de submissão |
| Teste exploratório | Verificação de comportamentos não especificados pelo edital |
| Teste de consistência | Comparação entre as páginas do site, o edital e os modelos oficiais |
| Teste de compatibilidade | Verificação do funcionamento em diferentes navegadores |
| Teste de responsividade | Verificação da adaptação do layout em diferentes resoluções e orientações |
| Teste de acessibilidade | Navegação por teclado, contraste, textos alternativos e nomes acessíveis |
| Validação HTML | Identificação de erros de marcação e atributos de identificação duplicados |
| Teste de desempenho | Verificação do tempo de carregamento da página inicial |

Os testes funcionais foram planejados predominantemente com abordagem de caixa-preta, considerando os dados de entrada, o comportamento apresentado pelo sistema e os resultados esperados.

As verificações complementares de HTML e acessibilidade incluem a inspeção da estrutura da página.

## 4. Cenários de teste:

Foram definidos **11 cenários de teste**, agrupando **80 casos de teste documentados**, dos quais 5 estão fora do escopo em razão da modalidade escolhida pelo grupo.

| ID | Cenário de teste | Quantidade de casos |
|---|---|---:|
| CEN-01 | Navegação | 9 |
| CEN-02 | Download de documentos | 5 |
| CEN-03 | Consistência de conteúdo | 8 |
| CEN-04 | Login e autenticação | 10 |
| CEN-05 | Submissão de trabalhos | 32 |
| CEN-06 | Responsividade | 4 |
| CEN-07 | Compatibilidade | 4 |
| CEN-08 | Desempenho | 1 |
| CEN-09 | Acessibilidade | 4 |
| CEN-10 | Validação HTML | 2 |
| CEN-11 | Segurança | 1 |
| **Total** | | **80** |

O detalhamento dos cenários, requisitos associados, objetivos, procedimentos, resultados esperados, prioridades e status está disponível em [03-casos-de-teste.md](03-casos-de-teste.md).

A existência de um caso de teste no planejamento não significa necessariamente que ele tenha sido executado.

## 5. Ambiente:

| Item | Valor |
|---|---|
| Sistema avaliado | https://eventosanima.com.br/fadergs/sipe/ |
| Ambiente | Produção |
| Sistema operacional | Windows |
| Navegadores previstos | Google Chrome, Mozilla Firefox e Microsoft Edge |
| Cobertura adicional | Opera GX |
| Chrome — execução inicial | Versão 157.0.8103.79 |
| Chrome — reexecução | Versão 158.0.8127.38 |
| Dispositivos previstos | Desktop, tablet e celular |
| Resoluções verificadas na automação | 360 px, 768 px e 1280 px |
| Data da execução automatizada inicial | 27/11/2026 |
| Data da reexecução automatizada | 01/12/2026 |
| Registros complementares dos testes manuais | 02/12/2026 |
| Visão predominante do sistema | Visitante, sem autenticação |

As versões dos demais navegadores utilizados não foram registradas na documentação de execução.

### Ferramentas:

| Ferramenta | Uso |
|---|---|
| Java 17+ | Linguagem utilizada na implementação dos testes automatizados |
| Maven | Gerenciamento de dependências e execução da suíte de testes |
| JUnit 5 | Organização, execução e validação dos testes automatizados |
| Selenium WebDriver | Automação das interações com o navegador |
| IntelliJ IDEA | Ambiente de desenvolvimento e execução dos testes |
| Chrome DevTools | Inspeção de elementos, responsividade e desempenho |
| Lighthouse | Avaliação de acessibilidade e verificações de qualidade |
| Nu HTML Checker (W3C) | Validação da estrutura HTML |
| Git | Controle de versão |
| GitHub | Armazenamento do código, documentação e evidências |
| GitHub Issues | Registro e acompanhamento dos defeitos encontrados |

A divisão entre testes automatizados e manuais está descrita em [06-automacao.md](06-automacao.md).

## 6. Estratégia de execução:

A execução dos testes foi organizada em duas abordagens complementares.

### 6.1. Testes automatizados:

Os testes automatizados foram implementados utilizando Java, Maven, JUnit 5 e Selenium WebDriver.

A automação contempla verificações de navegação, downloads, consistência de conteúdo, login, responsividade, desempenho, acessibilidade, estrutura HTML e uso de HTTPS.

A suíte automatizada contempla **29 casos de teste**, com **31 execuções**, considerando que o CT-RSP-01 é executado em três resoluções diferentes.

Os testes que dependem de credenciais, configurações específicas ou condições indisponíveis no ambiente podem ser ignorados, desde que a justificativa seja registrada.

### 6.2. Testes manuais:

Os testes manuais complementam a automação, permitindo verificar aspectos que exigem inspeção visual, interpretação de conteúdo, interação com documentos e avaliação em diferentes ambientes.

As verificações manuais contemplam:

- Navegação e links de redes sociais;
- Download, abertura e conteúdo dos documentos;
- Consistência das informações do edital;
- Funcionalidades disponíveis na tela de login;
- Responsividade em tablet e rotação de tela;
- Compatibilidade entre navegadores;
- Acessibilidade com Lighthouse;
- Validação HTML com Nu HTML Checker.

### 6.3. Responsabilidades:

| Integrante | Responsabilidades |
|---|---|
| Gabriel Cardoso Possamai | Execução automatizada, navegação, redes sociais, downloads e abertura dos documentos |
| Breno Paiva Pinter | Consistência de conteúdo, downloads, abertura dos modelos e verificações manuais de login |
| Arthur Marques Sartori | Responsividade, compatibilidade entre navegadores, acessibilidade e validação HTML |

Os resultados individuais e as evidências estão disponíveis em [04-relatorio-execucao.md](04-relatorio-execucao.md).

## 7. Critérios:

### 7.1. Critérios de entrada:

- Site disponível para acesso;
- Edital e modelos oficiais disponíveis;
- Requisitos identificados e documentados;
- Cenários e casos de teste definidos;
- Ambiente de execução configurado;
- Ferramentas necessárias instaladas;
- Credenciais válidas ou autorização específica para os testes que dependem de autenticação.

A ausência de credenciais não impede a execução dos casos que podem ser realizados como visitante.

### 7.2. Critérios de aprovação:

Um caso de teste será considerado aprovado quando o resultado obtido corresponder ao resultado esperado definido na documentação.

Quando o comportamento observado divergir do resultado esperado, o caso deverá ser registrado como reprovado, acompanhado das informações necessárias para análise do defeito.

Quando não houver informações ou evidências suficientes para uma conclusão, o caso deverá permanecer em análise ou verificado com ressalva, conforme a situação.

### 7.3. Critérios de saída:

A etapa de testes poderá ser encerrada quando:

- Os casos de prioridade alta executáveis nas condições disponíveis tiverem sido executados ou tiverem sua não execução devidamente justificada;
- Os resultados dos testes executados estiverem documentados;
- Os defeitos confirmados estiverem registrados nas Issues do GitHub;
- Os casos bloqueados, ignorados, não executados e fora do escopo estiverem identificados e justificados;
- As evidências disponíveis estiverem organizadas e relacionadas aos respectivos casos;
- As limitações e ocorrências ainda em análise estiverem registradas;
- O relatório de execução apresentar os resultados e a conclusão do trabalho.

O encerramento da etapa de testes não exige a correção dos defeitos encontrados, considerando que o sistema avaliado pertence a terceiros.

Também não exige o fechamento das Issues cuja correção ou investigação depende da organização responsável pelo sistema.

## 8. Status possíveis:

| Status | Descrição |
|---|---|
| Aprovado | O resultado obtido corresponde ao resultado esperado |
| Reprovado | O resultado obtido diverge do resultado esperado |
| Ignorado | O teste automatizado não foi executado devido a uma condição ou configuração necessária |
| Em análise | As informações ou evidências disponíveis ainda não permitem uma conclusão definitiva |
| Verificado com ressalva | O caso foi verificado parcialmente ou apresenta limitações que impedem uma conclusão completa |
| Bloqueado | O caso não pode ser executado nas condições disponíveis ou sem afetar o sistema real |
| Não executado | O caso foi planejado, mas não foi executado |
| Fora do escopo | O caso não pertence ao escopo definido para o trabalho |

Os status individuais estão registrados em [03-casos-de-teste.md](03-casos-de-teste.md).

## 9. Riscos e limitações:

| Risco ou limitação | Tratamento |
|---|---|
| Sistema em ambiente de produção | Não realizar ações que possam comprometer o funcionamento do site ou os dados reais |
| Criação de submissões falsas | Não enviar trabalhos fictícios ao sistema real |
| Encerramento do prazo de submissão | Manter bloqueados os casos que dependem de condições indisponíveis |
| Ausência de credenciais válidas | Registrar os casos de autenticação não executados ou ignorados |
| Instabilidade do servidor | Repetir a verificação, quando possível, antes de confirmar um defeito |
| Diferenças entre ambientes | Registrar navegador, sistema operacional e condições da execução |
| Evidências insuficientes | Manter a ocorrência em análise até que existam informações suficientes |
| Divergências entre edital e modelos | Registrar as inconsistências identificadas e seus possíveis impactos |
| Alterações posteriores no site | Considerar as datas das execuções e preservar os resultados históricos |

O edital apresenta 09/11/2026 como data de encerramento das submissões. Há referência à prorrogação para 15/11/2026, porém a confirmação por meio de comunicado oficial permanece pendente no CT-CNT-07.

O prazo de submissão encontra-se encerrado. Os casos que dependem de envio de trabalhos ou de condições específicas da plataforma permanecem bloqueados.

A ocorrência registrada na Issue #11, referente à abertura dos modelos no ambiente utilizado por Breno com Opera GX, permanece em análise. A causa técnica ainda não foi confirmada, não sendo possível atribuir definitivamente o problema ao navegador.

## 10. Severidade dos defeitos:

| Nível | Descrição | Exemplo |
|---|---|---|
| Crítica | Impede completamente uma funcionalidade essencial do sistema | Impossibilidade generalizada de realizar login ou submissão |
| Alta | Compromete uma funcionalidade importante ou uma regra essencial do sistema | Validação incorreta de uma regra obrigatória do edital |
| Média | Afeta parcialmente uma funcionalidade, a compreensão das informações ou a acessibilidade | Informações inconsistentes ou ausência de nomes acessíveis |
| Baixa | Problema de menor impacto funcional, relacionado à apresentação, estrutura ou redação | Erros de ortografia, padronização ou marcação HTML |

A severidade representa o impacto do defeito sobre o sistema e seus usuários.

A prioridade representa a importância ou urgência atribuída à execução de um caso de teste ou à correção de um defeito.

Nos casos de teste, a prioridade é representada por:

| Sigla | Prioridade |
|---|---|
| A | Alta |
| M | Média |
| B | Baixa |

## 11. Registro de defeitos e evidências:

Os defeitos identificados durante a execução são registrados por meio do GitHub Issues.

Cada registro deve apresentar, conforme as informações disponíveis:

- Título do defeito;
- Identificação do caso de teste relacionado;
- Descrição da ocorrência;
- Ambiente de execução;
- Passos para reprodução;
- Resultado esperado;
- Resultado obtido;
- Severidade;
- Impacto;
- Evidências disponíveis;
- Observações e limitações.

As ocorrências cuja causa ainda não foi confirmada devem permanecer identificadas como situações em análise, sem atribuição definitiva de responsabilidade técnica.

As Issues estão disponíveis em:

https://github.com/cxrdwsx999/sipe-casos-de-teste/issues

As evidências dos testes manuais estão organizadas no diretório [07-evidencias](07-evidencias/).

## 12. Entregáveis:

| Documento ou recurso | Finalidade |
|---|---|
| [01-requisitos.md](01-requisitos.md) | Documentação dos requisitos funcionais e não funcionais |
| [02-plano-de-testes.md](02-plano-de-testes.md) | Planejamento, escopo, técnicas, ambiente e critérios |
| [03-casos-de-teste.md](03-casos-de-teste.md) | Cenários, casos de teste, prioridades e status |
| [04-relatorio-execucao.md](04-relatorio-execucao.md) | Resultados das execuções, defeitos, limitações e conclusão |
| [05-guia-git.md](05-guia-git.md) | Orientações sobre controle de versão e organização dos commits |
| [06-automacao.md](06-automacao.md) | Documentação dos testes automatizados |
| [07-evidencias](07-evidencias/) | Evidências dos testes manuais |
| Código-fonte | Implementação dos testes automatizados |
| GitHub Issues | Registro e acompanhamento dos defeitos encontrados |
| README.md | Apresentação geral e organização do repositório |

## 13. Considerações finais:

O plano de testes estabelece a estratégia utilizada para avaliar o site do XIV SIPE FADERGS 2026, considerando os requisitos identificados, os recursos disponíveis e as limitações de um ambiente real de produção.

A combinação de testes manuais e automatizados permite ampliar a cobertura das verificações e identificar problemas funcionais, inconsistências de conteúdo, falhas de acessibilidade e problemas estruturais.

Os casos que não puderam ser executados permanecem documentados com suas respectivas justificativas, preservando a transparência e a rastreabilidade do processo de teste.

Os resultados finais estão disponíveis em [04-relatorio-execucao.md](04-relatorio-execucao.md).
