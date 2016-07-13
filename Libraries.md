## Introduction 

This will be a list of the libraries and things used by the code in this repo. To begin, it will just be a list of the items but should fill out the details about it to act as a reference. 

1. [TypeScript](https://www.typescriptlang.org/) because restore is written in TypeScript.

1. [Redux](http://redux.js.org/docs/introduction/index.html) is the most obvious. It is the basis for how the data will be stored that is retrieved and encapsulated as resource objects. 

1. [reselect](https://github.com/reactjs/reselect) is used to define selectors which pull data out of the redux store. 

1. [immutable.js](https://facebook.github.io/immutable-js/) is used to ensure the contents of the Redux store are not mutated. 

1. [lodash](https://lodash.com/), not sure how much used but a lodash function is included at least in resource.js

1. [normalizr](https://github.com/paularmstrong/normalizr) is used to split embedded objects received from the API into separate objects. 