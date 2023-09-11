On this page, we are looking at how to deploy Gieß den Kiez API on Vercel. For this, you will need a GitHub account and a Vercel account.

1. Log into GitHub and fork the [Gieß den Kiez postgres API repo](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api).
2. Log into Vercel and click on "Add new project"
3. Select GitHub as your Git provider and select your Gieß den Kiez API fork.
4. Click on "Environment Variables" and fill in the required environment variables
> - see the .env.example within the Repository for details or
> - see the documentation at [[Setup Vercel|External-Providers-—-Set-up-Vercel]] for details
5. Click on **Deploy**

You successfully deployed your own _Gieß den Kiez API_!

Next, find out how to add [custom domains on Vercel](https://vercel.com/docs/concepts/projects/domains).
You'll need the URL of the API to make the Frontend in Vercel talk to the Backend.