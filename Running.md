To run packages from the root directory:

```bash
yarn run web:dev
yarn run api:dev
```

If you want to run packages within their respective directories, first `cd` into
the package directory then run the following commands.

**Note:** Running the front and back end use the same Yarn commands.

```bash
# Run for developing with automatic code reloading
yarn run dev

# Run for production
yarn start

# Only build TypeScript (dev and start commands also build before running)
yarn run build
```

## API Keys

Both the api and web package require API keys from Google Maps API.  These are read from environment variables and stored in `.env` files.  

* `packages/api/.env` Requires the Places and Routes APIs enabled.

  ```text
  GOOGLE_API_KEY=key_here
  ```

* `packages/web/.env.development` API key requires Google Maps JavaScript API.

  ```text
  GATSBY_GOOGLE_API_KEY=key_here
  GATSBY_DEV=1
  ```

  `GATSBY_DEV=1` can be used to use a local instance of the YOUtinerary API.  If you want to use the production server, you can omit this variable.

* `packages/web/.env.production`

  ```text
  GATSBY_GOOGLE_API_KEY=key_here
  ```

  Same as `packages/web/.env.development` but for production build.