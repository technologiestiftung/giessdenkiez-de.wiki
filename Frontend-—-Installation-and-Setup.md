Welcome to the frontend documentation of **Gieß Den Kiez**!

## Stack

### The client stack

- **UI Framework**: [Next.js](https://nextjs.org/), a React framework
- **State management**: A customized [Unistore](https://github.com/developit/unistore)
- **External data management and caching**: [React Query](https://github.com/tannerlinsley/react-query)
- **Map**: [React Map GL](https://github.com/visgl/react-map-gl) and [Deck Gl](https://github.com/visgl/deck.gl)
- **User Authentication**: [Auth0](https://github.com/auth0/auth0-spa-js)
- **Styling**: [Styled Components](https://github.com/styled-components/styled-components)
- **Data visualizations**: [D3](https://github.com/d3/d3)
- **Icons**: [Material UI Icons](https://material-ui.com/components/material-icons/)

### The development stack

- **Programming Language**: [TypeScript](https://www.typescriptlang.org/)
- **Unit testing**: [Jest](https://jestjs.io/) with [Testing Library](https://testing-library.com/)
- **UI-components testing**: [Storybook](https://storybook.js.org/)
- **Code linting**: [Eslint](https://eslint.org/)
- **Code formatting**: [Prettier](https://prettier.io/)

### External services stack

- **Map**: [Mapbox](https://www.mapbox.com/)
- **Authentication**: [Supabase](https://supabase.com/)

## Getting Started

1. Clone the repo and install the dependencies

```sh
git clone git@github.com:technologiestiftung/giessdenkiez-de.git
cd giessdenkiez-de
nvm use # Make sure to use the node version specified in the .nvmrc file
npm install
```

2. Duplicate the `.env.sample` file, name it `.env` and adapt the values accordingly.
3. Once the env variables are set, start the development server:

```sh
npm run dev
```

### Quality management

1. To run the tests while developing, run:

```sh
npm t # Or npm run test
```

2. To test your components in an isolated storybook, run:

```sh
npm run storybook
```

3. To find and fix problems in your JavaScript code, run:

```sh
npm run lint-fix
```

4. To format your code automatically, run:

```sh
npm run prettier:write
```

5. To type-check your code, run:

```sh
npm run type-check
```

### QM with Github actions

To ensure that a pull request is not merged with errors, we use GitHub actions to lint, format, type-check, test, etc. The GitHub actions are located in the `.github/workflows` directory. Failing checks will prevent pull requests from merging unless the warning is ignored by an administrator and the PR merged anyway.

## Deployment

We are currently deploying Gieß Den Kiez on [Vercel](https://vercel.com/). See this guide for [how to get started with deploying on Vercel](https://vercel.com/docs/concepts/get-started).
