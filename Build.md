# Build the USEEIO Widgets

In order to build and test the widgets you need to have a current version of
[Node.js](https://nodejs.org) installed. Make sure that the `node` and `npm`
commands are available in your systems path (you can test this via `node -v` and
`npm -v` on the command line which should give you the respective version of
these tools). The first step is then to install the build tools and
dependencies:

```bash
cd useeio-widgets
npm install
```

You can build the widget libraries via:

```bash
npm run build
```

This should create a `build` folder which contains in the `lib` sub-folder a
small JavaScript library for each widget. 