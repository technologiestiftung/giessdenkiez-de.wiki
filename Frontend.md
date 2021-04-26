Welcome to the frontend documentation of **Gieß Den Kiez**!

## Stack

- **UI Framework**: [React](https://reactjs.org/)
- **State management**: A customized [Unistore](https://github.com/developit/unistore)
- **External data management and caching**: [React Query](https://github.com/tannerlinsley/react-query)
- **Map**: [React Map GL](https://github.com/visgl/react-map-gl) and [Deck Gl](https://github.com/visgl/deck.gl)
- **User Authentication**: [Auth0](https://github.com/auth0/auth0-spa-js)
- **Styling**: [Styled Components](https://github.com/styled-components/styled-components)
- **Data visualizations**: [D3](https://github.com/d3/d3)
- **Icons**: [Material UI Icons](https://material-ui.com/components/material-icons/)

## External Services
- **Map**: [Mapbox](https://www.mapbox.com/)
- **Authentication**: [Auth0](https://auth0.com/)

## Installation

1. Clone the repo and install the dependencies
```sh
git clone git@github.com:technologiestiftung/giessdenkiez-de.git
cd giessdenkiez-de
nvm use # Make sure to use the node version specified in the .nvmrc file
npm install
```

2. Duplicate the `.env.sample` file, name it `.env` and adapt the values accordingly
  - `MAPBOX_API_KEY`: This is the API key that connects the map component to Mapbox. This key should start with `pk.`.
  - `AUTH0_DOMAIN`, `AUTH0_CLIENT_ID`, and `AUTH0_AUDIENCE` are related to Auth0. Follow their documentation to find the relevant values.
  - `USER_DATA_API_URL` is a wrapper around user management. Follow [this guide](FIXME) to setup.
  - `API_ENDPOINT_DEV` and `API_ENDPOINT_PROD` is the URL the backend API of the application. Follow [this guide](FIXME) to setup.

3. To be continued...