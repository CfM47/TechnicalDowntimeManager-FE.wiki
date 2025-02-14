[Technical Downtime Manager --Frontend](../wiki/modules) / [services/routes/utils](../wiki/services.routes.utils) / buildQueryParams

# Function: buildQueryParams()

> **buildQueryParams**(`params`?): `string`

Defined in: [src/services/routes/utils.ts:28](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/routes/utils.ts#L28)

Builds a query string from an object of query parameters.

## Parameters

### params?

[`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams)

An optional object containing key-value pairs to be converted into query parameters.

## Returns

`string`

A query string starting with '?' if there are parameters, otherwise an empty string.
