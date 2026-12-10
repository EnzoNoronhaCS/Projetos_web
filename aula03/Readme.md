# Aula 03 — Calculadora de média com funções

Aplicação web que recebe o nome do estudante e três notas, valida os dados e informa a média e a situação final. A lógica de cálculo fica em funções separadas da interface.

| Média | Situação |
|---:|---|
| Maior ou igual a 7 | Aprovado |
| De 5 a 6,9 | Recuperação |
| Menor que 5 | Reprovado |

## Como executar

1. Abra a pasta `aula03`.
2. Abra o arquivo `index.html` no navegador.
3. Preencha o nome e as três notas e clique em **Calcular**.

## Arquivos

- `index.html` — estrutura da página e campos do formulário
- `estilo.css` — aparência da calculadora
- `script.js` — seleção dos elementos, validação, cálculo e classificação
- `evidencias/` — capturas de tela de cada teste

## Resultado dos testes

| Nº | Entrada | Resultado esperado | Resultado obtido | Evidência |
|---|---|---|---|---|
| 1 | Nome: Enzo · Notas: vazio, 8, 9 | Mensagem de preenchimento | Preencha todos os campos. | [ver](./evidencias/teste1-campo-vazio.png) |
| 2 | Nome: Enzo · Notas: 11, 8, 9 | Erro de nota fora de 0 a 10 | Use notas entre 0 e 10. | [ver](./evidencias/teste2-nota-invalida.png) |
| 3 | Nome: Enzo · Notas: 5, 5, 5 | Média 5 → Recuperação | Enzo: média 5.0. Situação: Recuperação. | [ver](./evidencias/teste3-media-5-recuperacao.png) |
| 4 | Nome: Enzo · Notas: 7, 7, 7 | Média 7 → Aprovado | Enzo: média 7.0. Situação: Aprovado. | [ver](./evidencias/teste4-media-7-aprovado.png) |
| 5 | Nome: Enzo · Notas: 3, 4, 2 | Média 3 → Reprovado | Enzo: média 3.0. Situação: Reprovado. | [ver](./evidencias/teste5-media-3-reprovado.png) |

Os cinco testes deram o resultado esperado.

# Registro de testes

| Nº | Entrada | Resultado esperado | Resultado obtido |
|---|---|---|---|
| 1 | Nome: Enzo · Notas: vazio, 8, 9 | Mensagem de preenchimento | Preencha todos os campos. |
| 2 | Nome: Enzo · Notas: 11, 8, 9 | Erro de nota fora de 0 a 10 | Use notas entre 0 e 10. |
| 3 | Nome: Enzo · Notas: 5, 5, 5 | Média 5 → Recuperação | Enzo: média 5.0. Situação: Recuperação. |
| 4 | Nome: Enzo · Notas: 7, 7, 7 | Média 7 → Aprovado | Enzo: média 7.0. Situação: Aprovado. |
| 5 | Nome: Enzo · Notas: 3, 4, 2 | Média 3 → Reprovado | Enzo: média 3.0. Situação: Reprovado. |

## Autor

Desenvolvido por [Enzo Noronha Costa Sousa](https://github.com/EnzoNoronhaCS).
