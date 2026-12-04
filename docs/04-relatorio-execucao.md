# 04 — Relatório de execução 

## Informações gerais

| **Item** | **Valor** |
|---|---|
| Data da execução inicial | 27/11/2026 |
| Responsável pela execução automatizada inicial | Gabriel Cardoso Possamai |
| Responsáveis pelos testes manuais | Gabriel Cardoso Possamai, Breno Paiva Pinter e Arthur Marques Sartori |
| Navegador da execução automatizada | Google Chrome, modo sem janela (versão 157.0.8103.79) |
| Navegadores utilizados nos testes manuais | Google Chrome, Mozilla Firefox, Microsoft Edge e Opera GX |
| Sistema operacional | Windows |
| Forma de execução | Automatizada (Java 17+, Maven, JUnit 5 e Selenium), no IntelliJ IDEA, e manual |
| Visão do site | Visitante (sem login) |
| Reexecução | 01/12/2026, em outro computador (Windows, Chrome versão 158.0.8127.38), apresentando os mesmos resultados da execução inicial. |
| Verificação complementar do CT-DWN-05 | 03/12/2026 |
| Consolidação dos resultados | 03/12/2026 |

---

## Resumo do planejamento

| **Indicador** | **Quantidade** |
|---|---:|
| Cenários de teste | 11 |
| Casos de teste documentados | 80 |
| Casos dentro do escopo | 75 |
| Casos fora do escopo | 5 |
| Casos de teste automatizados | 29 |
| Execuções automatizadas por rodada | 31 |
| Navegadores utilizados | 4 |
| Issues registradas no GitHub | 11 |

---

## Resumo consolidado dos casos de teste

A tabela abaixo apresenta a distribuição dos resultados finais dos casos de teste, considerando as verificações manuais e automatizadas.

| **Status** | **Quantidade** | **Percentual** |
|---|---:|---:|
| Aprovado | 35 | 43,75% |
| Reprovado | 8 | 10,00% |
| Ignorado | 2 | 2,50% |
| Não executado | 3 | 3,75% |
| Bloqueado | 27 | 33,75% |
| Fora do escopo | 5 | 6,25% |
| Em análise | 0 | 0% |
| Verificado com ressalva | 0 | 0% |
| **Total** | **80** | **100%** |

Os resultados consolidados consideram o status final de cada caso de teste, independentemente da quantidade de execuções realizadas.

O CT-CNT-07 foi ignorado na automação, mas posteriormente classificado como Reprovado na avaliação manual.

Os casos bloqueados, ignorados, não executados e fora do escopo não foram contabilizados como reprovações.

---

## Resumo da execução automatizada (Chrome)

| **Status** | **Execuções** | **Percentual** |
|---|---:|---:|
| Aprovado | 25 | 80,65% |
| Reprovado | 3 | 9,68% |
| Ignorado | 3 | 9,68% |
| **Total** | **31** | **100%** |

O CT-RSP-01 é executado em três larguras de tela (360, 768 e 1280 px), totalizando 31 execuções para 29 casos de teste.

Os três casos ignorados dependem de variáveis de ambiente ou de uma condição específica do site.

Os percentuais foram arredondados individualmente.

A consolidação dos resultados manuais não alterou os resultados da execução automatizada.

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

As evidências estão armazenadas em `docs/07-evidencias/gabriel/`, com arquivos numerados de 1 a 16.

| **ID** | **Resultado obtido** | **Status** | **Evidências** |
|---|---|---|---|
| CT-NAV-07 | Verificação do retorno à página inicial por meio do logotipo ou título do evento. | Aprovado | Arquivo 1 |
| CT-NAV-08 | Verificação dos links das redes sociais: Instagram, LinkedIn, Facebook e X (Twitter). | Aprovado | Arquivos 2 a 6 |
| CT-DWN-04 | Os três modelos correspondem à edição XIV SIPE 2026. | Aprovado | Arquivos 12 a 14 |
| CT-DWN-05 | Os três modelos foram identificados na página inicial e no menu Modelos, com registro dos downloads concluídos. | Aprovado | Arquivos 15 e 16 |

O CT-DWN-05 foi encerrado em 03/12/2026 mediante verificação manual e registro de duas capturas de tela, consideradas suficientes pela equipe para a aprovação do caso.

Não foi realizada comparação adicional de URLs ou hashes dos arquivos.

#### Relação das evidências — Gabriel

Os nomes dos arquivos mantêm os IDs usados na coleta original.

Os arquivos 7 a 10 documentam a abertura dos documentos, o arquivo 11 identifica a edição do edital, os arquivos 12 a 14 sustentam a aprovação do CT-DWN-04 e os arquivos 15 e 16 registram a verificação complementar do CT-DWN-05.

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
| 15 | `15-CT-DWN-05 PAGINA INICIAL.webp` | Registro dos botões de download da página inicial e dos downloads concluídos. |
| 16 | `16-CT-DWN-05 MENU MODELOS.webp` | Registro do menu Modelos e dos downloads concluídos. |

---

### Testes manuais — Breno Paiva Pinter

#### Testes de consistência

| **ID** | **Resultado obtido** | **Status** | **Defeito** |
|---|---|---|---|
| CT-CNT-03 | As categorias apresentam nomes diferentes entre as seções 3 e 4.1 do edital. A comparação completa com os modelos foi limitada pelos problemas de abertura dos arquivos no ambiente utilizado. | Reprovado | #4 |
| CT-CNT-05 | Foram identificados problemas de escrita, clareza e consistência no edital. A análise dos modelos foi limitada pelos problemas de abertura dos arquivos. | Reprovado | #5 a #10 |
| CT-CNT-06 | O edital estabelece até cinco palavras-chave, enquanto o modelo de Resumo Simples estabelece de três a cinco, apresentando divergência quanto à quantidade mínima exigida. | Reprovado | — |
| CT-CNT-07 | O encerramento das submissões e o início do período de avaliação estão previstos para 09/11, sem esclarecimento dos horários. A prorrogação para 15/11 não foi confirmada documentalmente. | Reprovado | #10 |

#### Inconsistência nas regras de palavras-chave — CT-CNT-06

| **Documento** | **Exigência** |
|---|---|
| Edital | Até cinco palavras-chave. |
| Modelo de Resumo Simples | De três a cinco palavras-chave. |

A divergência está relacionada à quantidade mínima de palavras-chave exigida.

Enquanto o edital estabelece o limite máximo de cinco palavras-chave, o modelo de Resumo Simples estabelece adicionalmente uma quantidade mínima de três.

Essa diferença pode gerar dúvidas durante a elaboração e a submissão dos trabalhos acadêmicos.

O CT-CNT-06 foi classificado como Reprovado com base na inconsistência documental anteriormente identificada, sem nova execução do teste.

A ocorrência foi registrada neste relatório e no documento de casos de teste, sem abertura de uma Issue específica.

#### Inconsistência no cronograma — CT-CNT-07

A análise manual do cronograma identificou que o encerramento das submissões e o início do período de avaliação estão previstos para a mesma data, 09/11/2026, sem esclarecimento dos horários.

Além disso, não foi possível confirmar documentalmente a informação referente à prorrogação do prazo para 15/11/2026.

Considerando a falta de clareza do cronograma e as limitações da comparação entre as fontes, a equipe classificou o CT-CNT-07 como Reprovado na avaliação manual.

Essa classificação não significa que a prorrogação não tenha ocorrido.

A inconsistência referente ao cronograma está registrada na Issue #10.

O resultado original da execução automatizada permanece Ignorado.

#### Testes de downloads

| **Verificação** | **Resultado obtido** | **Situação** | **Issue** |
|---|---|---|---|
| Abertura dos modelos de resumo | Breno baixou os dois modelos pelo Opera GX. O Windows ofereceu apenas o Bloco de Notas e o Opera como opções de abertura, e a tentativa exibiu caracteres incompreensíveis. | Ocorrência registrada, sem investigação complementar | #11 |

#### Comparação dos resultados de downloads

Os testes automatizados CT-DWN-01 e CT-DWN-02 foram aprovados, pois verificam se o download ocorre corretamente e se os arquivos apresentam formato .docx válido.

Durante os testes manuais, foram observados resultados diferentes entre os ambientes utilizados:

| **Responsável** | **Navegador** | **Resultado** |
|---|---|---|
| Gabriel Cardoso Possamai | Google Chrome | Todos os documentos foram baixados e abertos corretamente. |
| Breno Paiva Pinter | Opera GX | Os modelos de Resumo Simples e Resumo Expandido foram baixados, mas apresentaram problemas de abertura. |

A Issue #11 permanece aberta como registro da ocorrência relatada.

A causa técnica não foi determinada e não foi confirmada uma incompatibilidade com o Opera GX.

Não foram realizadas investigações complementares sobre essa ocorrência.

Os resultados individuais foram mantidos para representar corretamente as condições observadas durante cada execução.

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

A verificação genérica de dados inválidos não permite concluir individualmente os casos CT-LOG-03 e CT-LOG-04.

---

### Testes manuais — Arthur Marques Sartori

| **Caso** | **Resultado obtido** | **Status** |
|---|---|---|
| CT-RSP-03 | Layout organizado em tablet emulado a 768 px. | Aprovado |
| CT-RSP-04 | O conteúdo se adaptou à rotação do celular. | Aprovado |
| CT-CMP-01 | Sequência CT-NAV-01 a CT-NAV-08 executada manualmente e aprovada no Chrome. | Aprovado |
| CT-CMP-02 | Sequência CT-NAV-01 a CT-NAV-08 aprovada no Firefox. | Aprovado |
| CT-CMP-03 | Sequência CT-NAV-01 a CT-NAV-08 aprovada no Edge. | Aprovado |
| CT-CMP-04 | Sequência CT-NAV-01 a CT-NAV-08 aprovada no Opera GX. | Aprovado |
| CT-ACE-03 | Verificação de contraste com Lighthouse aprovada. | Aprovado |
| CT-HTM-02 | O Nu HTML Checker apontou erros de marcação na página inicial, incluindo uso de `aria-labelledby` em um `div` (linha 85) e duplicação do ID `navbarDropdown` (linha 97). | Reprovado |

As [evidências da rodada de Arthur](07-evidencias/Arthur%20S/) incluem a [captura do validador](07-evidencias/Arthur%20S/CT-HTM-02%20URL.png), que documenta a reprovação do CT-HTM-02, e a [captura do Chrome](07-evidencias/Arthur%20S/CT-CMP-01%20Chrome.png), que mostra o carregamento inicial.

A equipe confirmou a aprovação da sequência completa de navegação no Chrome.

A [Issue #3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) já documenta o ID duplicado.

O arquivo `CT-CMP-02 Edge.png` corresponde ao CT-CMP-03.

O CT-CMP-04 registra a verificação manual adicional no Opera GX.

---

## Compatibilidade entre navegadores

| **Navegador** | **Execução automatizada** | **Verificação manual de navegação** |
|---|---|---|
| Google Chrome | Executada | Aprovado |
| Mozilla Firefox | Não executada | Aprovado |
| Microsoft Edge | Não executada | Aprovado |
| Opera GX | Não executada | Aprovado |

A aprovação dos testes de compatibilidade refere-se à sequência de navegação definida nos casos CT-CMP-01 a CT-CMP-04.

O problema de abertura dos documentos relatado no ambiente utilizado por Breno permanece registrado separadamente na Issue #11.

---

## Defeitos encontrados

Durante a execução dos testes automatizados e manuais, foram registradas 11 ocorrências no GitHub.

| **Nº** | **Defeito** | **Caso de teste** | **Severidade** | **Issue** |
|---:|---|---|---|---|
| 1 | O banner principal da página inicial não possui texto alternativo (alt). | CT-ACE-02 | Média | [#1](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/1) |
| 2 | Links representados somente por ícones, incluindo redes sociais e botão "voltar ao topo", não possuem nome acessível. | CT-ACE-04 | Média | [#2](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/2) |
| 3 | IDs repetidos no HTML: navbarDropdown aparece duas vezes e sobre aparece três vezes. O menu "Edições Anteriores" aponta, por aria-labelledby, para o botão do menu "Modelos". | CT-HTM-01, CT-HTM-02 | Baixa | [#3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) |
| 4 | Categorias com nomes diferentes entre as seções 3 e 4.1 do edital. A seção 3 apresenta Pesquisa Científica, Extensão Universitária e Ensino e Práticas Pedagógicas, enquanto a seção 4.1 apresenta Projeto Científico, Projeto Aplicado e Projeto de Extensão. | CT-CNT-03 | Média | [#4](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/4) |
| 5 | Contradição entre as seções 7 e 8 do edital. A seção 7 informa que os trabalhos aprovados serão apresentados oralmente, enquanto a seção 8 informa que a aprovação não garante a seleção. | CT-CNT-05 | Média | [#5](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/5) |
| 6 | O cronograma apresenta a expressão "Envio das apresentações em PDF pelos trabalhos selecionados", atribuindo a ação aos trabalhos em vez dos autores. | CT-CNT-05 | Baixa | [#6](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/6) |
| 7 | Flexão de gênero inconsistente no edital, utilizando expressões como "O(a) orientador(a)" e "Os autores(as)" sem padronização. | CT-CNT-05 | Baixa | [#7](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/7) |
| 8 | Repetição da informação sobre a quantidade de autores responsáveis pela apresentação nas seções 8 e 11 do edital. | CT-CNT-05 | Baixa | [#8](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/8) |
| 9 | A seção 5 do edital limita o trabalho a seis autores, mas não esclarece se o orientador está incluído nesse limite. | CT-CNT-05 | Baixa | [#9](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/9) |
| 10 | O encerramento das submissões e o início das avaliações estão previstos para a mesma data (09/11), sem esclarecimento dos horários. | CT-CNT-05, CT-CNT-07 | Baixa | [#10](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/10) |
| 11 | Problema relatado na abertura dos modelos de resumo no ambiente de Breno, sem confirmação da causa técnica. | Ocorrência de abertura que limitou a comparação no CT-CNT-03 | Média | [#11](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/11) |

### Ocorrência adicional documentada

| **Caso de teste** | **Inconsistência** | **Status** | **Issue** |
|---|---|---|---|
| CT-CNT-06 | Divergência entre a quantidade de palavras-chave exigida pelo edital e pelo modelo de Resumo Simples. | Reprovado | Não registrada |

A inconsistência do CT-CNT-06 foi documentada neste relatório e no documento de casos de teste.

Não foi criada uma nova Issue para essa ocorrência.

A quantidade de Issues registradas no GitHub permanece em 11.

### Classificação por severidade das Issues registradas

| **Severidade** | **Quantidade** |
|---|---:|
| Crítica | 0 |
| Alta | 0 |
| Média | 5 |
| Baixa | 6 |
| **Total** | **11** |

As classificações representam a avaliação realizada pelo grupo considerando o impacto das ocorrências identificadas.

Algumas ocorrências estão relacionadas à clareza e à padronização das informações do edital, enquanto outras afetam aspectos técnicos e de acessibilidade do site.

A classificação da Issue #11 foi mantida, embora sua causa técnica não tenha sido determinada.

---

## Evidências dos testes

As evidências foram organizadas nas respectivas Issues e nos diretórios de documentação do projeto.

| **Localização** | **Conteúdo** |
|---|---|
| Issues #1 a #3 | Registros dos defeitos encontrados durante os testes automatizados. |
| Issues #4 a #10 | Registros das inconsistências encontradas no edital. |
| Issue #11 | Registro da ocorrência relatada na abertura dos modelos de resumo. |
| `docs/07-evidencias/gabriel/` | 16 evidências dos testes manuais de navegação e documentos. |
| `docs/07-evidencias/Breno/` | Evidências dos testes manuais de consistência e documentos. |
| `docs/07-evidencias/Arthur S/` | Evidências dos testes de responsividade, compatibilidade, acessibilidade e validação HTML. |
| `evidencias/` | Diretório local destinado às evidências geradas pela automação. |

As Issues podem ser consultadas na aba [Issues do repositório](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues).

---

## Casos de teste não executados e bloqueados

Alguns casos de teste previstos no planejamento não foram executados ou ficaram bloqueados devido às condições encontradas durante o desenvolvimento do trabalho.

| **Grupo** | **Casos de teste** | **Status** | **Observação** |
|---|---|---|---|
| Login | CT-LOG-02 | Ignorado | Depende de credenciais válidas e configuração das variáveis de ambiente. |
| Login | CT-LOG-03 | Ignorado | A variável necessária para a execução não foi definida. A verificação manual de dados inválidos foi realizada separadamente. |
| Login | CT-LOG-04 | Não executado | Não houve execução individual conclusiva com usuário inexistente. |
| Login | CT-LOG-09 | Não executado | Depende de uma sessão autenticada. |
| Login | CT-LOG-10 | Não executado | A verificação individual de acesso às páginas internas não foi realizada. |
| Submissão | CT-SUB-01 a CT-SUB-08 e CT-SUB-14 a CT-SUB-32 | Bloqueados | Dependem do prazo, de acesso ao sistema real ou das condições de uma submissão real. O prazo encerrou e não foram criadas submissões de teste. |
| Submissão | CT-SUB-09 a CT-SUB-13 | Fora do escopo | Casos de submissão de Resumo Expandido. |

Os casos bloqueados ou não executados não foram classificados como reprovados, pois não houve execução suficiente para determinar seus resultados.

---

## Pontos verificados na análise

- **Edição do evento:** confirmada a numeração "XIV" e a correspondência dos documentos à edição de 2026, conforme os casos CT-CNT-01 e CT-DWN-04.

- **Categorias:** foram identificadas inconsistências entre as categorias apresentadas nas seções 3 e 4.1 do edital, registradas na Issue #4.

- **Prazo:** o CT-CNT-07 foi classificado como Reprovado na avaliação manual devido à falta de clareza do cronograma e à ausência de confirmação documental da prorrogação. A inconsistência referente aos horários está registrada na Issue #10.

- **Página do edital:** apresentou acesso, download e abertura adequados no ambiente com Google Chrome.

- **Modelos de resumo:** foram baixados e abertos corretamente no ambiente com Google Chrome. No ambiente utilizado por Breno, foram relatados problemas de abertura, registrados na Issue #11.

- **Downloads da página inicial e do menu Modelos:** o CT-DWN-05 foi aprovado mediante verificação manual complementar realizada em 03/12/2026, com duas capturas de tela adicionadas ao repositório.

- **Palavras-chave:** o CT-CNT-06 foi reprovado devido à divergência entre o edital, que estabelece até cinco palavras-chave, e o modelo de Resumo Simples, que estabelece de três a cinco palavras-chave.

- **Navegação:** os links das redes sociais e o retorno à página inicial foram verificados manualmente.

- **Tela de login:** apresentou campo de senha mascarado, validação dos campos, mensagens para dados inválidos e opção de recuperação de senha.

- **Acessibilidade:** foram identificados problemas relacionados à ausência de texto alternativo em imagem e à ausência de nomes acessíveis em links, registrados nas Issues #1 e #2. A verificação manual de contraste com Lighthouse foi aprovada.

- **Estrutura HTML:** foram identificados atributos de identificação duplicados, registrados na Issue #3, além de erros de marcação apontados pelo Nu HTML Checker.

- **Responsividade:** os testes automatizados nas larguras de 360, 768 e 1280 pixels apresentaram resultados satisfatórios. As verificações manuais em tablet e rotação do celular também foram aprovadas.

- **Compatibilidade:** a sequência de navegação foi aprovada nos navegadores Google Chrome, Mozilla Firefox, Microsoft Edge e Opera GX.

- **Desempenho:** o tempo de carregamento atendeu ao critério estabelecido no teste automatizado.

- **Segurança:** foi confirmado o redirecionamento do protocolo HTTP para HTTPS.

---

## Consolidação final dos resultados

Durante a revisão final da documentação, foram consolidados os seguintes casos de teste:

| **Caso de teste** | **Status anterior** | **Status final** | **Justificativa** |
|---|---|---|---|
| CT-DWN-05 | Em análise | Aprovado | Verificação manual complementar e inclusão de duas evidências. |
| CT-CNT-06 | Em análise | Reprovado | Divergência entre as regras de palavras-chave do edital e do modelo de Resumo Simples. |
| CT-CNT-07 | Verificado com ressalva | Reprovado | Falta de clareza do cronograma e ausência de confirmação documental da prorrogação. |

Após a consolidação, nenhum caso de teste permaneceu classificado como Em análise ou Verificado com ressalva.

Os resultados das execuções automatizadas foram preservados.

Não foram criadas novas Issues durante a consolidação final.

A Issue #11 permanece aberta como registro da ocorrência relatada, sem investigação complementar.

---

## Limitações da execução

As seguintes limitações foram consideradas no encerramento do trabalho:

- Ausência de credenciais válidas para execução dos testes de autenticação completa.
- Encerramento do prazo de submissão dos trabalhos.
- Ausência de ambiente de testes autorizado para realização de submissões fictícias.
- Casos relacionados ao Resumo Expandido fora do escopo escolhido pelo grupo.
- Execução automatizada realizada exclusivamente no Google Chrome.
- Compatibilidade com Firefox, Edge e Opera GX avaliada manualmente.
- Ausência de confirmação da causa técnica da ocorrência registrada na Issue #11.
- Ausência de comparação adicional de URLs ou hashes no CT-DWN-05.
- Ausência de confirmação documental da prorrogação mencionada no CT-CNT-07.

As limitações foram registradas para preservar a transparência dos resultados e evitar conclusões sobre funcionalidades que não puderam ser avaliadas integralmente.

---

## Conclusão

A execução dos testes automatizados e manuais permitiu avaliar diferentes aspectos da qualidade do site oficial do XIV SIPE FADERGS 2026, incluindo navegação, acessibilidade, consistência das informações, downloads, login, responsividade, compatibilidade, desempenho, segurança e estrutura HTML.

Foram documentados 11 cenários de teste, abrangendo 80 casos de teste.

Na consolidação final, foram registrados 35 casos aprovados, oito reprovados, dois ignorados, três não executados, 27 bloqueados e cinco fora do escopo.

Na execução automatizada utilizando Google Chrome, foram realizadas 31 execuções, correspondentes a 29 casos de teste automatizados, das quais 25 foram aprovadas, três foram reprovadas e três foram ignoradas.

A repetição da suíte em outro computador apresentou os mesmos resultados, demonstrando consistência entre as duas rodadas de execução automatizada.

As três reprovações automatizadas estão relacionadas a problemas de acessibilidade e estrutura HTML, demonstrando a existência de pontos que podem ser corrigidos para melhorar a utilização do site.

Os testes manuais complementaram os resultados da automação, permitindo identificar inconsistências nas informações do edital, problemas de redação, ambiguidades e divergências nas regras apresentadas aos participantes.

O CT-CNT-06 foi reprovado devido à diferença entre a quantidade de palavras-chave estabelecida pelo edital e pelo modelo de Resumo Simples.

O CT-CNT-07 foi reprovado na avaliação manual devido à falta de clareza do cronograma e às limitações na confirmação documental da prorrogação.

Em relação aos downloads, todos os documentos foram baixados e abertos corretamente no ambiente que utilizava Google Chrome.

A verificação complementar do CT-DWN-05 foi aprovada, com duas novas evidências adicionadas ao repositório.

A ocorrência relatada na abertura dos modelos de resumo no ambiente utilizado por Breno permanece registrada na Issue #11, sem confirmação da causa técnica.

Ao todo, foram registradas 11 ocorrências no GitHub, sendo cinco classificadas com severidade média e seis com severidade baixa.

A inconsistência identificada no CT-CNT-06 também foi documentada neste relatório, sem abertura de uma nova Issue.

Na rodada manual de Arthur, foram aprovadas as verificações de tablet, rotação do celular, contraste e navegação nos navegadores Chrome, Firefox, Edge e Opera GX.

A validação do HTML da página inicial foi reprovada devido aos problemas de marcação identificados.

Os casos de submissão aplicáveis ficaram bloqueados devido às limitações de acesso e ao encerramento do prazo. Os casos CT-SUB-09 a CT-SUB-13 permaneceram fora do escopo.

De maneira geral, as principais funcionalidades avaliadas apresentaram resultados satisfatórios, embora existam pontos que necessitam de correção para melhorar a acessibilidade, a clareza das informações e a experiência dos usuários.

A combinação entre testes automatizados e manuais demonstrou a importância da utilização de diferentes estratégias de teste, permitindo identificar problemas que poderiam passar despercebidos caso fosse utilizada apenas uma forma de avaliação.

A etapa de testes foi encerrada considerando o escopo definido, os resultados obtidos, as evidências disponíveis e as limitações documentadas ao longo do projeto.
