 # Casos de Teste — Site do XIV SIPE FADERGS 2026

Trabalho semestral da disciplina de Teste de Software.

**Objeto de teste:** site oficial do XIV Salão de Iniciação Científica, Pesquisa e Extensão (SIPE) da FADERGS.

**Site:** https://eventosanima.com.br/fadergs/sipe/

### Integrantes

- Arthur Marques Sartori
- Breno Paiva Pinter
- Gabriel Cardoso Possamai

**Professores:**

- Adalto Selau Sparremberger
- Andre Flavio Treib

**Disciplina / Semestre:** Teste de Software / 4º semestre

**Modalidade de submissão do grupo:** Resumo Simples (350 a 500 palavras, até 5 palavras-chave, formato `.docx`).

---

## Objetivo do projeto

Avaliar a qualidade do site oficial do XIV SIPE FADERGS 2026 por meio da aplicação de técnicas de teste de software, identificando defeitos funcionais, inconsistências de conteúdo, problemas de acessibilidade, compatibilidade e estrutura HTML.

O trabalho contempla levantamento de requisitos, planejamento, elaboração de cenários e casos de teste, execução manual e automatizada, coleta de evidências e registro de defeitos.

---

## Resumo geral do projeto

| Indicador | Quantidade |
|:---|---:|
| Requisitos funcionais documentados | 14 |
| Requisitos não funcionais documentados | 5 |
| Cenários de teste | 11 |
| Casos de teste documentados | 80 |
| Casos fora do escopo | 5 |
| Casos contemplados pela automação | 29 |
| Execuções automatizadas por rodada | 31 |
| Execuções automatizadas aprovadas | 25 |
| Execuções automatizadas reprovadas | 3 |
| Execuções automatizadas ignoradas | 3 |
| Ocorrências registradas no GitHub Issues | 11 |
| Navegadores avaliados manualmente | 4 |

Os 80 casos representam o total documentado no planejamento, incluindo casos executados, bloqueados, ignorados, não executados, em análise e fora do escopo.

As 31 execuções automatizadas correspondem a 29 casos de teste, pois o CT-RSP-01 é executado em três resoluções diferentes.

---

## Como ler este repositório (passo a passo)

O histórico de commits conta a história do projeto. Cada documento representa uma etapa do desenvolvimento:

| Etapa | Documento | O que contém |
|:---:|:---|:---|
| 1 | [01-requisitos.md](docs/01-requisitos.md) | Requisitos funcionais e não funcionais extraídos do site, do edital e dos modelos. |
| 2 | [02-plano-de-testes.md](docs/02-plano-de-testes.md) | Escopo, estratégia, técnicas, cenários, ambiente e critérios. |
| 3 | [03-casos-de-teste.md](docs/03-casos-de-teste.md) | Cenários, casos de teste, requisitos associados, prioridades e status. |
| 4 | [04-relatorio-execucao.md](docs/04-relatorio-execucao.md) | Resultados dos testes automatizados e manuais, defeitos, evidências e limitações. |
| 5 | [05-guia-git.md](docs/05-guia-git.md) | Orientações sobre controle de versão, commits e branches. |
| 6 | [06-automacao.md](docs/06-automacao.md) | Documentação dos testes automatizados. |
| 7 | [07-evidencias](docs/07-evidencias/) | Evidências dos testes manuais. |
| 8 | [Issues](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues) | Defeitos e ocorrências registrados durante os testes. |

---

## Cenários de teste

Os casos de teste foram organizados em 11 cenários, permitindo relacionar os requisitos do sistema às funcionalidades e características de qualidade avaliadas.

| ID | Cenário de teste | Requisito | Quantidade de casos |
|:---|:---|:---|---:|
| CEN-01 | Navegação | RF01 | 9 |
| CEN-02 | Download de documentos | RF02 | 5 |
| CEN-03 | Consistência de conteúdo | RNF04 | 8 |
| CEN-04 | Login e autenticação | RF03 | 10 |
| CEN-05 | Submissão de trabalhos | RF04 a RF12, RF14 | 32 |
| CEN-06 | Responsividade | RNF01 | 4 |
| CEN-07 | Compatibilidade | RNF02 | 4 |
| CEN-08 | Desempenho | RNF03 | 1 |
| CEN-09 | Acessibilidade | RNF05 | 4 |
| CEN-10 | Validação HTML | RNF05 | 2 |
| CEN-11 | Segurança | Verificação complementar | 1 |
| **Total** | | | **80** |

Dos 80 casos documentados, cinco estão fora do escopo em razão da modalidade escolhida pelo grupo.

O detalhamento dos cenários e dos casos associados está disponível em [03-casos-de-teste.md](docs/03-casos-de-teste.md).

---

## Metodologia de teste

O projeto combina testes manuais e automatizados, utilizando diferentes técnicas de avaliação.

| Técnica | Aplicação |
|:---|:---|
| Partição de equivalência | Categorias, modalidades e formatos de arquivos. |
| Análise de valor limite | Quantidade de palavras, palavras-chave e autores. |
| Tabela de decisão | Combinação de condições e regras de submissão. |
| Teste exploratório | Comportamentos não especificados detalhadamente. |
| Teste de consistência | Comparação entre site, edital e modelos. |
| Teste de compatibilidade | Navegação em diferentes navegadores. |
| Teste de responsividade | Adaptação do layout em diferentes resoluções. |
| Teste de acessibilidade | Navegação por teclado, contraste e nomes acessíveis. |
| Validação HTML | Verificação da estrutura e marcação das páginas. |
| Teste de desempenho | Tempo de carregamento da página inicial. |

Os testes funcionais utilizam predominantemente a abordagem de caixa-preta.

As verificações complementares de HTML e acessibilidade incluem a inspeção da estrutura das páginas.

---

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|:---|:---|
| Java 17+ | Implementação dos testes automatizados. |
| Maven | Gerenciamento de dependências e execução dos testes. |
| JUnit 5 | Organização e validação dos testes automatizados. |
| Selenium WebDriver | Automação das interações com o navegador. |
| IntelliJ IDEA | Desenvolvimento e execução dos testes. |
| Chrome DevTools | Inspeção e verificação de responsividade. |
| Lighthouse | Verificações de acessibilidade e qualidade. |
| Nu HTML Checker (W3C) | Validação da estrutura HTML. |
| Git | Controle de versão. |
| GitHub | Organização do código, documentação e evidências. |
| GitHub Issues | Registro e acompanhamento dos defeitos encontrados. |

---

## Resultados da execução automatizada

A primeira execução foi realizada em 27/11/2026, utilizando Google Chrome 157.0.8103.79, no Windows, na visão de visitante (sem login).

Em 01/12/2026, a suíte foi executada novamente em outro computador, utilizando Google Chrome 158.0.8127.38, apresentando os mesmos resultados.

### Resumo dos resultados

| Status | Execuções | Percentual |
|:---|---:|---:|
| Aprovado | 25 | 80,65% |
| Reprovado | 3 | 9,68% |
| Ignorado | 3 | 9,68% |
| **Total** | **31** | **100%** |

Os percentuais individuais foram arredondados para duas casas decimais.

O CT-RSP-01 é executado em três larguras de tela (360, 768 e 1280 px), totalizando 31 execuções para 29 casos de teste.

Os três testes ignorados dependem de credenciais, variáveis de ambiente ou de uma condição específica do site.

Os percentuais apresentados correspondem exclusivamente à execução automatizada, e não ao total de 80 casos documentados.

### Reprovações automatizadas

| Caso de teste | Problema identificado | Issue |
|:---|:---|:---:|
| CT-ACE-02 | Ausência de texto alternativo no banner principal. | [#1](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/1) |
| CT-ACE-04 | Links representados por ícones sem nome acessível. | [#2](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/2) |
| CT-HTM-01 | Identificadores duplicados na estrutura HTML. | [#3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) |

---

## Resultados dos testes manuais

### Gabriel Cardoso Possamai

| Caso de teste | Descrição | Status |
|:---|:---|:---:|
| CT-NAV-07 | Retorno à página inicial pelo logotipo ou título do evento. | Aprovado |
| CT-NAV-08 | Verificação dos links das redes sociais. | Aprovado |
| CT-DWN-04 | Identificação da edição XIV SIPE 2026 nos três modelos. | Aprovado |
| CT-DWN-05 | Conferência de que os três botões da página inicial entregam os mesmos arquivos do menu Modelos. | Em análise |

As 14 evidências estão disponíveis na pasta [Evidências — Gabriel](docs/07-evidencias/gabriel/).

Os arquivos 12 a 14, identificados originalmente como CT-DWN-05, documentam a edição dos três modelos e sustentam o CT-DWN-04.

Os arquivos 7 a 10 registram a abertura dos documentos no ambiente com Chrome.

A equivalência entre os botões da página inicial e o menu segue pendente de comprovação.

### Breno Paiva Pinter

| Caso de teste | Descrição | Status |
|:---|:---|:---:|
| CT-CNT-03 | Consistência entre as exigências do edital e dos modelos. | Reprovado |
| CT-CNT-05 | Verificação de escrita, clareza e consistência textual. | Reprovado |
| CT-CNT-06 | Comparação das regras de palavras-chave do edital e do modelo de Resumo Simples. O relatório descreve uma verificação de links. | Em análise |
| CT-CNT-07 | Conferência manual do cronograma do edital. Falta confirmar a fonte oficial da prorrogação e concluir a comparação das datas. | Verificado com ressalva |
| Testes manuais de login | Verificação dos campos, mensagens, botões e identificação da opção de recuperação de senha. | Aprovado nas verificações realizadas |

Os testes manuais de login não representam a validação integral dos fluxos que dependem de autenticação válida.

Os resultados detalhados estão disponíveis no [Relatório de execução](docs/04-relatorio-execucao.md).

### Abertura dos modelos de resumo

Durante os testes manuais, foram identificados resultados diferentes na abertura dos modelos de Resumo Simples e Resumo Expandido.

No ambiente utilizado por Gabriel, com Google Chrome, todos os documentos foram baixados e abertos corretamente.

Breno baixou os dois modelos de resumo pelo Opera GX. O Windows ofereceu apenas o Bloco de Notas e o Opera como opções de abertura, e a tentativa exibiu caracteres incompreensíveis.

A ocorrência segue aberta, sem evidência suficiente para confirmar sua causa técnica.

Não é possível atribuir definitivamente o problema ao Opera GX, pois os testes foram realizados em ambientes diferentes.

A ocorrência está registrada na [Issue #11](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/11).

### Arthur Marques Sartori

| Caso | Resultado obtido | Status |
|:---|:---|:---:|
| CT-RSP-03 | Layout organizado em tablet emulado a 768 px. | Aprovado |
| CT-RSP-04 | O conteúdo se adaptou à rotação do celular. | Aprovado |
| CT-CMP-01 | Sequência CT-NAV-01 a CT-NAV-08 executada manualmente e aprovada no Chrome. | Aprovado |
| CT-CMP-02 | Sequência CT-NAV-01 a CT-NAV-08 aprovada no Firefox. | Aprovado |
| CT-CMP-03 | Sequência CT-NAV-01 a CT-NAV-08 aprovada no Edge. | Aprovado |
| CT-CMP-04 | Sequência CT-NAV-01 a CT-NAV-08 aprovada no Opera GX. | Aprovado |
| CT-ACE-03 | Verificação de contraste com Lighthouse aprovada. | Aprovado |
| CT-HTM-02 | O Nu HTML Checker apontou erros de marcação na página inicial, incluindo uso de `aria-labelledby` em um `div` (linha 85) e duplicação do ID `navbarDropdown` (linha 97). | Reprovado |

As [evidências da rodada de Arthur](docs/07-evidencias/Arthur%20S/) incluem a captura da página inicial no Chrome e o resultado do validador HTML.

O ID duplicado também está documentado na [Issue #3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3).

---

## Compatibilidade entre navegadores

| Navegador | Caso de teste | Resultado manual da navegação |
|:---|:---|:---:|
| Google Chrome | CT-CMP-01 | Aprovado |
| Mozilla Firefox | CT-CMP-02 | Aprovado |
| Microsoft Edge | CT-CMP-03 | Aprovado |
| Opera GX | CT-CMP-04 | Aprovado |

O Opera GX foi incluído como cobertura adicional ao requisito RNF02.

Os resultados correspondem à sequência de navegação CT-NAV-01 a CT-NAV-08, não representando a validação integral de todas as funcionalidades em cada navegador.

A suíte automatizada foi executada exclusivamente no Google Chrome.

---

## Defeitos encontrados

Durante a execução dos testes automatizados e manuais, foram registradas 11 ocorrências nas Issues do GitHub.

| Issue | Defeito | Caso de teste | Severidade |
|:---:|:---|:---:|:---:|
| [#1](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/1) | O banner principal da página inicial não possui texto alternativo (`alt`). | CT-ACE-02 | Média |
| [#2](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/2) | Links de redes sociais e botão "voltar ao topo" não possuem nome acessível. | CT-ACE-04 | Média |
| [#3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) | IDs repetidos no HTML (`navbarDropdown` e `sobre`). | CT-HTM-01 | Baixa |
| [#4](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/4) | Categorias com nomes diferentes entre as seções 3 e 4.1 do edital. | CT-CNT-03 | Média |
| [#5](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/5) | Contradição entre as seções 7 e 8 do edital sobre quais trabalhos são apresentados oralmente. | CT-CNT-05 | Média |
| [#6](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/6) | Cronograma atribui o envio das apresentações aos trabalhos, e não aos autores. | CT-CNT-05 | Baixa |
| [#7](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/7) | Flexão de gênero inconsistente no edital. | CT-CNT-05 | Baixa |
| [#8](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/8) | Frase sobre o número de autores na apresentação repetida nas seções 8 e 11. | CT-CNT-05 | Baixa |
| [#9](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/9) | Seção 5 não esclarece se o orientador está incluído no limite de seis autores. | CT-CNT-05 | Baixa |
| [#10](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/10) | Mesma data (09/11) para o encerramento das submissões e o início da avaliação, sem esclarecimento dos horários. | CT-CNT-05, CT-CNT-07 | Baixa |
| [#11](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/11) | Problema relatado na abertura dos modelos de resumo no ambiente de Breno. Causa em investigação. | Ocorrência que limitou o CT-CNT-03 | Média (provisória) |

### Resumo por severidade

| Severidade | Quantidade |
|:---|---:|
| Crítica | 0 |
| Alta | 0 |
| Média | 5 |
| Baixa | 6 |
| **Total** | **11** |

A classificação da Issue #11 permanece provisória, considerando que sua causa técnica ainda não foi confirmada.

### Distribuição das ocorrências

| Categoria | Quantidade |
|:---|---:|
| Acessibilidade | 2 |
| Estrutura HTML | 1 |
| Consistência e redação do edital | 7 |
| Abertura de documentos — em investigação | 1 |
| **Total** | **11** |

### Evidências dos defeitos

Os registros estão organizados nas respectivas Issues do GitHub:

- **Issues #1 a #3:** defeitos identificados durante os testes automatizados.
- **Issues #4 a #10:** inconsistências identificadas durante a análise do edital.
- **Issue #11:** relato de dificuldade na abertura dos modelos no ambiente de Breno, ainda em investigação.

As evidências dos testes manuais também estão organizadas no diretório [docs/07-evidencias/](docs/07-evidencias/).

---

## Casos de teste não executados, ignorados e bloqueados

Nem todos os casos planejados puderam ser executados durante o desenvolvimento do trabalho.

| Grupo | Casos de teste | Situação |
|:---|:---|:---|
| Login | CT-LOG-02 e CT-LOG-03 | Ignorados na automação por falta da configuração necessária. |
| Login | CT-LOG-04, CT-LOG-09 e CT-LOG-10 | Não executados ou sem verificação específica documentada. |
| Consistência | CT-CNT-07 | Ignorado na automação e verificado com ressalva manualmente. |
| Submissão | CT-SUB-01 a CT-SUB-08 e CT-SUB-14 a CT-SUB-32 | Bloqueados por dependerem do prazo, de acesso ao sistema real ou das condições de uma submissão real. |
| Submissão | CT-SUB-09 a CT-SUB-13 | Fora do escopo da modalidade escolhida pelo grupo. |

Os casos bloqueados, ignorados e não executados não representam automaticamente defeitos do sistema.

Não foram realizadas submissões fictícias, respeitando as limitações do ambiente de produção.

---

## Ocorrências ainda em análise

| Caso ou ocorrência | Situação |
|:---|:---|
| CT-DWN-05 | Falta comprovar a equivalência entre os arquivos disponibilizados na página inicial e no menu Modelos. |
| CT-CNT-06 | Falta concluir a comparação das regras de palavras-chave entre o edital e o modelo de Resumo Simples. |
| CT-CNT-07 | Falta confirmar a fonte oficial da prorrogação do prazo de submissão para 15/11/2026. |
| Issue #11 | Falta confirmar a causa técnica do problema de abertura dos documentos no ambiente de Breno. |

As limitações estão detalhadas no [Relatório de execução](docs/04-relatorio-execucao.md).

---

## Estrutura do projeto

| Diretório/Arquivo | Descrição |
|:---|:---|
| `README.md` | Apresentação geral do projeto. |
| `docs/` | Documentação, requisitos, planejamento, casos de teste e relatórios. |
| `docs/07-evidencias/` | Evidências dos testes manuais. |
| `src/test/` | Testes automatizados em Java, utilizando JUnit 5 e Selenium. |
| `evidencias/` | Pasta local para armazenar prints gerados durante os testes automatizados. |
| `relatorios/` | Pasta local para armazenar relatórios gerados pela automação. |
| `target/surefire-reports/` | Relatórios de execução gerados pelo Maven. |
| `pom.xml` | Configuração das dependências e execução pelo Maven. |

As pastas locais `evidencias/`, `relatorios/` e os arquivos gerados durante a compilação não integram as evidências versionadas do projeto.

As evidências selecionadas para documentação estão disponíveis nas Issues e no diretório `docs/07-evidencias/`.

---

## Como rodar os testes automatizados

### Pré-requisitos

- JDK 17 ou superior.
- Maven 3.9 ou superior.
- Google Chrome.
- IntelliJ IDEA ou outra IDE compatível com Java e Maven (opcional).

### Executar todos os testes no Chrome

```bash
mvn test
```

### Executar os testes com o navegador visível

```bash
mvn test -Dheadless=false
```

### Executar somente os testes de navegação

```bash
mvn test -Dtest=NavegacaoTest
```

### Executar os testes utilizando Firefox

```bash
mvn test -Dbrowser=firefox
```

### Executar os testes utilizando Edge

```bash
mvn test -Dbrowser=edge
```

Os comandos para Firefox e Edge estão disponíveis para reprodução dos testes, mas a suíte automatizada foi executada apenas no Chrome.

As verificações de compatibilidade nos quatro navegadores foram realizadas manualmente.

Os detalhes sobre a automação e as variáveis de ambiente necessárias para os testes de login estão documentados em [06-automacao.md](docs/06-automacao.md).

---

## Conclusão

O projeto contemplou 11 cenários e 80 casos de teste documentados, permitindo avaliar diferentes aspectos da qualidade do site oficial do XIV SIPE FADERGS 2026.

A suíte automatizada contemplou 29 casos de teste, totalizando 31 execuções por rodada.

Das 31 execuções automatizadas, 25 foram aprovadas, três foram reprovadas e três foram ignoradas.

A reexecução em outro computador apresentou os mesmos resultados da execução inicial.

Os testes manuais complementaram a automação, permitindo identificar inconsistências no edital, verificar a responsividade, avaliar a compatibilidade entre navegadores e analisar a estrutura HTML.

A sequência de navegação foi aprovada nos quatro navegadores avaliados: Google Chrome, Mozilla Firefox, Microsoft Edge e Opera GX.

Ao todo, foram registradas 11 ocorrências, sendo cinco classificadas com severidade média e seis com severidade baixa.

A Issue #11 permanece em investigação, sem confirmação da causa técnica.

Os resultados demonstram a importância da combinação entre testes automatizados e manuais para identificar problemas que podem afetar a experiência dos usuários e a qualidade do sistema.

Os casos não executados, ignorados, bloqueados, fora do escopo e ainda em análise foram registrados na documentação, respeitando as limitações encontradas durante o desenvolvimento do trabalho.

O objetivo do projeto é avaliar e documentar a qualidade do sistema, não implementar correções no site de terceiros.
