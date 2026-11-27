# JavaScript

Este repositório guarda o que estudei de JavaScript no navegador em três cursos. Aqui estão um jogo, cinco exercícios, exemplos curtos de cada tópico e uma apostila com a teoria. A primeira parte é uma vitrine para quem quer ver os projetos funcionando. A segunda, a [Apostila de JavaScript](#apostila-de-javascript), é para quem está começando e quer aprender a linguagem com códigos que dá para copiar e rodar.

**Tecnologias:** HTML5, CSS3, JavaScript (ES6+), DOM, BOM e Bootstrap 4.

**Site com os projetos funcionando:** [marcospontoexe.github.io/Javascript](https://marcospontoexe.github.io/Javascript/)

## Índice

- [Cursos](#cursos)
- [Projetos](#projetos)
  - [Mata Mosquito](#mata-mosquito)
- [Exercícios](#exercícios)
- [Exemplos por tópico](#exemplos-por-tópico)
- [Como executar](#como-executar)
- [Apostila de JavaScript](#apostila-de-javascript)
  - [O que é JavaScript](#o-que-é-javascript)
  - [Primeiro HTML com JavaScript](#primeiro-html-com-javascript)
  - [Entrada de dados](#entrada-de-dados)
  - [Variáveis](#variáveis)
  - [Números e operadores](#números-e-operadores)
  - [Condicionais](#condicionais)
  - [Laços de repetição](#laços-de-repetição)
  - [Arrays](#arrays)
  - [DOM](#dom)
  - [Como selecionar elementos](#como-selecionar-elementos)
  - [Eventos](#eventos)
  - [Exemplos de manipulação do DOM](#exemplos-de-manipulação-do-dom)
  - [Para continuar](#para-continuar)

## Cursos

| Curso | Plataforma | Material neste repositório |
| --- | --- | --- |
| [Curso de JavaScript e ECMAScript para Iniciantes](https://www.youtube.com/playlist?list=PLHz_AreHm4dlsK3Nr9GVvXCbpQyHQl1o1) | Curso em Vídeo (YouTube) | [curso em vídeo](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo) |
| [Desenvolvedor Web Completo](https://www.udemy.com/course/curso-desenvolvedor-web-completo/) | Udemy | [Desenvolvedor web completo](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvedor%20web%20completo) |
| [Desenvolvimento Web Completo](https://www.udemy.com/course/web-completo/) | Udemy | [Desenvolvimento Web Completo 2022](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022) |

## Projetos

### Mata Mosquito

<img src="https://github.com/marcospontoexe/Javascript/blob/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/PROJETOS/01-mata-mosca/imagens/game.png?raw=true" alt="Logotipo do jogo Mata Mosquito" width="180">

Jogo em que o jogador clica nos mosquitos que aparecem na tela antes que eles sumam. Cada mosquito que escapa esvazia um dos três corações. Com os três vazios, o próximo que escapar encerra a partida. Quem aguentar até o fim do cronômetro, que começa em 15 segundos, vence.

- Três níveis de dificuldade (Normal, Difícil e Chuck Norris) mudam o intervalo em que um mosquito novo aparece: 1,5 s, 1 s e 0,75 s. Esses valores estão no `jogo.js`, na variável `criaMosquitoTempo` (1500, 1000 e 750 ms), e os 15 segundos estão na variável `tempo`.
- Cada mosquito surge com posição, tamanho e direção aleatórios, dentro de uma área que acompanha o tamanho da janela.
- Conceitos praticados: `setInterval`/`clearInterval`, `Math.random`, criação e remoção de elementos com o DOM, navegação entre páginas com `window.location` e layout com Bootstrap 4.
- [Jogar online](https://marcospontoexe.github.io/Javascript/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/PROJETOS/01-mata-mosca/index.html) · [Código-fonte](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/PROJETOS/01-mata-mosca)

O jogo tem quatro páginas, ligadas assim:

```mermaid
flowchart TD
    A["index.html: escolha do nível"] --> B{Nível escolhido?}
    B -->|Não| C([Alerta pede um nível])
    C --> A
    B -->|Sim| D["app.html?nivel: partida"]
    D -->|Cronômetro terminou| E[vitoria.html]
    D -->|Mosquito escapou com os 3 corações vazios| F[fim_de_jogo.html]
    E -->|Reiniciar| A
    F -->|Reiniciar| A
```

Os retângulos com nome de arquivo são as páginas, e as setas mostram o que leva de uma a outra. O losango é a checagem que o `index.html` faz quando o jogador clica em **Iniciar Jogo**, e a caixa arredondada é o alerta que aparece se nenhum nível foi escolhido.

O nível escolhido no `index.html` chega ao `app.html` pela query string, o trecho da URL depois do `?` (por exemplo, `app.html?dificil`), e o `jogo.js` o lê com `window.location.search`. Abrir o `app.html` direto também funciona, mas sempre no nível Normal: sem nada na query string, o jogo fica com o intervalo padrão de 1,5 s.

## Exercícios

Os cinco exercícios são do Curso em Vídeo. Cada um fica numa pasta com `index.html`, `script.js` e `style.css`.

| Exercício | O que faz | Conceitos praticados | Online |
| --- | --- | --- | --- |
| [Hora do dia](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/01-horas) | Lê a hora do sistema ao abrir a página e mostra "Bom dia", "Boa tarde" ou "Boa noite", com imagem e cor de fundo de acordo com o período. | `Date`, `if/else`, estilos alterados pelo DOM | [abrir](https://marcospontoexe.github.io/Javascript/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/01-horas/index.html) |
| [Verificador de idade](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/02-idade) | Calcula a idade a partir do ano de nascimento e mostra uma foto da faixa etária (bebê, criança, adolescente, jovem, adulto ou idoso) de acordo com o sexo escolhido. | Validação de entrada, `if/else` encadeado, criação de `<img>` pelo DOM | [abrir](https://marcospontoexe.github.io/Javascript/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/02-idade/index.html) |
| [Contador](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/03-contador) | Conta de um número inicial até um final, em ordem crescente ou regressiva, com o passo informado pelo usuário. | Laço `for`, validação de entrada, emojis com `\u{...}` | [abrir](https://marcospontoexe.github.io/Javascript/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/03-contador/index.html) |
| [Tabuada](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/04-tabuada) | Gera a tabuada de 0 a 10 do número digitado e a mostra numa caixa de seleção. | Laço `for`, `createElement` e `appendChild` | [abrir](https://marcospontoexe.github.io/Javascript/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/04-tabuada/index.html) |
| [Analisador de números](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/05-funcao%2Barray) | Guarda números de 1 a 100 sem repetição e, ao concluir, mostra quantidade, maior, menor, soma e média. | Arrays (`push`, `indexOf`), funções, laço `for...in` | [abrir](https://marcospontoexe.github.io/Javascript/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/05-funcao%2Barray/index.html) |

## Exemplos por tópico

Exemplos curtos, um por assunto, separados pelo curso de onde vieram:

- **Curso em Vídeo:** [variáveis](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/01-variaveis), [operadores](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/02-operadores), [botão](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/03-botao), [DOM](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/04-DOM), [eventos](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/05-eventos) (lâmpada, menu e soma de valores), [condições](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/06-condi%C3%A7%C3%B5es) (`if` e `switch`), [arrays](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/08-variaveis_compostas(array)/01-array), [funções](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/09-funcoes) e [objetos](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/10-objeto).
- **Udemy – Desenvolvedor Web Completo:** objetos nativos [`Math`](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvedor%20web%20completo/01-math), [`String`](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvedor%20web%20completo/02-string) e [`Date`](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvedor%20web%20completo/03-date), e [objetos literais](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvedor%20web%20completo/04-objeto).
- **Udemy – Desenvolvimento Web Completo:** [funções](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/01-funcoes) (anônimas, callback, strings, datas e parâmetros variáveis), [eventos](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/02-eventos) (teclado, janela e formulário), [estilos pelo DOM](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/03-DOM), [tratamento de erros](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/04-tratamento%20de%20erro) e [BOM](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/Udemy/Desenvolvimento%20Web%20Completo%202022/05-BOM) (`window`, `screen`, `location` e temporizadores).

## Como executar

Não há nada para instalar nem compilar: os arquivos são HTML, CSS e JavaScript puros e rodam direto no navegador. O jeito mais rápido é abrir o [site](https://marcospontoexe.github.io/Javascript/) e escolher o projeto ou o exercício.

Para rodar no seu computador:

1. Baixe o repositório pelo botão **Code → Download ZIP** do GitHub ou com o Git:

   ```bash
   git clone https://github.com/marcospontoexe/Javascript.git
   ```

2. Abra no navegador o `index.html` da raiz do repositório. É a mesma página inicial do site, com links para o jogo, os exercícios e os exemplos por tópico. Se preferir, abra direto o `.html` do exemplo que quiser ver.

O Mata Mosquito carrega o Bootstrap pela internet. Sem conexão, o jogo funciona, mas nas telas de início e de fim o seletor de nível e os botões perdem a formatação e ficam encostados à esquerda.

---

## Apostila de JavaScript

Esta apostila resume a teoria dos cursos para quem está começando. Ela cobre a sintaxe básica do JavaScript e o uso do DOM para mudar uma página HTML. Cada tópico traz um código pronto e, quando existe, o link para o exemplo correspondente neste repositório.

Para testar os códigos:

- Os trechos que começam com `<!DOCTYPE html>` são páginas completas. Salve o trecho num arquivo `.html` e abra o arquivo no navegador. Todas têm a linha `<meta charset="utf-8">`, que faz os acentos aparecerem certos quando o arquivo é aberto do seu computador.
- Os trechos curtos de JavaScript com valores de exemplo podem ser colados no console do navegador. Para abrir o console, aperte F12 e escolha a aba **Console**.
- Trechos com palavras como `condição` ou `expression` no lugar dos valores mostram só o formato do comando e não rodam sozinhos.

### O que é JavaScript

O JavaScript, ou só JS, é a linguagem de programação que roda no navegador, do lado do cliente, isto é, no computador de quem está vendo a página (o servidor é o computador que envia a página). É uma linguagem completa, com variáveis, condicionais (`if/else`), laços de repetição (`for/while`) e funções. Nasceu para a web, mas serve para outros tipos de programa.

> Hoje o JavaScript também roda no servidor, com o [Node.js](https://nodejs.org/pt-br/about/), um ambiente que executa JS fora do navegador. Esta apostila trata só do JavaScript no navegador.

O JavaScript foi criado por Brendan Eich em 1995 e virou padrão da [Ecma International](https://www.ecma-international.org/) em 1997. O nome oficial do padrão é ECMA-262, e o da linguagem, ECMAScript. Apesar do nome, JavaScript não é Java: são linguagens diferentes, no conceito e no projeto.

#### HTML, CSS e JavaScript

Cada uma das três linguagens cuida de uma parte da página:

- O HTML define o conteúdo e a estrutura: títulos, parágrafos, botões e imagens.
- O CSS define a aparência desse conteúdo, como cores, fontes, tamanhos e posição.
- O JavaScript cuida da interatividade. Ele reage às ações de quem usa a página e muda o conteúdo enquanto ela está aberta.

![Três ícones de arquivo: HTML para o conteúdo, CSS para o estilo e JavaScript para a interatividade](https://github.com/marcospontoexe/Javascript/blob/main/imagens/1.jpeg)

### Primeiro HTML com JavaScript

Esta página tem um botão que, ao ser clicado, escreve a data e a hora atuais logo abaixo dele.

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
</head>
<body>

<h2>Meu primeiro Javascript</h2>

<button type="button" onclick="document.getElementById('textoDataHora').innerHTML = Date()">
Clique em mim para apresentar a data e hora atuais.</button>

<!-- Parágrafo vazio: depois do clique, o JavaScript coloca a data e a hora aqui -->
<p id="textoDataHora"></p>

</body>
</html>
```

O que acontece no código:

- O `<button>` tem o atributo `onclick`, que diz o que fazer quando alguém clica no botão.
- No clique, o JavaScript procura o elemento com `id="textoDataHora"`, que é o parágrafo `<p>`, e troca o conteúdo dele.
- A propriedade `innerHTML` lê ou troca o conteúdo HTML de dentro de um elemento, incluindo texto e tags.
- A função `Date()` devolve a data e a hora atuais em forma de texto.
- Como o `<p>` vem depois do `<button>`, a data aparece logo abaixo do botão, como mostra a imagem a seguir.

![Página com o título "Meu primeiro Javascript", o botão já clicado e, abaixo dele, a data e a hora preenchidas pelo JavaScript](https://github.com/marcospontoexe/Javascript/blob/main/imagens/2.jpeg)

#### Onde colocar o script

Quando o `<script>` fica no fim do `<body>`, o navegador já leu todos os elementos da página antes de rodar o código, e o JavaScript consegue encontrá-los. Se o script ficar no `<head>`, ele roda antes de o navegador ler o `<body>`, e os elementos ainda não existem. Para garantir que a página está pronta, seja qual for a posição do script, use o evento `DOMContentLoaded`, explicado em [Eventos](#eventos).

#### Eventos em atributos HTML

Neste exemplo, o clique foi definido direto no atributo `onclick` do botão. É o jeito mais fácil, mas não é uma boa prática: mistura o comportamento (JavaScript) com a estrutura (HTML), e cada elemento fica com uma única função por evento. Os primeiros exemplos usam essa forma para simplificar. A forma recomendada, com `addEventListener`, também está em [Eventos](#eventos).

[Veja um exemplo de botão com `onclick`](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/03-botao).

### Entrada de dados

Esta página pergunta o nome e o número favorito de quem a abre e escreve as respostas na tela. As perguntas são feitas com `prompt`, uma caixa de diálogo do navegador onde a pessoa digita a resposta.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
</head>
<body>
    <h2>Demonstração de JavaScript</h2>
    <p id="nom">Para conhecer você, clique no botão abaixo</p>
    <p id="num"></p>
    <br>
    <p id="tp_nom"></p>
    <p id="tp_num"></p>
    <button type="button" onclick="myFunction()">Ao acionar este botão, vou conhecer você!</button>

    <script>
    // Declara uma função sem parâmetros de entrada.
    function myFunction() {

        // Declara as variáveis "nom" e "num" e guarda nelas o que o usuário digitar no prompt
        let nom = prompt("Qual o seu nome? ");
        let num = prompt("Qual o seu número favorito? ");

        // Usa as respostas do usuário para apresentar a informação no HTML
        document.getElementById("nom").innerHTML = "Olá " + nom + "! É muito bom conhecer você!";
        document.getElementById("num").innerHTML = num + " também é meu número preferido! :D";

        // Mostra o tipo de dado das variáveis "nom" e "num" nos elementos com id="tp_nom" e id="tp_num"
        document.getElementById("tp_nom").innerHTML = "A variável \"nom\" é uma " + typeof nom;
        document.getElementById("tp_num").innerHTML = "A variável \"num\" é uma " + typeof num;

    }
    </script>
</body>
</html>
```

O que acontece no código:

- Comentários de uma linha começam com `//`. Comentários de várias linhas ficam entre `/*` e `*/`.
- `function myFunction() { ... }` declara uma função, um bloco de código com nome que só roda quando é chamado. Esta não recebe parâmetros.
- O botão chama a função pelo atributo `onclick="myFunction()"`.
- `let` cria uma variável. A seção [Variáveis](#variáveis) explica os detalhes.
- Cada comando termina com `;`, e as chaves `{ ... }` agrupam um conjunto de comandos. O JavaScript coloca o `;` sozinho em muitos casos, mas escrever evita surpresas.
- O `+` junta textos. Em programação, um texto é chamado de string.
- Para escrever aspas duplas dentro de uma string que já está entre aspas duplas, coloque uma barra invertida antes delas. Assim, `"A variável \"nom\" é uma "` aparece na tela como `A variável "nom" é uma`.
- `typeof` diz o tipo de uma variável. As duas aparecem como `string`, até o número favorito, porque o `prompt` sempre devolve texto. Para fazer contas com ele, converta antes com `Number(num)`.

![Página "Demonstração de JavaScript" antes do clique no botão "Ao acionar este botão, vou conhecer você!"](https://github.com/marcospontoexe/Javascript/blob/main/imagens/3.jpeg)

### Variáveis

Uma variável é um nome que guarda um valor para ser usado depois. No JavaScript atual, as variáveis são declaradas com `let` ou `const`.

[Veja um exemplo](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/01-variaveis).

Use `let` para uma variável cujo valor pode mudar depois. Ela só existe dentro do bloco `{ ... }` em que foi criada, o que se chama escopo de bloco.

```js
let meuNome;          // Declara a variável
meuNome = 'Pedro';    // Atribui um valor à variável

let idade = 27;       // Declara e atribui um valor na mesma linha
```

Use `const` para uma constante: o valor é atribuído uma vez e não pode ser trocado. A constante também tem escopo de bloco.

```js
const a = 5;
const b = 6;          // Os valores de 'a' e 'b' não podem ser alterados

let soma = a + b;     // soma vale 11, mas pode ser alterada depois
```

#### E o var?

O `let` e o `const` entraram no JavaScript em 2015, na versão chamada ES6. Antes deles, as variáveis eram declaradas com `var`, que ainda funciona:

```js
var variavelGlobal = 'Var tem escopo de função ou global';
```

O problema do `var` é o escopo. Uma variável criada com ele dentro de um `if` ou de um `for` continua existindo fora do bloco, e isso abre espaço para bugs difíceis de achar:

```js
if (true) {
  var x = 1;
  let y = 2;
}
console.log(x);   // 1: o var continua existindo fora do bloco
console.log(y);   // Erro "y is not defined": o let só existe dentro do bloco
```

Por isso, prefira `let` e `const`, que todos os navegadores atuais aceitam. Alguns exemplos antigos deste repositório ainda usam `var` porque seguem o estilo das aulas.

Para saber mais: [W3Schools – variáveis](https://www.w3schools.com/js/js_variables.asp), [W3Schools – let](https://www.w3schools.com/js/js_let.asp), [W3Schools – const](https://www.w3schools.com/js/js_const.asp) e [MDN – variáveis](https://developer.mozilla.org/pt-BR/docs/Learn/JavaScript/First_steps/Variables).

### Números e operadores

O JavaScript usa um único tipo, `number`, tanto para números inteiros quanto para números com casas decimais. Para conferir, cole no console:

```js
let A = 10;      // Número inteiro
let B = 7.89;    // Número com casas decimais
typeof A;        // 'number'
typeof B;        // 'number'
```

[Veja um exemplo](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/02-operadores).

Nas três tabelas abaixo, a coluna Resultado mostra o que o console devolve quando você cola o código da coluna Exemplo.

#### Operadores aritméticos

| Operador | Descrição         | Exemplo           | Resultado |
|----------|-------------------|-------------------|-----------|
| `+`      | Soma              | `3 + 4`           | `7`       |
| `-`      | Subtração         | `8 - 3`           | `5`       |
| `*`      | Multiplicação     | `2 * 7`           | `14`      |
| `**`     | Exponenciação     | `3 ** 2`          | `9`       |
| `/`      | Divisão           | `8 / 2`           | `4`       |
| `%`      | Resto da divisão  | `9 % 2`           | `1`       |
| `++`     | Incremento (+1)   | `x = 3; x++; x`   | `4`       |
| `--`     | Decremento (-1)   | `x = 3; x--; x`   | `2`       |

#### Operadores de atribuição

Cada um faz uma conta com a própria variável e guarda o resultado nela. Por exemplo, `x += 4` é o mesmo que `x = x + 4`.

| Operador | Equivale a   | Exemplo                 | Resultado |
|----------|--------------|-------------------------|-----------|
| `+=`     | `x = x + y`  | `x = 3; x += 4; x`      | `7`       |
| `-=`     | `x = x - y`  | `x = 3; x -= 4; x`      | `-1`      |
| `*=`     | `x = x * y`  | `x = 3; x *= 4; x`      | `12`      |
| `/=`     | `x = x / y`  | `x = 30; x /= 2; x`     | `15`      |
| `%=`     | `x = x % y`  | `x = 30; x %= 4; x`     | `2`       |
| `**=`    | `x = x ** y` | `x = 3; x **= 2; x`     | `9`       |

#### Operadores de comparação

Uma comparação sempre devolve `true` (verdadeiro) ou `false` (falso).

| Operador | Descrição                                        | Exemplo        | Resultado |
|----------|--------------------------------------------------|----------------|-----------|
| `==`     | Igualdade de valor                               | `5 == "5"`     | `true`    |
| `===`    | Igualdade de valor e de tipo (igualdade estrita) | `5 === "5"`    | `false`   |
| `!=`     | Diferença de valor                               | `5 != 2 + 3`   | `false`   |
| `!==`    | Diferença de valor ou de tipo                    | `5 !== "5"`    | `true`    |
| `<`      | Menor                                            | `5 < 10`       | `true`    |
| `>`      | Maior                                            | `5 > 10`       | `false`   |
| `<=`     | Menor ou igual                                   | `5 <= 5 + 3`   | `true`    |
| `>=`     | Maior ou igual                                   | `5 >= 13`      | `false`   |

Prefira `===` e `!==`. O `==` converte os tipos antes de comparar, e por isso `5 == "5"` dá `true` mesmo comparando um número com um texto.

Para saber mais: [W3Schools – operadores](https://www.w3schools.com/js/js_operators.asp) e [MDN – matemática básica](https://developer.mozilla.org/pt-BR/docs/Learn/JavaScript/First_steps/Math).

### Condicionais

As condicionais permitem que o programa tome decisões, executando um bloco de código ou outro conforme uma condição.

[Veja exemplos de `if` e `switch`](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/06-condi%C3%A7%C3%B5es).

#### if e else

O `if` executa um bloco só quando a condição é verdadeira:

```js
if (condição) {
  // bloco executado se a "condição" for VERDADEIRA
}
```

Para testar várias condições em sequência, encadeie com `else if` e termine com `else`, que roda quando nenhuma condição anterior foi verdadeira:

```js
if (condição1) {
  // bloco executado se a "condição1" for VERDADEIRA
} else if (condição2) {
  // bloco executado se a "condição1" for FALSA e a "condição2" for VERDADEIRA
} else {
  // bloco executado se a "condição1" e a "condição2" forem FALSAS
}
```

Para saber mais: [W3Schools – if...else](https://www.w3schools.com/js/js_if_else.asp) e [MDN – if...else](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/if...else).

#### switch

O `switch` compara uma expressão com vários valores e executa o bloco do `case` que for igual a ela. É uma alternativa mais organizada a uma sequência longa de `if/else` que testa sempre a mesma variável.

```js
switch(expression) {
  case x:
    // bloco executado se "expression" for igual a x
    break;
  case y:
    // bloco executado se "expression" for igual a y
    break;
  default:
    // bloco executado se "expression" for diferente de x e de y
}
```

O `break` encerra o `switch`. Sem ele, o código continua e executa também os blocos dos `case` seguintes, mesmo que eles não sejam iguais à expressão. Isso serve quando vários valores devem rodar o mesmo bloco; nos outros casos, termine cada `case` com `break`.

Para saber mais: [W3Schools – switch](https://www.w3schools.com/js/js_switch.asp) e [MDN – switch](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/switch).

### Laços de repetição

Um laço de repetição (loop) repete um bloco de código enquanto uma condição for verdadeira. O `for` reúne numa só linha o valor inicial, a condição e o incremento:

```js
for (let i = 0; i < 5; i++) {
  console.log("O número é " + i);
}
```

O `while` só recebe a condição, e o incremento fica dentro do bloco. Este código mostra no console as mesmas cinco linhas do anterior, de `O número é 0` a `O número é 4`:

```js
let i = 0;
while (i < 5) {
  console.log("O número é " + i);
  i++;
}
```

Se faltar o `i++`, a condição nunca fica falsa e o laço não termina.

Os exercícios [Contador](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/03-contador) e [Tabuada](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/EXERC%C3%8DCIOS/04-tabuada) usam o `for` na prática.

Para saber mais: [W3Schools – for](https://www.w3schools.com/js/js_loop_for.asp), [MDN – for](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/for), [W3Schools – while](https://www.w3schools.com/js/js_loop_while.asp) e [MDN – while](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/while).

### Arrays

Um array é uma variável que guarda uma lista ordenada de valores:

```js
const frutas = ['Abacate', 'Uva', 'Limão'];
```

Cada item tem uma posição, chamada índice, que começa em 0: `frutas[0]` é `'Abacate'` e `frutas[1]` é `'Uva'`. A propriedade `length` diz quantos itens o array tem. Para passar por todos os itens, o mais comum é usar um laço `for`, como nesta página:

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
</head>
<body>
<h2>JavaScript Arrays</h2>
<p id="texto1"></p>
<p id="texto2"></p>
<p id="texto3"></p>
<script>
  const frutas = ['Abacate', 'Uva', 'Limão'];
  const minhaFruta = frutas[1];   // Uva (o índice começa em 0)
  const fTam = frutas.length;     // Total de itens do array: 3
  document.getElementById("texto1").innerHTML = 'Minha fruta = ' + minhaFruta;
  document.getElementById("texto2").innerHTML = 'Total de frutas = ' + fTam;

  let text = "<ul>";                        // Começa o HTML da lista
  for (let i = 0; i < fTam; i++) {          // Percorre o array e
    text += "<li>" + frutas[i] + "</li>";   // acrescenta um item por fruta
  }
  text += "</ul>";                                    // Fecha o HTML da lista
  document.getElementById("texto3").innerHTML = text; // Mostra a lista de frutas
</script>
</body>
</html>
```

![Página "JavaScript Arrays" com "Minha fruta = Uva", "Total de frutas = 3" e a lista Abacate, Uva e Limão](https://github.com/marcospontoexe/Javascript/blob/main/imagens/4.jpeg)

[Veja um exemplo](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/08-variaveis_compostas(array)/01-array).

Para saber mais: [W3Schools – arrays](https://www.w3schools.com/js/js_arrays.asp) e [MDN – Array](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array).

### DOM

O DOM (Document Object Model) é a forma como o navegador representa a página: cada tag do HTML vira um objeto numa árvore, e o JavaScript consegue ler e alterar qualquer um deles.

Na imagem abaixo, o `window` é a janela do navegador. Dentro dele estão o `document`, que é a página, e objetos como `location` (o endereço da página) e `history` (o histórico de navegação). Esses objetos da janela formam o BOM (Browser Object Model). A partir do `document`, a árvore segue a estrutura do HTML: `html`, que se divide em `head` e `body`, e assim por diante.

![Árvore DOM: window no topo, ligado a location, document e history; document leva a html, que se divide em head (com meta e title) e body (com h1, dois p, sendo um deles com strong, e div)](https://github.com/marcospontoexe/Javascript/blob/main/imagens/5.jpg)

[Veja um exemplo](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/04-DOM).

Os principais tipos de objeto da árvore são:

- **Node (nó):** o tipo base. Todo item da árvore é um nó, e por isso elementos, atributos e textos podem ser tratados de forma parecida.
- **Element (elemento):** uma tag HTML, como `<p>` ou `<div>`.
- **Attr (atributo):** um atributo de um elemento, como o `id` ou o `src`.
- **Text (texto):** o texto que fica dentro de um elemento.
- **Document:** a página inteira. É pelo `document` que o JavaScript começa a procurar os elementos.

Para saber mais: [MDN – introdução ao DOM](https://developer.mozilla.org/pt-BR/docs/Web/API/Document_Object_Model/Introduction) e [W3Schools – HTML DOM](https://www.w3schools.com/js/js_htmldom.asp).

### Como selecionar elementos

Para mudar um elemento (o texto, o estilo, o foco), o JavaScript primeiro precisa encontrá-lo. Os métodos mais usados são estes:

- `document.getElementById('id')` devolve o elemento com aquele `id`. O `id` deve ser único na página; se houver repetição, o método devolve o primeiro.
- `document.getElementsByClassName('classe')` devolve uma coleção, parecida com um array, com todos os elementos que têm aquela classe. Para pegar só o primeiro, use o índice: `document.getElementsByClassName('classe')[0]`.
- `document.querySelector('seletor')` devolve o primeiro elemento que combina com um seletor CSS. O seletor pode ser um `id`, uma classe, uma tag ou uma combinação deles, como em `document.querySelector('#meuId')` ou `document.querySelector('.minhaClasse p')`.
- `document.querySelectorAll('seletor')` funciona como o anterior, mas devolve todos os elementos que combinam com o seletor. Por exemplo, `document.querySelectorAll('.class1 p')` devolve todos os `<p>` que estão dentro de um elemento com `class="class1"`.

Para saber mais: [W3Schools – elementos do DOM](https://www.w3schools.com/js/js_htmldom_elements.asp) e, na MDN, [getElementById](https://developer.mozilla.org/pt-BR/docs/Web/API/Document/getElementById), [getElementsByClassName](https://developer.mozilla.org/pt-BR/docs/Web/API/Document/getElementsByClassName), [getElementsByName](https://developer.mozilla.org/pt-BR/docs/Web/API/Document/getElementsByName), [getElementsByTagName](https://developer.mozilla.org/pt-BR/docs/Web/API/Document/getElementsByTagName), [querySelector](https://developer.mozilla.org/pt-BR/docs/Web/API/Document/querySelector) e [querySelectorAll](https://developer.mozilla.org/pt-BR/docs/Web/API/Document/querySelectorAll).

### Eventos

Um evento é algo que acontece na página, como um clique, uma tecla apertada ou o envio de um formulário, e o JavaScript pode reagir a ele. A forma recomendada de ligar um evento a um elemento é o método `addEventListener`, no lugar do atributo `onclick` usado nos primeiros exemplos. Para o código não procurar elementos que ainda não foram carregados, ele costuma ficar dentro do evento `DOMContentLoaded`.

[Veja exemplos com eventos](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/05-eventos).

#### Principais eventos

| Evento      | Quando acontece                                   |
|-------------|---------------------------------------------------|
| `click`     | Um elemento é clicado.                            |
| `mouseover` | O ponteiro do mouse entra num elemento.           |
| `mouseout`  | O ponteiro do mouse sai de um elemento.           |
| `keydown`   | Uma tecla é pressionada.                          |
| `keyup`     | Uma tecla é solta.                                |
| `change`    | O valor de um campo de formulário muda.           |
| `submit`    | Um formulário é enviado.                          |
| `focus`     | Um elemento recebe o foco.                        |
| `blur`      | Um elemento perde o foco.                         |

#### addEventListener

O `addEventListener` liga uma função a um evento de um elemento. Um mesmo elemento pode ter várias funções para o mesmo evento, e uma não apaga a outra. Com o atributo `onclick`, cada nova função substitui a anterior.

```js
// Adiciona o evento de clique a um botão com id="meuBotao"
document.getElementById('meuBotao').addEventListener('click', function() {
    alert('Botão clicado!');
});

// Adiciona o evento de mudança de valor a um campo com id="cpf"
document.getElementById('cpf').addEventListener('change', function() {
    alert('Realizando validação do CPF!');
});
```

Esse trecho só funciona numa página que tenha um botão com `id="meuBotao"` e um campo com `id="cpf"`.

#### DOMContentLoaded

O evento `DOMContentLoaded` é disparado quando o navegador termina de ler o HTML da página. A partir desse momento, todos os elementos já existem e podem ser acessados. Colocar o código dentro dele evita erros de elemento não encontrado, mesmo que o `<script>` esteja no `<head>`.

```js
document.addEventListener('DOMContentLoaded', function() {
    // Avisa no console que a página foi carregada
    console.log('O DOM foi completamente carregado e analisado.');
    // Aqui entra o código que mexe nos elementos da página
});
```

A página a seguir usa o `addEventListener` e o `DOMContentLoaded` juntos, com três eventos distribuídos entre dois botões.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Exemplo de Eventos com JavaScript</title>
</head>
<body>

    <h2>Exemplo de Múltiplos Eventos com JavaScript</h2>

    <button id="botaoClique">Clique em mim</button>
    <button id="botaoHover">Passe o mouse sobre mim</button>
    <p id="mensagemClique"></p>
    <p id="mensagemHover"></p>

    <script>
    // Adiciona o evento de carregamento da página ao documento
    document.addEventListener('DOMContentLoaded', function() {

        // Atribui o evento de clique ao primeiro botão
        const botaoClique = document.getElementById('botaoClique');
        botaoClique.addEventListener('click', function() {
            const mensagemClique = document.getElementById('mensagemClique');
            mensagemClique.innerHTML = 'O botão de clique foi clicado!';
        });

        // Atribui o evento de mouseover ao segundo botão
        const botaoHover = document.getElementById('botaoHover');
        botaoHover.addEventListener('mouseover', function() {
            const mensagemHover = document.getElementById('mensagemHover');
            mensagemHover.innerHTML = 'Você passou o mouse sobre o botão!';
        });

        // Atribui o evento de mouseout ao segundo botão
        botaoHover.addEventListener('mouseout', function() {
            const mensagemHover = document.getElementById('mensagemHover');
            mensagemHover.innerHTML = 'Você tirou o mouse do botão!';
        });

    });
    </script>
</body>
</html>
```

Como a página funciona:

- O código todo está dentro do `DOMContentLoaded`, então só roda depois que o navegador leu a página inteira.
- O botão "Clique em mim" (`botaoClique`) tem um evento `click`. Ao clicar nele, o parágrafo `mensagemClique` mostra "O botão de clique foi clicado!".
- O botão "Passe o mouse sobre mim" (`botaoHover`) tem dois eventos. No `mouseover`, quando o mouse entra no botão, o parágrafo `mensagemHover` mostra "Você passou o mouse sobre o botão!". No `mouseout`, quando o mouse sai, a mensagem muda para "Você tirou o mouse do botão!".

### Exemplos de manipulação do DOM

Os cinco exemplos abaixo selecionam elementos e mudam a página. Cada um altera uma coisa diferente: vários elementos de uma vez, um atributo, o conteúdo, o estilo e a visibilidade. O primeiro roda sozinho quando a página abre; nos outros quatro, a mudança acontece no clique de um botão.

#### Exemplo 1: alterar vários elementos de uma vez

O laço `for` percorre os três `<p>` de dentro da `<div class="textos">` e escreve um número em cada um.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8">
  <title>Teste de Comandos JS</title>
  <style>
    html {
      font-family: 'Lucida Sans';
    }
    body {
      width: 70%;
      max-width: 900px;
      min-width: 500px;
      margin: 0 40px;
    }
  </style>
</head>
<body>
  <h2>Comandos JS</h2>
  <h4>Laço de repetição</h4>
  <div class="textos">
    <p class="texto1"></p>
    <p class="texto2"></p>
    <p class="texto3"></p>
  </div>
  <script>
    // Seleciona todos os <p> dentro de .textos
    const textos = document.querySelectorAll('.textos p');
    for (let i = 0; i < textos.length; i++) {
      textos[i].textContent = i + 1;
    }
  </script>
</body>
</html>
```

O que acontece no código:

- `querySelectorAll('.textos p')` devolve uma NodeList, uma lista parecida com um array, com os três `<p>` de dentro de `.textos`.
- `textos.length` dá o total de itens da lista, 3, e o laço usa esse valor para saber quando parar.
- A cada volta, `textContent` troca o texto de um parágrafo pelo número `i + 1`, que vai de 1 a 3.
- Aqui o `DOMContentLoaded` não faz falta, porque o `<script>` está no fim do `<body>` e os parágrafos já existem quando ele roda.

![Página "Comandos JS" com os números 1, 2 e 3, um em cada parágrafo](https://github.com/marcospontoexe/Javascript/blob/main/imagens/6.jpeg)

#### Exemplo 2: alterar um atributo

Dois botões trocam o atributo `src` de uma `<img>` (o endereço do arquivo da imagem) para acender ou apagar uma lâmpada.

As imagens da lâmpada não estão neste repositório. Para o exemplo funcionar, crie uma pasta `img` ao lado do arquivo HTML e coloque nela duas imagens com estes nomes: `lamp_On.png`, com a lâmpada acesa, e `lamp_Off.png`, com a lâmpada apagada.

```html
<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="utf-8">
    <title>Teste de Comandos JS</title>
    <style>
    html {
        font-family: 'Lucida Sans';
    }

    body {
        width: 70%;
        max-width: 900px;
        min-width: 500px;
        margin: 0 40px;
    }

    button {
        width: 250px;
    }
    </style>
</head>

<body>
    <h4>JS pode alterar os <b>atributos de elementos</b> HTML</h4>
    <p>Alterando o valor do atributo src (source) de uma imagem:</p>
    <img id="img" src="img/lamp_Off.png" style="width:100px"><br> <!-- Imagem original -->
    <button id="acender">Acende a Lâmpada</button>
    <button id="apagar">Apaga a Lâmpada</button>
    <br>
    <script>
    // Espera até que o DOM esteja totalmente carregado
    document.addEventListener('DOMContentLoaded', function() {
        // Adiciona um event listener ao botão "Acender"
        document.getElementById('acender').addEventListener('click', function() {
            // Muda o atributo 'src' da imagem para acender a lâmpada
            document.getElementById('img').src = 'img/lamp_On.png';
        });
        // Adiciona um event listener ao botão "Apagar"
        document.getElementById('apagar').addEventListener('click', function() {
            // Muda o atributo 'src' da imagem para apagar a lâmpada
            document.getElementById('img').src = 'img/lamp_Off.png';
        });
    });
    </script>
</body>

</html>
```

![Página "JS pode alterar os atributos de elementos HTML" com a imagem de uma lâmpada e os botões "Acende a Lâmpada" e "Apaga a Lâmpada"](https://github.com/marcospontoexe/Javascript/blob/main/imagens/7.jpeg)

#### Exemplo 3: alterar o conteúdo

A propriedade `innerHTML` troca o texto de um `<p>`: um botão põe uma frase nova, e o outro volta à frase original.

```html
<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="utf-8">
    <title>Teste de Comandos JS</title>
    <style>
    html {
        font-family: 'Lucida Sans';
    }

    body {
        width: 70%;
        max-width: 900px;
        min-width: 500px;
        margin: 0 40px;
    }

    button {
        width: 250px;
    }
    </style>
</head>

<body>
    <h4>JS pode alterar o conteúdo interno de elementos HTML</h4>
    <p id="meuTexto">Este é o texto original.</p> <!-- Conteúdo interno original -->
    <button type="button" id="mudarTexto">Clique para mudar o texto!</button>
    <button type="button" id="voltarTexto">Clique para voltar ao texto original!</button><br>
    <script>
    // Espera até que o DOM esteja totalmente carregado
    document.addEventListener('DOMContentLoaded', function() {
        // Adiciona um event listener ao botão "Clique para mudar o texto!"
        document.getElementById('mudarTexto').addEventListener('click', function() {
            // Muda o conteúdo interno do elemento <p> com id "meuTexto"
            document.getElementById('meuTexto').innerHTML = "Olá, eu sou o JavaScript!";
        });
        // Adiciona um event listener ao botão "Clique para voltar ao texto original!"
        document.getElementById('voltarTexto').addEventListener('click', function() {
            // Volta o conteúdo interno do elemento <p> com id "meuTexto" para o original
            document.getElementById('meuTexto').innerHTML = "Este é o texto original.";
        });
    });
    </script>
</body>

</html>
```

![Página "JS pode alterar o conteúdo interno de elementos HTML" com o texto original e os botões para mudar o texto e para voltar ao original](https://github.com/marcospontoexe/Javascript/blob/main/imagens/8.jpeg)

#### Exemplo 4: alterar o estilo

Este exemplo muda o tamanho da fonte de um `<p>` com a propriedade `style.fontSize`, que corresponde ao `font-size` do CSS. Um botão aumenta a fonte para 20px, e o outro usa o valor `medium` para voltar ao tamanho padrão.

```html
<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="utf-8">
    <title>Teste de Comandos JS</title>
    <style>
    html {
        font-family: 'Lucida Sans';
    }

    body {
        width: 70%;
        max-width: 900px;
        min-width: 500px;
        margin: 0 40px;
    }

    button {
        width: 250px;
    }
    </style>
</head>

<body>
    <h4>JS pode alterar o estilo de elementos HTML</h4>
    <p id="meuTexto1">Outro texto original.</p>
    <button type="button" id="mudarFonte">Clique para mudar o tamanho da fonte!</button>
    <button type="button" id="voltarFonte">Clique para voltar à fonte original!</button><br>
    <script>
    // Espera até que o DOM esteja totalmente carregado
    document.addEventListener('DOMContentLoaded', function() {
        // Adiciona um event listener ao botão "Clique para mudar o tamanho da fonte!"
        document.getElementById('mudarFonte').addEventListener('click', function() {
            // Muda o tamanho da fonte do elemento <p> com id "meuTexto1"
            document.getElementById('meuTexto1').style.fontSize = "20px";
        });
        // Adiciona um event listener ao botão "Clique para voltar à fonte original!"
        document.getElementById('voltarFonte').addEventListener('click', function() {
            // Volta o tamanho da fonte do elemento <p> com id "meuTexto1" para o original
            document.getElementById('meuTexto1').style.fontSize = "medium";
        });
    });
    </script>
</body>

</html>
```

![Página "JS pode alterar o estilo de elementos HTML" com um texto e os botões para mudar o tamanho da fonte e para voltar à fonte original](https://github.com/marcospontoexe/Javascript/blob/main/imagens/9.jpeg)

#### Exemplo 5: ocultar e exibir um elemento

Para esconder um elemento, basta mudar a propriedade `style.display` dele para `none`; para mostrá-lo de novo, use `block`. Neste exemplo, cada valor tem o seu botão.

```html
<!DOCTYPE html>
<html lang="pt-BR">

<head>
    <meta charset="utf-8">
    <title>Teste de Comandos JS</title>
    <style>
    html {
        font-family: 'Lucida Sans';
    }

    body {
        width: 70%;
        max-width: 900px;
        min-width: 500px;
        margin: 0 40px;
    }

    button {
        width: 250px;
    }
    </style>
</head>

<body>
    <h4>JS pode ocultar ou mostrar elementos HTML</h4>
    <p id="meuTexto2">Um outro texto original.</p>
    <button type="button" id="ocultarTexto">Clique para ocultar o texto!</button>
    <button type="button" id="mostrarTexto">Clique para mostrar o texto!</button><br><br><br>
    <script>
    // Espera até que o DOM esteja totalmente carregado
    document.addEventListener('DOMContentLoaded', function() {
        // Adiciona um event listener ao botão "Clique para ocultar o texto!"
        document.getElementById('ocultarTexto').addEventListener('click', function() {
            // Oculta o elemento <p> com id "meuTexto2"
            document.getElementById('meuTexto2').style.display = "none";
        });
        // Adiciona um event listener ao botão "Clique para mostrar o texto!"
        document.getElementById('mostrarTexto').addEventListener('click', function() {
            // Mostra o elemento <p> com id "meuTexto2"
            document.getElementById('meuTexto2').style.display = "block";
        });
    });
    </script>
</body>

</html>
```

![Página "JS pode ocultar ou mostrar elementos HTML" com um texto e os botões para ocultar e para mostrar o texto](https://github.com/marcospontoexe/Javascript/blob/main/imagens/10.jpeg)

### Para continuar

A apostila termina no DOM. Funções e objetos não têm teoria aqui, mas têm exemplos comentados: veja [funções](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/09-funcoes) e [objetos](https://github.com/marcospontoexe/Javascript/tree/main/material%20did%C3%A1tico/curso%20em%20v%C3%ADdeo/10-objeto) no Curso em Vídeo. Os demais assuntos, como BOM e tratamento de erros, estão em [Exemplos por tópico](#exemplos-por-tópico).
