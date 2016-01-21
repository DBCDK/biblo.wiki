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

Dette problem løses for det meste ved at tilføje modulnavn som et namespace til underelementer (I stil med BEM)

```scss
.parent {
  .parent-title {}
}

.child {
  .child-title {}
}
```


Der kan være tilfælde hvor det løses ved øget specificitet 

```scss
.parent {
  > .title {}
}

.child {
   > .title {}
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

## Imports
Hvis man skal bruge variabler, mixins, abstrakte klasser eller andet, skal disse importeres i starten af modulet for at være tilgængeligt. Disse vil altså ikke være globalt tilgængelig som normalt. Dette gør det tydeligt hvor ting kommer fra. 

## Webpack
Der vil blive genereret et stylesheet for hvert endpoint, og man skal huske at importere stylesheet i en template. Større generelle biblioteker f.eks. normalize.css kan importeres i en template for sig selv. 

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

