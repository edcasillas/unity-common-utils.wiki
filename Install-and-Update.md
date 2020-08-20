# Install
**Installation must be performed per project.**

Add the following line to your Packages/manifest.json file under dependencies:

`"com.ecasillas.commonutils": "https://github.com/edcasillas/unity-common-utils.git"`

Open Unity again; the Package Manager will run and the package will be installed.

# Update
To ensure you have the latest version of the package, remove the version lock the Package Manager creates in Packages/manifest.json. The lock looks like this:

```
    "com.ecasillas.commonutils": {
      "hash": "someValue",
      "revision": "HEAD"
    }
```