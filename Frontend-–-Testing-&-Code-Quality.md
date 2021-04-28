Testing is essential to ensure code quality and avoid bugs. We use TypeScript for type safety, unit and snapshot testing for bug prevention, and storybook for visual testing.

## TypeScript

Our [TypeScript](http://typescriptlang.org/) (TS) configuration is yet still loose, as we moved to TS in mid-flight. We want to strengthen our rules gradually. We use [Eslint]() with some TypeScript-related packages to lint our TS Errors. See the `.eslintrc.js` file for more details.

## Unit Testing

We use [Jest](https://jestjs.io/) with [Testing Library](https://testing-library.com/) to test our utils and React components.
See the `jest.config.js` file and the `src/__test__` folder for details on the configuration.

## Storybook

We use [Storybook](https://storybook.js.org/) to run our React components in an isolated environment that lets us easily test how they look and how they work.
Look at the `.storybook` folder for more information on the configuration.

## Snapshot testing

We combine Jest and Storybook using the [`@storybook/addon-storyshots`](https://github.com/storybookjs/storybook) to do snapshot testing. This means saving the rendered HTML of our React components and comparing them with newly rendered React components to ensure that no unwished markup changes/bugs are introduced.