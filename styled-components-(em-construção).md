# Instruções para instalação

Para instalar o pacote "styled-components" pelo Gerenciador de Pacotes npm, precisamos:
1. Abrir o Visual Studio Code
1. Instalar o pacote, digitando no console `npm install --save styled-components`.

# Instruções para utilização

Sempre que for usar uma função do pacote styled-components em algum arquivo, devemos colocar no início do arquivo: ``` import { *nome da função usada* } from 'styled-components' ```

# Introdução

De um modo geral, o css-in-js é utilizado para gerenciar código CSS por meio da linguagem JavaScript, ou seja, podemos definir o conteúdo CSS usando JS. As bibliotecas mais comuns para essa abordagem são styled-components, Emotion e JSS. Algumas vantagens do seu uso é que podemos "anexar" estilos diretamente aos componentes, sem se preocupar com nomes, o que não ocorre com CSS; além disso, é permitido aplicar estilos em componentes personalizados e também utilizar alguns recursos de JS, como ternários, acesso a propriedades, matemática etc. 

Em suma, com o styled-components conseguimos criar componentes de React já atribuindo que estilo de CSS eles terão.

Por exemplo:

```javascript
const Title = styled.h1`
    color : red;
`;
```

está informando que o componente "Title" sempre será um h1 com o estilo ```color: red```. 

Obs.: As classes criadas no código CSS não têm os nomes que demos no css-in-js, porque o styled-components usa nomes únicos (por exemplo "sc-runner-484" ou "cNZOxF") para evitar possíveis conflitos.

# Usando props:

"props" é o conjunto de todas as propriedades do elemento. Podemos criar propriedades novas quando declararmos o elemento, por exemplo, ```<MeuBotao cor='azul'></MeuBotao>``` cria uma propriedade "cor" com o valor "azul" que não vai ser usada pelo html em si, mas que podemos acessar pelo css-in-js.

Para acessar pelo css-in-js, fazemos, por exemplo:

```javascript
const MeuBotao = styled.button`
    background-color: ${props => props.cor ? props.cor : "white" };
`; 
```

Isso faz com que o css do MeuBotao tenha a cor de fundo (`background-color`) como o resultado da função `props =>props.cor?props.cor:"white"`, ou seja, se a propriedade "cor" for definida, ela será a cor de fundo; e, se não for, o fundo será branco.

Obs.: A propriedade que dá o conteúdo de dentro do elemento é chamada de `children`. Assim, se temos no html um div: `<div>Casa</div>`, então podemos acessar o interior do div (no caso, a palavra "Casa") fazendo `props.children` .

# Usando herança:

Podemos fazer uma classe herdar de outra, da seguinte forma:

1. Definimos a primeira classe:
```javascript
const MeuBotao = styled.button `
    font-size: 1em; 
    color: blue; 
    background-color: pink
`;
```

2. Definimos a segunda classe, não como um botão, mas como um MeuBotao:

```javascript
const MeuBotaoBranco = styled(MeuBotao)`
    background-color:white
`;
```

Este segundo botão é um MeuBotao, mas que tem uma propriedade extra, que inclusive sobrescreve a propriedade do MeuBotao original.
Podemos criar várias subclasses de MeuBotao, todas elas têm as propriedades do MeuBotao, mas sobrescrevendo as coisas que definirmos nela.

Num html, por exemplo:

```xhtml 
<MeuBotao>Meu botão</MeuBotao>
<MeuBotaoBranco>Meu botão branco</MeuBotaoBranco>
```

O primeiro botão tem as características ```font-size: 1em; color: blue; background-color: pink``` e o segundo tem as mesmas, porém com ```background-color: white``` (que sobrescreve a "`background-color:pink`").

# Usando a classe "MeuBotao" em mais de um tipo de elemento (por exemplo, button e a)

Mesmo que definamos o MeuBotao normalmente, para "button":
```javascript
const MeuBotao = styled.button`
    font-size: 1em; 
    color: blue; 
    background-color: pink
`; 
```

Podemos criar um link (ou seja, um "a") que tenha o mesmo estilo que o MeuBotao, usando o "as" da seguinte forma:
```xhtml
   <MeuBotao>Botão com o estilo do MeuBotao</MeuBotao>
   <MeuBotao as="a" href="#">Link com o mesmo estilo</MeuBotao>
```

Obs.: Também podemos usar o "as" para componentes que criamos (ou seja, para outras classes).

# Estados

Podemos usar "estados" para mudar propriedades, estilos ou mesmo o conteúdo (children) dos elementos. Para isso, primeiro definimos o estado `state`, um conjunto de propriedades, como o `props`, mas que só pode ser modificado pelos métodos do próprio componente (acessado como `this.state.(nomedapropriedade)`).

No exemplo abaixo, criamos o `state` com a propriedade `count` definida inicialmente como `0`. Fazemos isso escrevendo `state = {count:0}` dentro da classe, este é o construtor do state.

```javascript
import React from 'react';
import styled from 'styled-components'

const MeuContador = styled.div `color: orange`
const MeuParagrafo = styled.p `color: blue`
const MeuBotao = styled.button `color: pink`

export default class Counter extends React.Component {
    state = { count:0 };
    incremento = (() => this.setState({ count: this.state.count -1 }));
    decremento = (() => this.setState({ count: this.state.count +1 }));
	 
    render() {
        return (
            <Counter>
	        <MeuParagrafo>{this.state.count}</MeuParagrafo>
	        <MeuBotao onClick={this.incremento}>+</MeuBotao>
		<MeuBotao onClick={this.decremento}>-</MeuBotao>
	    </Counter>
        );
    }
}
```	 

****[EM CONSTRUÇÃO]****


