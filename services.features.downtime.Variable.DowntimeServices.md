[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/downtime](../wiki/services.features.downtime) / DowntimeServices

# Variable: DowntimeServices

> `const` **DowntimeServices**: `object`

Defined in: [src/services/features/downtime.ts:11](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/downtime.ts#L11)

This service is responsible for handling all the requests related to the downtime feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new downtime record.

#### Parameters

##### data

`any`

The downtime data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The downtime data created.

### delete()

> **delete**: (`id_sender`, `id_receiver`, `id_equipment`, `date`, `id_dep_receiver`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes a downtime record by its full composed key.

#### Parameters

##### id\_sender

`string`

The sender id

##### id\_receiver

`string`

The receiver id

##### id\_equipment

`string`

The equipment id

##### date

`string`

Date of the downtime

##### id\_dep\_receiver

`string`

The receiver department id

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The downtime data deleted.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all downtime records.

#### Parameters

##### query?

[`DowntimeQuery`](../wiki/types.downtime.Interface.DowntimeQuery)

The downtime query parameters.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All downtime records.

### getById()

> **getById**: (`id_sender`, `id_receiver`, `id_equipment`, `date`, `id_dep_receiver`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets a downtime record by its full composed key.

#### Parameters

##### id\_sender

`string`

The sender id

##### id\_receiver

`string`

The receiver id

##### id\_equipment

`string`

The equipment id

##### date

`string`

Date of the downtime

##### id\_dep\_receiver

`string`

The receiver department id

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

### lastYear()

> **lastYear**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all the downtimes of the last year

#### Parameters

##### query?

[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

Query for response pagination

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

A Paginated reponse of all the downtimes

### lastYearReport()

> **lastYearReport**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets the report of all the downtimes of the last year

#### Parameters

##### query?

###### format?

`string`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

A report of all the downtimes

### update()

> **update**: (`id_sender`, `id_receiver`, `id_equipment`, `date`, `id_dep_receiver`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates a downtime record by its full composed key.

#### Parameters

##### id\_sender

`string`

The sender id

##### id\_receiver

`string`

The receiver id

##### id\_equipment

`string`

The equipment id

##### date

`string`

Date of the downtime

##### id\_dep\_receiver

`string`

The receiver department id

##### data

`any`

The downtime data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The downtime data updated.
