# Introduction


# How to get client_id & client_secret ?
To obtain access to the YouTube Data API v3 and add testers to your project before the application is verified by Google, follow these steps:
1. Create a New Project in Google Cloud Console
* Access the Google Cloud Console: Navigate to [Google Cloud Console](https://console.developers.google.com/).​
* Create a New Project: Click on the project dropdown at the top of the page and select `New Project.` Provide a name for your project and click `Create.`​

2. Enable the YouTube Data API v3
* Navigate to the API Library: In the left-hand sidebar, select `APIs & Services` > `Library.`​
* Enable the API: Search for `YouTube Data API v3,` select it from the results, and click `Enable.`​

3. Create OAuth 2.0 Credentials
* Go to the Credentials page: Navigate to `APIs & Services` > `Credentials`.
* Create new credentials: Click `Create Credentials` and select `OAuth client ID`.
* Choose the application type: Select `TV and Limited Input devices`.
* Enter a client name: Provide a meaningful name for the OAuth client.
* Create the client ID: Click "Create" to generate the credentials.
* Save your credentials: Once created, you will receive a client ID and client secret. Store them securely, as they are required for authentication.

4. Add Test Users
* Since your application is not yet verified by Google, you need to add test users to access the OAuth consent screen:​
* Navigate to OAuth Consent Screen Settings: Go to `APIs & Services` > `OAuth consent screen.`​
* Add Test Users: Scroll down to the `Test users` section and click `Add users.`​
* Enter Email Addresses: Input the email addresses of the users you wish to add as testers.​
* Save Changes: Click `Save` to confirm.​
