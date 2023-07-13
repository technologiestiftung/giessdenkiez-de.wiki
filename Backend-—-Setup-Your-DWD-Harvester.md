The DWD harvester is Python script packed as a docker image that can be run as a GitHub action on a schedule. It will:

* Pull radolan data from the DWDs server
* Stencil this data to only get the rain data from Berlin
* Generate a geojson file with the rain grid
* Generate a csv with the trees and the rain sum of the last 30 days
* Generate vector tiles on Mapbox for mobile usage
* Push the generated data to Supabase storage

Refer to the following diagram to understand the relationship between Frontend, Backend and the DWD Harvester. We are aware that this is overly complex and should be simplified. It grew historically into this.


![gdk_dwd_final](https://github.com/technologiestiftung/giessdenkiez-de/assets/10830180/d7a97567-91d2-466d-86ba-4d88ada9d8f4)


You will have to update the sourcecode with a shapefile of your city to collect rain data for cities other then Berlin. How to do that can be found in the section `<<<<<<<<<<<<INSERT LINK HERE>>>>>>>>>>>>`.

You will also have to create an environment and some encrypted repo secrets.

* https://docs.github.com/en/actions/reference/environments
* https://docs.github.com/en/actions/reference/encrypted-secrets
* https://docs.github.com/en/actions/reference/environment-variables

We are running this from the giessdenkiez-de repository where the frontend is located. 

You should setup a [dedicated AWS IAM user with programmatic access](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html) that has access to at least this one S3 bucket. 

You also need a secret token from your Mapbox account to [upload data](https://docs.mapbox.com/api/maps/uploads/). Your token should have the following permissions.

* `DATASETS:WRITE`
* `UPLOADS:READ`
* `TILESETS:LIST`
* `UPLOADS:LIST`
* `TILESETS:READ`
* `UPLOAD:WRITE`
* `TILESETS:WRITE`

In one of your repos create the file `.github/workflows/dwd-harvester.yml`. (See our current action [here](https://github.com/technologiestiftung/giessdenkiez-de/blob/master/.github/workflows/rain.yml).)

Add the following code to that file.

See [https://github.com/technologiestiftung/giessdenkiez-de/blob/master/.github/workflows/rain.yml](https://github.com/technologiestiftung/giessdenkiez-de/blob/master/.github/workflows/rain.yml) for reference.

```yaml
# the display name
name: DWD Radolan Harvester

# the triggers for the workflow
on:
  # with the workflow_dispatch you can run this manually
  # https://docs.github.com/en/actions/reference/events-that-trigger-workflows#workflow_dispatch
  workflow_dispatch:
  # or run it on a schedule
  # https://docs.github.com/en/actions/reference/events-that-trigger-workflows#schedule
  # use crontab.guru to get your cron expression right
  # https://crontab.guru/#30_5_*_*_*
  schedule:
    - cron: '30 5 * * *'

# the job to run
jobs:
  rain:
    # The repository environment for our variables and secrets
    # https://docs.github.com/en/actions/reference/encrypted-secrets
    # https://docs.github.com/en/actions/reference/environments
    # https://docs.github.com/en/actions/reference/environment-variables
    environment: production
    # The platform we run on
    runs-on: ubuntu-latest
    name: Aggregate rain data from DWD radolan
    # The whole action is one single step
    steps:
      - name: Harvester
        # Load the action from our repository.
        uses: technologiestiftung/giessdenkiez-de-dwd-harvester@v2.0.0
        id: harvester
        with:
          # The hostname of your postgres database
          PG_SERVER: ${{ secrets.PG_SERVER }}
          # The port of the database. Default is 5432
          PG_PORT: ${{ secrets.PG_PORT }}
          # The database user
          PG_USER: ${{ secrets.PG_USER }}
          # The users password
          PG_PASS: ${{ secrets.PG_PASS }}
          # The name of the database
          PG_DB: ${{ secrets.PG_DB }}
          # The base URL of Supabase
          SUPABASE_URL: ${{ vars.SUPABASE_URL }}
          # The Supabase bucket name
          SUPABASE_BUCKET_NAME: ${{ vars.SUPABASE_DATA_ASSETS_BUCKET }}
          # The Supabase service role key to access the bucket
          SUPABASE_SERVICE_ROLE_KEY: ${{ secrets.SUPABASE_SERVICE_ROLE_KEY }}
          # If you want some logging output
          OUTPUT: 'True'
          # Which log level to use
          LOGGING: 'INFO'
          # Your mapbox users name
          MAPBOXUSERNAME: ${{ secrets.MAPBOXUSERNAME }}
          # Your mapbox secret token
          MAPBOXTOKEN: ${{ secrets.MAPBOXTOKEN }}
          # Your desired tileset name (will be used in the frontend)
          MAPBOXTILESET: ${{ secrets.MAPBOXTILESET }}
```

To test if this is working as desired you should run the action using the workflow_dispatch trigger from the GitHub user interface.
