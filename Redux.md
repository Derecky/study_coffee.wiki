# O que é o Redux?
É uma implementação de uma arquitetura de software chamada flux.

# Como instalar Redux?
```
npm install redux
```

# Como utilizar?

```javascript
import { createStore } from 'redux'

function counterReducer = (state = {counter: 0}, action) => {
    switch (action.type) {
        case ‘increment’ :
            return{ counter: state.value +1}
        case ‘decrement’:
            return { counter: state.value -1}

        default:
            return state
}
}

Let store = createStore(counterReducer)

store.subscribe(() => console.log(store.getState()))

store.dispatch( { type: 'counter/incremented' } )
store.dispatch({ type: 'counter/decremented' })
```

Nesse caso o ```store.dispatch(incremented({ type: 'counter/incremented' }))``` estaria incrementando o valor do estado em +1 e o ```store.dispatch(deremented({ type: 'counter/decremented' }))``` estaria decrementando o valor do estado em -1.


# O que é a arquitetura flux?
É uma estrutura que indica como devemos estruturar a aplicação. Os dados são separados em uma store que podem ser lidos pelos componentes de renderização e que podem também interagir com eles através do dispatcher.

# O que é Redux Toolkit?
É uma biblioteca oficialmente recomendada, para gerenciamento do redux na aplicação.

# Como instalar?

```
npm install @reduxjs/toolkit
```

# Como utilizar?

```javascript
import { createStore, configureStore } from '@reduxjs/toolkit'

const counterStore = createStore({
    name: 'counter',
    initialState: {
    value: 0
  },
    reducers: {
        incremented: state => { state.value += 1 },
        decremented: state => { state.value -= 1 }
  }
})

export const { incremented, decremented } = counterStore.actions

const store = configureStore({
    reducer: counterSlice.reducer
})

store.subscribe(() => console.log(store.getState()))

store.dispatch(incremented())
store.dispatch(decremented())
```

Nesse caso, assim como no exemplo do redux, o ```store.dispatch(incremented())``` estaria incrementando o valor do estado em +1 e o ```store.dispatch(decremented()```) estaria decrementando o valor do estado em -1, a diferença está na simplificação do código, como no exemplo mais simples de não precisar digitar o tipo da função repetidamente.
