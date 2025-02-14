[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/technician](../wiki/services.features.technician) / TechnicianServices

# Variable: TechnicianServices

> `const` **TechnicianServices**: `object`

Defined in: [src/services/features/technician.ts:10](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/technician.ts#L10)

This service is responsible for handling all the requests related to the technician feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new technician record.

#### Parameters

##### data

`any`

The technician data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The technician data created.

### delete()

> **delete**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes a technician record by its ID.

#### Parameters

##### id

`string`

The technician ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The deleted technician data.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all technician records.

#### Parameters

##### query?

[`TechnicianQuery`](../wiki/types.technician.Interface.TechnicianQuery)

The technician query parameters.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All technician records.

### getById()

> **getById**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets a technician record by its ID.

#### Parameters

##### id

`string`

The technician ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The technician record.

### Interventions()

> **Interventions**: (`id`, `query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Fetches the interventions data of a technician.

#### Parameters

##### id

`string`

The technician ID.

##### query?

[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

Optional query parameters for pagination.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The interventions data of the technician.

### interventionsReport()

> **interventionsReport**: (`id`, `query`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Fetches the interventions report of a technician in PDF format.

#### Parameters

##### id

`string`

The technician ID.

##### query

The query parameters including format.

###### format

`string`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

### Performance()

> **Performance**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Fetches the performance data of technicians.

#### Parameters

##### query?

[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

Optional query parameters for pagination.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The performance data of technicians.

### performanceReport()

> **performanceReport**: (`query`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Fetches the performance report of technicians in PDF format.

#### Parameters

##### query

The query parameters including format.

###### format

`string`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

### update()

> **update**: (`id`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates a technician record by its ID.

#### Parameters

##### id

`string`

The technician ID.

##### data

`any`

The technician data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The updated technician data.
