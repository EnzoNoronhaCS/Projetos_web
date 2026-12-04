# Desenvolvimento de Interface — ADS

Repositório com as atividades práticas da disciplina **Desenvolvimento de Interface** do curso de **Análise e Desenvolvimento de Sistemas** (Turma B, CEUB).

O conteúdo reúne a primeira página em HTML, os laboratórios de JavaScript, a introdução a frameworks com Bootstrap e Vue e um portfólio pessoal construído de duas formas. As atividades cobrem estruturação de páginas, estilização, lógica de programação, validação de dados, manipulação do DOM e resposta a eventos do usuário.

## Tecnologias utilizadas

- **HTML5** — estrutura das páginas e formulários
- **CSS3** — estilização, CSS Grid e layout responsivo
- **JavaScript** — lógica, validação e interação
- **Bootstrap** — grade responsiva e componentes prontos
- **Vue** — estado da página, vínculo de campos e listas dinâmicas

> Os projetos são páginas estáticas, sem instalação. As páginas com Bootstrap e Vue carregam as bibliotecas pela internet.

## Conteúdo do repositório

| Diretório | Conteúdo |
|---|---|
| [primeira-pagina-html5](./primeira-pagina-html5) | Primeira página em HTML e CSS, com o tema café. |
| [aula01_JavaScript](./aula01_JavaScript) | Introdução ao JavaScript: console, operadores e calculadoras. |
| [aula02](./aula02) | Entrada de dados, condicionais e validação. |
| [aula03](./aula03) | DOM, eventos, funções e cálculo de média. |
| [FrameworkCSS](./FrameworkCSS) | Unidade 6: calculadora de média com Bootstrap e Vue. |
| [Portifolio](./Portifolio) | Unidade 7: portfólio pessoal em duas versões, Bootstrap + Vue e nativa. |

## Estrutura do repositório

```text
.
├── primeira-pagina-html5/
│   ├── Site-Cafe
│   └── imagens (.jpg)
├── aula01_JavaScript/
│   ├── evidencias/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── aula02/
│   ├── Lab_01/          # Verificador de idade
│   ├── Lab_02/          # Calculadora de média e situação
│   └── exercicios-4-e-5.png
├── aula03/
│   ├── evidencias/
│   ├── estilo.css
│   ├── index.html
│   └── script.js
├── FrameworkCSS/
│   ├── index.html       # Calculadora com Bootstrap e Vue
│   ├── evidencia.png
│   ├── Material_Estudante_Unidade_6_CEUB.md
│   ├── Unidade_6_Calculadora_de_Media_Laboratorio.pdf
│   └── Readme.md
├── Portifolio/
│   ├── Portfolio_TI_Bootstrap_Vue.html
│   ├── Portfolio_TI_HTML_CSS_JS.html
│   ├── Unidade_7_Material_Estudante_Portfolio_TI_CEUB.pdf
│   └── Readme.md
└── README.md
```

## Conteúdos estudados

- Estrutura de documentos HTML, listas, tabelas, links e imagens
- Estilização com CSS, CSS Grid, `@media` e layout responsivo
- Variáveis com `let` e `const` e tipos de dados
- Operadores aritméticos, de atribuição, comparação e lógicos
- Estruturas condicionais `if`, `else if` e `else`
- Conversão de valores com `Number()`
- Leitura de campos com `value` e `trim()`
- Validação de entradas antes do cálculo
- Seleção de elementos com `getElementById()` e `querySelector()`
- Manipulação do DOM com `textContent`, `innerHTML` e `hidden`
- Eventos com `addEventListener()`
- Funções, `some()`, template literals e `toFixed()`
- Grade do Bootstrap com `row`, `col-*` e `row-cols-*`
- Vue: `v-model`, `@submit.prevent`, propriedades computadas e `v-for`

## Projetos e exercícios

### Primeira página — O mundo do café

Página informativa sobre café com cabeçalho translúcido, galeria de fotos, tabela de métodos de preparo, tipos de grão, curiosidades e link externo.

- [Acesso à pasta](./primeira-pagina-html5)
- [Código da página](./primeira-pagina-html5/Site-Cafe)

### Aula 1 — Introdução ao JavaScript

Cadastro de usuário e exercícios de fixação no console, calculadora das quatro operações com tratamento de divisão por zero e calculadora de média com validação das notas.

- [Acesso à pasta da Aula 1](./aula01_JavaScript)
- [Abrir aplicação](./aula01_JavaScript/index.html)
- [Código JavaScript](./aula01_JavaScript/script.js)
- [Arquivo CSS](./aula01_JavaScript/style.css)
- [Evidência — calculadora](./aula01_JavaScript/evidencias/calculadora.png)
- [Evidência — média](./aula01_JavaScript/evidencias/media-estudante.png)

### Aula 2 — Condicionais e validação

Laboratórios com entrada de dados, validação de campos e estruturas condicionais, além dos exercícios de fixação (par ou ímpar, desconto, acesso, saudação e temperatura).

- [Acesso à pasta da Aula 2](./aula02)
- [Laboratório 1 — verificador de idade](./aula02/Lab_01/index.html)
- [Código JavaScript do laboratório 1](./aula02/Lab_01/script.js)
- [Laboratório 2 — média e situação](./aula02/Lab_02/index.html)
- [Código JavaScript do laboratório 2](./aula02/Lab_02/script.js)
- [Evidências do laboratório 1](./aula02/Lab_01/evidencias)
- [Evidências do laboratório 2](./aula02/Lab_02/evidencias)
- [Evidência — exercícios 4 e 5](./aula02/exercicios-4-e-5.png)

| Média (Laboratório 2) | Situação |
|---:|---|
| Maior ou igual a 6 | Aprovado |
| Menor que 6 | Recuperação |

### Aula 3 — Cálculo e classificação de média

Aplicação web que recebe o nome do estudante e três notas, valida os dados e informa a média e a situação final. A lógica fica em funções separadas da interface.

- [Acesso à pasta da Aula 3](./aula03)
- [Abrir aplicação](./aula03/index.html)
- [Código JavaScript](./aula03/script.js)
- [Arquivo CSS](./aula03/estilo.css)
- [Evidência 1 — campo vazio](./aula03/evidencias/teste1-campo-vazio.png)
- [Evidência 2 — nota inválida](./aula03/evidencias/teste2-nota-invalida.png)
- [Evidência 3 — recuperação](./aula03/evidencias/teste3-media-5-recuperacao.png)
- [Evidência 4 — aprovado](./aula03/evidencias/teste4-media-7-aprovado.png)
- [Evidência 5 — reprovado](./aula03/evidencias/teste5-media-3-reprovado.png)

| Média | Situação |
|---:|---|
| Maior ou igual a 7 | Aprovado |
| De 5 a 6,9 | Recuperação |
| Menor que 5 | Reprovado |

### Unidade 6 — Frameworks CSS com Bootstrap e Vue

Calculadora que recebe duas notas e mostra a média e a situação. O Bootstrap cuida da aparência dos campos e do botão e faz cada campo ocupar a linha inteira no celular e metade da linha a partir de 768 px. O Vue guarda as notas com `v-model.number` e calcula o resultado quando o formulário é enviado.

- [Acesso à pasta](./FrameworkCSS)
- [Abrir aplicação](./FrameworkCSS/index.html)
- [Evidência](./FrameworkCSS/evidencia.png)
- [Material da Unidade 6](./FrameworkCSS/Material_Estudante_Unidade_6_CEUB.md)
- [Roteiro do laboratório (PDF)](./FrameworkCSS/Unidade_6_Calculadora_de_Media_Laboratorio.pdf)

| Média | Situação |
|---:|---|
| Maior ou igual a 7 | Aprovado |
| Menor que 7 | Em recuperação |

### Unidade 7 — Portfólio de TI

Portfólio pessoal com os projetos da disciplina, construído duas vezes para comparar um framework com as tecnologias nativas do navegador. As duas versões têm o mesmo visual e as mesmas funções: busca sem diferença de acentos, filtro por categoria, contagem de resultados e botão para limpar os filtros.

- [Acesso à pasta](./Portifolio)
- [Versão Bootstrap + Vue](./Portifolio/Portfolio_TI_Bootstrap_Vue.html)
- [Versão HTML, CSS e JavaScript](./Portifolio/Portfolio_TI_HTML_CSS_JS.html)
- [README do portfólio, com testes e comparação](./Portifolio/Readme.md)
- [Material da Unidade 7 (PDF)](./Portifolio/Unidade_7_Material_Estudante_Portfolio_TI_CEUB.pdf)

| Responsabilidade | Bootstrap + Vue | Nativo |
|---|---|---|
| Layout | Classes `row-cols-*` | CSS Grid com `@media` |
| Interação | `v-model`, propriedade computada e `v-for` | `addEventListener` e `hidden` |

## Como executar

Não é necessário instalar dependências ou configurar um servidor.

1. Clone o repositório:

```bash
git clone https://github.com/EnzoNoronhaCS/Projetos_web.git
```

2. Acesse o diretório:

```bash
cd Projetos_web
```

3. Abra o arquivo `.html` desejado diretamente no navegador. Por exemplo:

```bash
# Linux
xdg-open Portifolio/Portfolio_TI_HTML_CSS_JS.html

# macOS
open Portifolio/Portfolio_TI_HTML_CSS_JS.html

# Windows
start Portifolio/Portfolio_TI_HTML_CSS_JS.html
```

Os projetos também podem ser executados com a extensão **Live Server** do VS Code. As páginas da Unidade 6 e a versão Bootstrap + Vue do portfólio precisam de internet para carregar as bibliotecas. Nos exercícios que exibem resultados no console, abra as Ferramentas do Desenvolvedor (`F12`) e selecione **Console**.

## Autor

Desenvolvido por [Enzo Noronha Costa Sousa](https://github.com/EnzoNoronhaCS).
