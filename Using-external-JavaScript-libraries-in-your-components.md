## Uploading the dependency

You can upload your dependency to Betty Blocks by going to `Tools > Public files`.

![Go to public files](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/dependencies-public-files.png)

Create a new file and upload your library. Copy the URL by right-clicking the link behind `File`.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/dependencies-public-files-save.png)

Navigate to `Tools > Configurations`. Create a new `Custom` configuration and name it `vendor_bundle`, set the file URL you just copied as it's value.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/dependencies-configurations.png)

The configuration will be used by your application to load the file.

## Limitations

- Dependencies are added globally, this means they are exposed on the browser's `window` object. You can use namespacing to prevent name clashes, e.g.: `window.VENDOR = { myDep1, myDep2 }`
- Dependencies are tied to your application, not to your components. This means your component set will only be usable in applications loading the correct dependencies.
- If you want to load multiple libraries, you have to do bundling yourself. [Webpack](https://webpack.js.org/) is an excellent choice.