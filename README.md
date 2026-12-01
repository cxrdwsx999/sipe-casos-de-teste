Casos de Teste — Site do XIV SIPE FADERGS 2026

Trabalho semestral da disciplina de Teste de Software. Objeto de teste: site oficial do XIV Salão de Iniciação Científica, Pesquisa e Extensão (SIPE) da FADERGS https://eventosanima.com.br/fadergs/sipe/

Integrantes: Gabriel Cardoso Possamai, Breno Paiva Pinter, Arthur Marques Sartori
Professor(a): Adalto Selau Sparremberger, Andre Flavio Treib
Disciplina / Semestre: Teste de Software / 4° semestre

Modalidade de submissão do grupo: Resumo simples (350 a 500 palavras, até 5 palavras-chave, .docx).

Como ler este repositório (passo a passo)

O histórico de commits conta a história do projeto. Cada documento é uma etapa:

Etapa	Documento	O que contém
1	docs/01-requisitos.md	Requisitos extraídos do site, do edital e do modelo
2	docs/02-plano-de-testes.md	Escopo, estratégia, ambiente, critérios
3	docs/03-casos-de-teste.md	Tabela completa de casos de teste
4	docs/04-relatorio-execucao.md	Resultados da execução e resumo
5	docs/06-automacao.md + src/test/	Testes automatizados (Java, Maven, JUnit 5, Selenium)
6	Aba Issues	Um defeito por Issue, com evidências
—	docs/05-guia-git.md	Sequência de commits e branches usada
Resultados da execução (27/11/2026)

Execução automatizada em Google Chrome 157.0.8103.79 (Windows), na visão de visitante (sem login).

Status	Execuções
Aprovado	25
Reprovado	3
Ignorado	3
Total	31

O CT-RSP-01 roda em três larguras de tela (360, 768 e 1280 px), por isso são 31 execuções para 29 casos de teste. Os 3 ignorados dependem de credenciais ou de uma condição do site. Detalhes em docs/04-relatorio-execucao.md.

Defeitos encontrados
Issue	Defeito	Caso de teste	Severidade
#1	O banner principal da página inicial não tem texto alternativo (alt)	CT-ACE-02	Média
#2	Links só com ícone (redes sociais e "voltar ao topo") não têm nome acessível	CT-ACE-04	Média
#3	IDs repetidos no HTML (navbarDropdown 2x e sobre 3x)	CT-HTM-01	Baixa
Ainda pendente
Testes manuais (navegação, downloads, consistência entre edital e modelo, responsividade em tablet, Lighthouse e validador W3C).
Repetição da suíte em Firefox e Edge.
Casos de submissão (CT-SUB): bloqueados, porque o prazo de envio do SIPE já encerrou e não foram criadas submissões de teste no sistema real.
Estrutura
docs/         documentação (etapas 1 a 4, guia de Git e automação)
src/test/     testes automatizados em Java (JUnit 5 + Selenium)
evidencias/   prints de evidência dos testes
pom.xml       configuração do Maven

A pasta relatorios/ (tabela de resultados gerada pelos testes) não é versionada.

Como rodar os testes automatizados

Pré-requisitos: JDK 17 ou superior, Maven (já incluso no IntelliJ IDEA) e Google Chrome.

bash
mvn test                       # roda todos os testes, Chrome sem abrir janela
mvn test -Dheadless=false      # abre o navegador
mvn test -Dbrowser=firefox     # roda em outro navegador (firefox ou edge)

Detalhes e variáveis de ambiente (login com conta própria) em docs/06-automacao.md.

Aviso ético

Os testes foram feitos em um sistema real. Não foram criadas inscrições falsas nem foi feito teste de carga ou de segurança ofensivo. Casos que exigiriam registro real estão marcados como Bloqueado.
