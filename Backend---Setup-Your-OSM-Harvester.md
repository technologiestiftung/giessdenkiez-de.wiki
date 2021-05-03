
# Setup Your OSM Pumps Harvester

The Pumps Harvester is also Python script, packed as an Docker image that is run as a GitHub action from our giessdenkiez-de repository. See our [current active action here](https://github.com/technologiestiftung/giessdenkiez-de/blob/master/.github/workflows/pumps.yml).

In the example below we  omit all comments that are the same as in the DWD harvester example. Create the file `.github/workflows/pumps-harvester.yml` and add the following code to it.



```yaml
name: Pumps CI

on:
  workflow_dispatch:
  schedule:
    - cron: '0 4 * * 0'

jobs:
  pumps:
    runs-on: ubuntu-latest
    name: Aggregate pumps data from open street maps
    steps:
      # We want the pumps.geojson file to live in the repository therefore
      # you must check out the repository,
      - name: Checkout
        uses: actions/checkout@v2
        # Use the custom action from our repository
      - name: Pumps data generate step
        uses: technologiestiftung/giessdenkiez-de-osm-pumpen-harvester@v1.2.3
        id: pumps
        # The file where we want to write to
        with:
          outfile-path: 'public/data/pumps.geojson'
      # Use the output from the `pumps` 
      # This step is just for showing how to pass strings around
      - name: File output
        run: echo "The file was written to ${{ steps.pumps.outputs.file }}"
        # Next we want to add this to our version control again.
        # Let's use an existing action for that.
        # https://github.com/marketplace/actions/add-commit?version=v4.4.0
        # See the actions README for further details
      - name: Add & Commit
        uses: EndBug/add-and-commit@v4.4.0
        with:
          add: public/data
          # This will be set as the author of the commit.
          # you can add any name and email.
          # We suggest to use one that really exists.
          author_name: tsboter
          author_email: roboter@tsb-berlin.de
          # The commit message
          message: 'Update ${{ steps.pumps.outputs.file }} via workflow'
        env:
          # This is necessary in order to push a commit to the repo
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }} # Leave this line unchanged
        # We want this action to trigger a rebuild of our site.
        # Since we are using netlify.com we use their build hook system
        # to trigger a rebuild.
        # https://docs.netlify.com/configure-builds/build-hooks/
        # You should add this as a secret to your repository.
        # https://docs.github.com/en/actions/reference/encrypted-secrets
      - name: Run a netlify build hook
        run: curl -X POST -d {} ${{ secrets.NETLIFY_BUILD_HOOK_URL }}
```
