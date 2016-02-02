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
Denne mappe indeholder appens konstanter, på den måde er de samlede og nemme at ændre. 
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

// Dernæst det relevante dumme komponenter:
// Components
import GroupForm from '../General/GroupForm.component';
import BackButton from '../../General/BackButton.component';

// Så henter vi de relevante actions ind:
// Actions
import * as groupActions from '../../../Actions/group.actions';

// Og til importerer vi den relevanter SASS partial.
// SASS
import './_groupcreatecontainer.component.scss';

// Nu kan komponenten oprettes
class GroupCreateContainer extends React.Component {
  // Denne funktion bliver kaldt når GroupForm komponenten modtager en submit.
  // Hvis browseren understøtter det, benytter vi FormData til at sende responsen asynkront,
  // ellers bliver formen sendt som en almindelig post request.
  groupFormSubmit(formElement, event) {
    if ('FormData' in window) {
      event.preventDefault();
      let formData = new FormData(formElement);

      // imageFile er kun sat hvis man vælger at uploade en billede, dette kan ske både ved drag and drop
      // og ved en almindelig file input.
      if (this.props.group.imageFile) {
        formData.append('group_image', this.props.group.imageFile);
      }

      let request = new XMLHttpRequest();
      request.open('POST', window.location.href);
      request.setRequestHeader('X-Requested-With', 'XMLHttpRequest');
      request.onreadystatechange = (event) => {
        if (
          event.currentTarget.readyState === 4 &&
          event.currentTarget.status !== 404 &&
          event.currentTarget.status !== 500 &&
          event.currentTarget.status !== 403
        ) {
          const data = JSON.parse(event.target.response);
          alert(data.status); // eslint-disable-line no-alert
        }
        else if (event.currentTarget.readyState === 4) {
          alert('error occurred'); // eslint-disable-line no-alert
        }
      };
      request.send(formData);
    }
  }

  render() {
    return (
      <div className="group-create">
        <BackButton />
        <h1>Opret gruppe</h1>
        <GroupForm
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
[Kommer snart]

## Utils
[Kommer snart]

## Top level
[Kommer snart]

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

