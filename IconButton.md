# Propriedades:
* icon (string): É um atributo obrigatório. Seus possíveis valores são as strings: MapPin, MapPinLine,Trash,CurrencyDollar, ShoppingCart, Timer, Package, Coffee, Plus, Minus, CreditCard, Money, Bank. Indica o ícone que será impresso no botão, à esquerda do texto (quando houver texto) ou centralizado.
* size (number): Não é obrigatório e o valor padrão é 20. Indica o tamanho do ícone (implementado pelo próprio phosphor-icons).
* background (string): Não é obrigatório e o valor padrão é "purpleDark". Indica a cor de fundo do botão quando não está em "hover" (com o mouse sobre ele). 
* backgroundHover (string): Não é obrigatório e o valor padrão é "purple". Indica a cor de fundo do botão quando está em "hover" (com o mouse sobre ele).
* color (string): Não é obrigatório e o valor padrão é "white". Indica a cor do texto no botão quando não está em "hover". Só é usada quando há texto no botão.
* colorHover (string): Não é obrigatório e o valor padrão é igual à color. Indica a cor do texto no botão quando está em "hover". Só é usada quando há texto no botão.
* colorIcon (string): Não é obrigatório e o valor padrão é igual à color. Indica a cor do ícone no botão quando não está em "hover".
* colorIconHover (string): Não é obrigatório e o valor padrão é igual à color. Indica a cor do ícone no botão quando está em "hover".
* text (string): Não é obrigatório. Quando passado, o botão exibirá o texto à direita do ícone. 
* clickFunction (função com retorno void): É um atributo obrigatório. Indica a função que será executada ao clicar no botão.

***
Obs.: Todas as cores devem ser passadas como strings, assim, não é necessário importar o arquivo de temas onde o componente é chamado. As possibilidades de string são as cores dadas no arquivo `styles/themes/themes.ts`.

# Exemplos de utilização:

`<IconButton color='white' background='purpleDark' backgroundHover='purple' icon="ShoppingCart"  funcao={ ()=> alert('a')} />`

`<IconButton icon="Trash" size={32} clickFunction={ ()=> alert('b') } color='baseTitle' colorIcon="purple" colorIconHover="purpleDark" colorHover='baseSubTitle' background='baseButton' backgroundHover='baseHover' text="REMOVER"/>`
