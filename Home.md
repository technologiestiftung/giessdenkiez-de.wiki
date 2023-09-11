<img src="https://github.com/technologiestiftung/giessdenkiez-de/assets/52455010/578ade61-d653-4087-9a4c-8c366e5bbcc6.jpg" alt="Gieß den Kiez Wiki - logo" width="340"/>
<br><br/>

Welcome to Gieß den Kiez Wiki! This documentation should help you **set up your own Gieß den Kiez** and understand the different parts that compose it. The project is split into **four different repositories** and separated into 2 main areas: The Backend (including the two Harvesters) and the Frontend. To replicate the project on your own, we recommend you proceed in the following order:

### A. Set up Accounts
First and foremost, we encourage you to setup a **GitHub Account to fork all our repositories** and work up-stream. Doing so, you can pull the latest improvements from our App and while we can also get the latest improvements from your side. Follow the spirit of the open source community and work open 👾


To make Gieß den Kiez work properly, you need to set up accounts at the following external providers:
1. [[Set up Mapbox|External Providers — Set up Mapbox]]
2. [[Set up Vercel|External Providers — Set up Vercel]]
3. [[Set up Supabase|External Providers — Set up Supabase]]

**Since early summer 2023, we are not using any Auth0 and AWS services anymore. Instead, we migrated the trees data, the authentification and the user data to [Supabase](https://app.supabase.com/).**

### B. [[Set up the Backend|Backend — Overview]]

1. [[Configure Supabase|Backend-—-Configure-Supabase]]
2. [[Deploy your Vercel API|Backend-—-Deploy-Your-Vercel-API]]
3. [[Set up Your DWD Harvester|Backend — Setup Your DWD Harvester]]
4. [[Set up Your OSM Harvester|Backend — Setup Your OSM Harvester]]

### C. [[Set up the Frontend|Frontend — Installation and Setup]]

1. [[Setup & Installation|Frontend — Installation and Setup]]
2. [[Configuration files|Frontend — Configuration files]]
3. [[Code Structure|Frontend — Code Structure]]
4. [[Working With Data|Frontend — Working With Data]]
5. [[How it works|Frontend — How it works]]
6. [[Testing & Code Quality|Frontend — Testing and Code Quality]]
7. [[Deploying on Vercel|Frontend — Deploying with Vercel]]

### Deprecated
Until early summer 2023, the project was using Auth0 and Terraform to setup the Backend using several AWS services. This was not proven to be developer friendly which is thy we migrated the while bacend to Supabase. However, the provide the following, deprecated wiki pages to understand the former setup and code.

❌ [[Set up Auth0|External Providers — Set up Auth0]]

❌ [[Set up Your Database|Backend — Setup Your Database]]

❌ [[Set up Your Database API|Backend — Setup Your Database API]]

❌ [[Set up Your User Management API|Backend — Setup Your User Management API]]

❌ [[Set up Your S3|Backend — Setup Your S3]]
