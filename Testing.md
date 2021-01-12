Before you can start testing the `functions`, you'll need to create a test Firebase project using the [Firebase Setup](./firebase-setup) instructions. This test project will be used within the test suite to avoid messing the production data. Follow [these instructions](./service-account) to create a service account and save the file as `serviceAccountKey.relar-test.json` in the root of the repository. 

> Eventually, once there is a storage emulator (see this [issue](https://github.com/firebase/firebase-tools/issues/1738)), we won't need a test project.

Next, you will need to create a local `.runtimeconfig.json` file with the firebase functions config. This `.runtimeconfig.json` file is loaded during testing automatically (more information [here](https://firebase.google.com/docs/functions/local-emulator)) since function config is *not* loaded.

```
# in functions/
firebase functions:config:get --project <PROJECT_ID> > .runtimeconfig.json
```

> Make sure to use the project ID from your real firebase project and not your test project.

Both the `app` and `functions` directories have their own test suite that uses [`esbuild-register`](https://github.com/egoist/esbuild-register) and [`uvu`](https://github.com/lukeed/uvu) to run the tests. In either of the directories, you can now run the `test` command to kick off the test suite.

```
# in functions/ or app/
npm run test
```
