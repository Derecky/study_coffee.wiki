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
Os ícones podem ser encontrados no [https://phosphoricons.com](https://phosphoricons.com)