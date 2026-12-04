# 06 — Automação dos testes (Java + Maven + JUnit 5 + Selenium) 

Parte dos casos documentados em [03-casos-de-teste.md](03-casos-de-teste.md) foi implementada por meio de testes automatizados.

A automação complementa os testes manuais, permitindo executar verificações repetíveis, registrar resultados e identificar possíveis defeitos no site oficial do XIV SIPE FADERGS 2026.

Os casos que dependem de interpretação de conteúdo, inspeção visual, acesso autenticado ou submissão de trabalhos possuem limitações específicas de execução.

--- 

## 1. Objetivos da automação

- Automatizar verificações funcionais e não funcionais do site.
- Reduzir a necessidade de repetir manualmente verificações recorrentes.
- Padronizar a execução dos casos de teste.
- Registrar automaticamente os resultados obtidos.
- Gerar evidências das execuções.
- Facilitar a reprodução dos defeitos encontrados.
- Complementar as verificações manuais realizadas pelos integrantes.

---

## 2. Pré-requisitos

- **JDK 17 ou superior** (`java -version`).
- **Maven 3.9 ou superior** (`mvn -version`).
- **Google Chrome**, Mozilla Firefox ou Microsoft Edge.
- **IDE opcional:** IntelliJ IDEA ou Eclipse, abrindo a pasta como projeto Maven.

O Selenium Manager auxilia no gerenciamento dos drivers necessários para a execução dos navegadores.

A execução automatizada documentada neste projeto foi realizada no Google Chrome.

---

## 3. Estrutura do código (`src/test/java/sipe/`)

| Classe | Função |
|---|---|
| `SipeConfig` | Configuração da URL do site e leitura de credenciais por variáveis de ambiente. |
| `Http` | Requisições GET, verificações de status, redirecionamentos e download de arquivos. |
| `DriverFactory` | Criação do navegador Chrome, Firefox ou Edge, com ou sem janela. |
| `BaseTest` | Abertura e encerramento do navegador em cada teste e disponibilização de métodos utilitários. |
| `EvidenciaExtension` | Captura de evidências ao final dos testes e armazenamento na pasta `evidencias/`. |
| `NavegacaoTest` | Implementação dos casos de navegação CT-NAV. |
| `DownloadsTest` | Implementação dos casos de download CT-DWN. |
| `ConteudoTest` | Implementação dos casos de consistência de conteúdo CT-CNT. |
| `LoginTest` | Implementação dos casos de login CT-LOG. |
| `QualidadeTest` | Implementação dos casos CT-RSP, CT-ACE, CT-HTM, CT-SEG e CT-DES. |
| `TabelaResultadosListener` | Geração do arquivo `relatorios/tabela-resultados.md` ao final da execução. |
| `GeradorDocxLimites` | Geração de arquivos `.docx` com 349, 350, 500 e 501 palavras para análise de valor limite. |

Cada teste possui o identificador do caso em seu `@DisplayName`.

Exemplo:

```java
@DisplayName("CT-NAV-03 - Menu Edital")
```

Essa identificação permite relacionar o código automatizado aos casos documentados em [03-casos-de-teste.md](03-casos-de-teste.md).

---

## 4. Casos de teste contemplados pela automação

O projeto possui 11 cenários de teste e 80 casos documentados.

Desse total, 29 casos foram contemplados pela suíte automatizada.

| Módulo | Casos automatizados | Casos destinados à verificação manual ou não automatizados |
|---|---|---|
| NAV | 01, 02, 03, 04, 05, 06, 09 | 07, 08 |
| DWN | 01, 02, 03 | 04, 05 |
| CNT | 01, 02, 04, 07, 08 | 03, 05, 06 |
| LOG | 01, 02*, 03*, 05, 06, 07 | 04, 08, 09, 10 |
| RSP | 01 (360, 768 e 1280 px), 02 | 03, 04 |
| CMP | Suíte configurável por meio de `-Dbrowser=` | CT-CMP-01 a CT-CMP-04, verificados manualmente |
| ACE | 01, 02, 04 | 03 (Lighthouse) |
| HTM | 01 | 02 (Nu HTML Checker) |
| SEG | 01 | — |
| DES | 01 | — |
| SUB | Nenhum | Casos planejados, bloqueados ou fora do escopo |

\* Os casos CT-LOG-02 e CT-LOG-03 dependem de variáveis de ambiente específicas.

A indicação de um caso como destinado à verificação manual não significa que ele tenha sido efetivamente executado.

Os resultados individuais estão disponíveis em [03-casos-de-teste.md](03-casos-de-teste.md).

### Distribuição dos casos automatizados

| Módulo | Quantidade de casos | Quantidade de execuções por rodada |
|---|---:|---:|
| Navegação (NAV) | 7 | 7 |
| Downloads (DWN) | 3 | 3 |
| Consistência (CNT) | 5 | 5 |
| Login (LOG) | 6 | 6 |
| Responsividade (RSP) | 2 | 4 |
| Acessibilidade (ACE) | 3 | 3 |
| Validação HTML (HTM) | 1 | 1 |
| Segurança (SEG) | 1 | 1 |
| Desempenho (DES) | 1 | 1 |
| **Total** | **29** | **31** |

O CT-RSP-01 é parametrizado para três larguras de tela: 360, 768 e 1280 pixels.

Por esse motivo, os 29 casos automatizados correspondem a 31 execuções por rodada.

---

## 5. Como executar os testes

Os comandos devem ser executados no terminal, a partir da pasta raiz do projeto, onde está localizado o arquivo `pom.xml`.

### 5.1. Executar toda a suíte no Chrome

```bash
mvn test
```

Por padrão, os testes são executados no Google Chrome em modo headless, sem abrir uma janela visível.

### 5.2. Executar com o navegador visível

```bash
mvn test -Dheadless=false
```

Esse modo permite acompanhar visualmente as interações realizadas pelo Selenium e pode ser utilizado durante demonstrações do projeto.

### 5.3. Executar somente uma classe

```bash
mvn test -Dtest=NavegacaoTest
```

### 5.4. Executar somente um caso

```bash
mvn test -Dtest=NavegacaoTest#ctNav03MenuEdital
```

### 5.5. Executar no Firefox

```bash
mvn test -Dbrowser=firefox
```

### 5.6. Executar no Microsoft Edge

```bash
mvn test -Dbrowser=edge
```

Os comandos para Firefox e Edge estão disponíveis na configuração da automação.

Entretanto, as duas execuções automatizadas registradas neste projeto foram realizadas exclusivamente no Google Chrome.

Os casos de compatibilidade CT-CMP-01 a CT-CMP-04 foram verificados manualmente.

---

## 6. Configuração dos testes de login

Os testes que dependem de credenciais válidas ou de autorização para tentativa de login inválido exigem a configuração de variáveis de ambiente.

As credenciais nunca devem ser inseridas diretamente no código-fonte ou enviadas ao GitHub.

### Windows (PowerShell)

```powershell
$env:SIPE_EMAIL="seu-email"
$env:SIPE_SENHA="sua-senha"
$env:SIPE_TENTAR_LOGIN_INVALIDO="1"
```

### Linux/macOS

```bash
export SIPE_EMAIL="seu-email"
export SIPE_SENHA="sua-senha"
export SIPE_TENTAR_LOGIN_INVALIDO=1
```

| Variável | Finalidade |
|---|---|
| `SIPE_EMAIL` | Identificação de uma conta própria e autorizada. |
| `SIPE_SENHA` | Senha da conta utilizada no teste. |
| `SIPE_TENTAR_LOGIN_INVALIDO` | Habilitação explícita de uma tentativa de login com senha incorreta. |
| `SIPE_BASE_URL` | Configuração opcional de outro endereço para execução dos testes. |

A variável `SIPE_TENTAR_LOGIN_INVALIDO` deve ser utilizada somente quando houver condições adequadas e autorização para realizar a tentativa.

Nas execuções documentadas, os testes CT-LOG-02 e CT-LOG-03 foram ignorados devido à ausência das configurações necessárias.

### Configuração de outro endereço

É possível configurar outro endereço de execução utilizando a variável `SIPE_BASE_URL`.

Exemplo no PowerShell:

```powershell
$env:SIPE_BASE_URL="http://localhost:8000/"
```

Exemplo no Linux/macOS:

```bash
export SIPE_BASE_URL="http://localhost:8000/"
```

Essa configuração é opcional e não representa a existência de uma cópia local do site avaliado.

---

## 7. Geração de documentos para análise de valor limite

A classe `GeradorDocxLimites` permite gerar documentos `.docx` com diferentes quantidades de palavras.

```bash
mvn test-compile exec:java
```

Os arquivos são gerados no diretório `tools/saida/`.

| Quantidade de palavras | Objetivo |
|---:|---|
| 349 | Verificar valor abaixo do limite mínimo. |
| 350 | Verificar o limite mínimo permitido. |
| 500 | Verificar o limite máximo permitido. |
| 501 | Verificar valor acima do limite máximo. |

Esses arquivos foram previstos como apoio aos casos de teste de submissão relacionados à análise de valor limite.

A existência do gerador não significa que os documentos tenham sido submetidos ao sistema real.

Os casos de submissão aplicáveis permaneceram bloqueados devido às limitações do ambiente de produção e ao encerramento do prazo.

---

## 8. Arquivos gerados durante a execução

| Diretório ou arquivo | Finalidade |
|---|---|
| `evidencias/` | Armazenamento das capturas de tela geradas durante a execução automatizada. |
| `relatorios/tabela-resultados.md` | Tabela consolidada dos resultados automatizados. |
| `target/surefire-reports/` | Relatórios brutos gerados pelo Maven e pelo JUnit. |
| `tools/saida/` | Documentos gerados para os casos de análise de valor limite. |

Exemplo de nome de evidência:

```text
evidencias/CT-NAV-03_Menu_Edital_chrome_OK.png
```

Em caso de reprovação, o arquivo pode apresentar o identificador `_FALHA.png`.

Os relatórios gerados auxiliam na atualização de [04-relatorio-execucao.md](04-relatorio-execucao.md).

As evidências selecionadas para documentar as três reprovações automatizadas foram anexadas nas Issues #1, #2 e #3.

As pastas locais geradas durante a execução não precisam ser integralmente versionadas no Git.

---

## 9. Histórico das execuções automatizadas

A suíte automatizada foi compilada e executada contra o site oficial do XIV SIPE FADERGS 2026.

Foram documentadas duas rodadas de execução.

| Rodada | Data | Navegador | Sistema operacional |
|---|---|---|---|
| Execução inicial | 27/11/2026 | Google Chrome 157.0.8103.79 | Windows |
| Reexecução | 01/12/2026 | Google Chrome 158.0.8127.38 | Windows |

A segunda execução foi realizada em outro computador e apresentou os mesmos resultados da primeira.

### Resultados por rodada

| Status | Execução inicial | Reexecução |
|---|---:|---:|
| Aprovado | 25 | 25 |
| Reprovado | 3 | 3 |
| Ignorado | 3 | 3 |
| **Total** | **31** | **31** |

Os resultados representam 31 execuções por rodada, correspondentes a 29 casos de teste automatizados.

### Percentuais por rodada

| Status | Percentual |
|---|---:|
| Aprovado | 80,65% |
| Reprovado | 9,68% |
| Ignorado | 9,68% |

Os percentuais foram calculados considerando as 31 execuções e arredondados para duas casas decimais.

Esses percentuais não representam a taxa de aprovação dos 80 casos documentados no projeto.

Os resultados completos estão disponíveis em [04-relatorio-execucao.md](04-relatorio-execucao.md).

---

## 10. Reprovações identificadas

Durante as duas execuções automatizadas, foram identificadas três reprovações relacionadas à acessibilidade e à estrutura HTML do site.

| Caso de teste | Resultado obtido | Status | Issue |
|---|---|---|---|
| CT-ACE-02 | Banner principal sem atributo `alt`. | Reprovado | [#1](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/1) |
| CT-ACE-04 | Links representados por ícones sem nome acessível. | Reprovado | [#2](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/2) |
| CT-HTM-01 | Identificadores duplicados no HTML: `navbarDropdown` e `sobre`. | Reprovado | [#3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) |

As evidências das reprovações estão anexadas nas respectivas Issues.

Uma reprovação automatizada não significa necessariamente que exista um erro no código do teste.

Quando o resultado obtido diverge do resultado esperado, a ocorrência deve ser analisada para determinar se o problema está no sistema avaliado, na configuração do ambiente ou na implementação do teste.

No caso das três reprovações registradas, os problemas identificados foram documentados como defeitos do site.

---

## 11. Casos ignorados na automação

| Caso de teste | Motivo |
|---|---|
| CT-CNT-07 | As datas esperadas não foram identificadas pelo teste automatizado. |
| CT-LOG-02 | Ausência da configuração de credenciais válidas. |
| CT-LOG-03 | Ausência da variável `SIPE_TENTAR_LOGIN_INVALIDO`. |

Os casos ignorados não devem ser classificados como aprovados ou reprovados.

O CT-CNT-07 foi posteriormente verificado manualmente, permanecendo com o status Verificado com ressalva.

As verificações manuais de login foram registradas separadamente no relatório de execução.

---

## 12. Compatibilidade entre navegadores

A estrutura de automação permite configurar os seguintes navegadores:

- Google Chrome.
- Mozilla Firefox.
- Microsoft Edge.

Entretanto, as execuções automatizadas documentadas foram realizadas exclusivamente no Google Chrome.

Os testes manuais de compatibilidade apresentaram os seguintes resultados:

| Navegador | Caso de teste | Tipo de execução | Status |
|---|---|---|---|
| Google Chrome | CT-CMP-01 | Manual | Aprovado |
| Mozilla Firefox | CT-CMP-02 | Manual | Aprovado |
| Microsoft Edge | CT-CMP-03 | Manual | Aprovado |
| Opera GX | CT-CMP-04 | Manual | Aprovado |

Os resultados correspondem à sequência de navegação CT-NAV-01 a CT-NAV-08.

O Opera GX foi incluído como cobertura adicional ao requisito RNF02.

A aprovação da navegação não representa a validação integral de todas as funcionalidades do sistema.

A ocorrência de abertura dos modelos no ambiente de Breno, registrada na Issue #11, permanece em investigação e não foi atribuída definitivamente ao Opera GX.

---

## 13. Segurança e ética

O sistema avaliado pertence a terceiros e está disponível em ambiente de produção.

Por esse motivo, foram estabelecidas as seguintes restrições:

- Não realizar testes de carga ou estresse.
- Não realizar testes de invasão ou exploração de vulnerabilidades.
- Não criar submissões fictícias.
- Não alterar informações reais do sistema.
- Não utilizar credenciais de terceiros.
- Não inserir senhas ou informações pessoais no código-fonte.
- Não realizar tentativas repetidas de autenticação inválida.
- Executar somente verificações compatíveis com a utilização normal do site.

A tentativa de login inválido é limitada a uma tentativa e depende da configuração explícita da variável `SIPE_TENTAR_LOGIN_INVALIDO=1`.

A verificação de segurança contemplada pelo CT-SEG-01 limita-se ao redirecionamento de HTTP para HTTPS.

Essa verificação não representa uma auditoria completa de segurança.

### Execução da automação

As execuções registradas neste projeto foram realizadas localmente, utilizando Maven e IntelliJ IDEA.

O repositório não possui uma pipeline de execução automatizada pelo GitHub Actions na branch principal.

O GitHub foi utilizado para versionamento do código, organização da documentação, armazenamento das evidências selecionadas e registro dos defeitos por meio de Issues.

Uma eventual implementação futura de integração contínua deverá considerar as limitações de execução contra um sistema real de produção.

---

## 14. Organização dos commits

A evolução da implementação pode ser acompanhada pelo histórico de commits do repositório.

Os commits relacionados à automação devem utilizar mensagens que identifiquem claramente as alterações realizadas.

Exemplos:

```text
test: configura projeto Maven, JUnit 5 e Selenium
test: automatiza casos de navegacao
test: automatiza downloads e consistencia de conteudo
test: automatiza casos de login
test: automatiza responsividade e acessibilidade
test: registra resultados da execucao automatizada
docs: atualiza documentacao da automacao
```

Essas mensagens representam exemplos de organização, não uma transcrição obrigatória do histórico existente.

Não é necessário recriar branches, repetir commits anteriores ou modificar o histórico para atualizar a documentação.

As orientações gerais sobre versionamento estão disponíveis em [05-guia-git.md](05-guia-git.md).

---

## 15. Ciclo de execução e análise

O procedimento de execução e análise dos testes automatizados consiste nas seguintes etapas:

1. Configurar o ambiente de execução.
2. Executar a suíte completa ou uma classe específica utilizando Maven.
3. Conferir os resultados apresentados pelo JUnit.
4. Analisar as reprovações identificadas.
5. Reproduzir manualmente a ocorrência, quando possível.
6. Verificar se o problema pertence ao sistema ou à implementação do teste.
7. Registrar o defeito no GitHub Issues, quando confirmado.
8. Organizar as evidências disponíveis.
9. Atualizar os status dos casos de teste.
10. Atualizar o relatório de execução.
11. Registrar as alterações documentais por meio de commits.

Os casos que não puderem ser concluídos devem permanecer com seus respectivos status e justificativas.

Uma nova execução pode apresentar resultados diferentes caso o site seja alterado após as datas documentadas.

---

## 16. Limitações da automação

A automação não contempla integralmente todos os cenários definidos no projeto.

Algumas limitações identificadas foram:

- Dependência de credenciais para determinados testes de autenticação.
- Necessidade de interpretação humana para comparação de informações do edital.
- Necessidade de inspeção visual para determinadas verificações de acessibilidade e responsividade.
- Limitações para verificar a abertura de documentos em diferentes aplicativos.
- Impossibilidade de realizar submissões fictícias em ambiente de produção.
- Encerramento do prazo de submissão.
- Possibilidade de alterações no conteúdo e na estrutura do site.
- Dependência das condições do navegador, da conexão e do ambiente de execução.

Essas limitações justificam a utilização complementar de testes manuais.

---

## 17. Conclusão

A automação implementada com Java, Maven, JUnit 5 e Selenium WebDriver permitiu executar verificações repetíveis sobre diferentes funcionalidades e características de qualidade do site oficial do XIV SIPE FADERGS 2026.

A suíte contemplou 29 casos de teste, totalizando 31 execuções por rodada.

Na execução inicial, realizada em 27/11/2026, foram registradas 25 aprovações, três reprovações e três casos ignorados.

A reexecução, realizada em 01/12/2026 em outro computador, apresentou os mesmos resultados.

As três reprovações automatizadas permitiram identificar problemas relacionados à acessibilidade e à estrutura HTML, documentados nas Issues #1, #2 e #3.

Os testes manuais complementaram a cobertura da automação, permitindo avaliar aspectos que dependem de inspeção visual, interpretação de conteúdo e utilização de diferentes navegadores.

A combinação entre testes automatizados e manuais contribuiu para a identificação de defeitos, a organização das evidências e a avaliação da qualidade do sistema.

Os resultados finais estão documentados em [04-relatorio-execucao.md](04-relatorio-execucao.md).
