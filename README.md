# Fundação Rotária · Rotaract Brasil

Site oficial de acompanhamento das contribuições do Rotaract Brasil à
Fundação Rotária (The Rotary Foundation), mantido pela equipe de
assessoria nacional de Fundação Rotária. Reúne relatórios por distrito,
reconhecimento aos destaques mensais, informações institucionais e o
Programa de Reconhecimento do Ano Rotário 2026-27.

**Site no ar:** https://dashboard-fundacao-rotaria.github.io/

Site estático (HTML, CSS e JavaScript puros — sem build, sem backend,
sem banco de dados), hospedado via GitHub Pages.

---

## Sobre o projeto

O site funciona como um hub de navegação e comunicação, reunindo:

- Relatórios de contribuição por distrito, incorporados via Looker Studio;
- Reconhecimento mensal aos distritos com maior contribuição (Destaques);
- As regras do Programa de Reconhecimento da Fundação Rotária;
- Apresentação da equipe nacional de assessoria;
- Conteúdo institucional sobre a Fundação Rotária e formas de doar;
- Portão de entrada (dirigente de distrito × membro de clube) com um menu
  de vídeos tutoriais — como doar e como acessar os relatórios;
- Cotação do Dólar Rotário na navbar, atualizada automaticamente;
- Na Início, carrossel com os projetos por área de enfoque e atalhos para
  os Destaques do mês, o total de contribuições e os vídeos tutoriais.

## Estrutura de páginas

| Página | Arquivo |
|---|---|
| Início | `index.html` |
| Nossa Equipe | `equipe.html` |
| Destaques | `destaques.html` |
| Programa de Reconhecimento | `reconhecimento.html` |
| Sobre a Fundação Rotária | `sobre.html` |
| Projetos por Área de Enfoque | `projetos.html` |
| Total de contribuição — Brasil / Área 29 / Área 31 | `estat-geral.html`, `estat-area29.html`, `estat-area31.html` |
| Doações por Fundo | `estat-fundo.html` |
| Rotary Direct | `rotary-direct.html` |
| ABTRF | `abtrf.html` |
| Adesão ao Seguro Solidário (sistema da ARCCA embutido) | `seguro-solidario.html` |
| Fale Conosco | `contato.html` |
| Campanhas (fora do menu até ter conteúdo) | `campanhas.html` |

O menu de navegação é gerado por `js/nav.js` a partir de uma única lista
(`TABS`): todas as páginas herdam o mesmo menu, sem editar cada HTML.

## Estrutura de pastas

```
.
├── *.html                          → páginas do site
├── css/
│   └── styles.css                  → estilo global
├── js/
│   ├── nav.js                      → menu (fonte única) + widget do Dólar Rotário
│   ├── portao-entrada.js           → portão de entrada + menu e modal de vídeos
│   ├── destaques.js                → destaques mensais
│   ├── equipe.js                   → equipe nacional
│   ├── projetos.js                 → projetos por área de enfoque
│   └── carrossel-home.js           → carrossel da Início (lê os dados de projetos.js)
├── assets/                         → imagens, fotos e dolar-rotario.json
└── .github/                        → automação do Dólar Rotário (workflows + script)
```

## Como contribuir

1. Faça as alterações na branch `feature/dev` (ou numa branch criada a
   partir dela).
2. Abra um pull request para a `main`.
3. Depois de aprovado e mesclado, o GitHub Pages publica sozinho em cerca
   de um minuto — tudo que está na `main` vai ao ar.

Não há etapa de build: para testar localmente, basta servir a pasta (por
exemplo, `python3 -m http.server`) e abrir `http://localhost:8000`.

## Manutenção

**Destaques** (`js/destaques.js`): a cada mês fechado, adicione um bloco
em `PERIODOS_MENSAIS` com os três distritos (ouro, prata e bronze) e o
valor contribuído em dólares. Cada mês só aparece no site a partir do
**dia 10 do mês seguinte** — dá para cadastrar antes, sem vazar a
informação. A página abre sempre no mês liberado mais recente.

**Equipe** (`js/equipe.js`): edite nome, cargo, distrito e foto de cada
membro na lista `EQUIPE`.

**Projetos** (`js/projetos.js`): adicione projetos seguindo o mesmo
padrão. O carrossel da Início lê essa mesma lista, então um projeto novo
aparece nos dois lugares.

**Menu** (`js/nav.js`): para adicionar, remover ou reordenar abas, edite
só a lista `TABS`. Para trazer Campanhas de volta, descomente a linha
correspondente.

## Portão de entrada e vídeos tutoriais

`js/portao-entrada.js` mostra, na primeira página aberta em cada sessão do
navegador, um popup obrigatório perguntando se a pessoa é dirigente de
distrito ou membro de clube. Depois da escolha, abre um menu com os
vídeos relevantes para aquele perfil (lista `MENUS`). No celular em pé, o
vídeo abre girado, como se o aparelho estivesse deitado.

Os vídeos ficam no Google Drive. Cada arquivo precisa estar com
compartilhamento **"Qualquer pessoa com o link → Leitor"** (nunca
"Editor") para funcionar incorporado no site sem permitir edição. Para
adicionar ou trocar um vídeo: cadastre o link em `VIDEOS` e referencie a
chave em `MENUS`.

## Dólar Rotário (atualizado sozinho)

A navbar mostra o valor oficial do Dólar Rotário publicado em
rotary.org.br. Não há API pública para esse valor, então o site lê
`assets/dolar-rotario.json`, mantido por um GitHub Action
(`.github/workflows/atualizar-dolar-rotario.yml`) que roda todo dia à
meia-noite de Brasília e também pode ser disparado em
**Actions → Run workflow**.

O script (`.github/scripts/atualizar_dolar_rotario.py`, com testes em
`test_atualizar_dolar_rotario.py`) só atualiza o arquivo se encontrar o
padrão esperado na página. Se a Rotary mudar o layout, a automação para
de atualizar (sem gravar valor errado) e abre uma issue avisando; nesse
caso, o padrão de busca do script precisa ser ajustado.

## Tecnologias

- HTML5, CSS3 e JavaScript (ES6+), sem frameworks nem etapa de build
- Fonte DM Sans (Google Fonts)
- Relatórios incorporados via Looker Studio
- Vídeos hospedados no Google Drive
- Formulário de contato via Google Forms

## Licença e créditos

Mantido pela Assessoria Nacional de Fundação Rotária do Rotaract Brasil.

Os textos originais, o layout e o código do site estão sob a licença
[Creative Commons Atribuição-NãoComercial 4.0 (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/deed.pt-br):
pode reaproveitar, com crédito e sem fins comerciais. Ficam de fora as
marcas e logotipos do Rotary e do Rotaract, as fotos de pessoas e de
projetos e o conteúdo da Fundação Rotária e de terceiros — veja os
detalhes em [`LICENSE`](LICENSE).
