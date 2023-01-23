# Aqui estão os ícones listados na ordem que aparecem nos Assets do Figma:

1. `<MapPin size={32} weight="fill" />`
2. `<MapPinLine size={32} />`
3. `<Trash size={32} />`
4. `<CurrencyDollar size={32} />`
5. `<ShoppingCart size={32} weight="fill" />`
6. `<Timer size={32} weight="fill" />`
7. `<Package size={32} weight="fill" />`
8. `<Coffee size={32} weight="fill" />`
9. `<Plus size={32} weight="fill" />`
10. `<Minus size={32} weight="fill" />`
11. `<CreditCard size={32} />`
12. `<Money size={32} />`
13. `<Bank size={32} />`

Eles podem ser baixados no [https://phosphoricons.com](https://phosphoricons.com)

# Para instalar:
`npm install --save phosphor-react`

# Uso:
```import React from "react";
import ReactDOM from "react-dom";
import { Horse, Heart, Cube } from "phosphor-react";

const App = () => {
  return (
    <div>
      <Coffee size={32} weight="fill" />
      <Heart color="#AE2983" weight="fill" size={32} />
      <Cube color="teal" weight="duotone" />
    </div>
  );
};

ReactDOM.render(<App />, document.getElementById("root"));
```
