# 04 - Relatório de execução;

## Informações gerais

| **Item** | **Valor** |
|---|---|
| Data da execução inicial | 27/11/2026 |
| Responsável pela execução automatizada inicial | Gabriel Cardoso Possamai |
| Responsáveis pelos testes manuais | Gabriel Cardoso Possamai e Breno Paiva Pinter |
| Navegador da execução automatizada | Google Chrome, modo sem janela (versão 157.0.8103.79) |
| Navegadores utilizados nos testes manuais | Google Chrome e Opera GX |
| Sistema operacional | Windows |
| Forma de execução | Automatizada (Java 17+, Maven, JUnit 5 e Selenium), no IntelliJ IDEA, e manual |
| Visão do site | Visitante (sem login) |
| Reexecução | 01/12/2026, em outro computador (Windows, Chrome versão 158.0.8127.38), apresentando os mesmos resultados da execução inicial. |

---

## Resumo da execução automatizada (Chrome)

| **Status** | **Execuções** |
|---|---:|
| Aprovado | 25 |
| Reprovado | 3 |
| Ignorado | 3 |
| **Total** | **31** |

O CT-RSP-01 é executado em três larguras de tela (360, 768 e 1280 px), totalizando 31 execuções para 29 casos de teste.

Os três casos ignorados dependem de variáveis de ambiente ou de uma condição específica do site.

---

## Resultado por caso (automatizado)

| **ID** | **Resultado obtido** | **Status** | **Evidência** | **Issue** |
|---|---|---|---|---|
| CT-ACE-01 | Teclado alcança os elementos da página. | Aprovado | — | — |
| CT-ACE-02 | Imagem sem atributo alt: banner_xiv_sipe.png. | Reprovado | Anexo na Issue #1 | #1 |
| CT-ACE-04 | Links sem texto, aria-label ou title: redes sociais e botão "voltar ao topo". | Reprovado | Anexo na Issue #2 | #2 |
| CT-CNT-01 | Numeração "XIV" consistente. | Aprovado | — | — |
| CT-CNT-02 | Datas de 23 a 27 de novembro presentes. | Aprovado | — | — |
| CT-CNT-04 | Edital acessível em texto ou PDF. | Aprovado | — | — |
| CT-CNT-07 | As datas 09/11 e 15/11 não foram identificadas pelo teste automatizado. | Ignorado | — | — |
| CT-CNT-08 | PDF "Saiba mais" abre e apresenta formato válido. | Aprovado | — | — |
| CT-DES-01 | Carregamento abaixo de 3 segundos. | Aprovado | — | — |
| CT-DWN-01 | Modelo de Resumo Simples baixa e apresenta formato .docx válido. | Aprovado | — | — |
| CT-DWN-02 | Modelo de Resumo Expandido baixa e apresenta formato .docx válido. | Aprovado | — | — |
| CT-DWN-03 | Modelo de Pôster baixa e apresenta formato .pptx válido. | Aprovado | — | — |
| CT-HTM-01 | IDs repetidos: navbarDropdown e sobre. | Reprovado | Anexo na Issue #3 | #3 |
| CT-LOG-01 | Tela de login abre com campo de senha. | Aprovado | — | — |
| CT-LOG-02 | Variável SIPE_EMAIL não definida. Login válido não executado. | Ignorado | — | — |
| CT-LOG-03 | Variável SIPE_TENTAR_LOGIN_INVALIDO não definida. | Ignorado | — | — |
| CT-LOG-05 | Campos vazios são validados. | Aprovado | — | — |
| CT-LOG-06 | E-mail inválido não é aceito. | Aprovado | — | — |
| CT-LOG-07 | Senha mascarada (type=password). | Aprovado | — | — |
| CT-NAV-01 | Página inicial carrega com a identificação "XIV SIPE". | Aprovado | — | — |
| CT-NAV-02 | Menu Início funciona corretamente. | Aprovado | — | — |
| CT-NAV-03 | Menu Edital funciona corretamente. | Aprovado | — | — |
| CT-NAV-04 | Menu Local funciona corretamente. | Aprovado | — | — |
| CT-NAV-05 | Menu Contatos funciona corretamente. | Aprovado | — | — |
| CT-NAV-06 | Edições anteriores de 2022, 2023 e 2024 abrem corretamente. | Aprovado | — | — |
| CT-NAV-09 | Página inexistente retorna 404 sem apresentar erro técnico. | Aprovado | — | — |
| CT-RSP-01 (1280 px) | Sem rolagem horizontal. | Aprovado | — | — |
| CT-RSP-01 (360 px) | Sem rolagem horizontal. | Aprovado | — | — |
| CT-RSP-01 (768 px) | Sem rolagem horizontal. | Aprovado | — | — |
| CT-RSP-02 | Menu acessível em tela pequena. | Aprovado | — | — |
| CT-SEG-01 | HTTP redireciona para HTTPS. | Aprovado | — | — |

As evidências das três reprovações automatizadas estão anexadas nas Issues #1, #2 e #3.

A execução pode ser reproduzida utilizando o comando:

```bash
mvn test
```

As evidências geradas durante a execução automatizada são armazenadas na pasta local `evidencias/`, que não é versionada no Git.

---

## Resultados dos testes manuais

### Testes de navegação e documentos — Gabriel Cardoso Possamai

Os testes foram realizados utilizando o navegador Google Chrome.

As evidências estão armazenadas em `docs/07-evidencias/gabriel/`, com arquivos numerados de 1 a 14.

| **ID** | **Resultado obtido** | **Status** | **Evidências** |
|---|---|---|---|
| CT-NAV-07 | Verificação do retorno à página inicial por meio do logotipo ou título do evento. | Aprovado* | Arquivo 1 |
| CT-NAV-08 | Verificação dos links das redes sociais: Instagram, LinkedIn, Facebook e X (Twitter). | Aprovado* | Arquivos 2 a 6 |
| CT-DWN-04 | Os três modelos correspondem à edição XIV SIPE 2026. | Aprovado | Arquivos 12 a 14 |
| CT-DWN-05 | Os documentos abriram no ambiente com Chrome. Falta comprovar que os três botões da página inicial entregam os mesmos arquivos do menu Modelos. | Em análise | Arquivos 7 a 10 documentam a abertura |

\* Resultados registrados conforme a execução manual, com evidências disponíveis para conferência.

#### Relação das evidências — Gabriel

Os nomes dos arquivos mantêm os IDs usados na coleta. Os arquivos 7 a 10 documentam a abertura, o 11 identifica a edição do edital e os arquivos 12 a 14 sustentam a aprovação do CT-DWN-04 conforme o objetivo original.

| **Nº** | **Arquivo** | **Descrição** |
|---:|---|---|
| 1 | `1-CT-NAV-07 INICIO.png` | Retorno à página inicial pelo logotipo ou título. |
| 2 | `2-CT-NAV-08 INSTA.png` | Destino do link do Instagram. |
| 3 | `3-CT-NAV-08 LINK.png` | Destino do link do LinkedIn. |
| 4 | `4-CT-NAV-08 FACE.png` | Destino do link do Facebook. |
| 5 | `5-CT-NAV-08 X.png` | Destino do link do X (Twitter). |
| 6 | `6-CT-NAV-08 ICONES.png` | Registro dos ícones de redes sociais disponíveis no site. |
| 7 | `7-CT-DWN-04 EDITAL.png` | Download e abertura do edital. |
| 8 | `8-CT-DWN-04 POSTER.png` | Download e abertura do modelo de Pôster. |
| 9 | `9-CT-DWN-04 RESUMO EXPANDIDO.png` | Download e abertura do modelo de Resumo Expandido. |
| 10 | `10-CT-DWN-04 RESUMO SIMPLES.png` | Download e abertura do modelo de Resumo Simples. |
| 11 | `11-CT-DWN-05  EDITAL.png` | Verificação da edição no edital. |
| 12 | `12-CT-DWN-05  RESUMO SIMPLES.png` | Verificação da edição no modelo de Resumo Simples. |
| 13 | `13-CT-DWN-05  RESUMO EXPANDIDO.png` | Verificação da edição no modelo de Resumo Expandido. |
| 14 | `14-CT-DWN-05 POSTER.png` | Verificação da edição no modelo de Pôster. |

---

### Testes manuais — Breno Paiva Pinter

#### Testes de consistência

| **ID** | **Resultado obtido** | **Status** | **Defeito** |
|---|---|---|---|
| CT-CNT-03 | Exigências do edital conferidas. As exigências correspondentes nos modelos não puderam ser comparadas devido aos problemas de abertura dos arquivos no ambiente utilizado. As categorias apresentam nomes diferentes entre as seções 3 e 4.1 do edital. | Reprovado | #4 |
| CT-CNT-05 | Foram identificados problemas de escrita, clareza e consistência no edital. A análise dos modelos foi limitada pelos problemas de abertura dos arquivos. | Reprovado | #5 a #10 |
| CT-CNT-06 | O registro descreve erros durante uma verificação de links. O caso original pede a comparação das regras de palavras-chave do edital e do modelo de Resumo Simples. O resultado dessa comparação segue pendente. | Em análise | — |
| CT-CNT-07 | Datas conferidas manualmente no cronograma do edital. O encerramento das submissões e o início do período de avaliação estão previstos para 09/11. Falta confirmar o comunicado oficial de prorrogação para 15/11 e concluir a comparação entre as fontes. | Verificado com ressalva | #10 |

#### Testes de downloads

| **ID** | **Resultado obtido** | **Status** | **Defeito** |
|---|---|---|---|
| Abertura dos modelos de resumo | Breno baixou os dois modelos pelo Opera GX. O Windows ofereceu apenas o Bloco de Notas e o Opera como opções de abertura, e a tentativa exibiu caracteres incompreensíveis. | Em análise | #11 |

#### Comparação dos resultados de downloads

Os testes automatizados CT-DWN-01 e CT-DWN-02 foram aprovados, pois verificam se o download ocorre corretamente e se os arquivos apresentam formato .docx válido.

Durante os testes manuais, foram observados resultados diferentes entre os ambientes utilizados:

| **Responsável** | **Navegador** | **Resultado** |
|---|---|---|
| Gabriel Cardoso Possamai | Google Chrome | Todos os documentos foram baixados e abertos corretamente. |
| Breno Paiva Pinter | Opera GX | Os modelos de Resumo Simples e Resumo Expandido foram baixados, mas apresentaram problemas de abertura. |

A Issue #11 segue aberta. Falta evidência da ocorrência no ambiente de Breno. A causa técnica e a hipótese de incompatibilidade com o Opera GX permanecem sem confirmação.

A causa técnica ainda não foi confirmada, pois os testes foram realizados em ambientes diferentes.

Os resultados individuais foram mantidos para representar corretamente as condições observadas durante cada execução.

O relato de erros na verificação de links carece de evidência que o associe à Issue #11.

#### Testes de login

| **Nº** | **Passo** | **Status** |
|---:|---|---|
| 1 | Acessar a área de login. | Aprovado |
| 2 | Verificar se os campos estão funcionando. | Aprovado |
| 3 | Conferir as mensagens apresentadas para dados inválidos. | Aprovado |
| 4 | Verificar se existe opção de recuperação de senha. | Aprovado |
| 5 | Conferir se os botões e links funcionam. | Aprovado |

**Mensagem exibida para dados inválidos:**

> Usuário não foi encontrado! Verifique seu cpf/email e senha.

**Opção de recuperação de senha disponível:**

> Esqueci minha senha...

Os testes manuais de login apresentaram resultados satisfatórios nas funcionalidades verificadas.

---

### Testes manuais — Arthur Marques Sartori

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

As [evidências da rodada de Arthur](07-evidencias/Arthur%20S/) incluem a [captura do validador](07-evidencias/Arthur%20S/CT-HTM-02%20URL.png), que documenta a reprovação do CT-HTM-02, e a [captura do Chrome](07-evidencias/Arthur%20S/CT-CMP-01%20Chrome.png), que mostra o carregamento inicial. A equipe confirmou a aprovação da sequência completa de navegação no Chrome. A [Issue #3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) já documenta o ID duplicado. O arquivo `CT-CMP-02 Edge.png` corresponde ao CT-CMP-03. CT-CMP-04 registra a verificação manual adicional no Opera GX.

---

## Defeitos encontrados

Durante a execução dos testes automatizados e manuais, foram registradas 11 ocorrências no GitHub.

| **Nº** | **Defeito** | **Caso de teste** | **Severidade** | **Issue** |
|---:|---|---|---|---|
| 1 | O banner principal da página inicial não possui texto alternativo (alt). | CT-ACE-02 | Média | [#1](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/1) |
| 2 | Links representados somente por ícones, incluindo redes sociais e botão "voltar ao topo", não possuem nome acessível. | CT-ACE-04 | Média | [#2](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/2) |
| 3 | IDs repetidos no HTML: navbarDropdown aparece duas vezes e sobre aparece três vezes. O menu "Edições Anteriores" aponta, por aria-labelledby, para o botão do menu "Modelos". | CT-HTM-01 | Baixa | [#3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) |
| 4 | Categorias com nomes diferentes entre as seções 3 e 4.1 do edital. A seção 3 apresenta Pesquisa Científica, Extensão Universitária e Ensino e Práticas Pedagógicas, enquanto a seção 4.1 apresenta Projeto Científico, Projeto Aplicado e Projeto de Extensão. | CT-CNT-03 | Média | [#4](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/4) |
| 5 | Contradição entre as seções 7 e 8 do edital. A seção 7 informa que os trabalhos aprovados serão apresentados oralmente, enquanto a seção 8 informa que a aprovação não garante a seleção. | CT-CNT-05 | Média | [#5](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/5) |
| 6 | O cronograma apresenta a expressão "Envio das apresentações em PDF pelos trabalhos selecionados", atribuindo a ação aos trabalhos em vez dos autores. | CT-CNT-05 | Baixa | [#6](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/6) |
| 7 | Flexão de gênero inconsistente no edital, utilizando expressões como "O(a) orientador(a)" e "Os autores(as)" sem padronização. | CT-CNT-05 | Baixa | [#7](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/7) |
| 8 | Repetição da informação sobre a quantidade de autores responsáveis pela apresentação nas seções 8 e 11 do edital. | CT-CNT-05 | Baixa | [#8](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/8) |
| 9 | A seção 5 do edital limita o trabalho a seis autores, mas não esclarece se o orientador está incluído nesse limite. | CT-CNT-05 | Baixa | [#9](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/9) |
| 10 | O encerramento das submissões e o início das avaliações estão previstos para a mesma data (09/11), sem esclarecimento dos horários. | CT-CNT-05, CT-CNT-07 | Baixa | [#10](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/10) |
| 11 | Problema relatado na abertura dos modelos de resumo no ambiente de Breno. Causa em investigação. | Ocorrência de abertura que limitou a comparação no CT-CNT-03 | Média | [#11](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/11) |

### Classificação por severidade

| **Severidade** | **Quantidade** |
|---|---:|
| Alta | 0 |
| Média | 5 |
| Baixa | 6 |
| **Total** | **11** |

As classificações representam a avaliação realizada pelo grupo considerando o impacto das ocorrências identificadas.

Algumas ocorrências estão relacionadas à clareza e à padronização das informações do edital, enquanto outras afetam aspectos técnicos e de acessibilidade do site.

---

## Evidências dos testes

As evidências foram organizadas nas respectivas Issues e nos diretórios de documentação do projeto.

| **Localização** | **Conteúdo** |
|---|---|
| Issues #1 a #3 | Registros dos defeitos encontrados durante os testes automatizados. |
| Issues #4 a #10 | Registros das inconsistências encontradas no edital. |
| Issue #11 | Registro do problema de abertura dos modelos no ambiente com Opera GX. |
| `docs/07-evidencias/gabriel/` | Evidências dos testes manuais de navegação e documentos. |
| `docs/07-evidencias/` | Diretório destinado à organização das evidências dos testes manuais. |
| `evidencias/` | Diretório local destinado às evidências geradas pela automação. |

As Issues podem ser consultadas na aba [Issues do repositório](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues).

---

## Casos de teste não executados e bloqueados

Alguns casos de teste previstos no planejamento não foram executados ou ficaram bloqueados devido às condições encontradas durante o desenvolvimento do trabalho.

| **Grupo** | **Casos de teste** | **Status** | **Observação** |
|---|---|---|---|
| Login | CT-LOG-02 | Ignorado na automação | Depende de credenciais válidas e configuração das variáveis de ambiente. |
| Login | CT-LOG-03 | Ignorado na automação | A variável necessária para a execução não foi definida. A verificação manual de dados inválidos foi realizada separadamente. |
| Submissão | CT-SUB-01 a CT-SUB-08 e CT-SUB-14 a CT-SUB-32 | Bloqueados | Dependem do prazo, de acesso ao sistema real ou das condições de uma submissão real. O prazo encerrou e não foram criadas submissões de teste. |
| Submissão | CT-SUB-09 a CT-SUB-13 | Fora do escopo | Casos de submissão de Resumo Expandido. |

---

## Pontos verificados na análise

- **Edição do evento:** confirmada a numeração "XIV" e a correspondência dos documentos à edição de 2026, conforme os casos CT-CNT-01 e CT-DWN-04.

- **Categorias:** foram identificadas inconsistências entre as categorias apresentadas nas seções 3 e 4.1 do edital, registradas na Issue #4.

- **Prazo:** a verificação manual identificou que o encerramento das submissões e o início das avaliações estão previstos para a mesma data, sem esclarecimento dos horários. A ocorrência foi registrada na Issue #10.

- **Página do edital:** apresentou acesso, download e abertura adequados no ambiente com Google Chrome.

- **Modelos de resumo:** foram baixados e abertos corretamente no ambiente com Google Chrome, mas apresentaram problemas de abertura no ambiente com Opera GX. A ocorrência foi registrada na Issue #11.

- **Palavras-chave** — CT-CNT-06 segue em análise porque o registro de execução descreve uma verificação de links. A comparação planejada entre o edital e o modelo segue pendente.

- **Navegação:** os links das redes sociais e o retorno à página inicial foram verificados manualmente.

- **Tela de login:** apresentou campo de senha mascarado, validação dos campos, mensagens para dados inválidos e opção de recuperação de senha.

- **Acessibilidade:** foram identificados problemas relacionados à ausência de texto alternativo em imagem e à ausência de nomes acessíveis em links, registrados nas Issues #1 e #2.

- **Estrutura HTML:** foram identificados atributos de identificação duplicados, registrados na Issue #3.

- **Responsividade:** os testes automatizados nas larguras de 360, 768 e 1280 pixels apresentaram resultados satisfatórios. As verificações manuais específicas em tablet e rotação do celular não foram executadas.

- **Desempenho:** o tempo de carregamento atendeu ao critério estabelecido no teste automatizado.

- **Segurança:** foi confirmado o redirecionamento do protocolo HTTP para HTTPS.

---

## Conclusão

A execução dos testes automatizados e manuais permitiu avaliar diferentes aspectos da qualidade do site oficial do XIV SIPE FADERGS 2026, incluindo navegação, acessibilidade, consistência das informações, downloads, login, responsividade, desempenho e estrutura HTML.

Na execução automatizada utilizando Google Chrome, foram realizadas 31 execuções, das quais 25 foram aprovadas, três foram reprovadas e três foram ignoradas. A repetição da suíte em outro computador apresentou os mesmos resultados.

As três reprovações automatizadas estão relacionadas a problemas de acessibilidade e estrutura HTML, demonstrando a existência de pontos que podem ser corrigidos para melhorar a utilização do site.

Os testes manuais complementaram os resultados da automação, permitindo identificar inconsistências nas informações do edital, problemas de redação, ambiguidades e divergências na abertura dos modelos de resumo.

Em relação aos downloads, todos os documentos foram baixados e abertos corretamente no ambiente que utilizava Google Chrome. Entretanto, no ambiente que utilizava Opera GX, os modelos de Resumo Simples e Resumo Expandido apresentaram problemas de abertura.

A Issue #11 segue aberta enquanto a causa permanece em investigação.

Ao todo, foram registradas 11 ocorrências no GitHub, sendo cinco classificadas com severidade média e seis com severidade baixa.

De maneira geral, as principais funcionalidades avaliadas apresentaram resultados satisfatórios, embora existam pontos que necessitam de correção para melhorar a acessibilidade, a clareza das informações e a experiência dos usuários.

Na rodada manual de Arthur, foram aprovadas as verificações de tablet, rotação do celular, contraste e navegação em Chrome, Firefox, Edge e Opera GX. A validação do HTML da página inicial foi reprovada. Os casos de submissão aplicáveis ficaram bloqueados. CT-SUB-09 a CT-SUB-13 permanecem fora do escopo.

A combinação entre testes automatizados e manuais demonstrou a importância da utilização de diferentes estratégias de teste, permitindo identificar problemas que poderiam passar despercebidos caso fosse utilizada apenas uma forma de avaliação.
