# Install
**Installation must be performed per project.**

1. Open the Package Manager in Unity (menu Window / Package Manager).
2. Press the "+" button at the top left corner of the Package Manager panel and select "Add package from git URL..."
3. When promted, enter the URL https://github.com/edcasillas/unity-common-utils.git

Alternatively, you can manually add the following line to your Packages/manifest.json file under dependencies:

`"com.ecasillas.commonutils": "https://github.com/edcasillas/unity-common-utils.git"`

Open Unity again; the Package Manager will run and the package will be installed.

# Update
1. Open the Package Manager in Unity (menu Window / Package Manager).
2. Look for the "Common Utils for Unity" package in the list pf installed packages and select it.
3. Press the "Update" button.

Alternatively, you can manually remove the version lock the Package Manager creates in Packages/manifest.json so when it runs again it gets the newest version. The lock looks like this:

```
    "com.ecasillas.commonutils": {
      "hash": "someValue",
      "revision": "HEAD"
    }
```