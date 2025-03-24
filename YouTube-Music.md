# Introduction
To work using `YouTube Data API v3`, so first get client id & client secret, [details here](https://github.com/drhspfn/musichelper/wiki/YouTube#how-to-get-client_id--client_secret-)

Next, having in hand it is necessary to authorize the application, for this purpose do the following:
1. Run the `ytmusicapi oauth --file .ytm-oauth` in the project folder, which uses the library
2. Enter client id and client secret as prompted by the script
3. Click on the link generated and typed in the console
4. open Google Account authorization, `select the account on whose behalf the library will access YouTube`, and log in through it.
5. Enter the code that was in the link during authorization (code=XXX-XXX-XXX - "XXX-XXX-XXX")
6. Confirm authorizations