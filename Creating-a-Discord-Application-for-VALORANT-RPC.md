# Creating a Discord application for RPC party invites
> must have Riot account connected in `config.json`

VALORANT-RPC v2.0+ includes support for Discord's rich presence party invites; however, due to current limitations set by Discord, an app can only support up to 50 users on a whitelist. This tutorial covers how to create your own Discord application to use with friends.

## Creating your application

On [discord.com/developres/applications](https://discord.com/developers/applications), create a **new application**

![image](https://user-images.githubusercontent.com/42125428/112074897-b75cff80-8b4d-11eb-9104-987c54af6897.png)

The application name will appear in a user's rich presence as the game name: 

![image](https://user-images.githubusercontent.com/42125428/112074987-e4111700-8b4d-11eb-99a3-7692cbb91e37.png)

Download the [assets](https://github.com/colinhartigan/valorant-rpc/tree/v2/assets) and upload them to **art assets**
> feel free to modify any of the assets to give your presence a *personal touch*, but maintain the filenames and resolutions

![image](https://user-images.githubusercontent.com/42125428/112075194-68639a00-8b4e-11eb-9dc6-84d660d720d3.png)

## Setting up OAuth2

To authorize your Discord application with a user's Discord account, VALORANT-RPC runs a local webserver to handle authorization callback at `https://127.0.0.1:6969` 

Enter the webserver url in the *Redirects* box and save

![image](https://user-images.githubusercontent.com/42125428/112076456-d610c580-8b50-11eb-8ece-b5be486fea56.png)

## Connecting VALORANT-RPC to your application

Open the `config.json` file, [as demonstrated here](https://github.com/colinhartigan/valorant-rpc/blob/v2/README.md#editing-the-configuration), then copy/paste your client id and client secret to `rpc-client-override.client_id` and `rpc-client-override.client_secret`, respectively

![image](https://user-images.githubusercontent.com/42125428/112075475-f5a6ee80-8b4e-11eb-9e9f-adf91e4f264f.png)
![image](https://user-images.githubusercontent.com/42125428/112075638-41599800-8b4f-11eb-9fd2-4f2daa01f2f7.png)

## Whitelisting users to your application

In order for your friends to use the application, they must be **whitelisted**

To whitelist someone, select *app whitelist* and type in their Discord user#tag

![image](https://user-images.githubusercontent.com/42125428/112075748-7665ea80-8b4f-11eb-8cbf-f859ff9730e6.png)

They will receive an email for confirmation/approval

After whitelisting, the other users must [replace the client id and client secret in the `config.json`](https://github.com/colinhartigan/valorant-rpc/wiki/Creating-a-Discord-Application#connecting-valorant-rpc-to-your-application) with the ones for your Discord application

## All done!

Upon [restarting the application](https://github.com/colinhartigan/valorant-rpc/blob/v2/README.md#restarting-the-application), Discord should show a modal requesting the user to authorize the Discord application, and if your VALORANT party is open, you should see an option on Discord to invite the channel to your party!

![image](https://user-images.githubusercontent.com/42125428/112076228-67336c80-8b50-11eb-9644-514ea766108e.png)