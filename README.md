# Experiment 10 — Static and dynamic websites

The `static-site` folder is a plain website suitable for a static host. The Express app serves it at `/static/`. The root page is dynamic and requests the server time from `/api/time`.

## Run locally

Run `npm install`, then `npm start`, and open <http://localhost:3000> for the dynamic example or <http://localhost:3000/static/> for the static example.

For the later deployment exercise, deploy `static-site` to Netlify. Deploy the Express app to a Node capable host such as AWS. Heroku no longer offers its former free dynos; deployment is deliberately not performed here.
