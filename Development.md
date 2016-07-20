## Installation

Before starting, you'll want to make sure you have a couple tools installed.

* Get the tools for [React Native](https://facebook.github.io/react-native/docs/getting-started.html)
  - [Homebrew](http://brew.sh/) - for installing Watchman and Flow
  - Watchman - `brew install watchman`
  - Flow - `brew install flow`
  - [Node.js](https://nodejs.org/) 4.0 or newer. The React Native docs suggest doing this with **nvm**. See the React Native page for more info.
  - React Native command line tools: `npm install -g react-native-cli`
* Install [Android Studio](http://developer.android.com/sdk/index.html). This is the IDE used for developing the app and should make getting setup faster. Downloading it should also come with the Android SDK which you'll need.

## Getting Started

* **Clone this repository.**

  ```
  $ mkdir ds-android
  $ git clone https://github.com/DoSomething/LetsDoThis-Android.git ds-android
  ```

* **Install React Native.** From the project root:

  ```
  $ npm install
  ```

* You may need to set the location of the SDK. This should be done in a **local.properties** file in the project root. Example:

  ```
  sdk.dir=/the/path/to/the-android-sdk
  ```

* **Setup secret keys.** Instead of hardcoding secret keys and values into code that would get committed, they instead live in the **/app/secrets.properties** file that you will have to create. The values in the file are used by the **/app/build.gradle** script which determines what values to use depending on the app variation being made.

  Consult this [documentation](https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This) to find out what values should go here.

  Your file should look something like this:

  ```
  # Fabric - build distribution and Crashlytics
  FabricApiKey=FABRIC_API_KEY_HERE

  # Facebook App Credentials
  FacebookAppIdProduction=FACEBOOK_PRODUCTION_APP_ID_HERE
  FacebookAppIdDebug=FACEBOOK_TEST_APP_ID_HERE

  # Parse - push notifications
  ParseAppId=PARSE_APP_ID_HERE
  ParseClientKey=PARSE_CLIENT_KEY_HERE

  # New Relic
  NewRelicAppToken=NEW_RELIC_APP_TOKEN_HERE

  # Northstar - user API
  NorthstarApiKeyDebug=NORTHSTAR_STAGING_API_KEY_HERE
  NorthstarApiKeyThor=NORTHSTAR_THOR_API_KEY_HERE
  NorthstarApiKeyProduction=NORTHSTAR_PRODUCTION_API_KEY_HERE
  ```

* **Setup Fabric values.** You will need to create an **/app/fabric.properties** file. Values can again be found [here](https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This). And your resulting file should look something like...

  ```
  apiSecret=FABRIC_SECRET_HERE
  apiKey=FABRIC_KEY_HERE
  ```

* **Setup New Relic values.** You will need to create an **/app/newrelic.properties** file. Values can again be found [here](https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This). And your resulting file should look something like...

  ```
  com.newrelic.application_token=NEW_RELIC_APP_TOKEN_HERE
  ```

* **Install fonts.** Our custom font files need to be included in the **/app/src/main/assets/fonts** folder. The fonts can be found [here](https://www.dropbox.com/sh/jdu5fkm3o8zuxi8/AACN8OSH9bUFXNKOoRKSE67la?dl=0).

* **Setup gradle.properties.** This file lives in the project root. See [ServerConfig](https://github.com/DoSomething/ServerConfig/wiki/3.0-Mobile-app:-Let's-Do-This).

  ```
  org.gradle.daemon=true
  org.gradle.jvmargs=-Xmx2048m -XX:MaxPermSize=512m -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
  org.gradle.parallel=true

  LDT_RELEASE_STORE_FILE=letsdothis-android-release.keystore
  LDT_RELEASE_STORE_PASSWORD=[see link above]
  LDT_RELEASE_KEY_ALIAS=letsdothis-android-release
  LDT_RELEASE_KEY_PASSWORD=[same as LDT_RELEASE_STORE_PASSWORD]

  android.useDeprecatedNdk=true
  ```

## Development

#### IDE

The [Android Studio docs](http://developer.android.com/tools/studio/index.html) are hopefully sufficient in figuring out how to get started using the IDE.

#### Emulator

Using [Genymotion](https://www.genymotion.com/) as a virtual emulator has been helpful to productivity.

#### React Native

A benefit to developing the React Native JavaScript for the app is that code can be deployed to the app without requiring a rebuild. In order for this to work though, it does require the React Native packager to be running. You can do this simply by running this from the project root:

```
$ npm start
```

## Building for Release

* **Upgrade the apk version.** If you haven't already done this, you'll need to update the `versionCode` and `versionName` for the new apk. These values are found in the **app/build.gradle** file. See [here](http://developer.android.com/tools/publishing/versioning.html) for more info.

* **Download the keystore.** The file can be found [here](https://www.dropbox.com/sh/1ma7nrojps15cbg/AAA_cmy4BF__u12ueyEpX_XMa?dl=0). You will need to be a member of the org to have access to it. This file should be saved to the project root.

* **Bundle React Native.** When the React Native packager isn't running, the app expects there to be an **index.android.bundle** file instead. In order to create this for Release builds, you will run this from the project root:

  ```
  $ react-native bundle --platform android --dev false --entry-file index.android.js \
    --bundle-output app/src/main/assets/index.android.bundle \
    --assets-dest app/src/main/res/
  ```

* **Build for Release.** This can either be done from within [Android Studio](http://developer.android.com/tools/building/building-studio.html). Or from the command line:

  ```
  $ ./gradlew installRelease
  ```

  Other related documentation that would just be good to know: http://developer.android.com/tools/publishing/preparing.html