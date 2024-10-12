# Sign up
## Endpoint
`URL` : `http://loadbalance/client/api/v1/sign-up`

## Request body
| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| nit               | Integer        | Número de identificador tributario del cliente. |
| name              | String         | Nombre de la empresa. |
| email             | String         | Email asociado al cliente. Campo utilizado para realizar el proceso de autenticación. |
| password          | String         | Valor generado por el cliente para realizar el proceso de autenticación. |

## Response body
### `200`
| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| message           | String         | Descripción de la transacción |

### `400` `500`
| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| message           | String         | Descripción del error |

# Sign in

## Endpoint
`URL` : `http://loadbalance/client/api/v1/sign-in`

| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| email             | String         | Email asociado al cliente utilizado al momento del registro. |
| password          | String         | Password activo asociado al email suministrado |

## Response body
### `200`
| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| token             | String         | JWT                 |

### `400` `500`
| Nombre argumento  | Tipo argumento | Descripción         |
| -------------     | -------------  | ---                 |
| message           | String         | Descripción del error |