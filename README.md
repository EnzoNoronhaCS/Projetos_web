<div align="center">

# Desenvolvimento de Interface

**Atividades práticas da disciplina de Desenvolvimento de Interface**<br>
Análise e Desenvolvimento de Sistemas · Turma B · CEUB

<br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)
![Vue](https://img.shields.io/badge/Vue.js-4FC08D?style=for-the-badge&logo=vuedotjs&logoColor=white)

![Último commit](https://img.shields.io/github/last-commit/EnzoNoronhaCS/Projetos_web?style=flat-square&color=0f4c5c&label=%C3%BAltimo%20commit)
![Tamanho](https://img.shields.io/github/repo-size/EnzoNoronhaCS/Projetos_web?style=flat-square&color=e3a72f&label=tamanho)

<br>

[Projetos](#projetos) ·
[O que aprendi](#o-que-aprendi) ·
[Como executar](#como-executar) ·
[Estrutura](#estrutura) ·
[Autor](#autor)

</div>

---

## Sobre

Este repositório reúne tudo o que foi construído na disciplina, da primeira página em HTML até um portfólio pessoal feito em duas versões. Cada pasta é uma atividade completa, com o código, as capturas de tela dos testes e, quando pedido, um README próprio.

> Todos os projetos são páginas estáticas. Não é preciso instalar nada: basta abrir o `index.html` no navegador.

---

## Projetos

| | Projeto | O que faz | Tecnologias |
|:-:|---|---|---|
| **01** | [**O mundo do café**](./primeira-pagina-html5) | Página informativa com cabeçalho translúcido, galeria, tabela de preparos e layout responsivo. | HTML · CSS |
| **02** | [**Introdução ao JavaScript**](./aula01_JavaScript) | Exercícios no console, calculadora das quatro operações e calculadora de média com validação. | HTML · CSS · JS |
| **03** | [**Condicionais e validação**](./aula02) | Verificador de idade e calculadora de média que aponta qual campo está inválido. | HTML · CSS · JS |
| **04** | [**Média com funções**](./aula03) | Recebe nome e três notas e classifica em Aprovado, Recuperação ou Reprovado. | HTML · CSS · JS |
| **05** | [**Frameworks CSS**](./FrameworkCSS) | Calculadora de média responsiva com Bootstrap e Vue. | Bootstrap · Vue |
| **06** | [**Portfólio de TI**](./Portifolio) | Portfólio pessoal com busca e filtros, feito em duas versões para comparar framework e código nativo. | Bootstrap · Vue · JS |

---

### 01 · O mundo do café

Primeira página da disciplina, sobre café. Tem cabeçalho com efeito translúcido sobre foto, galeria com legendas, tabela de métodos de preparo, tipos de grão, curiosidades, link externo e imagem de fundo.

**[Abrir página](./primeira-pagina-html5/index.html)** · [Ver pasta](./primeira-pagina-html5)

---

### 02 · Aula 1 — Introdução ao JavaScript

Cadastro de usuário e exercícios de fixação no console. Na página, há uma calculadora das quatro operações, que avisa quando a divisão é por zero, e uma calculadora de média que só aceita notas de 0 a 10.

**[Abrir aplicação](./aula01_JavaScript/index.html)** · [JavaScript](./aula01_JavaScript/script.js) · [CSS](./aula01_JavaScript/style.css)

<details>
<summary><b>Evidências</b></summary>
<br>

- [Calculadora de operações](./aula01_JavaScript/evidencias/calculadora.png)
- [Calculadora de média](./aula01_JavaScript/evidencias/media-estudante.png)

</details>

---

### 03 · Aula 2 — Condicionais e validação

Dois laboratórios com entrada de dados, validação e estruturas condicionais, além dos exercícios de fixação: par ou ímpar, desconto, acesso, saudação e temperatura.

| Laboratório | Abrir | Código |
|---|---|---|
| Verificador de idade | [index.html](./aula02/Lab_01/index.html) | [script.js](./aula02/Lab_01/script.js) |
| Média e situação | [index.html](./aula02/Lab_02/index.html) | [script.js](./aula02/Lab_02/script.js) |

<details>
<summary><b>Evidências</b></summary>
<br>

- [Testes do verificador de idade](./aula02/Lab_01/evidencias)
- [Testes da média e situação](./aula02/Lab_02/evidencias)
- [Exercícios 4 e 5](./aula02/exercicios-4-e-5.png)

</details>

---

### 04 · Aula 3 — Média com funções

Aplicação que recebe o nome do estudante e três notas, valida os dados e mostra a média com a situação final. A lógica fica em funções separadas da interface.

| Média | Situação |
|:-:|:-:|
| 7 ou mais | Aprovado |
| de 5 a 6,9 | Recuperação |
| menos de 5 | Reprovado |

**[Abrir aplicação](./aula03/index.html)** · [JavaScript](./aula03/script.js) · [CSS](./aula03/estilo.css) · [README com o registro de testes](./aula03/Readme.md)

<details>
<summary><b>Evidências dos 5 testes</b></summary>
<br>

| Teste | Resultado | Captura |
|---|---|---|
| Campo vazio | Preencha todos os campos. | [ver](./aula03/evidencias/teste1-campo-vazio.png) |
| Nota 11 | Use notas entre 0 e 10. | [ver](./aula03/evidencias/teste2-nota-invalida.png) |
| Média 5 | Recuperação | [ver](./aula03/evidencias/teste3-media-5-recuperacao.png) |
| Média 7 | Aprovado | [ver](./aula03/evidencias/teste4-media-7-aprovado.png) |
| Média 3 | Reprovado | [ver](./aula03/evidencias/teste5-media-3-reprovado.png) |

</details>

---

### 05 · Unidade 6 — Frameworks CSS

Calculadora de duas notas em que o **Bootstrap** cuida da aparência e do layout e o **Vue** guarda as notas e calcula o resultado ao enviar o formulário. No celular, os campos ficam um embaixo do outro; a partir de 768 px, ficam lado a lado.

**[Abrir aplicação](./FrameworkCSS/index.html)** · [README da unidade](./FrameworkCSS/Readme.md) · [Material](./FrameworkCSS/Material_Estudante_Unidade_6_CEUB.md)

<details>
<summary><b>Capturas</b></summary>
<br>

| Tela estreita | Tela larga |
|:-:|:-:|
| <img src="./FrameworkCSS/evidencia-tela-estreita.png" width="200" alt="Calculadora em tela estreita"> | <img src="./FrameworkCSS/evidencia.png" width="480" alt="Calculadora em tela larga"> |

</details>

---

### 06 · Unidade 7 — Portfólio de TI

Portfólio pessoal com os projetos da disciplina, construído duas vezes para comparar um framework com as tecnologias nativas do navegador. As duas versões têm o mesmo visual e as mesmas funções: busca que ignora acentos, filtro por categoria, contagem de resultados e botão para limpar os filtros.

| Versão | Layout | Interação |
|---|---|---|
| [**Bootstrap + Vue**](./Portifolio/Portfolio_TI_Bootstrap_Vue.html) | Classes `row-cols-*` | `v-model`, propriedade computada e `v-for` |
| [**HTML, CSS e JavaScript**](./Portifolio/Portfolio_TI_HTML_CSS_JS.html) | CSS Grid com `@media` | `addEventListener` e `hidden` |

[README do portfólio, com testes e comparação](./Portifolio/Readme.md)

---

## O que aprendi

<table>
<tr>
<td valign="top" width="50%">

**Estrutura e estilo**
- Documentos HTML semânticos
- Listas, tabelas, links e imagens
- CSS Grid, `@media` e layout responsivo
- Grade do Bootstrap: `row`, `col-*` e `row-cols-*`

**Lógica**
- `let`, `const` e tipos de dados
- Operadores aritméticos, de comparação e lógicos
- Condicionais `if`, `else if` e `else`
- Funções, `some()` e template literals

</td>
<td valign="top" width="50%">

**DOM e eventos**
- `getElementById()` e `querySelector()`
- Leitura de campos com `value` e `Number()`
- Validação antes do cálculo
- `addEventListener()`, `textContent` e `hidden`

**Vue**
- `v-model` para ligar campos aos dados
- `@submit.prevent` para tratar o envio
- Propriedades computadas
- Listas dinâmicas com `v-for`

</td>
</tr>
</table>

---

## Como executar

**1. Clone o repositório**

```bash
git clone https://github.com/EnzoNoronhaCS/Projetos_web.git
cd Projetos_web
```

**2. Abra o projeto desejado no navegador**

```bash
# Linux
xdg-open Portifolio/Portfolio_TI_HTML_CSS_JS.html

# macOS
open Portifolio/Portfolio_TI_HTML_CSS_JS.html

# Windows
start Portifolio/Portfolio_TI_HTML_CSS_JS.html
```

Também dá para baixar pelo botão **Code → Download ZIP** ou abrir as páginas com a extensão **Live Server** do VS Code.

> [!NOTE]
> A Unidade 6 e a versão Bootstrap + Vue do portfólio carregam as bibliotecas pela internet. Nos exercícios que mostram resultados no console, aperte `F12` e abra a aba **Console**.

---

## Estrutura

```text
Projetos_web/
├── primeira-pagina-html5/    O mundo do café
├── aula01_JavaScript/        Introdução ao JavaScript
│   └── evidencias/
├── aula02/                   Condicionais e validação
│   ├── Lab_01/               Verificador de idade
│   └── Lab_02/               Média e situação
├── aula03/                   Média com funções
│   └── evidencias/
├── FrameworkCSS/             Unidade 6 · Bootstrap e Vue
├── Portifolio/               Unidade 7 · Portfólio de TI
└── README.md
```

---

## Autor

<div align="center">

<a href="https://github.com/EnzoNoronhaCS"><img src="https://github.com/EnzoNoronhaCS.png" width="110" alt="Foto de perfil de Enzo Noronha"></a>

**Enzo Noronha Costa Sousa**<br>
Estudante de Análise e Desenvolvimento de Sistemas · CEUB

[![GitHub](https://img.shields.io/badge/GitHub-EnzoNoronhaCS-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/EnzoNoronhaCS)

<sub>Disciplina de Desenvolvimento de Interface · Profa. Kadidja Valéria</sub>

</div>
