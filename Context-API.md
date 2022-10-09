# O que é a context API?
É uma forma de compartilhar dados, globalmente, entre vários componentes da árvore de componentes, de uma forma mais simples, visando evitar o repasse excessivo de dados, como variáveis e propriedades em cada nível de sua estrutura, evitando assim o prop drilling.

# Qual problema esta API resolve?
Sempre que um componente precisa de informações definidas no componente pai, é necessário passar esses dados através de props, para fazer a chamada dessas informações no componente filho. Quanto mais abaixo se vai na árvore de componentes, mais chamadas são necessárias de fazer e mais difícil se torna, descobrir onde os dados estão sendo inicializados, atualizados e onde são utilizados. 
E a solução para a resolução desse problema é justamente a utilização do create context.

# Como utilizar o React Context?
Para utilizar o react context, incialmente será necessário importar o createContext do react e inicializa-lo:

```javascript
import { createContext } from "react";

const CartContext = createContext({cart})
```

# Utilização do provedor:
Logo após, será necessário criar um provedor, que será responsável por passar as informações para todos os componentes que as utilizarão. Através da utilização da tag do provedor envolvendo os componentes que utilizarão seus dados, é possível passar as informações para todos os componentes envolvidos por ela, sendo o valor do contexto determinado pela prop value definida no provedor:

```javascript
function Component1() {
    const [cart, setCart] = useState();

        return (
            <CartContext.Provider value={{ cart , setCart }}>
                <Header />
                <Checkout />
            </CartContext.Provider>
  );
}
```

# Utilização do useContext:
O ```useContext``` é um Hook responsável por acessar um contexto em um componente filho, aceitando o objeto do contexto retornado pelo ```createContext```, retornando o valor atual do contexto. Para utilizá-lo é necessário fazer sua importação, e defini-lo através do ```useContext()``` e definir como seu argumento o objeto do contexto em si:

```javascript
import { useState, createContext, useContext } from "react";

function Component1() {
    const { cart , setCart }  = useContext(CartContext);

        return (
            <h1>{ cart }</h1>
        );
}
```

# Vantagens:
Evita o prop drilling.
Guarda as informações relativas à inicialização dos dados, bem como sua atualização e utilização em um mesmo local, facilitando a manutenção do código.
Facilita a reutilização de dados (constantes, funções, estados, etc.)

# Desvantagens:
Aumento na complexidade inicial do código.
Quando utilizado desnecessária e demasiadamente pode aumentar a complexidade do código.

****[EM CONSTRUÇÃO]****