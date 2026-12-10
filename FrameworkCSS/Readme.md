# Unidade 6 — Calculadora de média com Bootstrap e Vue

Página que recebe duas notas de 0 a 10 e informa a média e a situação do estudante. O **Bootstrap** estiliza os campos e o botão e ajusta o layout ao tamanho da tela. O **Vue** guarda as notas digitadas, calcula a média quando o formulário é enviado e mostra o resultado.

| Média | Situação |
|---:|---|
| Maior ou igual a 7,0 | Aprovado |
| Menor que 7,0 | Em recuperação |

## Integrantes

- Enzo Noronha Costa Sousa

## Como executar

1. Baixe ou clone o repositório:

```bash
git clone https://github.com/EnzoNoronhaCS/Projetos_web.git
```

2. Abra a pasta `FrameworkCSS`.
3. Abra o arquivo `index.html` no navegador, com acesso à internet. O Bootstrap e o Vue são carregados por CDN.
4. Digite as duas notas e clique em **Calcular**.

## Testes

| Entrada ou ação | Resultado esperado | O que observamos |
|---|---|---|
| 8 e 6 | Média 7,0 · Aprovado | Média 7,0 · Aprovado |
| 6,5 e 7 | Média 6,75 · Em recuperação | Média 6,75 · Em recuperação |
| 0 e 10 | Média 5,0 · Em recuperação | Média 5,0 · Em recuperação |
| 11 e 8 | O navegador indica que 11 excede o limite. | O formulário não foi enviado e o navegador avisou que o valor deve ser menor ou igual a 10. |
| Primeiro campo vazio e 8 | O navegador solicita o preenchimento. | O formulário não foi enviado e o navegador pediu para preencher o campo. |
| Alterar uma nota depois de calcular | A mensagem anterior desaparece. | A mensagem sumiu assim que a nota foi alterada. |
| Diminuir e ampliar a janela | Os campos passam de uma coluna para duas a partir de 768 px. | Uma coluna até 767 px e duas colunas a partir de 768 px. |

## Responsividade

**Tela estreita:** os campos Nota 1 e Nota 2 ficam um embaixo do outro, cada um ocupando a largura inteira.

![Calculadora em tela estreita](./evidencia-tela-estreita.png)

**Tela larga:** a partir de 768 px, os dois campos ficam lado a lado, cada um com metade da largura. Isso acontece por causa das classes `col-12 col-md-6`: `col-12` ocupa a linha inteira em telas pequenas e `col-md-6` ocupa metade da linha a partir do tamanho médio (768 px).

![Calculadora em tela larga](./evidencia.png)

## Fechamento

**Qual classe do Bootstrap ajudou a organizar os campos?**
As classes `col-12 col-md-6`, dentro de um formulário com `row g-3`. Elas colocam um campo por linha no celular e dois lado a lado a partir de 768 px.

**Qual instrução do Vue chamou o cálculo ao enviar o formulário?**
A instrução `@submit.prevent="calcular"` no `<form>`. Ela chama o método `calcular` no envio, e o `.prevent` impede que a página recarregue.

## Tecnologias

- HTML5
- Bootstrap 5
- Vue 3

## Bootstrap o que é 

https://learn.microsoft.com/pt-br/power-pages/configure/bootstrap-overview

## Autor

Desenvolvido por [Enzo Noronha Costa Sousa](https://github.com/EnzoNoronhaCS).
