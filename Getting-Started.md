Welcome to the getting started guide. This app runs on [Firebase](https://firebase.google.com), a suite of software tools created by Google that work to help you quickly build web and mobile apps. Eventually, you'll have to configure a Firebase project but this page will just cover the basics.

Before starting, make sure you have this repository cloned locally 💻

> If you get stuck, feel free to create an issue or email me at [jsmith@hey.com](mailto:jsmith@hey.com). These instructions aren't simple and I definitely have some mistakes.

# Quick Start
## 1. Node & npm

First, you'll have to make sure you have `node` v12 and `npm` installed correctly. If not installed, we recommend the following steps to getting them set up.

1. Install [Node Version Manager (NVM)](https://github.com/creationix/nvm#install-script)
2. Install [Node and npm using NVM](https://github.com/creationix/nvm#usage)

> Although these instructions use `npm`, `yarn` can also be used if desired.

## 2. Dependency Installation

You can install all dependencies in one go using the following command.

```
npm run bootstrap
```

This runs `npm install` in the root the repository and the `app`, `functions` and `native-audio` folders. It also symlinks `shared` to `app/shared`, `functions/shared` and `scripts/shared`.

> ⚠️⚠️⚠️ Are you using Windows? ⚠️⚠️⚠️ You will have issues with the symlinks I use to share code between packages. If this happens to you and you're stuck, feel free to file an issue.

We install [`firebase-tools`](https://firebase.google.com/docs/cli) during this process. This Firebase CLI will be used in future steps so definitely check out the documentation.

## 3. Google Cloud CLI Installation

Next, install the `gcloud` and the `gsutil` Google Cloud CLI utilities. You'll use these to configure Google Cloud Storage settings.

```
curl https://sdk.cloud.google.com | bash
exec -l $SHELL
```

> See the official gsutil installation documentation [here](https://cloud.google.com/sdk/docs/downloads-interactive).

## 4. Sentry (Optional)

If you want to turn on [Sentry](https://sentry.io/), sign up for an account, create your own project and then retrieve your project's [DSN](https://docs.sentry.io/product/sentry-basics/dsn-explainer/) value. For now, just save this value :)

## 5. Send Grid

[Send Grid](https://sendgrid.com) is an email service that Relar uses to send emails to users. You _will_ need an API key to get the sign up system to work. Here is some [documentation](https://sendgrid.com/docs/for-developers/sending-email/api-getting-started) that explains how to get an API key.

## 6. Firebase Project Configuration
At this point in the setup guide, you need to configure your app to point to a Firebase project.  If you want to get access to Relar's staging environment for local development, you can email me at [jsmith@hey.com](mailto:jsmith@hey.com). Alternative, follow the [Firebase Setup](./firebase-setup) guide to configure your own project.

## 7. Firebase CLI Login

Before you can even start local development, you'll have to login to the Firebase CLI using the same Google account that you created your project.

```
npx firebase-tools login
```

# Next Steps
Once you've completed all of these steps, check out the development/deployment guides or read through the tech/architecture information pages.
 
[↳ Development](./development)  
[↳ Deployment](./deployment)  
[↳ Testing](./testing)  
[↳ Tech](./tech)    
[↳ Architecture](./architecture) 
