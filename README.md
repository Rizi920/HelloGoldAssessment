# HelloGold Assessment

An Android app (Java) built in 2019 as a take-home assessment for HelloGold: a sign-up screen that registers
a user against the HelloGold staging API, followed by a dashboard showing live gold spot prices.

## Features

- Registration form with email and field validation (`POST /api/v3/users/register.json`)
- Dashboard listing gold spot prices (`GET /api/v2/spot_price.json`) with pull-to-refresh
- Retrofit + Gson networking with typed request and response models

## Tech stack

Java · Android SDK (Support Library, RecyclerView) · Retrofit 2 · OkHttp 3 · Gson

## Status

Archived. The HelloGold staging endpoints this assessment used are no longer expected to be available,
so the app is kept as a code sample rather than a runnable project.

## License

[MIT](LICENSE)
