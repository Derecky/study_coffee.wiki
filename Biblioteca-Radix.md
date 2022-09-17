Uma biblioteca com componentes de interface de usuário para designs de qualidade e acessíveis.

## Como instalar?

Cada componente primitivo deve ser instalado separadamente. Por exemplo:

* Para instalar o componente `Dialog`: `npm install @radix-ui/react-dialog`
* Para instalar o componente `Dropdown Menu`: `npm install @radix-ui/react-dropdown-menu`

A lista completa de primitivos é:
Accordion, Alert Dialog, Aspect Ratio, Avatar, Carousel (em breve) , Checkbox, Collapsible, Context Menu, Dialog, Dropdown Menu, Hover Card, Label, Menubar (em breve), Navigation Menu, Popover, Progress, Radio Group, Scroll Area, Select, Separator, Slider, Switch, Tabs, Toast, Toggle, Toggle Group, Toolbar, Tooltip.

## Como utilizar os unstyles components?

No arquivo `Popover.tsx`, precisamos:

* Importar o estilo e o componente primitivo que será utilizado (por exemplo, a Popover)
`
import { PopoverContainer } from './styles'
import * as PopoverPrimitive from '@radix-ui/react-popover';
`

* Exportar a Popover e seus pedaços. Neste exemplo, PopoverPrimitive.Trigger é o botão que chama a Popover e o PopoverPrimitive.Content é o conteúdo da Popover.
`
export const Popover = PopoverPrimitive.Root;
export const PopoverTrigger = PopoverPrimitive.Trigger;
export const PopoverContent = PopoverPrimitive.Content;
`

No arquivo do componente que estamos criando:

* Precisamos importar o arquivo com a Popover
`
import {
  Popover,
  PopoverTrigger,
  PopoverContent,
} from 'your-components/Popover';
`

* E usar no componente, desta forma:
`
function MeuComponente() {
  return (
    <Popover>
      <PopoverTrigger>...</PopoverTrigger>
      <PopoverContent>...</PopoverContent>
    </Popover>
  );
}
`

Obs.: A lista de unstyled componentes é bem grande. Para o nosso projeto, provavelmente serão úteis:
* Hover Card, 
* Select, 
* Dialog, 
* Acessible Icon. 

# Argumentos para a utilização dele no nosso projeto

Uma vantagem desta biblioteca é que ela nos proporciona uma variedade de componentes que podem ser úteis e que não são nativos do html e que melhoram a experiência do usuário. Além disso, todos os estilos de todos os componentes são possíveis de alteração pelo desenvolvedor, o que torna a biblioteca compatível com qualquer design.

Todos os componentes desta biblioteca também são voltados à acessibilidade sem que precisemos fazer essas alterações manualmente. Eles seguem a especificação técnica WEB-ARIA (Web Accessibility Initiative - Accessible Rich Internet Applications), que foi especialmente desenhada para aumentar a acessibilidade das páginas, em particular, de conteúdo dinâmico e componentes UI.

A propriedade `asChild` também nos permite usar parte dos componentes da biblioteca dentro dos nossos próprios componentes.
