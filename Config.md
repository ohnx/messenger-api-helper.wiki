To configure `messenger-api-helper`, create the file `config/default.json` in the root of your project:

Fill it with something like this:

```js
{
    "appSecret": "",
    "pageAccessToken": "",
    "validationToken": "",
    "serverURL": ""
}
```

## App Secret
Create an app based on the tutorial: https://developers.facebook.com/docs/apps/register
![screenshot](https://cloud.githubusercontent.com/assets/6683648/20465366/b6db2abe-af29-11e6-9243-60d6946892d2.png)

## Page Access Token
Once in the Messenger dashboard, under the Token Generation section, click "Select a Page" and pick a page to generate a token for.
![screenshot](https://cloud.githubusercontent.com/assets/6683648/20465418/a13b4814-af2a-11e6-95bd-8b491f19176d.png)

## Validation Token
Any random string. Just make sure it's the same when you are setting up the webhook.

## Server URL
Where the server is running (ie, `https://example.com/`)

# Setting up the webhook
Now that your server is properly configured, you can set up the webhook.

Your server **must** support HTTPS, signed by a reputable place - Let's Encrypt certs won't work.
My workaround was to use Let's Encrypt, but then use Cloudflare's free SSL cert.

Anyways, the callback URL is your server URL plus `/webhook` (ie, `https://example.com/webhook`).
The verify token is the validation token you set in the config.

Enter those things and click Verify and Save. You should be set after that!
![screenshot](https://cloud.githubusercontent.com/assets/6683648/20465479/03101dd4-af2c-11e6-9f61-08957031e620.png)
