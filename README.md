# failure-anali

A small static website (login → welcome → about) in plain HTML, CSS and JavaScript, used as a sandbox for practising front-end basics.

- `index.html`: login form with client-side validation
- `welcome.html`: greets the signed-in user and offers a logout button
- `about.html`: static about page
- `script.js`: a demo "session" kept in `localStorage`

> This is a learning project: any non-empty username and password is accepted, and nothing is sent to a server. It is not real authentication.

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
python -m http.server 8000
```
