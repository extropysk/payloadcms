> **@extropysk/payload-db-postgres** is a community-maintained fork of the [Payload](https://github.com/payloadcms/payload) 2.x Postgres adapter by Extropy. It is not affiliated with or endorsed by Payload CMS, Inc.
>
> Install it under the `@payloadcms/db-postgres` alias so that existing imports, generated migrations and bundler mocks keep working:
>
> ```json
> "dependencies": {
>   "@payloadcms/db-postgres": "npm:@extropysk/payload-db-postgres@^2.33.0"
> }
> ```
>
> It works with the official `payload` 2.x as well as with the forked core [@extropysk/payloadcms](https://www.npmjs.com/package/@extropysk/payloadcms).

# Payload Postgres Adapter

Official Postgres adapter for [Payload](https://payloadcms.com).

- [Main Repository](https://github.com/payloadcms/payload)
- [Payload Docs](https://payloadcms.com/docs)

## Installation

```bash
npm install @payloadcms/db-postgres
```

## Usage

```ts
import { buildConfig } from 'payload/config'
import { postgresAdapter } from '@payloadcms/db-postgres'

export default buildConfig({
  db: postgresAdapter({
    pool: {
      connectionString: process.env.DATABASE_URI,
    }
  }),
  // ...rest of config
})

```

More detailed usage can be found in the [Payload Docs](https://payloadcms.com/docs/configuration/overview).

