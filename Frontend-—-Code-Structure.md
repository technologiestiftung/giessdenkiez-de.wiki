On this page, we will go through the file structure of our source code and will discuss the role of each different folder. The structure is largely following Next.js requirements and conventions.

| Folder | Role / Purpose |
| --- | --- |
| `pages` | Each file in this folder corresponds to a route that Next.js makes available in the frontend. |
| `public` | Static assets such as fonts, images, and data. |
| `src/components` | This is the core of the application, where the business logic lies. This is where the [React](https://reactjs.org/) components are placed. |
| `src/utils` | This is where to place utility functions, request helpers, [React Hooks](https://reactjs.org/docs/hooks-intro.html), authentication logic, etc. Any code that is mostly logic and not rendering anything is placed there. |
| `src/state` | This is where our global custom [Unistore]() UI state is written. Only global, internal, and non-async states should be placed here such as `sidebarIsOpened`. |
| `src/Providers` | Here are all the [React](https://reactjs.org/) context providers are placed. This makes it easy to know what global context the application needs. |
| `src/common` | Includes mostly [TypeScript](http://typescriptlang.org/) type definitions, constant, etc. Parts of the code needed everywhere. Avoid using if unnecessary. |
| `src/assets` | Contains texts, CSS, and other resources needed within the app. |
| `src/mocks` | This folder contains [MSW](https://mswjs.io/) mocking files for request mocking purposes. |
| `src/__tests__` | Contains global tests that couldn't be placed in their respective folders directly. |
| `test` | This folder currently defines some test setups for Jest. |
