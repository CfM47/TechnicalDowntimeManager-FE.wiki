[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/rate](../wiki/services.features.rate) / RateServices

# Variable: RateServices

> `const` **RateServices**: `object`

Defined in: [src/services/features/rate.ts:9](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/rate.ts#L9)

This service is responsible for handling all the requests related to the rate feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new rate record.

#### Parameters

##### data

`any`

The rate data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The rate data created.

### delete()

> **delete**: (`id_technician`, `id_user`, `date`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes a rate record by its full composed key.

#### Parameters

##### id\_technician

`string`

The technician id

##### id\_user

`string`

The user id

##### date

`string`

Date of the rate

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The rate data deleted.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all rate records.

#### Parameters

##### query?

[`RateQuery`](../wiki/types.rate.TypeAlias.RateQuery)

The rate query parameters.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All rate records.

### getById()

> **getById**: (`id_technician`, `id_user`, `date`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets a rate record by its full composed key.

#### Parameters

##### id\_technician

`string`

The technician id

##### id\_user

`string`

The user id

##### date

`string`

Date of the rate

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The rate data retrieved.

### update()

> **update**: (`id_technician`, `id_user`, `date`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates a rate record by its full composed key.

#### Parameters

##### id\_technician

`string`

The technician id

##### id\_user

`string`

The user id

##### date

`string`

Date of the rate

##### data

`any`

The rate data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The rate data updated.
