# 04 - Relatório de execução;

## Informações gerais

| **Item**            | **Valor**                                                                                                                                             |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Data de execução    | 27/11/2026                                                                                                                                            |
| Executado por       | Gabriel Cardoso Possamai                                                                                                                              |
| Navegador           | Google Chrome, modo sem janela (versão: 157.0.8103.79)                                                                                                |
| Sistema operacional | Windows                                                                                                                                               |
| Forma de execução   | Automatizada (Java 17+, Maven, JUnit 5, Selenium), no IntelliJ IDEA, e manual para os casos de consistência, downloads e login                        |
| Visão do site       | Visitante (sem login)                                                                                                                                 |
| Reexecução          | 01/12/2026, em outro computador (Windows, Chrome versão 158.0.8127.38): resultado idêntico ao de 27/11, com 31 execuções, 3 reprovadas e 3 ignoradas. |

## Resumo da execução automatizada (Chrome);

| **Status** | **Execuções** |
| ---------- | ------------- |
| Aprovado   | 25            |
| Reprovado  | 3             |
| Ignorado   | 3             |
| **Total**  | **31**        |

O CT-RSP-01 roda três vezes (360, 768 e 1280 px), por isso são 31 execuções para 29 casos de teste. Os 3 ignorados dependem de variáveis de ambiente ou de uma condição do site (veja a tabela).

## Resultado por caso (automatizado);

| **ID**              | **Resultado obtido**                                                                                                  | **Status** | **Evidência**     | **Issue** |
| ------------------- | --------------------------------------------------------------------------------------------------------------------- | ---------- | ----------------- | --------- |
| CT-ACE-01           | Teclado alcança os elementos da página                                                                                | Aprovado   | —                 | —         |
| CT-ACE-02           | Imagem sem atributo alt: banner_xiv_sipe.png                                                                          | Reprovado  | Anexo na Issue #1 | #1        |
| CT-ACE-04           | Links sem texto, aria-label ou title: redes sociais (Twitter, Facebook, LinkedIn, Instagram) e botão "voltar ao topo" | Reprovado  | Anexo na Issue #2 | #2        |
| CT-CNT-01           | Numeração "XIV" consistente                                                                                           | Aprovado   | —                 | —         |
| CT-CNT-02           | Datas 23 a 27 de novembro presentes                                                                                   | Aprovado   | —                 | —         |
| CT-CNT-04           | Edital acessível (texto ou PDF)                                                                                       | Aprovado   | —                 | —         |
| CT-CNT-07           | Nenhuma das datas (09/11 e 15/11) aparece no texto da home e do edital; teste ignorado                                | Ignorado   | —                 | —         |
| CT-CNT-08           | PDF "Saiba mais" abre e é um PDF válido                                                                               | Aprovado   | —                 | —         |
| CT-DES-01           | Carregamento abaixo de 3 s                                                                                            | Aprovado   | —                 | —         |
| CT-DWN-01           | Modelo de Resumo Simples baixa e é .docx válido                                                                       | Aprovado   | —                 | —         |
| CT-DWN-02           | Modelo de Resumo Expandido baixa e é .docx válido                                                                     | Aprovado   | —                 | —         |
| CT-DWN-03           | Modelo de Pôster baixa e é .pptx válido                                                                               | Aprovado   | —                 | —         |
| CT-HTM-01           | IDs repetidos: navbarDropdown e sobre                                                                                 | Reprovado  | Anexo na Issue #3 | #3        |
| CT-LOG-01           | Tela de login abre, com campo de senha                                                                                | Aprovado   | —                 | —         |
| CT-LOG-02           | Variável SIPE_EMAIL não definida (login válido não executado)                                                         | Ignorado   | —                 | —         |
| CT-LOG-03           | Variável SIPE_TENTAR_LOGIN_INVALIDO não definida                                                                      | Ignorado   | —                 | —         |
| CT-LOG-05           | Campos vazios são validados                                                                                           | Aprovado   | —                 | —         |
| CT-LOG-06           | E-mail inválido não é aceito                                                                                          | Aprovado   | —                 | —         |
| CT-LOG-07           | Senha mascarada (type=password)                                                                                       | Aprovado   | —                 | —         |
| CT-NAV-01           | Página inicial carrega, com "XIV SIPE"                                                                                | Aprovado   | —                 | —         |
| CT-NAV-02           | Menu Início                                                                                                           | Aprovado   | —                 | —         |
| CT-NAV-03           | Menu Edital                                                                                                           | Aprovado   | —                 | —         |
| CT-NAV-04           | Menu Local                                                                                                            | Aprovado   | —                 | —         |
| CT-NAV-05           | Menu Contatos                                                                                                         | Aprovado   | —                 | —         |
| CT-NAV-06           | Edições anteriores 2022, 2023 e 2024 abrem                                                                            | Aprovado   | —                 | —         |
| CT-NAV-09           | Página inexistente retorna 404 sem erro técnico                                                                       | Aprovado   | —                 | —         |
| CT-RSP-01 (1280 px) | Sem rolagem horizontal                                                                                                | Aprovado   | —                 | —         |
| CT-RSP-01 (360 px)  | Sem rolagem horizontal                                                                                                | Aprovado   | —                 | —         |
| CT-RSP-01 (768 px)  | Sem rolagem horizontal                                                                                                | Aprovado   | —                 | —         |
| CT-RSP-02           | Menu acessível em tela pequena                                                                                        | Aprovado   | —                 | —         |
| CT-SEG-01           | HTTP redireciona para HTTPS                                                                                           | Aprovado   | —                 | —         |

As evidências das três reprovações automatizadas estão anexadas nas Issues #1, #2 e #3. Os demais casos foram aprovados, e a execução pode ser reproduzida com `mvn test`, que gera os prints na pasta evidencias/ (não versionada).

## Resultados dos testes manuais

### Testes de navegação e documentos — Gabriel Cardoso Possamai

As evidências destes testes estão armazenadas em `docs/07-evidencias/gabriel/`, com arquivos numerados de 1 a 14.

| **ID** | **Resultado obtido** | **Status** | **Evidências** |
|---|---|---|---|
| CT-NAV-07 | Verificação do retorno à página inicial por meio do logotipo ou título do evento. | Aprovado* | Arquivo 1 |
| CT-NAV-08 | Verificação dos links das redes sociais: Instagram, LinkedIn, Facebook e X (Twitter). | Aprovado* | Arquivos 2 a 6 |
| CT-DWN-04 | Edital e modelos de pôster, Resumo Simples e Resumo Expandido baixados e abertos da forma correta. Os links direcionaram para os arquivos e locais corretos. | Aprovado | Arquivos 7 a 10 |
| CT-DWN-05 | Edital, modelo de Resumo Simples, modelo de Resumo Expandido e modelo de pôster correspondem todos à edição de 2026 (XIV SIPE FADERGS 2026). | Aprovado | Arquivos 11 a 14 |

\* Os resultados de navegação devem corresponder ao que está demonstrado nas capturas de tela.  

#### Relação das evidências — Gabriel

| **Nº** | **Arquivo** | **Descrição** |
|---:|---|---|
| 1 | `1-CT-NAV-07 INICIO.png` | Retorno à página inicial pelo logotipo ou título. |
| 2 | `2-CT-NAV-08 INSTA.png` | Destino do link do Instagram. |
| 3 | `3-CT-NAV-08 LINK.png` | Destino do link do LinkedIn. |
| 4 | `4-CT-NAV-08 FACE.png` | Destino do link do Facebook. |
| 5 | `5-CT-NAV-08 X.png` | Destino do link do X (Twitter). |
| 6 | `6-CT-NAV-08 ICONES.png` | Registro dos ícones de redes sociais disponíveis no site. |
| 7 | `7-CT-DWN-04 EDITAL.png` | Download e abertura do edital. |
| 8 | `8-CT-DWN-04 POSTER.png` | Download e abertura do modelo de pôster. |
| 9 | `9-CT-DWN-04 RESUMO EXPANDIDO.png` | Download e abertura do modelo de Resumo Expandido. |
| 10 | `10-CT-DWN-04 RESUMO SIMPLES.png` | Download e abertura do modelo de Resumo Simples. |
| 11 | `11-CT-DWN-05 EDITAL.png` | Verificação da edição no edital. |
| 12 | `12-CT-DWN-05 RESUMO SIMPLES.png` | Verificação da edição no modelo de Resumo Simples. |
| 13 | `13-CT-DWN-05 RESUMO EXPANDIDO.png` | Verificação da edição no modelo de Resumo Expandido. |
| 14 | `14-CT-DWN-05 POSTER.png` | Verificação da edição no modelo de pôster. |

### Testes manuais — Breno Paiva Pinter

#### Teste de consistência: Reprovado — Breno Paiva Pinter;

| **ID**    | **Resultado obtido**                                                                                                                                                                                    | **Status**               | **Defeito**  |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ | ------------ |
| CT-CNT-03 | Exigências do edital conferidas. As exigências correspondentes no modelo não puderam ser comparadas, pois os modelos não abrem. As categorias estão com nomes diferentes entre o §3 e o §4.1 do edital. | Reprovado                | #4, #5       |
| CT-CNT-05 | Trecho do edital analisado, com 6 erros de escrita e clareza. O trecho analisado do modelo não pôde ser verificado, pois o arquivo não abre.                                                            | Reprovado                | #4, #6 a #11 |
| CT-CNT-06 | Verificação dos links presentes nos documentos, com 2 erros registrados.                                                                                                                                | Reprovado                | —            |
| CT-CNT-07 | Datas conferidas manualmente no cronograma do edital. As submissões encerram em 09/11 e o período de avaliação começa em 09/11.                                                                         | Verificado, com ressalva | #11          |

#### Teste de downloads — Breno Paiva Pinter;

| **ID**    | **Resultado obtido**                                                                                                  | **Status** | **Defeito** |
| --------- | --------------------------------------------------------------------------------------------------------------------- | ---------- | ----------- |
| CT-DWN-04 | Os modelos de Resumo Simples e Resumo Expandido (.docx) são baixados normalmente, mas não abrem em nenhum aplicativo. | Reprovado  | #4          |

Observação: CT-DWN-01 e CT-DWN-02 (automatizados) aprovam esses mesmos arquivos porque conferem apenas se o download ocorre e se o formato é um .docx válido. A abertura manual mostrou que os arquivos não podem ser usados. O teste automatizado não detecta esse problema.

#### Teste de login: Aprovado — Breno Paiva Pinter

| **#** | **Passo**                                               | **Status** |
| ----- | ------------------------------------------------------- | ---------- |
| 1     | Acessar a área de login                                 | Aprovado   |
| 2     | Verificar se os campos estão funcionando                | Aprovado   |
| 3     | Conferir as mensagens apresentadas para dados inválidos | Aprovado   |
| 4     | Verificar se existe opção de recuperação de senha       | Aprovado   |
| 5     | Conferir se os botões e links funcionam                 | Aprovado   |

- Mensagem exibida para dados inválidos: "Usuário não foi encontrado! Verifique seu cpf/email e senha."
- Opção de recuperação de senha disponível: "Esqueci minha senha..."

## Defeitos encontrados

| **#** | **Defeito**                                                                                                                                                                                                                                                                                                 | **Caso**             | **Severidade** | **Issue** |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | -------------- | --------- |
| 1     | O banner principal da home não tem texto alternativo (alt).                                                                                                                                                                                                                                                 | CT-ACE-02            | Média          | #1        |
| 2     | Links só com ícone (redes sociais e "voltar ao topo") não têm nome acessível.                                                                                                                                                                                                                               | CT-ACE-04            | Média          | #2        |
| 3     | IDs repetidos no HTML (navbarDropdown 2x e sobre 3x); o menu "Edições Anteriores" aponta, por aria-labelledby, para o botão do menu "Modelos".                                                                                                                                                              | CT-HTM-01            | Baixa          | #3        |
| 4     | Os modelos de Resumo Simples e Resumo Expandido (.docx) baixam, mas não abrem em nenhum aplicativo, o que impede a submissão conforme o edital.                                                                                                                                                             | CT-DWN-04, CT-CNT-03 | Alta           | a abrir   |
| 5     | Categorias com nomes diferentes (§4.1). O §3 define Pesquisa científica, Extensão universitária e Ensino e práticas pedagógicas, mas o §4.1 cita "Projeto Científico, Projeto Aplicado e Projeto de Extensão". Ensino e práticas pedagógicas fica sem menção, e não fica claro se pode usar resumo simples. | CT-CNT-03            | Média          | a abrir   |
| 6     | Contradição entre as seções 7 e 8. A seção 7 diz que os trabalhos "aprovados" serão apresentados oralmente, e a seção 8 diz que a aprovação não garante a seleção. A seção 7 deveria falar em "trabalhos selecionados".                                                                                     | CT-CNT-05            | Média          | a abrir   |
| 7     | Cronograma: "Envio das apresentações em PDF pelos trabalhos selecionados". Quem envia são os autores, então o correto seria "pelos(as) autores(as) dos trabalhos selecionados".                                                                                                                             | CT-CNT-05            | Baixa          | a abrir   |
| 8     | Flexão de gênero inconsistente. O edital usa "O(a) orientador(a)", mas também "Os autores(as)" nas seções 7, 9 e 14. O paralelo seria "Os(As) autores(as)".                                                                                                                                                 | CT-CNT-05            | Baixa          | a abrir   |
| 9     | Repetição. A frase sobre apresentação por "um(a) ou até dois(duas) autores(as)" aparece quase igual nas seções 8 e 11. Dá para manter só na 8 e remeter a ela na 11.                                                                                                                                        | CT-CNT-05            | Baixa          | a abrir   |
| 10    | Ambiguidade (seção 5). O edital limita o trabalho a "até seis autores(as)" e diz que o orientador "poderá integrar a lista", sem deixar claro se ele conta dentro desses seis.                                                                                                                              | CT-CNT-05            | Baixa          | a abrir   |
| 11    | Datas sobrepostas (cronograma). As submissões encerram em 09/11 e o período de avaliação começa em 09/11. Vale deixar claro que o prazo vai até o fim do dia 09/11.                                                                                                                                         | CT-CNT-05, CT-CNT-07 | Baixa          | a abrir   |

## Casos ainda não executados (manuais)

| **Grupo**       | **Casos**             | **Observação**                                                                                               |
| --------------- | --------------------- | ------------------------------------------------------------------------------------------------------------ |
| Navegação       | CT-NAV-07, CT-NAV-08  | Título volta ao início; links de redes sociais abrem os perfis corretos.                                     |
| Login           | CT-LOG-02 e CT-LOG-03 | Exigem conta própria.                                                                                        |
| Responsividade  | CT-RSP-03, CT-RSP-04  | Tablet e rotação do celular.                                                                                 |
| Compatibilidade | CT-CMP-01, 02, 03     | Repetir a suíte em Firefox e Edge (-Dbrowser=firefox e -Dbrowser=edge).                                      |
| Qualidade       | CT-ACE-03, CT-HTM-02  | Lighthouse e validador W3C.                                                                                  |
| Submissão       | CT-SUB-01 a 32        | Bloqueado: o prazo de submissão do SIPE já encerrou e não foram criadas submissões de teste no sistema real. |

## Pontos verificados na análise

- **Edição do evento:** confirmada a numeração "XIV" (CT-CNT-01 aprovado).
- **Categorias:** a home segue o §3 do edital, mas o modelo de Resumo Simples e o §4.1 usam outros nomes (defeito #5).
- **Prazo:** o teste automático foi ignorado, porque as datas não aparecem no texto da home. A verificação manual no edital encontrou sobreposição em 09/11 (defeito #11).
- **Página do edital:** acessível (CT-CNT-04 aprovado).
- **Modelos de resumo:** baixam, mas não abrem (defeito #4).
- **Tela de login:** o botão "Entrar" leva à tela de login, com campo de senha mascarado e validação de campos (CT-LOG-01, 05, 06 e 07 aprovados). O teste manual de login também foi aprovado.

## Conclusão

Na execução automatizada em Chrome, 25 de 31 execuções foram aprovadas, 3 foram reprovadas e 3 foram ignoradas por dependerem de credenciais ou de uma condição do site.

As três reprovações automatizadas são defeitos reais de acessibilidade e de marcação HTML, todos corrigíveis sem alterar a regra de negócio.

Nos testes manuais, o teste de login foi aprovado, mas o teste de consistência foi reprovado. O defeito mais grave é que os modelos de Resumo Simples e Resumo Expandido não abrem, o que impede a elaboração do trabalho e a submissão conforme o edital. O edital também tem inconsistências de categorias, contradição entre as seções 7 e 8 e problemas de redação e de datas.

Navegação, consistência de edição, validação do login, responsividade, HTTPS e tempo de carregamento atenderam ao esperado. Restam alguns testes manuais e a repetição da suíte em Firefox e Edge. Os casos de submissão ficaram bloqueados, por se tratar de um sistema real e com prazo encerrado.
