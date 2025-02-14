[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/maintenance](../wiki/services.features.maintenance) / MaintenanceServices

# Variable: MaintenanceServices

> `const` **MaintenanceServices**: `object`

Defined in: [src/services/features/maintenance.ts:9](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/maintenance.ts#L9)

This service is responsible for handling all the requests related to the maintenance feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new maintenance record.

#### Parameters

##### data

`any`

The maintenance data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The maintenance data created.

### delete()

> **delete**: (`id_technician`, `id_equipment`, `date`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes a maintenance record by its full composed key.

#### Parameters

##### id\_technician

`string`

The technician id

##### id\_equipment

`string`

The equipment id

##### date

`string`

Date of the maintenance

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The maintenance data deleted.

### equipmentHistoryReport()

> **equipmentHistoryReport**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Generates a report of the equipment history.

#### Parameters

##### query?

###### format?

`string`

###### id_equipment?

`string`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The equipment history report.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all maintenance records.

#### Parameters

##### query?

[`MaintenanceQuery`](../wiki/types.maitenance.Interface.MaintenanceQuery)

The maintenance query parameters.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All maintenance records.

### getById()

> **getById**: (`id_technician`, `id_equipment`, `date`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets a maintenance record by its full composed key.

#### Parameters

##### id\_technician

`string`

The technician id

##### id\_equipment

`string`

The equipment id

##### date

`string`

Date of the maintenance

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The maintenance data retrieved.

### update()

> **update**: (`id_technician`, `id_equipment`, `date`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates a maintenance record by its full composed key.

#### Parameters

##### id\_technician

`string`

The technician id

##### id\_equipment

`string`

The equipment id

##### date

`string`

Date of the maintenance

##### data

`any`

The maintenance data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The maintenance data updated.
