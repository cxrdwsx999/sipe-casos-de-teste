# 03 — Casos de Teste  

Modalidade escolhida pelo grupo: **Resumo simples** (350 a 500 palavras, até 5 palavras-chave, .docx, apresentação oral de 5 minutos).
Os casos do Resumo expandido (CT-SUB-09 a 13) ficam como `Fora do escopo`.

**Status possíveis** — `Não executado` · `Aprovado` · `Reprovado` · `Ignorado` · `Em análise` · `Verificado com ressalva` · `Bloqueado` · `Fora do escopo`.

A prioridade é alta (A), média (M) ou baixa (B). Os resultados constam no [relatório de execução](04-relatorio-execucao.md).

No Chrome, a automação registrou **25 execuções aprovadas, 3 reprovadas e 3 ignoradas**, totalizando **31 execuções** para 29 casos.

O CT-RSP-01 foi aprovado em 360, 768 e 1280 px.

O CT-CNT-07 foi ignorado na automação e posteriormente classificado como Reprovado na avaliação manual.

---

## Cenários de Teste

Os cenários de teste foram definidos com base nos requisitos funcionais (RF) e não funcionais (RNF) do site oficial do XIV SIPE FADERGS 2026, além de verificações complementares.

Cada cenário representa uma funcionalidade ou característica de qualidade a ser avaliada, agrupando os casos de teste relacionados e permitindo a rastreabilidade entre requisitos, casos de teste e resultados.

| ID | Cenário de teste | Requisito | Objetivo | Casos de teste associados |
|---|---|---|---|---|
| CEN-01 | Navegação | RF01 | Validar menus, links, páginas internas, redes sociais e tratamento de páginas inexistentes | CT-NAV-01 a CT-NAV-09 |
| CEN-02 | Download de documentos | RF02 | Verificar o download, a abertura, o formato e o conteúdo dos modelos oficiais | CT-DWN-01 a CT-DWN-05 |
| CEN-03 | Consistência de conteúdo | RNF04 | Verificar a coerência das informações entre o site, o edital e os modelos disponibilizados | CT-CNT-01 a CT-CNT-08 |
| CEN-04 | Login e autenticação | RF03 | Validar credenciais, campos obrigatórios, recuperação de senha e controle de sessão | CT-LOG-01 a CT-LOG-10 |
| CEN-05 | Submissão de trabalhos | RF04 a RF12, RF14 | Validar categorias, modalidades, limites de palavras, formatos de arquivos, prazos e regras de submissão | CT-SUB-01 a CT-SUB-32 |
| CEN-06 | Responsividade | RNF01 | Verificar a adaptação do site a diferentes resoluções e orientações de tela | CT-RSP-01 a CT-RSP-04 |
| CEN-07 | Compatibilidade | RNF02 | Verificar o funcionamento do site nos navegadores Chrome, Firefox, Edge e Opera GX | CT-CMP-01 a CT-CMP-04 |
| CEN-08 | Desempenho | RNF03 | Avaliar o tempo de carregamento da página inicial | CT-DES-01 |
| CEN-09 | Acessibilidade | RNF05 | Verificar navegação por teclado, textos alternativos, contraste de cores e nomes acessíveis | CT-ACE-01 a CT-ACE-04 |
| CEN-10 | Validação HTML | RNF05 | Verificar a validade da estrutura HTML e a ausência de identificadores duplicados | CT-HTM-01 a CT-HTM-02 |
| CEN-11 | Segurança | — | Verificar o uso do protocolo HTTPS e o redirecionamento de HTTP para HTTPS | CT-SEG-01 |

### Distribuição dos casos por cenário

| Cenário | Quantidade de casos planejados |
|---|---:|
| CEN-01 — Navegação | 9 |
| CEN-02 — Download de documentos | 5 |
| CEN-03 — Consistência de conteúdo | 8 |
| CEN-04 — Login e autenticação | 10 |
| CEN-05 — Submissão de trabalhos | 32 |
| CEN-06 — Responsividade | 4 |
| CEN-07 — Compatibilidade | 4 |
| CEN-08 — Desempenho | 1 |
| CEN-09 — Acessibilidade | 4 |
| CEN-10 — Validação HTML | 2 |
| CEN-11 — Segurança | 1 |
| **Total** | **80** |

### Cobertura e restrições dos cenários

Foram definidos **11 cenários de teste**, abrangendo **80 casos de teste documentados**, dos quais 5 estão fora do escopo em razão da modalidade escolhida pelo grupo.

- Os cenários contemplam testes manuais e automatizados.
- Os casos de submissão que dependem de acesso à plataforma real ou do envio de trabalhos permanecem bloqueados.
- Os casos CT-SUB-09 a CT-SUB-13 permanecem fora do escopo, considerando que a modalidade escolhida pelo grupo foi Resumo Simples.
- A inclusão de um caso em um cenário não significa que ele tenha sido executado ou aprovado.
- A cobertura de compatibilidade inclui o Opera GX como verificação adicional ao RNF02.
- Os resultados individuais, as limitações de execução e as evidências estão disponíveis no [relatório de execução](04-relatorio-execucao.md).

---

## Navegação (RF01)

| ID | Req. | Objetivo | Passos | Resultado esperado | Prio. | Status |
|---|---|---|---|---|---|---|
| CT-NAV-01 | RF01 | Abrir a página inicial | Acessar a URL do SIPE | Página carrega com banner, título "XIV SIPE FADERGS 2026" e menu | A | Aprovado |
| CT-NAV-02 | RF01 | Menu: Início | Clicar em "Início" | Retorna à página inicial | A | Aprovado |
| CT-NAV-03 | RF01 | Menu: Edital | Clicar em "Edital" | Abre o edital com o conteúdo legível | A | Aprovado |
| CT-NAV-04 | RF01 | Menu: Local | Clicar em "Local" | Exibe informações do local (FADERGS, Porto Alegre) | M | Aprovado |
| CT-NAV-05 | RF01 | Menu: Contatos | Clicar em "Contatos" | Exibe meios de contato válidos | M | Aprovado |
| CT-NAV-06 | RF01 | Edições anteriores | Abrir SIPE 2022, 2023 e 2024 | Cada página abre sem erro | M | Aprovado |
| CT-NAV-07 | RF01 | Título retorna ao início | Em qualquer página, clicar no título do evento | Volta à página inicial | B | Aprovado |
| CT-NAV-08 | RF01 | Links de redes sociais | Clicar nos ícones do topo | Abrem os perfis corretos (nova aba) | B | Aprovado |
| CT-NAV-09 | RF01 | Página inexistente | Acessar `/fadergs/sipe/xyz.php` | Mensagem de erro amigável (404), sem exibir erro técnico do servidor | M | Aprovado |

---

## Downloads (RF02)

| ID | Req. | Objetivo | Passos | Resultado esperado | Prio. | Status |
|---|---|---|---|---|---|---|
| CT-DWN-01 | RF02 | Baixar modelo de Resumo Simples | Menu Modelos > Resumo Simples | Baixa .docx que abre no Word | A | Aprovado |
| CT-DWN-02 | RF02 | Baixar modelo de Resumo Expandido | Menu Modelos > Resumo Expandido | Baixa .docx que abre no Word | A | Aprovado |
| CT-DWN-03 | RF02 | Baixar modelo de Pôster | Menu Modelos > Pôster | Baixa .pptx que abre no PowerPoint | A | Aprovado |
| CT-DWN-04 | RF02 | Conteúdo dos modelos é de 2026 | Abrir os 3 arquivos | Mostram XIV SIPE / 2026, sem referência a edição anterior | M | Aprovado |
| CT-DWN-05 | RF02 | Botões "Baixar o modelo" da página inicial | Clicar nos 3 botões da seção Modelos | Mesmo arquivo do menu | B | Aprovado |

---

## Consistência de conteúdo (RNF04)

| ID | Req. | Objetivo | Passos | Resultado esperado | Prio. | Status |
|---|---|---|---|---|---|---|
| CT-CNT-01 | RNF04 | Numeração da edição | Comparar site, edital e Anais | Todos usam "XIV" | M | Aprovado |
| CT-CNT-02 | RNF04 | Datas do evento | Comparar site, edital e página Local | 23 a 27/11/2026 em todos | A | Aprovado |
| CT-CNT-03 | RNF04 | Categorias: edital §3 × edital §4.1 × modelo de resumo simples | Comparar os três textos | Mesmos nomes de categoria nos três | M | Reprovado ([#4](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/4)) |
| CT-CNT-04 | RNF04 | Edital acessível | Abrir `edital.php` | Texto do edital ou PDF visível e baixável | A | Aprovado |
| CT-CNT-05 | RNF04 | Ortografia e links quebrados | Revisar todas as páginas | Sem erros de texto nem links quebrados | B | Reprovado ([#5](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/5), [#6](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/6), [#7](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/7), [#8](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/8), [#9](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/9), [#10](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/10)) |
| CT-CNT-06 | RNF04 | Palavras-chave: edital × modelo | Comparar edital §4.1 ("até cinco") e modelo ("de três a cinco") | Mesma regra nos dois | M | Reprovado |
| CT-CNT-07 | RNF04 | Prazo de encerramento: edital × site × comunicado | Comparar §13 do edital (09/11), site, e-mail ou comunicado de prorrogação (15/11) | Mesma data em todos; edital atualizado | A | Reprovado ([#10](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/10)) |
| CT-CNT-08 | RNF04 | PDF "Saiba mais" da home abre | Rolar a home até "SAIBA MAIS" e abrir o PDF incorporado | PDF carrega e é legível | M | Aprovado |

---

## Login (RF03)

| ID | Req. | Objetivo | Passos | Dados | Resultado esperado | Prio. | Status |
|---|---|---|---|---|---|---|---|
| CT-LOG-01 | RF03 | Abrir a tela de login | Clicar em "Entrar" | — | Tela de login carrega sem erro | A | Aprovado |
| CT-LOG-02 | RF03 | Login válido | Preencher e enviar | Conta própria do testador | Acessa a área logada | A | Ignorado |
| CT-LOG-03 | RF03 | Senha incorreta | Preencher e enviar | Usuário válido + senha errada | Mensagem de erro; não entra | A | Ignorado |
| CT-LOG-04 | RF03 | Usuário inexistente | Preencher e enviar | E-mail não cadastrado | Mensagem de erro genérica; não entra | M | Não executado |
| CT-LOG-05 | RF03 | Campos vazios | Enviar sem preencher | vazio | Validação de campo obrigatório | A | Aprovado |
| CT-LOG-06 | RF03 | E-mail em formato inválido | Preencher e enviar | `abc`, `abc@`, `@x.com` | Validação de formato | M | Aprovado |
| CT-LOG-07 | RF03 | Senha mascarada | Digitar a senha | qualquer | Caracteres ocultos | M | Aprovado |
| CT-LOG-08 | RF03 | Recuperar senha (exploratório) | Procurar a opção | — | Existe fluxo de recuperação | M | Aprovado |
| CT-LOG-09 | RF03 | Sair da conta (exploratório) | Clicar em sair, depois no botão voltar do navegador | — | Sessão encerrada; área logada não reabre | M | Não executado |
| CT-LOG-10 | RF03 | Páginas internas sem login | Acessar URL interna sem estar logado | — | Redireciona para o login | M | Não executado |

---

## Submissão (RF04 a RF12 e RF14)

> Casos que enviam arquivo ao sistema só devem ser executados com o **trabalho real** do grupo ou em ambiente de teste autorizado. Caso contrário, marcar como `Bloqueado`.
>
> A classe `GeradorDocxLimites` (`mvn test-compile exec:java`) gera os arquivos de valor limite em `tools/saida/`.

| ID | Req. | Técnica | Objetivo | Dados | Resultado esperado | Prio. | Status |
|---|---|---|---|---|---|---|---|
| CT-SUB-01 | RF04 | Partição | Categorias disponíveis | — | Exatamente 3: Pesquisa científica, Extensão universitária, Ensino e práticas pedagógicas | A | Bloqueado |
| CT-SUB-02 | RF05 | Partição | Modalidades disponíveis | — | Exatamente 2: Resumo simples e Resumo expandido | A | Bloqueado |
| CT-SUB-03 | RF06 | Valor limite | Resumo simples com 349 palavras | .docx com 349 palavras | Rejeitado ou alertado | A | Bloqueado |
| CT-SUB-04 | RF06 | Valor limite | Resumo simples com 350 palavras | .docx com 350 palavras | Aceito | A | Bloqueado |
| CT-SUB-05 | RF06 | Valor limite | Resumo simples com 500 palavras | .docx com 500 palavras | Aceito | A | Bloqueado |
| CT-SUB-06 | RF06 | Valor limite | Resumo simples com 501 palavras | .docx com 501 palavras | Rejeitado ou alertado | A | Bloqueado |
| CT-SUB-07 | RF06 | Valor limite | 5 palavras-chave | 5 palavras | Aceito | A | Bloqueado |
| CT-SUB-08 | RF06 | Valor limite | 6 palavras-chave | 6 palavras | Rejeitado ou alertado | A | Bloqueado |
| CT-SUB-09 | RF07 | Valor limite | Expandido com 3 páginas | .docx de 3 páginas | Rejeitado ou alertado | A | Fora do escopo |
| CT-SUB-10 | RF07 | Valor limite | Expandido com 4 páginas | .docx de 4 páginas | Aceito | A | Fora do escopo |
| CT-SUB-11 | RF07 | Valor limite | Expandido com 6 páginas | .docx de 6 páginas | Aceito | A | Fora do escopo |
| CT-SUB-12 | RF07 | Valor limite | Expandido com 7 páginas | .docx de 7 páginas | Rejeitado ou alertado | A | Fora do escopo |
| CT-SUB-13 | RF07 | Valor limite | Resumo com 250 e 251 palavras | 250 / 251 palavras | 250 aceito; 251 rejeitado ou alertado | M | Fora do escopo |
| CT-SUB-14 | RF08 | Valor limite | 6 autores / 7 autores | 6 / 7 nomes | 6 aceito; 7 bloqueado | A | Bloqueado |
| CT-SUB-15 | RF06/07 | Partição | Arquivo que não é .docx | .pdf, .txt, .jpg | Rejeitado com mensagem clara | A | Bloqueado |
| CT-SUB-16 | RF06/07 | Exploratório | Arquivo vazio e arquivo muito grande | 0 KB; > 20 MB | Rejeitado com mensagem clara | M | Bloqueado |
| CT-SUB-17 | RF04/05 | Tab. decisão | Enviar sem categoria ou sem modalidade | campos vazios | Validação de campo obrigatório | A | Bloqueado |
| CT-SUB-18 | RF09 | Tab. decisão | Submissão após o encerramento do prazo | Executar somente após o prazo | Envio bloqueado com aviso de prazo encerrado | A | Bloqueado |
| CT-SUB-19 | RF09 | Tab. decisão | Submissão antes de 16/10/2026 | (não executável hoje) | Envio bloqueado | B | Bloqueado |
| CT-SUB-20 | RF10 | Partição | Enviar dois trabalhos pelo mesmo autor | 2 trabalhos reais | Ambos registrados | M | Bloqueado |
| CT-SUB-21 | RF11 | Exploratório | E-mail de confirmação | submissão real | Recebe confirmação no e-mail informado | M | Bloqueado |
| CT-SUB-22 | — | Exploratório | Editar/excluir submissão antes do prazo | submissão real | Edital não prevê; registrar comportamento | M | Bloqueado |
| CT-SUB-23 | RF14 | Partição | Ausência de cobrança | fluxo completo | Nenhuma tela pede pagamento | B | Bloqueado |
| CT-SUB-24 | RF06 | Partição | Usar o modelo oficial de Resumo Simples | Baixar o modelo (CT-DWN-01), preencher e enviar | Aceito sem pedir adequação de formatação | A | Bloqueado |
| CT-SUB-25 | RF06 | Partição | Resumo simples enviado na categoria correta | Escolher cada uma das 3 categorias em submissões reais do grupo | Sistema aceita a modalidade em todas as categorias do §3 (ver inconsistência com §4.1, CT-CNT-03) | A | Bloqueado |
| CT-SUB-26 | RF06 | Valor limite | Palavras-chave: 2, 3, 5 e 6 (modelo diz "de três a cinco"; edital diz "até cinco") | 2 / 3 / 5 / 6 palavras | 2 alerta ou aceito (registrar); 3 e 5 aceitos; 6 rejeitado ou alertado | A | Bloqueado |
| CT-SUB-27 | RF06 | Exploratório | Contagem de palavras: com ou sem título, referências e palavras-chave | Texto de 350 palavras + título e palavras-chave | Registrar como o sistema conta (edital não especifica) | M | Bloqueado |
| CT-SUB-28 | RF12 | Exploratório | Envio da apresentação em PDF (só após aprovação) | PDF do pôster/slides | Aceita PDF; rejeita outros formatos | M | Bloqueado |
| CT-SUB-29 | RF06 | Valor limite | Título com 20 e 21 palavras (modelo: máx. 20) | título de 20 / 21 palavras | 20 aceito; 21 rejeitado ou alertado | M | Bloqueado |
| CT-SUB-30 | RF06 | Partição | Campo de categoria usa os nomes do modelo | Abrir a tela de submissão | Opções coerentes com o modelo (Projeto Científico/Aplicado/Extensão) ou com o edital §3; registrar qual | A | Bloqueado |
| CT-SUB-31 | RF06 | Exploratório | Resumo sem as seções do modelo (Introdução, Metodologia, Resultados e Discussão, Considerações finais) | .docx de 350 palavras sem seções | Sistema aceita (validação é humana) ou alerta; registrar | B | Bloqueado |
| CT-SUB-32 | RF06 | Exploratório | Modelo enviado com as instruções em vermelho/negrito não removidas | modelo sem editar | Sistema aceita (validação é humana) ou alerta; registrar | B | Bloqueado |

---

## Responsividade, compatibilidade e outros (RNF01 a RNF05)

| ID | Req. | Objetivo | Passos | Resultado esperado | Prio. | Status |
|---|---|---|---|---|---|---|
| CT-RSP-01 | RNF01 | Layout em celular (360 px) | Abrir o site no modo responsivo | Sem rolagem horizontal; texto legível | A | Aprovado |
| CT-RSP-02 | RNF01 | Menu em tela pequena | Abrir menu e submenus (Modelos, Edições) | Menu abre e todos os itens são clicáveis | A | Aprovado |
| CT-RSP-03 | RNF01 | Layout em tablet (768 px) | Abrir no modo responsivo | Layout organizado | M | Aprovado |
| CT-RSP-04 | RNF01 | Rotação do celular | Girar para paisagem | Conteúdo se adapta | B | Aprovado |
| CT-CMP-01 | RNF02 | Chrome | Executar CT-NAV-01 a 08 | Mesmo resultado esperado | A | Aprovado |
| CT-CMP-02 | RNF02 | Firefox | Executar CT-NAV-01 a 08 | Mesmo resultado esperado | A | Aprovado |
| CT-CMP-03 | RNF02 | Edge | Executar CT-NAV-01 a 08 | Mesmo resultado esperado | M | Aprovado |
| CT-CMP-04 | RNF02 (cobertura adicional) | Opera GX | Executar CT-NAV-01 a 08 | Mesmo resultado esperado | M | Aprovado |
| CT-DES-01 | RNF03 | Tempo de carregamento | Medir no DevTools (aba Network) ou Lighthouse | Página inicial carrega em até 3 s | M | Aprovado |
| CT-ACE-01 | RNF05 | Navegação por teclado | Percorrer o menu com Tab e Enter | Todos os itens alcançáveis, foco visível | M | Aprovado |
| CT-ACE-02 | RNF05 | Texto alternativo no banner | Inspecionar a imagem do banner | Atributo `alt` descritivo presente | M | Reprovado ([#1](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/1)) |
| CT-ACE-03 | RNF05 | Contraste de cores | Rodar Lighthouse (Accessibility) | Sem falhas de contraste graves | B | Aprovado |
| CT-ACE-04 | RNF05 | Links só com ícone têm nome acessível | Inspecionar ícones de redes sociais e botão "voltar ao topo" | Cada link tem texto, aria-label ou title | M | Reprovado ([#2](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/2)) |
| CT-HTM-01 | RNF05 | IDs únicos no HTML | Consultar ids repetidos no console ou rodar o teste automatizado | Nenhum id repetido (a análise do HTML apontou `navbarDropdown` e `sobre`) | B | Reprovado ([#3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3)) |
| CT-HTM-02 | RNF05 | HTML válido | Validar a home em validator.w3.org | Sem erros de marcação | B | Reprovado |
| CT-SEG-01 | — | Uso de HTTPS | Verificar o cadeado e tentar `http://` | Conexão segura; http redireciona para https | M | Aprovado |

---

## Observações sobre a execução

- **CT-NAV-07 e CT-NAV-08.** As aprovações manuais de Gabriel no Chrome têm registro nos arquivos 1 a 6 das [evidências](07-evidencias/gabriel/).

- **CT-DWN-01 a CT-DWN-04.** A automação aprovou os downloads e os formatos dos três modelos. Gabriel baixou e abriu os documentos normalmente pelo Chrome. Os arquivos 12 a 14 das [evidências](07-evidencias/gabriel/), identificados originalmente como CT-DWN-05, mostram os três modelos da edição XIV SIPE 2026 e sustentam a aprovação do CT-DWN-04 conforme seu objetivo original.

- **CT-DWN-05.** A verificação manual complementar realizada em 03/12/2026 identificou os três modelos disponíveis na página inicial e no menu Modelos, com registro dos downloads concluídos. O caso foi classificado como Aprovado pela equipe, utilizando os arquivos 15 e 16 das [evidências](07-evidencias/gabriel/). Não foi realizada comparação adicional de URLs ou hashes dos arquivos.

- **Abertura dos modelos no ambiente do Breno.** Breno baixou os modelos de Resumo Simples e Resumo Expandido pelo Opera GX. O Windows ofereceu apenas o Bloco de Notas e o Opera como opções de abertura, e a tentativa exibiu caracteres incompreensíveis. A causa técnica permanece indeterminada. A [Issue #11](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/11) permanece aberta como registro da ocorrência, sem confirmação de incompatibilidade com o Opera GX. Não foram realizadas investigações complementares.

- **CT-CNT-03 e CT-CNT-05.** A divergência entre as categorias das seções 3 e 4.1 do edital já contraria o resultado esperado do CT-CNT-03. A abertura dos modelos limitou a comparação de Breno. No CT-CNT-05, os problemas de redação e clareza do edital sustentam a reprovação, embora a revisão completa das páginas e dos links não tenha sido confirmada.

- **CT-CNT-06.** O edital estabelece até cinco palavras-chave, enquanto o modelo de Resumo Simples estabelece de três a cinco palavras-chave. A diferença quanto à quantidade mínima exigida caracteriza uma inconsistência documental. O caso foi classificado como Reprovado com base nas informações anteriormente identificadas, sem nova execução e sem abertura de uma Issue específica.

- **CT-CNT-07.** A automação ignorou o caso porque não identificou as datas. A conferência manual encontrou 09/11 como data de encerramento das submissões e de início da avaliação, sem horários especificados. Considerando a falta de clareza do cronograma e a ausência de confirmação documental da prorrogação para 15/11, a equipe classificou o caso como Reprovado na avaliação manual. Essa classificação não significa que a prorrogação não tenha ocorrido. A inconsistência do cronograma está registrada na [Issue #10](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/10).

- **Login.** A automação ignorou o CT-LOG-02 por falta de credenciais configuradas e o CT-LOG-03 por falta de `SIPE_TENTAR_LOGIN_INVALIDO`. O teste manual registrou mensagem para dados inválidos, com dados de entrada insuficientes para confirmar os cenários específicos de senha incorreta (CT-LOG-03) e usuário inexistente (CT-LOG-04). A opção "Esqueci minha senha..." foi localizada no CT-LOG-08.

- **Rodada manual de Arthur Marques Sartori.** CT-RSP-03, CT-RSP-04 e CT-ACE-03 foram aprovados. A sequência CT-NAV-01 a CT-NAV-08 foi aprovada no Firefox (CT-CMP-02), Edge (CT-CMP-03) e Opera GX (CT-CMP-04). O Opera GX amplia a cobertura descrita no RNF02. As [capturas de Arthur](07-evidencias/Arthur%20S/) estão no repositório. O arquivo do Edge, `CT-CMP-02 Edge.png`, corresponde ao CT-CMP-03.

- **CT-HTM-02.** O Nu HTML Checker apontou erros de marcação na página inicial, incluindo uso de `aria-labelledby` em um `div` na linha 85 e duplicação do ID `navbarDropdown` na linha 97. A [captura do validador](07-evidencias/Arthur%20S/CT-HTM-02%20URL.png) registra a reprovação manual. A [Issue #3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3) já documenta o ID duplicado.

- **CT-CMP-01.** A equipe confirmou a execução manual e a aprovação de CT-NAV-01 a CT-NAV-08 no Chrome. A [captura do Chrome](07-evidencias/Arthur%20S/CT-CMP-01%20Chrome.png) documenta o carregamento da página inicial.

- **Submissão.** Os casos aplicáveis dependem do prazo, de acesso à plataforma real ou das condições de uma submissão real. O prazo encerrou e o relatório registra que não foram criadas submissões de teste. CT-SUB-18 requer acesso ao fluxo após o encerramento, CT-SUB-19 depende do período anterior à abertura e CT-SUB-28 depende de aprovação. CT-SUB-09 a CT-SUB-13 permanecem fora do escopo.

---

## Consolidação dos resultados

### Distribuição final dos casos de teste por status

| Status | Quantidade |
|---|---:|
| Aprovado | 34 |
| Reprovado | 9 |
| Ignorado | 2 |
| Não executado | 3 |
| Bloqueado | 27 |
| Fora do escopo | 5 |
| Em análise | 0 |
| Verificado com ressalva | 0 |
| **Total** | **80** |

A distribuição considera o resultado consolidado de cada caso de teste, incluindo as verificações manuais e automatizadas.

O CT-CNT-07 possui resultado consolidado Reprovado, embora tenha sido ignorado durante a execução automatizada.

### Resultados da execução automatizada

| Status | Quantidade de execuções |
|---|---:|
| Aprovado | 25 |
| Reprovado | 3 |
| Ignorado | 3 |
| **Total** | **31** |

As 31 execuções correspondem a 29 casos de teste automatizados, considerando que o CT-RSP-01 foi executado em três resoluções diferentes.

Os resultados automatizados permanecem inalterados após a consolidação dos resultados manuais.

### Indicadores gerais

| Indicador | Quantidade |
|---|---:|
| Cenários de teste | 11 |
| Casos de teste documentados | 80 |
| Casos dentro do escopo | 75 |
| Casos fora do escopo | 5 |
| Casos automatizados | 29 |
| Execuções automatizadas por rodada | 31 |
| Navegadores utilizados | 4 |
| Issues registradas no GitHub | 11 |

---

## Encerramento

Os casos de teste foram consolidados considerando os resultados obtidos durante as execuções automatizadas e manuais, as evidências disponíveis e as limitações encontradas durante o desenvolvimento do trabalho.

Os casos CT-DWN-05, CT-CNT-06 e CT-CNT-07 tiveram seus resultados consolidados, não permanecendo casos classificados como Em análise ou Verificado com ressalva na tabela de casos de teste.

Os casos bloqueados, ignorados, não executados e fora do escopo foram mantidos com suas respectivas classificações, preservando a transparência dos resultados.

As ocorrências identificadas estão documentadas no relatório de execução e nas Issues existentes no GitHub.

Não foram criadas novas Issues durante a consolidação final.

A Issue #11 permanece aberta como registro da ocorrência relatada, sem investigação complementar.

Para consultar os resultados detalhados, as evidências e as limitações da execução, acessar o [Relatório de execução](04-relatorio-execucao.md).
