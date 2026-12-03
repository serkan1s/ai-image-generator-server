# AI Image Generator — Server

An Express API that accepts a text prompt and requests an image through the legacy OpenAI SDK.

## Features

- `POST /create-image` accepts JSON with an `inputValue` string.
- Returns an array containing the generated image URL on success.
- Separates API credentials from the React Native client.

## Stack

Node.js, Express, OpenAI SDK v3, dotenv and CORS.

## Local development

Create an untracked `.env` file containing `OPENAI_API_KEY=your_new_key_here`, then run:

```sh
npm ci
node app.js
```

The API listens on port 3001. Compatibility with current OpenAI endpoints has not been verified.

## Security and status

Historical portfolio prototype. Credential logging has been removed; revoke any key previously exposed in logs. Do not deploy this API publicly without authentication, rate limits, input validation and updated API integration. No public backend deployment is provided.

Original development history is preserved.
