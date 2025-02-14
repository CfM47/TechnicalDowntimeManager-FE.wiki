[Technical Downtime Manager --Frontend](../wiki/modules) / [services/routes/utils](../wiki/services.routes.utils) / buildUrl

# Function: buildUrl()

> **buildUrl**(`route`, `params`?): `string`

Defined in: [src/services/routes/utils.ts:12](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/routes/utils.ts#L12)

Constructs a URL by replacing route parameters with provided values.

## Parameters

### route

[`Route`](../wiki/services.routes.types.TypeAlias.Route)

The route object containing the path template.

### params?

[`UrlParams`](../wiki/services.routes.types.TypeAlias.UrlParams)

An optional object containing key-value pairs to replace in the route path.

## Returns

`string`

The constructed URL with parameters replaced.
