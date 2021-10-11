**_This information will apply only after the upcoming migration of the client-side codebase_**

The client side code in support-frontend has been migrated from [Flow](https://flow.org/) to [TypeScript](https://www.typescriptlang.org/) using automated tooling, which has turned the code into usable and buildable Typescript, but with a large amount of type errors and linting issues, which mean that currently we do not have a TS compile step or a lint step in the client-side build.

We aim by the end of Q3 2021 to have brought these errors down to zero, so we can start properly benefitting from Typescript’s enhanced type checking. As part of this process you will notice:

- Any commits in the support-frontend monorepo that involve a *.ts or *.tsx file will invoke a pre-commit hook that runs ESLint on the changed files and re-generates the `typescript-errors.json` file at the root of the support-frontend folder. If the files contain any lint errors the commit will fail. In an absolute emergency this can be overridden by passing the `—n` flag when running `git commit`.
- Any PR to support-frontend will run the [typescript-monitor-action](https://github.com/guardian/typescript-monitor-action), which will check the number of TS and ESLint errors in the PR versus the main branch, and comment on the PR with the increase/decrease. An increase in errors will cause the action to report a failed check.

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-monitor-decrease.png|width=500px]]

[[https://raw.githubusercontent.com/guardian/support-frontend/main/support-frontend/wiki-images/migration/ts-monitor-increase.png||width=500px]]

When you’re working through some errors, whether alone or with a colleague, remember to create a card for this from the [Typescript Error-Busting Template](https://trello.com/c/KwEHesEh) to make sure your work is visible to the team!

## Fixing a file
You can identify files with unresolved type errors by looking at the error-busting spreadsheet(to link to once it exists!) to find a file that no-one else is currently working on. If you’re dealing with an unfamiliar part of the codebase or just want an extra pair of eyes, you are strongly encouraged to pair with a teammate!

When using both VSCode and IntelliJ, both ESLint and TS errors should be automatically highlighted for you.

Let’s take a look at a fairly simple .tsx file with a couple of common errors, and look at how to fix them.

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-fix-file-before.png|width=750px]]

The first error, on line 6, concerns the `Node` type from React. React is a Flow codebase and this is one of its own Flow types, which won’t work in TS. The Typescript equivalent is `ReactNode`. We can just replace this on lines 6 and 9, and the error is resolved.

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-fix-file-react-type.png|width=750px]]

The next is a warning on line 25, about the lack of a return type from the `Block` function. This is easy to resolve as TS can already infer the return type- just hover over the function and you’ll see the inferred return type is `JSX.Element`- we just need to make this explicit.

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-fix-file-return-type.png|width=750px]]

Now the file is fixed! You can run `node scripts/ts-log-errors.js` and see the diff in the `typescript-errors.json` file which has reduced the number of errors and removed this file from the list of files with errors.

## Further improvements
If you feel confident about it, this is also an opportunity to do a little refactoring. Many of our components have prop type definitions named simply `PropTypes`, which can become confusing when working across files or when you need to import prop types. We can improve this by

a) Renaming the props type to something more explicit:

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-improve-type-name.png|width=750px]]

or b) For short props like this, inlining the types in the function:

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-inline-type.png|width=750px]]

We can also make it easier to spot unused props by destructuring the props object in the function- this also enables us to delete the `defaultProps` declaration:

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-props-destructuring.png|width=750px]]

## How to fix some of our most common type errors
### Type [x] is not assignable to type [y]/Argument of type [x] is not assignable to parameter of type [y]
This error tends to arise where we now have better/more specific type information from Typescript than we had previously in Flow- for example, we are now able to access the TS type definitions provided by many of our dependencies. It can also stem from an actual type issue in the code which for some reason was not being picked up correctly by Flow.

In some cases we can simply substitute a new type- for example, using Emotion’s built-in `SerializedStyles` where we’ve previously been using `string` for our CSS.  In other cases the code itself may need to be fixed to resolve the error.

### [X] implicitly has an ‘any’ type
This means that something- usually a function parameter- has no type information, which can lead to us writing code that causes runtime errors by trying to access nonexistent properties or use the parameter in the wrong way. However we can often discern the correct type by either looking at the surrounding code, or looking at existing type information from where the function with the un-typed parameter is intended to be used.

For example, the `event` parameter in this `checkForParentMessage` function has an implicit `any` type:

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-parameter-type-error.png|width=750px]]

If we look down to where it’s used, VSCode automatically provides information about the parameters that will be passed to an event listener for `‘message’`, letting us know that this event is of the type `MessageEvent`.

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-vscode-inference.png|width=750px]]

Adding this type to the parameter both fixes the error, and lets us now see useful contextual information when looking at the `event` object’s properties.

[[https://github.com/guardian/support-frontend/blob/main/support-frontend/wiki-images/migration/ts-type-correction-inference.png|width=750px]]

### Property [x] does not exist on type [y]
This means that our type information is incorrect or incomplete for the object on which a property is being accessed. This may require fixing the types- type information may be incomplete or missing- or fixing an actual error in the code.

Many of these errors relate to us accessing information from `window.guardian`, and we will need to extend the built-in `Window`/`globalThis` type to include all the information we expect to be accessible from this config.  We can do this with a top-level type .d.ts file- see [dotcom-rendering](https://github.com/guardian/dotcom-rendering/blob/a42df26f3e33fd7340bdea059a3f67bf91b678db/dotcom-rendering/window.guardian.d.ts) for how it’s done. If you are setting this up for the first time, please invite colleagues to pair!
 
### Cannot find module [path/package name] or its corresponding type definitions
This problem has one of two causes- either the named path is the package name of a third-party dependency which does not export its own TS type definitions, or it’s the path to a non-JS/TS file imported into a TS file (eg. an SCSS file or an image).

In the former case, the error can usually be resolved by adding the dependency’s `@types` package from the [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) project as a dev dependency- the type definitions this provides will be automatically picked up by TS. In the unlikely event that we have a dependency that does not have an existing set of types we will need to write our own- this would definitely be a good opportunity for pairing, and potentially for contributing to DefinitelyTyped if it’s not an internal Guardian module.

In the latter case we will also need to provide our own type defs, but these can be much more general just to inform the TS compiler that, say, an SCSS file is a string. There’s a good example of how to do this [in the Webpack docs](https://webpack.js.org/guides/typescript/#importing-other-assets)
