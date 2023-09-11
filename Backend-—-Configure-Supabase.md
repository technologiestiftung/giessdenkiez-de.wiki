After you've [setup your Supabase Account](https://github.com/technologiestiftung/giessdenkiez-de/wiki/External-Providers-%E2%80%94-Setup-Supabase), you'll need to configure your Supabase Project.

We highly recommend to use the Supabse CLI to facilitate working with Supbase. Of course you can also work directly with Supabase Studio in the browser. However, single steps and configurations might not be reproducable and thus are prone to errors and not very developer friendly. Thus, we use the Supbase CLI to use Docker and run Supabase locally. First edit your Backend locally, before you migrate/push it to our remote Supabase project.

## Use Supabase CLI for local instance, database setup and migrations

1. Install the supbase CLI running `npm i supabase --save-dev`
2. Open your favoured developer console and navigate to your fork of the [Gieß den Kiez API Repo](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api)
3. Run `npm ci` to install dependencies
4. Run `supabase login` to login to your Supabase account that you've created earlier
5. Run `supabase start`to start a local instance of Supabase on your computer. Please note that you need Docker to be running.
> - supabase will start a database according to the SQL statements in the [seed.sql](https://github.com/technologiestiftung/giessdenkiez-de-postgres-api/blob/master/supabase/seed.sql), afterwards it will execute all the migrations within the `migrations` folder. 
6. You should now see a locally running Supabase instance. Credentials and the link to the locally running Supabase Studio will be provided in your console.
7. Transform your tree data according to the structure of the `trees` table (e.g. by using a python script)
8. Push the tree data into your locally running `trees` table (e.g. by using a python script)
> - we use [this Python script](https://github.com/technologiestiftung/giessdenkiez-de-tree-data/tree/main/tree_data) to  update our tree data on a yearly basis. The script might be a good starting point for your own Python script
9. Check if your data was INSERTED the right way – if not, adjust your Python script!
10. Run `supabase db push` to push your local changes to your remote Supbase project.

💡 We highly recommend to use transform the tree data into the current Gieß den Kiez data structure to avoid customization of the Frontend. However, if you like to use a customized database schema, please read about Supbase migrations to keep track of your changes: [`$ subase db diff`](https://supabase.com/docs/reference/cli/supabase-db-diff)

## Use Supabase Studio for Storage
_Gieß den Kiez_ uses Supabase Storage to store two files:
- pumps.geojson
- weather_light.geojson

In ordern to Setup the DWD (weather data) Harvester and the OSM Pumps Harvester, you'll first need to **activate Supabase Storage**. Therefore, navigate to your Supabase project and click on _Storage_ in the sidebar. Create a new folder called `data_assets`. That's it! 🎉
You'll need the storage, once you will configure the GitHub Actions of the [DWD Harvester Repository](https://github.com/technologiestiftung/giessdenkiez-de-dwd-harvester) and the [OSM Pumps Repository](https://github.com/technologiestiftung/giessdenkiez-de-osm-pumpen-harvester).