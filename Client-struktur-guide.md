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
bob

## Reducers
bob

## Utils
bob

## Top level
bob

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

