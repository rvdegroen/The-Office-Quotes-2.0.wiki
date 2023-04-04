# Express

For my server, I'm using Express. I installed Express in my project with `npm i express`. Since I used commonJS before, I wanted to try using modules. To be able to do this, I had to write `"type": "module",` in `line 6` of my `package.json` file.

## Using express

My Express server is in my `app.js` file, like so:

```

// Here I am importing express. I'm also importing my routes for my application in this file.

import express from "express";
import {router as frontendRouter} from "./routes/frontend.js";
import {router as apiRouter} from "./routes/api.js";

// These are the just variables that are used to initialize express. I got this from the express documentation from their website.

const app = express();
const port = 3000;

// This is all middleware:

// Here I'm telling where to find my public folder. I need this for my styles, my scripts (client-side) and for my manifest.json.
app.use(express.static("public"));

// Here I'm telling my express server that I'm using EJS as my view engine and that my dynamic pages (EJS files) can be found in my "views folder". By doing this, I don't have to put "public" in the path of the files within this folder.
app.set("views", "./views");
app.set("view engine", "ejs");

// This is middleware I'm using for my routers.
app.use("/", frontendRouter);

// if you go to localhost:3000/api, you can see data that has been fetched. I wanted to use this to fetch my data instead, but it just got me a bit overwhelmed and I did not end up using this.
// api
app.use("/api", apiRouter);


```
