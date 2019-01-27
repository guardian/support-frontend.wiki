## How do I add a CSS file?

There are three types of CSS files in this project:

- **Page stylesheets** - There's one of these per page; they live next to the page's `.jsx` file and share the same name.
- **Component stylesheets** - There's one of these per component; they live next to the component's `.jsx` file and share the same name.
- **gu-sass stylesheets** - These contain CSS generic to the entire site, e.g. accessibility, colour palette, fonts. Ideally these consist of function and mixins, to be used in either of the other types of stylesheets described above.

To add a new stylesheet to the project simply create the file and then `import` it into your page or component. Webpack will resolve this and add it to a CSS file named after your bundle's entry point.

**Example**

```es6
📄 myComponent.jsx

import React from 'react';
import './myComponent.scss'; /*looks weird at first*/
```

## Coding conventions

Currently in `support-frontend` there are two types of components.

**Shared component**: Components that are used in more than one page, they are located inside the global `components` folder. These should only contain rules which are context-independent. For instance, font sizes, colours, padding (since it's internal), margins of child elements. But margin on the parent, for example, should probably be avoided, because it's presupposing that it will be used in a particular place. This kind of positional styling should happen in the page-level CSS.

**Non-shared component**: Components specific to a page which are not used outside that page. Typically located inside the `components` folder of a certain page.

### Apply style only via css classes

The classes should follow the [BEM](http://getbem.com/introduction/) convention system. The shared components should have the `component` prefix in their class names.

**Example**

*Bad*

```scss
#double-heading {
  font-size: 22px;
}

h2 {
  color: gu-colour(neutral-1);
}
```

*Good*

```scss
.component-double-heading {
  font-size: 22px;
}

.component-double-heading__subheading {
  color: gu-colour(neutral-1);
}
```

### No nesting

Nesting should be avoided. The only case where it is justified is inside a CSS file of a page, where we nest the entire style of a page inside the page's id to avoid conflicts with other pages' rules.

**Example**

*Bad*

```scss
.component-cta-link {
  width: 200px;

  .component-cta-link__text {
    font-family: $gu-egyptian-web;
  }
}
```

*Good*

```scss
.component-cta-link {
  width: 200px;
}

.component-cta-link__text {
  font-family: $gu-egyptian-web;
}
```

#### Exception: Page Nesting

The `.scss` file of `examplePage` will have the following shape:

```scss
#example-page {
  .component-example-component{
    // Specific rules for a shared component in this specific page
  }
}
```

### Avoid overriding shared components CSS properties

When we add a shared component into a page, sometimes we would like to add extra CSS rules for that component. Those rules should be put inside the CSS file of a page. Additionally, we should not overide any rule of the shared component. If we find ourselves overriding a lot of CSS rules, that is an indicator that we probably should move those rules out of the shared component's css file and we should place them inside the pace specific file.

As an example, a shared component which will have a different position (determine via `margin-right`) in each page, should not have a `margin-right` value in the shared component'css file but inside each specific page.

### Use two spaces for indentation

When we write `css` files we should indent them using two-spaces and avoid other styles such as tabs or four-spaces.

**Example**

*Bad*

```scss
.component-cta-link {
    width: 200px;
}
```

*Good*

```scss
.component-cta-link {
  width: 200px;
}
```

### Full Example

As an example consider the following CSS for a shared component called `DoubleHeading`.

```scss
.component-double-heading {
  font-size: 28px;
  line-height: 32px;
}

.component-double-heading__heading {
  font-weight: 900;
  font-family: $gu-egyptian-web;
  color: gu-colour(neutral-1);
}

.component-double-heading__subheading {
  color: gu-colour(neutral-1);
  font-family: $gu-text-sans-web;
  font-weight: normal;
  font-size: 20px;
  line-height: 24px;

  @include mq($from: phablet) {
    font-size: 24px;
    line-height: 28px;
  }
}

```

Note that we avoid nesting, we use a BEM approach and we prefix the classes with `component`.

## Can I use flexbox?

Yes! But since we still support IE11, there are a few caveats (courtesy of caniuse.com):

- IE11 requires a unit to be added to the third argument, the flex-basis property. [see MSFT documentation](https://msdn.microsoft.com/en-us/library/dn254946%28v=vs.85%29.aspx)
- In IE11, containers with `display: flex` and `flex-direction: column` will not properly calculate their flexed childrens' sizes if the container has `min-height` but no explicit `height` property. See [bug](https://connect.microsoft.com/IE/feedback/details/802625/min-height-and-flexbox-flex-direction-column-dont-work-together-in-ie-10-11-preview).
- IE 11 does not vertically align items correctly when min-height is used see [bug](https://connect.microsoft.com/IE/feedback/details/816293/ie11-flexbox-with-min-height-not-vertically-aligning-with-align-items-center)
