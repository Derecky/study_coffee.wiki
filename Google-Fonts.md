As fontes do Google podem ser acessadas em [https://fonts.google.com/](https://fonts.google.com/).

No site, você deve escolher a fonte que quer e escolher qual o estilo dessa fonte (bold, regular, italic, etc). Ao colocar todas as fontes que você quer no "carrinho" (que, no caso é o "selected families" no canto superior direito do site), você pode copiar o texto que fica em "Use on the web" e esse texto deve ser colocado dentro da tag <head></head> ou <Head></Head> do seu projeto com duas modificações:

1. As tags <link> devem ser fechadas, ou seja, as tags `<link blablabla>` devem ser alteradas para `<link blablabla/>` (com a `/` antes do fechamento da tag)
2. A palavra `crossOrigin` do código dado pelo Google Fonts deve ser substituída por `crossOrigin = "anonymous"`

Para o nosso projeto atual, o código (já corrigido) será:

```xhtml
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossOrigin = "anonymous"/>
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@700;800&family=Roboto:wght@400;700&display=swap" rel="stylesheet"/>
```

E deverá ser colocado no arquivo src/pages/_documents.tsx , dentro da tag `<Head>`

# As fontes no css devem ser declaradas como:

Roboto:
`font-family: 'Roboto', sans-serif;`
e
Balloo 2:
`font-family: 'Baloo 2', cursive;`

