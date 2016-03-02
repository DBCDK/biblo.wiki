# Mapper
Herunder beskrives strukturen i src/client mappen.

## Actions
Denne mappe indeholder Redux Actions. Hver action er en funktion som returnerer et action object.
En action tilføjes en ved følgende trin:

1. Tilføj en unik konstant til action typen. (Se næste afsnit)
2. Tilføj en synkron action med følgende format:
    ```javascript
    import {ACTION_TYPE_CONSTANT} from 'ACTION_CONSTANTS_FILE';
    
    export function actionName(action_parameter, ...) {
      return {
        type: ACTION_TYPE_CONSTANT,
        action_parameter: action_parameter
      };
    }
    ```
3. (Valgfri) Tilføj en asynkron action med følgende format:
    ```javascript
    ...
    
    export function asyncActionName(action_parameter, ...) {
      return (dispatch) => {
        // Do async stuff here (like waiting for xhr)...
        return dispatch(actionName(action_parameter, ...));
      }
    }
    ```

## Constants
Denne mappe indeholder appens konstanter, på den måde er de samlet og nemme at ændre. 
Derudover bliver det nemmere at overskue hvilke navne er taget, så man undgår name clashes.

En konstant tilføjes ved følgende trin:

1. Find eller opret den konstanten logisk hører til.
2. Tilføj konstanten i følgende format:
    ```javascript

    export const YOUR_ACTION_CONSTANT = 'YOU_ACTION_CONSTANT';

    ```

## Components
I denne mappe finder man alle React komponenter. Navnekonventionen for komponenter er ``` KomponentCamelCase.component.js```. Hver JavaScript fil må højst indeholde en React komponent. Styling findes sammen med komponenter i form a partials, navnet på de partials er ```_komponentnavn.component.scss```.

I projektet skelner man mellem to typer af react komponenter, netop dummer og kloge komponenter.

Et dumt komponent er et komponent som renderes udelukkende baseret på de props den modtager.

Et klogt komponent er et komponent som kender til state og er integreret med actions. Det er et klogt komponents ansvar at sende funktioner med actions og props ned i hierakiet. Kloge komponenter må ikke nestes, de kan dog være side om side.

### Dumme komponenter
Et dumt komponent laver så lidt som den kan, den får alt foræret. Dette betyder at man kan lave de fleste dumme komponenter som funktionelt rene komponenter.
Et eksempel på et dumt komponent kunne være en submit knap, som kan se ud som følger:

```javascript
'use strict';

import React from 'react';
import './_roundedbutton.submit.component.scss';

const RoundedButtonSubmit = ({clickFunction, buttonText}) => {
  return (
    <input className="rounded-button-submit" onClick={clickFunction} type='submit' value={buttonText} />
  );
};

RoundedButtonSubmit.displayName = 'RoundedButton.submit.component';

RoundedButtonSubmit.propTypes = {
  buttonText: React.PropTypes.string.isRequired,
  clickFunction: React.PropTypes.func
};

RoundedButtonSubmit.defaultProps = {
  clickFunction: () => {}
};

export default RoundedButtonSubmit;
```

### Kloge komponenter
Et eksempel på et klogt komponent kunne være gruppe oprettelses containeren. Den ser ud som følger:
```javascript
'use strict';

// Først importerer man de biblioteker der er brug for, her er et rimeligt generisk bud:
// Libraries
import React from 'react';
import {bindActionCreators} from 'redux';
import {connect} from 'react-redux';
import 'normalize.css';

// Dernæst de relevante dumme komponenter:
// Components
import GroupForm from '../General/GroupForm.component';
import BackButton from '../../General/BackButton.component';

// Så henter vi de relevante actions ind:
// Actions
import * as groupActions from '../../../Actions/group.actions';

// Og til sidst importerer vi den relevanter SASS partial.
// SASS
import './_groupcreatecontainer.component.scss';

// Nu kan komponenten oprettes
class GroupCreateContainer extends React.Component {
  groupFormSubmit(event, name, description) {
    if ('FormData' in window) {
      event.preventDefault();
      this.props.actions.asyncSubmitGroupCreateForm(
        this.props.group.imageFile,
        name,
        description,
        this.props.group.colour
      );
    }
  }

  render() {
    return (
      <div className="group-create">
        <BackButton />
        <h1>Opret gruppe</h1>
        <GroupForm
          changeColourAction={this.props.actions.changeGroupColour}
          changeImageAction={this.props.actions.asyncChangeImage}
          groupImageSrc={this.props.group.UI.imageSrc}
          submit={this.groupFormSubmit.bind(this)} />
      </div>
    );
  }
}

GroupCreateContainer.displayName = 'GroupCreateContainer';
GroupCreateContainer.propTypes = {
  group: React.PropTypes.object.isRequired,
  actions: React.PropTypes.object.isRequired
};

// Så opsættes redux så state og actions bliver indskudt som props på komponenten. 
// Funktionen her returnerer komponenten med state og actions som props.
/**
 * Connect the redux state and actions to container props
 */
export default connect(
  // Map redux state to group prop
  (state) => {
    return {
      group: state.groupReducer
    };
  },

  // Map group actions to actions props
  (dispatch) => {
    return {
      actions: bindActionCreators(groupActions, dispatch)
    };
  }
)(GroupCreateContainer);
```

Det vigtige ved eksemplet herover, er at det er kun denne komponent som kender til state og actions. Denne komponent sender alt det nødvendige information og alle funktioner videre ned i komponent strukturen.

## Reducers
I denne mappe findes Redux reducere, de har ansvar for at eksponere fra state. Der er to typer reducere i denne mappe: generiske reducere og root reduceren. Root reduceren kombinerer alle reducere i projektet til en samlet state, **når man tilføjer en ny reducer, er det vigtigt at tilføje den til root reduceren**.
En generisk reducer er en funktion som modtager en state og en action, det forventes at man returnerer den nye state. Den modtagne state må ikke manipuleres direkte, derfor kloner man typisk state objektet og modificerer det. En reducer kunne se ud som følger:

```javascript
'use strict';

import assignToEmpty from '../Utils/assign';
import {CHANGE_PERSON_NAME} from '../Constants/action.constants';

const initialState = {
  name: ''
};

export default function personReducer(state = initialState, action) {
  Object.freeze(state);
  switch (action.type) {
    case CHANGE_PERSON_NAME:
      return assignToEmpty(state, {
        name: action.name
      });

    default:
      return state;
  }
}
```

## Utils
Rimeligt generisk mappe til ting der skal bruges på kryds og tværs. Lige nu indeholder den en enkelt fil, som indeholder en enkelt funktion, der bruges til at klone et object med ændringer ind i et ny object.

## Top level
På top niveau findes App.js, som injector redux ind i komponenter som renderes. Filen eksponerer en renderComponent funktion som skal benyttes til at renderer komponenter. Derudover anvender den redux-thunk som giver os muligheden for asynkrone actions.

# Videre læsning
* React
 * https://facebook.github.io/react/ # Official documentation
 * https://github.com/facebook/react # GitHub Repo
* Redux
 * https://github.com/rackt/redux # GitHub Repo
 * https://github.com/rackt/react-redux # GitHub Repo
 * https://github.com/rackt/react-redux/blob/master/docs/quick-start.md#quick-start # Documentation on the official react bindings for redux.
 * https://github.com/gaearon/redux-thunk # Asynchronous actions.
* Containers and components
 * https://medium.com/@dan_abramov/smart-and-dumb-components-7ca2f9a7c7d0#.3rcz2f6zs # An article explaining why you should split components into smart and dumb.