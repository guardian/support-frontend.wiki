The client-side JavaScript sits inside the assets folder and is organised in the following way:

```
 .
 +-- assets
 |   +-- components  // Shared components.
 |   |   +-- exampleComponent1
 |   |   |   +-- exampleComponent.jsx
 |   |   |   +-- exampleComponent.css
 |   |   +-- exampleComponent2
 |   +-- helpers     // Shared helpers.
 |   |   +-- helper.js  
 |   +-- images      
 |   +-- pages       // Support's pages
 |   |   +-- page1   // A specific page.    
 |   |   |   +-- components // Components of a certain page/redux app.
 |   |   |   |   +-- component1.jsx
 |   |   |   |   +-- component2.jsx
 |   |   |   +-- helpers    // Helpers of a certain page/redux app.
 |   |   |   +-- page1.jsx  // Root component of a page.
 |   |   |   +-- page1.scss // Stylesheet containing all the style of this page's components.
 |   |   |   +-- page1Actions.js    // Actions of a certain page/redux app.
 |   |   |   +-- page1Reducers.js   // Reducers of a certain page/redux app.
 |   |   +-- page2
 |   +-- stylesheets // Shared stylesheets
 |       +-- main.scss //Entry point of the scss files.
 ...
```

# Summary

* The UI of the project is organised in components. The shared components are self-contained and are located in the top `components` folder. Additionally, in order to keep the components as simple as possible, the **shared components are presentational components**. The components specific to a page (which are not used in other pages) are located inside the `components` folder inside a specific page.
* The CSS for a non-shareable component is located inside the `page.scss` file.
