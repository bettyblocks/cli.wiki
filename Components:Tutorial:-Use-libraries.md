## Setting up your bundle

The easiest way to use libraries is to bundle them yourself. You can use the `bb bundle init <path>` command to get started:

```bash
$ bb bundle init hello-world
Bundle succesfully initialized in directory 'hello-world'.
$ cd hello-world/ && bun i
```

Now you're all set to start bundling your own dependencies. The project that has been set up is just a regular webpack project. You can use `bun run build` to create your dist file, the output is located in `dist/bundle.umd.js`.

## Installing a React component library

In this example we're going to install the [Grommet](https://www.npmjs.com/package/grommet) React library. Grommet requires `React` and `ReactDOM`. Since these are already available in the Betty Blocks runtime there is no need to bundle them: Flag them as [external](https://webpack.js.org/configuration/externals) by adding the `externals` key to your Webpack configuration (the `webpack.config.js` file):

```javascript
  externals: {
    react: 'React',
    'react-dom': 'ReactDOM',
  },
```

Install the Grommet library:

```bash
$ bun add grommet styled-components
```

Include Grommet in `src/index.js` by adding the following code:

```javascript
import * as Grommet from 'grommet';

window.Grommet = Grommet;
```

Run the build command:

```bash
$ bun run build
```

Upload the Grommet bundle located in `dist/bundle.umd.js` by following the steps below. You can now use Grommet inside your components 🎉:

```jsx
<Grommet.Text>Hello World!</Grommet.Text>
```

## Uploading the dependency to the Betty Blocks asset store

You can upload your dependency to Betty Blocks by going to `Tools > Public files`.

![Go to public files](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/dependencies-public-files.png)

Create a new file and upload your library. Copy the URL by right-clicking the link behind `File`.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/dependencies-public-files-save.png)

Navigate to `Tools > Configurations`. Create a new `Custom` configuration and name it `vendor_bundle`, set the file URL you just copied as it's value.

![](https://raw.githubusercontent.com/bettyblocks/cli-wiki-images/master/dependencies-configurations.png)

The configuration will be used by your application to load the file.