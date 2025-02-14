[Technical Downtime Manager --Frontend](../wiki/modules) / [services/routes/utils](../wiki/services.routes.utils) / buildUrlWithQuery

# Function: buildUrlWithQuery()

> **buildUrlWithQuery**(`params`): `string`

Defined in: [src/services/routes/utils.ts:45](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/routes/utils.ts#L45)

Constructs a URL with the given route, URL parameters, and query parameters.

## Parameters

### params

The parameters for building the URL.

#### queryParams?

[`QueryParams`](../wiki/services.routes.types.TypeAlias.QueryParams)

Optional query parameters to include in the URL.

#### route

[`Route`](../wiki/services.routes.types.TypeAlias.Route)

The route to build the URL for.

#### urlParams?

[`UrlParams`](../wiki/services.routes.types.TypeAlias.UrlParams)

Optional URL parameters to include in the URL.

## Returns

`string`

The constructed URL with the query parameters appended.
