On this page, we will talk about the business logic of the app, which are the main components and how is everything wired together.

This page will try to cover the following topics:
- **Routing**: How is page navigation achieved
- **Layout & Styling**: What are the core layout components and global styles
- **The Map**: How is the Map rendered and how does it work?
- **The Sidebar**: How is the sidebar work and how are the different states set up?
- **The Overlay**: How is the Overlay made visible and where to find it?

## Routing

Routing is achieved using [`react-router-dom`](https://github.com/ReactTraining/react-router#readme). The routes are defined in the `Sidebar` component, as the rest of the components (Map, Legend, etc) always remain visible.

The [`react-router-dom`](https://github.com/ReactTraining/react-router#readme) has a `Provider` that provides routing context to the application. This Provider is used in the `Providers` file.

## Layout & Styling

Layouting and Styling is achieved using [`styled-components`](https://github.com/styled-components/styled-components), a CSS-in-JS library that creates scoped, styled React wrappers. 

### Global- & Library-Styles 

Those are placed in the `assets` folder:
- `Global.tsx`: The **Gieß Den Kiez** global styles 
- `RCSliderStyles`, `MapboxStyleOverride`, etc. include CSS that is required for external libaries to display correctly

The `GlobalStyles` component is rendered in the `Providers` file.

### Component-based Styles

See the [`styled-components` documentation](https://styled-components.com/docs/basics#getting-started) to see how to write Styled Components.

Example:
```tsx
const SidebarTitle = styled.h2`
  font-size: ${p => p.theme.fontSizeXxl};
  font-weight: bold;
  padding: 20px 0 10px;
  margin: 0;
  box-sizing: border-box;
  display: block;
`;
```

### Theming

[`styled-components`](https://github.com/styled-components/styled-components) allows us to use an app-wide theme. You can see in the example above how the theme is accessed from within a component. The theme is nothing else than a JavaScript object, which must be provided to [`styled-components`](https://github.com/styled-components/styled-components)'s `ThemeProvider`, which in turn provides it via context to the application. The latter is used in our `Providers` file.

## Components

### The Map

The `Map` is a React component that uses [React Map GL](https://github.com/visgl/react-map-gl) and [Deck Gl](https://github.com/visgl/deck.gl) to render a [Mapbox](https://www.mapbox.com/) map. 

Here a few duties of the Map component:
- Configure the Mapbox base-map styles
- Generate GeoJson layers to pass down to the relevant [React Map GL](https://github.com/visgl/react-map-gl) and [Deck Gl](https://github.com/visgl/deck.gl) components.
- Adapt the GeoJson layers based on current filters (By altering the styles of the GeoJson features).
- Manage the viewport itself in order to support "flying toward" a point in the map.
- Render additional UI elements such as hover tooltips or zoom navigation.
- Configure features such a geolocalisation?

The `Map` component is rendered in the `App` file.

<details>
  <summary>Beware of the components complexity!</summary>
  Currently, the Map component is too long and too complex. We are working on simplifying it and better separating the above tasks into dedicated files. Feel free to contribute with a PR if you have improvement suggestions! ⚒
</details>

### The Sidebar

The `Sidebar` component is a React component in which the routing takes place. Each `Sidebar` route is wrapped by a `SidebarWrapper` component that sets basic common styles and layout for all pages. It has basic styles showing/positioning the shadowed white background and the close button.

There are 4 main routes:
- `/about`: Displays information about the project as well as the FAQ
- `/search`: Displays the full-text search as well as the filters
- `/profile`: Displays profile information when logged in and a login link when logged out
- `/tree/:treeId`: Displays information about a selected tree

The `Sidebar` component is rendered in the `App` file.

### The Overlay

The `Overlay` (or Splashscreen) is a React component that welcomes the user when they arrives on the page for the first time. It introduces the project, gives an overview on how to navigate the interface, and gives some basic advice on how to water the trees. Finally, it provides a login button for registered users to log in easily.

The `Overlay` component is rendered in the `App` file.

### The Legend

The `Legend` component is a React component that describe how data is visually displayed. It is displayed in the bottom right corner of the app and is collapsible. Depending on the selected dataset (pumps, trees, or rain), the legends adapts.

The `Legend` component is rendered in the `App` file.

### Other components

Other components such as the `Credits` (logos on the top right corner), `Loading` screen, `Cookie` banner, or `ImprintAndPrivacy` links are all rendered in the `App` file, as it is the entry file for all global aka. "always visible" components.