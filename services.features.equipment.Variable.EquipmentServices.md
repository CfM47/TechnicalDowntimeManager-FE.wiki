[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/equipment](../wiki/services.features.equipment) / EquipmentServices

# Variable: EquipmentServices

> `const` **EquipmentServices**: `object`

Defined in: [src/services/features/equipment.ts:11](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/equipment.ts#L11)

This service is responsible for handling all the requests related to the equipment feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new equipment record.

#### Parameters

##### data

`any`

The equipment data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The equipment data created.

### delete()

> **delete**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes an equipment record by its ID.

#### Parameters

##### id

`string`

The equipment ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The deleted equipment data.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all equipment records.

#### Parameters

##### query?

[`EquipmentQuery`](../wiki/types.equipment.Interface.EquipmentQuery)

The equipment query parameters.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All equipment records.

### getById()

> **getById**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets an equipment record by its ID.

#### Parameters

##### id

`string`

The equipment ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The equipment record.

### maintenancesLastYear()

> **maintenancesLastYear**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

#### Parameters

##### query?

[`PaginationQuery`](../wiki/services.routes.types.TypeAlias.PaginationQuery)

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

### maintenancesLastYearReport()

> **maintenancesLastYearReport**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets the maintenance report for the last year.

#### Parameters

##### query?

###### format?

`string`

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

### update()

> **update**: (`id`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates an equipment record by its ID.

#### Parameters

##### id

`string`

The equipment ID.

##### data

`any`

The equipment data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The updated equipment data.
