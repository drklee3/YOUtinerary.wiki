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