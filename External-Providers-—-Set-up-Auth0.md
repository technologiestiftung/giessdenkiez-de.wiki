On this page, we will see what an external Auth0 account is used for, how to set it up, and how to configure it.

## Purpose

[Auth0](https://auth0.com) is an authentication and authorization platform that _Gieß den Kiez_ uses to register and manage its users. You will need an Auth0 account to obtain the following values for the following Frontend's environment variables:

- `AUTH0_DOMAIN` - Represents the custom domain used to reference your Auth0 account
- `AUTH0_CLIENT_ID` - Is the unique identifier of your Auth0 project
- `AUTH0_AUDIENCE` - A unique identifier expressed as a URL that identified the API you wish to manage its authorization for using Auth0

## Set up your account

1. Go to [auth0.com](https://auth0.com/signup) and create a new account.
2. You will be asked whether you want a personal or company account. Choose respectively to your needs.
3. You will be asked to define a subdomain for your Auth0 account. This will be later set as the value of the `AUTH0_DOMAIN` variable.
4. Choose the region closest to most of your users.
5. You should now have landed on a welcome/dashboard-like page.
6. In the left sidebar, click on **Applications**, then on **Create Application**
7. Give your Application a descriptive name and select **Single Page Application** as the Application type.
8. Once created, you should see in small on your screen a **Client ID** displayed. This will be later set as the value of the `AUTH0_CLIENT_ID` variable.
9. In the left sidebar, below the "Applications" section, click on **APIs**, then on **Create API**
10. Give your application a name, then set the URL of your future _Gieß den Kiez_ API into the **Identifier** field. It is possible that you didn't yet set up your _Gieß den Kiez_ API. Postpone this step to later if you don't yet know which URL it will be accessible from. Remember that this value cannot be changed later on. This will later be set as the value of the `AUTH0_AUDIENCE` variable.
11. For the signing Algorithm, leave the default value.

That's it. You can further configure Auth0 to your needs, but you should have all you need from Auht0 in order to [[configure the Frontend|Frontend — Installation and Setup]]. 