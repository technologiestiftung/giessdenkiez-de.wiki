For a detailed guide, follow the README or README_DEV at https://github.com/technologiestiftung/giessdenkiez-de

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

## Quality management

1. To run the unit tests

```sh
test:unit
```

2. To run the end to end tests, you need the database + API setup locally (follow https://github.com/technologiestiftung/giessdenkiez-de-postgres-api)

```sh
test:e2e
```

## Deployment

We are currently deploying Gieß Den Kiez on [Vercel](https://vercel.com/). See this guide for [how to get started with deploying on Vercel](https://vercel.com/docs/concepts/get-started).
