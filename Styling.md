## Struktur

Til hver react komponent vil der være en tilsvarende scss komponent. F.eks. hvis man har en Button.component.js findes der en tilsvarende _button.scss. 

```js 
// Button.component.js 
export default function Button (props) {
  return(
    <a href={props.link} onClick={this.props.action} class='button'>{props.value}</a>
    );
}
```
```scss
  // _button.scss
  .button {
    // Alt styling af komponenten Button.component.js her
  }
```


## Modulopbygning
Alt styling af componenten pakkes ind i en classe svarende til modulets navn. Alle underelementer i komponenten er indeholdt i den overordnede modulklassen. Det samme gælder variationer og tilstande. 
Farver og fontstørrelser defineres i en generel settingsfil. Denne settingsfil skal importeres i modulet. 

```scss
@import '../settings';
@import 'compass'

.button {
  padding: 20px;
  color: $button-color;
  & .alert {
    color: $button-alert-color;
  }
  &:hover {
    color: darken($button-color, 20%);
  }
}
```

### Specificitet
**@todo** Afklaring af hvordan dette skal løses

Når man får opbygget et hieraki af komponenter kan der opstå et problem med at der er sammenfald mellem navngivning af klasser imellem en over > under komponent

```scss
.parent {
  .title {
    // hvis child er indeholdt i parent, arver child parent styling
  }
}

.child {
   .title {}
}
```

Dette kan enten løses ved øget specificitet 

```scss
.parent {
  > .title {}
}

.child {
   > .title {}
}
```
Eller ved at tilføje et namespace til underelementer
```scss
.parent {
  .parent-title {}
}

.child {
  .child-title {}
}
```



## Abstracte klasser
Hvis der er noget generisk styling som skal bruges i forskellige moduler, kan dette abstraheres ud i nogle abstrakte klasser. 

Alle abstrakte klasser placeres i folderen styleguide

```scss
%title {
  font-size: $title-size;   
}
```

for at implementere en abstract klasse extender man en klasse med den abstrakte klasse 

```scss
@import '../styleguide/typography'

.component {

  .title {
    @extend %title
  }
}
```

## Grid
Grid implementeres med Suzy. Detaljerne omkring implementering kan læses i dokumentationen:
http://susydocs.oddbird.net/en/latest/

Generelt styres layout ved at tilføje grid styling til layout klasser 

```scss
main {
  float: left;
  width: span(4);
  margin-left: span(2) + gutter();
  margin-right: gutter();
}
```

## Videre læsning
Ovenstående model er bl.a. inspireret af følgende artikler
* https://benfrain.com/oocss-atomic-css-responsive-web-design-anti-pattern/
* http://thesassway.com/advanced/modular-css-an-example

