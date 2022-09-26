# Propriedades:
* icon (string): É um atributo obrigatório. Seus possíveis valores são as strings: MapPin, MapPinLine,Trash,CurrencyDollar, ShoppingCart, Timer, Package, Coffee, Plus, Minus, CreditCard, Money, Bank. Indica o ícone que será impresso no botão, à esquerda do texto (quando houver texto) ou centralizado.
* color (string): É um atributo obrigatório. Indica a cor do background do ícone. O ícone em si será sempre branco.
* description (string[]): É um atributo obrigatório. Deve ser um vetor de tamanho 4. Dadas, por exemplo, essas strings: {["aaa","bbb","c","ddd"]}, elas serão impressas como:
<pre>
aaa <b>bbb</b>
c <b>ddd</b>
</pre>
* distance (string): É um atributo opcional que será a margem entre os elementos. O valor padrão é "10px 0px".


***
# Exemplos de utilização:

```
<IconFeatures 
    icon="Timer" 
    color={ defaultTheme.yellow } 
    description={['Entrega rápida e rastreada', '', '', '']}
/>
```

```
<IconFeatures 
    icon="CurrencyDollar" 
    color={ defaultTheme.yellowDark } 
    description={[
        'Pagamento na entrega','', 
        '','xxxx modo de pagamento']}
    distance="21px 0px" 
/>  
```