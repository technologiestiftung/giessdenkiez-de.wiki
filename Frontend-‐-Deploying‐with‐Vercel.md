On this page, we are looking at how to deploy _Gieß den Kiez_ on Vercel. For this, you will need a GitHub account and a Vercel account.

1. Log into GitHub and fork the [_Gieß den Kiez_ repo](https://github.com/technologiestiftung/giessdenkiez-de).
2. Log into Vercel and click on **"Add new project"**
3. Select **GitHub** as your Git provider and select your _Gieß den Kiez_ fork.
4. Click on "Environment Variables" and fill in the [required environment variables](https://github.com/technologiestiftung/giessdenkiez-de/wiki/Frontend-%E2%80%93-Installation-&-Setup#getting-started)
   > - see the `.env.example` in the Repository for details or
   > - see the documentation at [[Setup Vercel|External-Providers-—-Set-up-Vercel]] for details
5. Click on **Deploy**

You successfully deployed your own _Gieß den Kiez_!

Next, find out how to add [custom domains on Vercel](https://vercel.com/docs/concepts/projects/domains).

We also need to tell Mapbox to allow our new URL to load our Mapbox basemap and tilesets.

1. Log into your [Mapbox Account](https://www.mapbox.com/) and click on your _Gieß den Kiez_ project.
2. Copy the fresh URL of your Vercel site, and add it to the allowlist of URLs. Otherwise, Mapbox won't load the tiles.
3. Save. You should now see the map loading when reloading the page. Note that it might take a while before the new permissions apply.

Perfect. Everything should now work just fine.
