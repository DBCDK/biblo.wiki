This document describes how to interact with [widgets](https://github.com/DBCDK/biblo/tree/master/src/client/components/WidgetContainer/widgets) in biblo.

To see a list of the widgets currently available please look in the widgets directory [here](https://github.com/DBCDK/biblo/tree/master/src/client/components/WidgetContainer/widgets). For examples of how individual widgets work (including what to specify in the widgetConfig), please look in the README.md, in the relevant subdirectory in the widgets directory.

The WidgetContainer (the component which renders the widget) expects a widgetLocations object that takes the following format:

```javascript
    {
      locationMachineName: [
        {
          widgetName: '<widgetMachineName>',
          widgetConfig: {
            ...
          }
        },
        ...
      ]
    }
```

For a more detailed view into this object, please see the tests in the [__tests__ folder](https://github.com/DBCDK/biblo/tree/master/src/client/components/WidgetContainer/__tests__).

## Locations
Here are the locations we currently have:

* FrontPageContent
* ContentPageLeft
* ContentPageFactBox

## Example widgetLocations

```javascript
{
  widgetLocations: {
    FrontPageContent: [{
      widgetName: 'ColoredHeaderWidget',
      widgetConfig: {
        title: 'VELKOMMEN TIL BIBLO',
        text: 'Her er der grupper, konkurrencer og børn.'
      }
    }, {
      widgetName: 'LatestReviewsWidget',
      widgetConfig: {
        displayTitle: 'Brugerne Siger',
        reviewsToLoad: 15
      }
    }],
    ContentPageLeft: [{
      widgetName: 'ContentPageTextWidget',
      widgetConfig: {
        content: '<h2>Hello</h2>'
      }
    }]
  }
}
```
