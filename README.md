# nextjs-cors

CORS middleware for Next.js API routes.

## Installation

```bash
npm install nextjs-cors
# or
yarn add nextjs-cors
# or
pnpm add nextjs-cors
```

## Usage

```ts
import NextCors from "nextjs-cors";

export default async function handler(req, res) {
  // Run CORS middleware
  await NextCors(req, res, {
    methods: ["GET", "HEAD", "PUT", "PATCH", "POST", "DELETE"],
    origin: "*",
    optionsSuccessStatus: 200,
  });

  // Your API logic
  res.json({ message: "Hello NextJs Cors!" });
}
```

## Options

This package uses the [cors](https://github.com/expressjs/cors) package. See the [cors documentation](https://github.com/expressjs/cors#configuration-options) for all available options.
