# Desenvolvimento de Interface — ADS

Repositório com as atividades práticas da disciplina **Desenvolvimento de Interface** do curso de **Análise e Desenvolvimento de Sistemas** (Turma B, CEUB).

O conteúdo reúne a primeira página em HTML e os laboratórios de JavaScript, cobrindo estruturação de páginas, estilização, lógica de programação, validação de dados, manipulação do DOM e resposta a eventos do usuário.

## Tecnologias utilizadas

- **HTML5** — estrutura das páginas e formulários
- **CSS3** — estilização e organização visual
- **JavaScript** — lógica, validação e interação

> Os projetos são estáticos e não utilizam frameworks ou dependências externas.

## Conteúdo do repositório

| Diretório | Conteúdo |
|---|---|
| [primeira-pagina-html5](./primeira-pagina-html5) | Primeira página em HTML e CSS, com o tema café. |
| [aula01_JavaScript](./aula01_JavaScript) | Introdução ao JavaScript: console, operadores e calculadoras. |
| [aula02](./aula02) | Entrada de dados, condicionais e validação. |
| [aula03](./aula03) | DOM, eventos, funções e cálculo de média. |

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
└── README.md
```

## Conteúdos estudados

- Estrutura de documentos HTML, listas, tabelas, links e imagens
- Estilização com CSS e layout responsivo
- Variáveis com `let` e `const` e tipos de dados
- Operadores aritméticos, de atribuição, comparação e lógicos
- Estruturas condicionais `if`, `else if` e `else`
- Conversão de valores com `Number()`
- Leitura de campos com `value` e `trim()`
- Validação de entradas antes do cálculo
- Seleção de elementos com `getElementById()` e `querySelector()`
- Manipulação do DOM com `textContent` e `innerHTML`
- Eventos com `addEventListener()`
- Funções, `some()`, template literals e `toFixed()`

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

3. Abra o arquivo `index.html` desejado diretamente no navegador. Por exemplo:

```bash
# Linux
xdg-open aula03/index.html

# macOS
open aula03/index.html

# Windows
start aula03/index.html
```

Os projetos também podem ser executados com a extensão **Live Server** do VS Code. Nos exercícios que exibem resultados no console, abra as Ferramentas do Desenvolvedor (`F12`) e selecione **Console**.

## Autor

Desenvolvido por [Enzo Noronha Costa Sousa](https://github.com/EnzoNoronhaCS).
