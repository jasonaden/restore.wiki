## Introduction 

This will be a list of the libraries and things used by the code in this repo. To begin, it will just be a list of the items but should fill out the details about it to act as a reference. 

1. [TypeScript](https://www.typescriptlang.org/) because restore is written in TypeScript.

1. [typings](https://github.com/typings/typings) is used to manage type definition files for TypeScript. As of this writing (7/23/16), the POC uses a pre-1.0 release of typings and Restore use a > 1.0 release which involves a significant name change. As per this [posting](https://github.com/typings/typings/issues/343), the earlier name for implicitly available type definitions was "ambient" but that was changed to "global." We've targeted to get both on the same typings. 

1. [Redux](http://redux.js.org/docs/introduction/index.html) is the most obvious. It is the basis for how the data will be stored that is retrieved and encapsulated as resource objects. There's also a great series of videos by the developer of Redux at [Getting Started with Redux](https://egghead.io/courses/getting-started-with-redux).

1. [reselect](https://github.com/reactjs/reselect) is used to define selectors which pull data out of the redux store. From its github page: "Reselect provides a function createSelector for creating memoized selectors. createSelector takes an array of input-selectors and a transform function as its arguments. If the Redux state tree is mutated in a way that causes the value of an input-selector to change, the selector will call its transform function with the values of the input-selectors as arguments and return the result. If the values of the input-selectors are the same as the previous call to the selector, it will return the previously computed value instead of calling the transform function."

1. [immutable.js](https://facebook.github.io/immutable-js/) is used to ensure the contents of the Redux store are not mutated. 

1. [lodash](https://lodash.com/), not sure how much used but a lodash function is included at least in resource.js

1. [normalizr](https://github.com/paularmstrong/normalizr) is used to split embedded objects received from the API into separate objects. 

1. [TypeDoc](http://typedoc.io/guides/doccomments.html) is used to generate documentation. As of this writing there doesn't appear to be much embedded documentation that would add to the generated docs. 

1. [redux-thunk](https://github.com/gaearon/redux-thunk) is used to add functionality to vanilla Redux that allows us to interact with the Redux store using asynch actions. See [thunk](https://github.com/jasonaden/restore/wiki/Glossary#thunk) for additional information about thunks. 