# Tech

This section will outline the important technologies that we use for development. A lot of links will be shared (e.g. to articles/documentation) that should be read or at least skimmed through if unfamiliar with the technology.

# TypeScript

All of our frontend repositories are written in `TypeScript`. If you don’t already know, `TypeScript` is a superset of `JavaScript` that offers type-checking and compiles to `JavaScript`. It is pretty important that you know how `TypeScript` works but if you know how to write `JavaScript`, `TypeScript` should be pretty intuitive. Instead of going into detail in this guide, I’m going to link to some nice articles that you should read if you’re unfamiliar with the language.

- [TypeScript for JavaScript Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes.html) is from the official documentation and provides a very nice/short overview of the most essential aspects.
- [Porting a React Frontend to TypeScript](https://www.executeprogram.com/blog/porting-a-react-frontend-to-typescript) by Gary Bernhardt which explains why someone would desire writing a frontend in a type checked language.
- [Are Tests Necessary in TypeScript?](https://www.executeprogram.com/blog/are-tests-necessary-in-typescript) by Gary Bernhardt which helps explain what TypeScript can and cannot check.
- [Advanced Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html) is an essential guide for advanced type usage (which you *will* see within the repositories). You don’t have to read through this article yet but definitely keep it saved as a bookmark. Here are some of the sections which will be very applicable:
    - [Type Guards and Differentiating Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-guards-and-differentiating-types)
    - [Nullable Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html#nullable-types)
    - [Type Aliases](https://www.typescriptlang.org/docs/handbook/advanced-types.html#type-aliases)
    - [String Literal Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html#string-literal-types)
    - [Numeric Literal Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html#numeric-literal-types)
    - [Discriminated Unions](https://www.typescriptlang.org/docs/handbook/advanced-types.html#discriminated-unions)
    - [Index Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html#index-types)
    - [Mapped Types](https://www.typescriptlang.org/docs/handbook/advanced-types.html#mapped-types)

# React

`React` is the JavaScript framework of choice for new development (although `Vue` was previously used). If you’ve used other JavaScript frameworks (such as `Vue`, `Svelte` or `Angular`), the transition to using `React` should be fairly painless. This guide will not really go through any `React` concepts and will leave that up to [Main Concepts](https://reactjs.org/docs/hello-world.html) guide. Additionally, if you are not yet familiar with hooks, make sure to go through the [hooks documentation](https://reactjs.org/docs/hooks-intro.html). Understanding how hooks work is very important to writing good frontend code so be sure to thoroughly go through hooks documentation and/or educational videos. This [article](https://wattenberger.com/blog/react-hooks) does a really neat comparison between hooks and class components which you might find useful 😊

# Tailwind CSS

We use [Tailwind CSS](https://tailwindcss.com/) for styling components with a little vanilla CSS sprinkled on top. But what is `Tailwind`?

> Tailwind CSS is a highly customizable, low-level CSS framework that gives you all of the building blocks you need to build bespoke designs without any annoying opinionated styles you have to fight to override.

We chose `Tailwind CSS` rather than a component library as it gives us more control/flexibility. Please read through the [Core Concepts](https://tailwindcss.com/docs/utility-first) to ensure you have a good understanding of the `Tailwind` system (you don’t need to read through *everything*, use your best judgement while going through the documentation)! While you’re at it, take a look at some of the content in [refactoring ui](https://refactoringui.com/) (a website from the creators of `Tailwind CSS`). They have a great set of design tips, articles and screencasts. If you really want to get into their content, I highly recommend purchasing [their book](https://refactoringui.com/book/) 📖  (edit: ask @Matthew Sampson for our Gray Wolf copy).

[The answer, my friend, is blowin' in the Tailwind](https://www.larssonhenrik.com/articles/the-answer-my-friend-is-blowin-in-the-tail-wind) is a good article that describes someone's transition from unstructured CSS to structured CSS to utility-first CSS.

# Flex

Whether you’re doing mobile or web development, `display: flex` will be your *best* friend for doing your layout. It’ll take some time getting used to but it’s `100%` worth it! [A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) is the best article I’ve found as it explains the background, terminology and is a great reference for all of the different CSS flex attributes. Bookmark this link as you will definitely need to reference the documentation while developing!

# State Management

We do not currently use [redux](https://redux.js.org/) in any of our repositories for state management. Although we might introduce it eventually, `redux` is usually unnecessary for most applications. Read [this article](https://kentcdodds.com/blog/application-state-management-with-react) by Kent C. Dodds to understand different ways of managing state (the most important information is near the bottom of the article although it would be a good idea to at least skim the beginning).

# rest-ts

[rest-ts](https://github.com/graywolftech/rest-ts) is actually a library that based off [RESTyped](https://github.com/rawrmaan/restyped). Take a look through the README and make sure that you understand the purpose of this library. It's very important as it's used as an interface with our backend.

# ESLint

With the deprecation of [TSLint](https://palantir.github.io/tslint/), [ESLint](https://eslint.org/) is the defacto linter for the JavaScript ecosystem. Each repository will be configured with a set of rules that the linter will use to lint your code. As mentioned above, it is essential that you use this during development to avoid common errors. For example, `React Hooks` publishes a [Rules of Hooks](https://reactjs.org/docs/hooks-rules.html) that are enforced using [eslint-plugin-react-hooks](https://www.npmjs.com/package/eslint-plugin-react-hooks) which you *will* need.

# Prettier

[Prettier](https://prettier.io/) is an absolutely amazing utility (that you will quickly fall in love with) that is used to ensure that all code follows the same format. If you’ve followed the `IDE Setup`, prettier should automatically run when you save any file. Formatting while saving or before committing code is super important as it ensures a good commit history.

# Sentry

[Sentry](https://sentry.io/) is one of many great tools for error reporting. Here is the description from their website: 

> Sentry provides self-hosted and cloud-based error monitoring that helps all software teams discover, triage, and prioritize errors in real-time.

We use `Sentry` to capture *unexpected* errors or *unexpected* states.

# GitHub Actions

[GitHub Actions](https://help.github.com/en/actions) are used to automate testing and deployment. These “actions” are always located in the `.github/workflows` files. `GitHub Actions` (along with most `GitHub` features) are free for public repositories so we don't have to worry about money 🤑 

# Snowpack

[Snowpack](https://www.snowpack.dev/) is a "modern frontend build tool for faster web development." Traditionally, web development using React is done with Webpack and Parcel; however, Snowpack leverages the web's native module system ([ESM](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import)) to create a fantastic development environment.
