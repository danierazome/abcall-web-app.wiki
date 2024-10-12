# Sign in

## Endpoint
`URL` : `http://loadbalance/user/api/v1/sign-in`

| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| email             | String         | Email asociado al usuario utilizado al momento del registro. |
| password          | String         | Password activo asociado al email suministrado por el usuario|

## Response body
### `200`
| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| token             | String         | JWT                 |

### `400` `500`
| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| message           | String         | Descripción del error |