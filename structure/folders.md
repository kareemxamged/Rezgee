# How Rezgee is organised

Only the top level is shown.

```
rezgee/
  src/
    components/     screens and shared parts, for members and for the admin panel
    lib/            one service per subject: matching, likes, family, payments, plans
    hooks/          live updates, permissions, site settings
    contexts/       who is logged in, and in which language
    locales/        every word on the site, in Arabic and English
    config/         limits and settings in one place
  supabase/
    migrations/     59 files, the full history of the database
    functions/      work that runs away from the browser: email, payments, backups
  telr-proxy/       the small Node.js service between the site and Telr
```

Most screens do not talk to the database themselves. They ask a service in `lib/`, and the service knows the tables. When a table changes, that is the first file I open.
