Create React App is a very useful tool to get up and running quickly, however I find the lack of Sass a bit annoying.

In order to Sass into the project I had to eject from CRA and then [import a Sass loader](https://medium.com/@Connorelsea/using-sass-with-create-react-app-7125d6913760#.gyxa6e6fb).

There was now the issue of Sass not being processed with Postcss. Adding `postcss-loader` to the Scss loaders config seems to fix that
