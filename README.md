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

**Modalidade de submissão do grupo:** Resumo simples (350 a 500 palavras, até 5 palavras-chave, formato `.docx`).

---

## Como ler este repositório (passo a passo)

O histórico de commits conta a história do projeto. Cada documento representa uma etapa do desenvolvimento:

| Etapa | Documento | O que contém |
|:---:|:---|:---|
| 1 | [01-requisitos.md](docs/01-requisitos.md) | Requisitos extraídos do site, do edital e dos modelos. |
| 2 | [02-plano-de-testes.md](docs/02-plano-de-testes.md) | Escopo, estratégia, ambiente e critérios. |
| 3 | [03-casos-de-teste.md](docs/03-casos-de-teste.md) | Tabela completa de casos de teste. |
| 4 | [04-relatorio-execucao.md](docs/04-relatorio-execucao.md) | Resultados dos testes automatizados e manuais. |
| 5 | [05-guia-git.md](docs/05-guia-git.md) | Sequência de commits e branches utilizadas. |
| 6 | [06-automacao.md](docs/06-automacao.md) | Documentação dos testes automatizados. |
| 7 | [07-evidencias](docs/07-evidencias/) | Evidências dos testes manuais. |
| 8 | [Issues](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues) | Defeitos encontrados durante os testes. |

---

## Resultados da execução automatizada

A primeira execução foi realizada em 27/11/2026, utilizando Google Chrome 157.0.8103.79, no Windows, na visão de visitante (sem login).

Em 01/12/2026, a suíte foi executada novamente em outro computador, utilizando Google Chrome 158.0.8127.38, apresentando os mesmos resultados.

### Resumo dos resultados

| Status | Execuções |
|:---|---:|
| Aprovado | 25 |
| Reprovado | 3 |
| Ignorado | 3 |
| **Total** | **31** |

O CT-RSP-01 é executado em três larguras de tela (360, 768 e 1280 px), totalizando 31 execuções para 29 casos de teste.

Os três testes ignorados dependem de credenciais, variáveis de ambiente ou de uma condição específica do site.

---

## Resultados dos testes manuais

### Gabriel Cardoso Possamai

| Caso de teste | Descrição | Status |
|:---|:---|:---:|
| CT-NAV-07 | Retorno à página inicial pelo logotipo ou título do evento. | Aprovado |
| CT-NAV-08 | Verificação dos links das redes sociais. | Aprovado |
| CT-DWN-04 | Identificação da edição XIV SIPE 2026 nos três modelos. | Aprovado |
| CT-DWN-05 | Conferência de que os três botões da página inicial entregam os mesmos arquivos do menu Modelos. | Em análise |

As 14 evidências estão disponíveis na pasta [Evidências — Gabriel](docs/07-evidencias/gabriel/). Os arquivos 12 a 14, rotulados como CT-DWN-05 no relatório, documentam a edição dos três modelos e sustentam o CT-DWN-04. Os arquivos 7 a 10 registram a abertura dos documentos no ambiente com Chrome. A equivalência entre os botões da página inicial e o menu segue pendente de comprovação.

### Breno Paiva Pinter

| Caso de teste | Descrição | Status |
|:---|:---|:---:|
| CT-CNT-03 | Consistência entre as exigências do edital e dos modelos. | Reprovado |
| CT-CNT-05 | Verificação de escrita, clareza e consistência textual. | Reprovado |
| CT-CNT-06 | Comparação das regras de palavras-chave do edital e do modelo de Resumo Simples. O relatório descreve uma verificação de links. | Em análise |
| CT-CNT-07 | Conferência manual do cronograma do edital. Falta confirmar a fonte oficial da prorrogação e concluir a comparação das datas. | Verificado com ressalva |
| Testes manuais de login | Verificação dos campos, mensagens, botões e recuperação de senha. | Aprovado |

Os resultados detalhados estão disponíveis no [Relatório de execução](docs/04-relatorio-execucao.md).

### Abertura dos modelos de resumo

Durante os testes manuais, foram identificados resultados diferentes na abertura dos modelos de Resumo Simples e Resumo Expandido.

No ambiente utilizado por Gabriel, com Google Chrome, todos os documentos foram baixados e abertos corretamente.

Breno baixou os dois modelos de resumo pelo Opera GX. O Windows ofereceu apenas o Bloco de Notas e o Opera como opções de abertura, e a tentativa exibiu caracteres incompreensíveis.

A ocorrência segue aberta. Falta evidência do ambiente de Breno, e a causa técnica permanece indeterminada. A incompatibilidade com o Opera GX segue sem confirmação. [Issue #11](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/11)

---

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

As [evidências da rodada de Arthur](docs/07-evidencias/Arthur%20S/) incluem a captura da página inicial no Chrome e o resultado do validador HTML. O ID duplicado também está documentado na [Issue #3](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/3).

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
| [#10](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/10) | Mesma data (09/11) para o encerramento das submissões e o início da avaliação. | CT-CNT-05, CT-CNT-07 | Baixa |
| [#11](https://github.com/cxrdwsx999/sipe-casos-de-teste/issues/11) | Problema relatado na abertura dos modelos de resumo no ambiente de Breno. Causa em investigação. | Ocorrência de abertura que limitou a comparação no CT-CNT-03 | Média |

### Resumo por severidade

| Severidade | Quantidade |
|:---|---:|
| Alta | 0 |
| Média | 5 |
| Baixa | 6 |
| **Total** | **11** |

### Evidências dos defeitos

Os registros dos defeitos estão organizados nas respectivas Issues do GitHub:

- **Issues #1 a #3:** defeitos identificados durante os testes automatizados.
- **Issues #4 a #10:** inconsistências identificadas durante a análise do edital.
- **Issue #11** — relato de dificuldade na abertura dos modelos no ambiente de Breno.

As evidências dos testes manuais também estão organizadas no diretório `docs/07-evidencias/`.

---

## Casos de teste não executados e bloqueados

Nem todos os casos planejados puderam ser executados durante o desenvolvimento do trabalho.

| Grupo | Casos de teste | Situação |
|:---|:---|:---|
| Login | CT-LOG-02 e CT-LOG-03 | Ignorados na automação por falta da configuração necessária. A verificação manual de dados inválidos foi registrada separadamente. |
| Submissão | CT-SUB-01 a CT-SUB-08 e CT-SUB-14 a CT-SUB-32 | Bloqueados por dependerem do prazo, de acesso ao sistema real ou das condições de uma submissão real. |
| Submissão | CT-SUB-09 a CT-SUB-13 | Fora do escopo da modalidade escolhida pelo grupo. |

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
| `pom.xml` | Configuração das dependências e execução pelo Maven. |

As pastas locais `evidencias/` e `relatorios/`, geradas durante a execução automatizada, não são versionadas no Git.

---

## Como rodar os testes automatizados

### Pré-requisitos

- JDK 17 ou superior.
- Maven.
- Google Chrome.
- IntelliJ IDEA ou outra IDE compatível com Java e Maven.

### Executar todos os testes no Chrome

```bash
mvn test
```

### Executar os testes com o navegador visível

```bash
mvn test -Dheadless=false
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

Os detalhes sobre a automação e as variáveis de ambiente necessárias para os testes de login estão documentados em [06-automacao.md](docs/06-automacao.md).

---

## Conclusão

A execução dos testes automatizados e manuais permitiu avaliar diferentes aspectos do site oficial do XIV SIPE FADERGS 2026, incluindo navegação, acessibilidade, downloads, consistência de informações, login, responsividade e desempenho.

Das 31 execuções automatizadas, 25 foram aprovadas, três foram reprovadas e três foram ignoradas.

Os testes manuais identificaram inconsistências no edital e registraram resultados diferentes na abertura dos modelos de resumo nos ambientes de Gabriel e Breno.

Ao todo, foram registradas 11 ocorrências, classificadas de acordo com sua severidade e relacionadas aos respectivos casos de teste.

Os resultados demonstram a importância da combinação entre testes automatizados e manuais para identificar problemas que podem afetar a experiência dos usuários e a qualidade do sistema.

Os casos não executados e bloqueados foram registrados na documentação, respeitando as limitações encontradas durante o desenvolvimento do trabalho.
