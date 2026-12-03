# Casos de Teste — Site do XIV SIPE FADERGS 2026

Trabalho semestral da disciplina de Teste de Software.

**Objeto de teste:** site oficial do XIV Salão de Iniciação Científica, Pesquisa e Extensão (SIPE) da FADERGS.

**Site:** https://eventosanima.com.br/fadergs/sipe/

### Integrantes

- Arthur Marques Sartori
- Breno Paiva Pinter
- Gabriel Cardoso Possamai

**Professor(es):**
- Adalto Selau Sparremberger
- Andre Flavio Treib

**Disciplina / Semestre:** Teste de Software / 4º semestre

**Modalidade de submissão do grupo:** Resumo simples (350 a 500 palavras, até 5 palavras-chave, formato `.docx`).

---

## Como ler este repositório (passo a passo)

O histórico de commits conta a história do projeto. Cada documento representa uma etapa do desenvolvimento:

| Etapa | Documento | O que contém |
|:---:|:---|:---|
| 1 | `docs/01-requisitos.md` | Requisitos extraídos do site, do edital e do modelo. |
| 2 | `docs/02-plano-de-testes.md` | Escopo, estratégia, ambiente e critérios. |
| 3 | `docs/03-casos-de-teste.md` | Tabela completa de casos de teste. |
| 4 | `docs/04-relatorio-execucao.md` | Resultados da execução e resumo. |
| 5 | `docs/06-automacao.md` + `src/test/` | Testes automatizados (Java, Maven, JUnit 5 e Selenium). |
| 6 | Aba Issues | Um defeito por Issue, com evidências anexadas. |
| — | `docs/05-guia-git.md` | Sequência de commits e branches utilizada. |
| — | `docs/07-evidencias/` | Prints dos testes manuais. |

---

## Resultados da execução (27/11/2026)

Execução automatizada em Google Chrome 157.0.8103.79 (Windows), na visão de visitante (sem login).

### Resumo dos resultados

| Status | Execuções |
|:---|---:|
| Aprovado | 25 |
| Reprovado | 3 |
| Ignorado | 3 |
| **Total** | **31** |

O CT-RSP-01 roda em três larguras de tela (360, 768 e 1280 px), por isso são 31 execuções para 29 casos de teste.

Os 3 casos ignorados dependem de credenciais ou de uma condição do site.

Os testes manuais de navegação, downloads, consistência e login também foram executados. Para consultar os resultados detalhados, acesse `docs/04-relatorio-execucao.md`.

---

## Defeitos encontrados

Durante a execução dos testes automatizados e manuais, foram identificados dez defeitos:

| Issue | Defeito | Caso de teste | Severidade |
|:---:|:---|:---:|:---:|
| [#1](../../issues/1) | O banner principal da página inicial não possui texto alternativo (`alt`). | CT-ACE-02 | Média |
| [#2](../../issues/2) | Links de redes sociais e botão "voltar ao topo" não possuem nome acessível. | CT-ACE-04 | Média |
| [#3](../../issues/3) | IDs repetidos no HTML (`navbarDropdown` 2x e `sobre` 3x). | CT-HTM-01 | Baixa |
| [#4](../../issues/4) | Categorias com nomes diferentes entre as seções 3 e 4.1 do edital. | CT-CNT-03 | Média |
| [#5](../../issues/5) | Contradição entre as seções 7 e 8 do edital sobre quais trabalhos são apresentados oralmente. | CT-CNT-05 | Média |
| [#6](../../issues/6) | Cronograma atribui o envio das apresentações aos trabalhos, e não aos autores. | CT-CNT-05 | Baixa |
| [#7](../../issues/7) | Flexão de gênero inconsistente no edital ("Os autores(as)"). | CT-CNT-05 | Baixa |
| [#8](../../issues/8) | Frase sobre número de autores na apresentação repetida nas seções 8 e 11. | CT-CNT-05 | Baixa |
| [#9](../../issues/9) | Seção 5 não deixa claro se o orientador conta no limite de seis autores. | CT-CNT-05 | Baixa |
| [#10](../../issues/10) | Mesma data (09/11) para o fim das submissões e o início da avaliação. | CT-CNT-05, CT-CNT-07 | Baixa |

### Evidências dos defeitos

As evidências estão anexadas diretamente nas respectivas Issues do GitHub:

- **Issues #1 a #3:** prints das reprovações dos testes automatizados.
- **Issues #4 a #10:** prints dos trechos do edital com o problema destacado.

Os prints permitem visualizar os erros identificados durante a execução dos testes.

---

## Ainda pendente

As seguintes atividades permanecem pendentes:

- Testes de login com conta própria (CT-LOG-02 e CT-LOG-03).
- Testes de responsividade em tablet e rotação do celular.
- Verificação com Lighthouse e validador W3C.
- Repetição da suíte de testes nos navegadores Firefox e Edge.

**Casos de submissão (CT-SUB):** bloqueados, porque o prazo de envio do SIPE já encerrou e não foram criadas submissões de teste no sistema real.

---

## Estrutura do projeto

| Diretório/Arquivo | Descrição |
|:---|:---|
| `docs/` | Documentação do projeto (etapas 1 a 4, guia Git, automação e evidências). |
| `src/test/` | Testes automatizados em Java (JUnit 5 + Selenium). |
| `evidencias/` | Pasta local para armazenar prints gerados durante a execução dos testes. |
| `pom.xml` | Configuração do Maven. |

**Observação sobre as evidências:** os prints referentes aos defeitos estão anexados diretamente nas Issues. Os prints dos testes manuais de navegação e downloads estão em `docs/07-evidencias/`.

A pasta `evidencias/`, utilizada para armazenar os prints gerados durante a execução dos testes automatizados, não é versionada no Git.

A pasta `relatorios/`, utilizada para armazenar tabelas de resultados geradas pelos testes, também não é versionada.

---

## Como rodar os testes automatizados

### Pré-requisitos

- JDK 17 ou superior.
- Maven (já incluso no IntelliJ IDEA).
- Google Chrome.

### Comandos

Executar todos os testes no Chrome, sem abrir a janela do navegador:

```bash
mvn test
```

Executar os testes com o navegador visível:

```bash
mvn test -Dheadless=false
```

Executar os testes utilizando Firefox:

```bash
mvn test -Dbrowser=firefox
```

Executar os testes utilizando Edge:

```bash
mvn test -Dbrowser=edge
```

Os detalhes sobre a automação e as variáveis de ambiente necessárias para os testes de login com conta própria estão documentados em `docs/06-automacao.md`.

---

## Aviso ético

Os testes foram realizados em um sistema real.

Não foram criadas inscrições falsas, nem foram realizados testes de carga ou de segurança ofensivos.

Os casos que exigiriam registros reais estão identificados como **Bloqueados**, respeitando o funcionamento do sistema e o encerramento do prazo de submissão.
