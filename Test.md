# Test the USEEIO Widgets

Once [built](Build.md), the `build` folder contains
some example HTML files that demonstrate the usage of these widgets.
  
 To test
these examples, you need some data that you can download from an instance of the
[USEEIO API](https://github.com/USEPA/USEEIO_API) via the following command:

```bash
cd useeio-widgets
npm run download -- --endpoint https://path/to/api --apikey an-optional-api-key
```

This will mirror the static data of that API into the `build/api` folder.


 You
can then start a server that hosts the examples and these data with the
following command:

```
npm run server
```

When you then open `http://localhost:8080` in your browser you should see the
index page with links to the examples.