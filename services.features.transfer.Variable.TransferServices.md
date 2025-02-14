[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/transfer](../wiki/services.features.transfer) / TransferServices

# Variable: TransferServices

> `const` **TransferServices**: `object`

Defined in: [src/services/features/transfer.ts:10](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/transfer.ts#L10)

This service is responsible for handling all the requests related to the transfer feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new transfer record.

#### Parameters

##### data

`any`

The transfer data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The transfer data created.

### delete()

> **delete**: (`id_sender`, `id_receiver`, `id_equipment`, `date`, `id_origin_dep`, `id_receiver_dep`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes a transfer record by its full composed key.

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

Date of the transfer

##### id\_origin\_dep

`string`

The origin department id

##### id\_receiver\_dep

`string`

The receiver department id

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The transfer data deleted.

### departmentRecordReport()

> **departmentRecordReport**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets the department transfer record report.

#### Parameters

##### query?

The query parameters, including the format.

###### format?

`string`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The department transfer record report.

### equipmentRecordReport()

> **equipmentRecordReport**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets the equipment transfer record report.

#### Parameters

##### query?

The query parameters, including the format.

###### format?

`string`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The equipment transfer record report.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all transfer records.

#### Parameters

##### query?

[`TransferQuery`](../wiki/types.transfer.TypeAlias.TransferQuery)

The transfer query parameters.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All transfer records.

### getById()

> **getById**: (`id_sender`, `id_receiver`, `id_equipment`, `date`, `id_origin_dep`, `id_receiver_dep`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets a transfer record by its full composed key.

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

Date of the transfer

##### id\_origin\_dep

`string`

The origin department id

##### id\_receiver\_dep

`string`

The receiver department id

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The transfer record.

### update()

> **update**: (`id_sender`, `id_receiver`, `id_equipment`, `date`, `id_origin_dep`, `id_receiver_dep`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates a transfer record by its full composed key.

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

Date of the transfer

##### id\_origin\_dep

`string`

The origin department id

##### id\_receiver\_dep

`string`

The receiver department id

##### data

`any`

The transfer data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The transfer data updated.
