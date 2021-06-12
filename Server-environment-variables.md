# Server environment variables

## Server variables

#####  `ENDPOINT`

The base url of the server api

_Default value:_ `http://localhost:3000`

#####  `TIMEZONE`

The timezone on which the server should operate

_Default value:_ `America/New_York`

#####  `SERVER_PORT`

The port on which the server should listen to

_Default value:_ `3000`

## Database variables

#####  `DB_HOST`

The host ip or domain of the postgres database

_Default value:_ `localhost`

#####  `DB_PORT`

The host port of the postgres database

_Default value:_ `5432`

#####  `DB_NAME`

The name of the postgres database

_Default value:_ `merlin`

#####  `DB_USER`

The user that should be used to connect to the postgres database

_Default value:_ `postgres`

#####  `DB_PASS`

The password that should be used to connect to the postgres database

_Default value:_ `postgres`

#####  `DB_MIGRATION_ENABLE`

Whether or not the server should run the sql migrations on startup

_Default value:_ `true`

#####  `DB_POOL_MIN`

The minimum number of connections that should be kept in the database pool

_Default value:_ `1`

#####  `DB_POOL_MAX`

The maximum number of concurrent connections in the database pool

_Default value:_ `50`

## Subscription variables (websocket)

#####  `PUBSUB_MAX_LISTENERS`

The maximum number of subscribers allowed

_Default value:_ `200`

## Sentry variables

#####  `SENTRY_ENABLED`

Enable or disable logging server errors on sentry

_Default value:_ `false`

#####  `SENTRY_DSN`

Your sentry project's url

## Scheduled task variables

#####  `SCHEDULER_HISTORICAL_PRICES_END_OF_DAY_ENABLED`

Whether or not the historical prices refresh job should be ran

_Default value:_ `true`

#####  `SCHEDULER_HISTORICAL_PRICES_END_OF_DAY_RULE`

The rule describing at which rate the historical prices refresh job should be ran

_Default value:_ `0 20 * * 1,2,3,4,5`

#####  `SCHEDULER_PRICES_SUBSCRIBED_ENABLED`

Whether or not the prices of the tickers watched by the users should be refreshed

_Default value:_ `true`

#####  `SCHEDULER_PRICES_SUBSCRIBED_RULE`

The rule describing at which rate the prices of the tickers watched by the users should be refreshed

_Default value:_ `* * * * *`

#####  `SCHEDULER_FOREX_ENABLED`

Whether or not the forex refresh job should be ran

_Default value:_ `true`

#####  `SCHEDULER_FOREX_RULE`

The rule describing at which rate the forex refresh job should be ran

_Default value:_ `* * * * *`

#####  `SCHEDULER_NEWS_ENABLED`

Whether or not the news refresh job should be ran

_Default value:_ `true`

#####  `SCHEDULER_NEWS_RULE`

The rule describing at which rate the news refresh job should be ran

_Default value:_ `* * * * *`

#####  `SCHEDULER_NEWS_SUBSCRIBED_ENABLED`

Whether or not the news of the tickers watched by the users should be refreshed

_Default value:_ `true`

#####  `SCHEDULER_NEWS_SUBSCRIBED_RULE`

The rule describing at which rate the news of the tickers watched by the users should be refreshed

_Default value:_ `* * * * *`

#####  `SCHEDULER_EARNINGS_SUBSCRIBED_ENABLED`

Whether or not the earnings of the tickers watched by the users should be refreshed

_Default value:_ `true`

#####  `SCHEDULER_EARNINGS_SUBSCRIBED_RULE`

The rule describing at which rate the earnings of the tickers watched by the users should be refreshed

_Default value:_ `* * * * *`

#####  `SCHEDULER_FULL_SYNC_ENABLED`

Whether or not the server should run the full refresh (all tickers available on the FMP api) job

It is strongly advised that you keep this disabled (`false`) if you do not have a paid subscription to the FMP api

_Default value:_ `false`

#####  `SCHEDULER_FULL_SYNC_RULE`

The rule describing at which rate the full sync job should be ran

Please keep in mind that this job can take between 2 and 12 hours to complete depending on your server hardware

_Default value:_ `0 22 * * 1,2,3,4,5`

## Datasource variables

#####  `EXTERNAL_API_FMP_KEY`

Your FMP api key

#####  `EXTERNAL_API_FMP_PLAN`

Wether or not you have a paid subscription to the FMP api

`free` if you have a free tier api key
`premium` if you currently have a paid subcription

_Default value:_ `free`

#####  `FINANCIALS_LINK`

Allows you to select which api to use to retrieve the income statements / balance sheets / cash flow statements of publicly traded companies

Possible values:
- `macrotrends` Provide 15 Years of historical financials data for free (recommended if you do not have a paid subscription to FMP)
- `fmp` Provide 5 years of financials data for free and 30 years if you have a paid subcription

_Default value:_ `macrotrends`

#####  `EARNINGS_LINK`

Allows you to select which api to use to retrieve the earning calendars of publicly traded companies

Possible values:
- `yahooFinance` Use this value if you do not have a paid subscription to FMP
- `fmp` Use this value if have a paid subcription to FMP

_Default value:_ `yahooFinance`