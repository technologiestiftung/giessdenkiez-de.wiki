On this page, we will see what an external Mapbox account is used for, how to set it up, and how to configure it.

## Purpose

[Mapbox](https://www.mapbox.com) is a location data platform for mobile and web applications. _Giess den Kiez_ uses Mapbox to render the base map. This includes the streets, the buildings, the public transportation stations, etc. You will need an account to obtain the following value for the following Frontend's environment variable:
- `MAPBOX_API_KEY` - This API key is what connects your Mapbox account to the JavaScript SDK used to display the map.

## Set up

1. Go to [mapbox.com](https://account.mapbox.com/auth/signup) and create an account by filling the required information
2. Verify by clicking on the link sent to you by email.
3. You should be brought to a welcome/dashboard-like page. Click on the **Create new token** button.
4. Give your new token a descriptive name.
5. In the list of permissions, disable the option `vision:read` option
6. Add the URLs used for development, production, and other URLs needing to be granted access to the Mapbox token.
7. Save your newly created token. This token will later be set as the value of the `MAPBOX_API_KEY` environment variable in the frontend.

That's it. You should now have all you need from Mapbox to [[configure the Frontend|Frontend — Installation and Setup]].

## Nice to know
You can create your own map layout to give your applivation an individuals touch. ✨ Doing so, you can customize map assets like the color of the basemap and single parts like e.g. waterways, the look and feel of icons, fonts, and much more. 

In your Mapbox Account, navigate to Studio and click on **New Style**. Create your customized map style and save it. You should now be able to copy the **Style URL** and place it accordingly in the Frontend code. The Frontend uses the map style of the Technology Foundation by default. If you want to replace this style, you need to replace `mapStyle='mapbox://styles/technologiestiftung/ckke3kyr00w5w17mytksdr3ro'` in the `TreesMap.tsx` accordingly.
