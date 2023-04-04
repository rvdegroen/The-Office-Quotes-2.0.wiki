# Routing

In my `routes/frontend.js` you can see all my front-end routes. I'll just explain this shortly:

As you can see I'm importaing on top of the page the following:

```
// to use express
import express from "express";
// to be able to use fetch in node - server side
import fetch from "node-fetch";
// to be able to shuffle an array
import shuffle from "shuffle-array";

```

- I define my routes with `router.get("/PATH", async (req, res) => {})`. An example of this is my game or quiz route: `router.get("/game", async (req, res) => {}`.

- When you go to `localhost:3000/game`, you will go to the page for my game.

- For my my `/game` and my `/characters` route I fetch data and give this data as output to my EJS, by putting this as a `param`, when I render my `EJS` files within the route like so: `res.render("pages/game", { OUTPUT FOR EJS FILES });`.
