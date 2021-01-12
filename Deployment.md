Want to deploy your app so you can access it on the web?? Read on 😸 

# 1. Building

To get things deployed, you'll have to build them first. Run the following set of commands to build the `functions`, `native-audio` and `app` folders.

```
# in native-audio/
npm run build

# in functions/
npm run build

# in app/
npm run build:web-production
```

# 2. Deployment

This is the last step, hooray!! Just run the `deploy` command with the correct project ID.

```
# <PROJECT_ID> should be replaced with the value you just saved
npx firebase-tools deploy --project <PROJECT_ID>
```

If everything goes well, Relar should be running at `https://<PROJECT_ID>.web.app`.

> Ok so... what about mobile deployment? I currently deploy to [Firebase App Distribution](https://firebase.google.com/docs/app-distribution) but the setup is rather complex. If you're interested in deploying the iOS or Android apps, email me at [jsmith@hey.com](mailto:jsmith@hey.com).
