## Cenários de Teste

Os cenários de teste foram definidos com base nos requisitos funcionais (RF) e não funcionais (RNF) do site do XIV SIPE FADERGS 2026. Cada cenário agrupa casos de teste relacionados a uma determinada funcionalidade ou característica de qualidade do sistema.

| ID | Cenário de teste | Requisito | Objetivo | Casos de teste associados |
|---|---|---|---|---|
| CEN-01 | Navegação | RF01 | Validar menus, links, páginas internas, redes sociais e tratamento de páginas inexistentes. | CT-NAV-01 a CT-NAV-09 |
| CEN-02 | Download de documentos | RF02 | Verificar o download, a abertura, o formato e o conteúdo dos modelos oficiais. | CT-DWN-01 a CT-DWN-05 |
| CEN-03 | Consistência de conteúdo | RNF04 | Verificar a coerência das informações entre o site, o edital e os modelos disponibilizados. | CT-CNT-01 a CT-CNT-08 |
| CEN-04 | Login e autenticação | RF03 | Validar credenciais, campos obrigatórios, recuperação de senha e controle de sessão. | CT-LOG-01 a CT-LOG-10 |
| CEN-05 | Submissão de trabalhos | RF04 a RF12, RF14 | Validar categorias, modalidades, limites de palavras, formatos de arquivos, prazos e regras de submissão. | CT-SUB-01 a CT-SUB-32 |
| CEN-06 | Responsividade | RNF01 | Verificar a adaptação do site a diferentes resoluções e orientações de tela. | CT-RSP-01 a CT-RSP-04 |
| CEN-07 | Compatibilidade | RNF02 | Verificar o funcionamento do site nos navegadores Chrome, Firefox, Edge e Opera GX. | CT-CMP-01 a CT-CMP-04 |
| CEN-08 | Desempenho | RNF03 | Avaliar o tempo de carregamento da página inicial. | CT-DES-01 |
| CEN-09 | Acessibilidade | RNF05 | Verificar navegação por teclado, textos alternativos, contraste de cores e nomes acessíveis. | CT-ACE-01 a CT-ACE-04 |
| CEN-10 | Validação HTML | RNF05 | Verificar a validade da estrutura HTML e a ausência de identificadores duplicados. | CT-HTM-01 a CT-HTM-02 |
| CEN-11 | Segurança | — | Verificar o uso do protocolo HTTPS e o redirecionamento de HTTP para HTTPS. | CT-SEG-01 |

### Cobertura dos cenários

Foram definidos **11 cenários de teste**, abrangendo **80 casos de teste**, distribuídos entre requisitos funcionais, não funcionais e verificações complementares.

A definição dos cenários permite estabelecer a rastreabilidade entre os requisitos e os casos de teste, facilitando a organização, a execução e a análise dos resultados.

### Restrições de execução

- Os casos de submissão que dependem de acesso à plataforma real ou do envio de trabalhos permanecem bloqueados.
- Os casos CT-SUB-09 a CT-SUB-13 permanecem fora do escopo, considerando que a modalidade escolhida pelo grupo foi Resumo Simples.
- Os cenários contemplam testes manuais e automatizados.
- A inclusão de um caso em um cenário não significa que ele tenha sido executado ou aprovado.
- Os resultados individuais e as evidências estão disponíveis no [relatório de execução](04-relatorio-execucao.md).

---
