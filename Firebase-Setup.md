These steps will get the project set up on [Firebase](https://firebase.google.com/). Once everything is set up, you'll be able to run the app locally and deploy it to your environment. There are a lot of steps but I don't think anything is too complex. If you get stuck or think I can improvements, please feel free to make an issue or pull request.

## 1. Firebase Project Creation

The first step is to create a new project in the Firebase console. Head to the [console](https://console.firebase.google.com/), sign into your Google account, click the "Add project" button, give your project a name and then click "Continue". On the next page, choose whether you want to enable analytics and continue with the setup. Once you're done, click the "Create project" button and let Firebase do it's thing :) Once the project is ready, click "Continue".

## 2. Firebase Authentication

From the Firebase console, head to the "Authentication" tab (on the left) and then click "Get started". It should then take you to the "Sign-in method" tab. Click the "Email/password" row, turn on the first toggle (not the "Email link (passwordless sign-in)" toggle) and then click "Save".

> Don't create any users now, there is a script that does this instead.

## 3. Firebase Cloud Firestore

Head to the "Cloud Firestore" tab and click "Create database". Select "Start in test mode", "Next", select your desired region (the default value is probably fine) and finally click "Enable".

## 4. Firebase Functions

In the "Functions" tab, click "Upgrade project". If you haven't set up a google cloud billing account before, there is lots of information online. Once you have a one set up, click "Purchase" in the modal. I recommend setting up a budget by clicking the "Set a budget alert". Once you've set your budget, click "Close".

## 5. App Configuration

This steps helps you configure your app using `.env` (powered by [@snowpack/plugin-dotenv](https://www.npmjs.com/package/@snowpack/plugin-dotenv)). 

First, click on the gear icon next to "Project Overview" > "Project settings". In the "General" tab, go down to the "Your apps" (it should say "There are no apps in your project") section and click on the web icon. Give your app a nickname and then click "Register app". Your web app configuration will show up on the next section. Copy these values and paste them in the `app/.env` file in the placeholders. Each property (e.g. `apiKey`) has a corresponding placeholder in the `.env` file (e.g. `SNOWPACK_PUBLIC_API_KEY`).

Additionally, `SNOWPACK_PUBLIC_BACKEND_URL` should be set to the backend URL for your `functions`. This URL should be formatted like this `https://<REGION>-<PROJECT_ID>.cloudfunctions.net` where `REGION` is the region you deployed your functions (see more details [here](https://firebase.google.com/docs/functions/http-events#invoke_an_http_function).

Finally, if desired, `SNOWPACK_PUBLIC_SENTRY_DSN` can be set to your Sentry DSN that you configured in the [Getting Started](./getting-started) guide.

## 6. Retrieving App ID

In the firebase console, click the gear icon again > "Project settings" and then find your "Project ID". Copy this down since you'll need it for future steps :)

## 7. Downloading Service Account File

This repository supports both staging and production environments. The `scripts` folder contains admin scripts that can be used to do routine operations such as creating user accounts. Each script can be configured to run with either environment (more details in `scripts/README.md`) but you'll need a service account first.


Click the hear icon again > "Project settings" and then select the "Service accounts" tab on the top. Next, make sure "Firebase Admin SDK" is selected and then click "Generate new private key" > "Generate Key". Store this file in the root of the repository as `serviceAccountKey.relar-production.json` or `serviceAccountKey.relar-staging.json`. You'll use this file later!

## 8. gsutil Configuration
This installs both `gcloud` _and_ `gsutil`. You'll have to login to this CLI utility as well (make sure to login to the same Google account). Once logged in, make sure to select the project you just created.

```
gcloud init
```

## 9. CORS

Now that you have `gsutil` installed and configured, you can deploy CORS configuration to your storage bucket. First, add `https://<PROJECT_ID>.web.app` to the `origin` property in `storage.json` and remove any values that aren't needed. Next, deploy this configuration to your storage bucket.

```
gsutil cors set storage.json gs://<PROJECT_ID>.appspot.com
```

## 10. Functions Configuration

You'll need to set a few functions configuration options before it can run.

```
firebase functions:config:set --project PROJECT \
  env.sendgrid_api_key="<SEND_GRID_API_KEY>" \
  env.notification_email="<YOUR_EMAIL>" \
  env.sentry_dsn="<SENTRY_DSN>"
```

> Both `notification_email` (your personal email address to notify you of new users or received feedback) and `sentry_dsn` are optional.

