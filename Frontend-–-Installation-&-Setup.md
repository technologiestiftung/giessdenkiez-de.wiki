Welcome to the frontend documentation of **Gieß Den Kiez**!

## Stack

### The client stack
- **UI Framework**: [React](https://reactjs.org/)
- **State management**: A customized [Unistore](https://github.com/developit/unistore)
- **External data management and caching**: [React Query](https://github.com/tannerlinsley/react-query)
- **Map**: [React Map GL](https://github.com/visgl/react-map-gl) and [Deck Gl](https://github.com/visgl/deck.gl)
- **User Authentication**: [Auth0](https://github.com/auth0/auth0-spa-js)
- **Styling**: [Styled Components](https://github.com/styled-components/styled-components)
- **Data visualizations**: [D3](https://github.com/d3/d3)
- **Icons**: [Material UI Icons](https://material-ui.com/components/material-icons/)

### The development stack
- **Programming Language**: [TypeScript](https://www.typescriptlang.org/)
- **Build tool**: [Webpack](https://webpack.js.org/) with [babel](https://babeljs.io/)
- **Unit testing**: [Jest](https://jestjs.io/) with [Testing Library](https://testing-library.com/)
- **UI-components testing**: [Storybook](https://storybook.js.org/)
- **Code linting**: [Eslint](https://eslint.org/)
- **Code formatting**: [Prettier](https://prettier.io/)

### External services stack
- **Map**: [Mapbox](https://www.mapbox.com/)
- **Authentication**: [Auth0](https://auth0.com/)

## Getting Started

1. Clone the repo and install the dependencies
```sh
git clone git@github.com:technologiestiftung/giessdenkiez-de.git
cd giessdenkiez-de
nvm use # Make sure to use the node version specified in the .nvmrc file
npm install
```

2. Duplicate the `.env.sample` file, name it `.env` and adapt the values accordingly
  - `MAPBOX_API_KEY`: This is the API key that connects the map component to Mapbox. This key should start with `pk.`.
  - `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID`, and `AUTH0_AUDIENCE` are related to Auth0. Follow [their documentation](https://auth0.com/docs/quickstart/spa/react) to find the relevant values.
  - `USER_DATA_API_URL` is a wrapper around user management. Follow [this guide](FIXME) to setup.
  - `API_ENDPOINT` is the URL of the application's API. Follow [this guide](FIXME) to setup.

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

To ensure that a Pull Request is not merged with errors, we use GitHub actions to lint, format, type-check, test, etc. The GitHub actions are located in the `.github/workflows` directory. Failing checks will prevent pull requests from merging unless the warning is ignored by an administrator and the PR merged anyway.

## Deployment

We are currently deploying Gieß Den Kiez on [Netlify](https://www.netlify.com/). The Netlify configuration file is called `netlify.toml` and can be found in the project's root. For more information about how to deploy to Netlify, see [this guide](https://docs.netlify.com/configure-builds/get-started/).
