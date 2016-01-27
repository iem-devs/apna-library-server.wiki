The models will be listed in this page. It will be updated as the specs update. This model will also be referenced by [Apna Library](https://github.com/iem-devs/apna-library) Android application.

## User

| Property              | Type                   | Remarks         | Validation                         |
|-----------------------|------------------------|-----------------|------------------------------------|
| userId                | ObjectId / String      |                 |                                    |
| first_name            | String                 |                 |                                    |
| last_name             | String                 |                 |                                    |
| email                 | String                 |                 | email validation & duplicate check |
| password              | String                 |                 | more than 6 characters             |
| phone                 | Number / Integer       |                 | 10 digits                          |
| birth_date            | String                 |                 | date validation                    |
| address               | String                 |                 |                                    |
| token                 | Number / Integer       | OTP             |                                    |
| gcm_id                | String                 | GCM             |                                    |
| image                 | String                 | URL             |                                    |
| location.coords       | List of Integer        | Nested Object   |                                    |
| location.coords.index | String, default = '2d' | only for server |                                    |
| verified              | Boolean                |                 |                                    |