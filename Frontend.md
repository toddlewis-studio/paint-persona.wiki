Paint Persona Frontend
---
I couldn't get a frontend to work... I tried vue and react but it wasn't working after too many hours.

So I just use strings.

I will rename all the variables to fit some standard instead of just being a vague description of what they're for.
---

When using strings you just gotta wait for them to render before you can access the el. Using `service/event.js` is helpful because it will create an ID and handle waiting for the string to be turned into DOM elements. You'll see alot of `event.el` or `event.click`.

---

I used lots of components which makes it easy to follow the trail of things going on. To pass data in between files we have the `service/data.js`. Use the data service to save data. The data saved persists if the page changes. The data saved is lost on reload.

---

Im using https://materializecss.com/ for styling

---

Good luck