[Technical Downtime Manager --Frontend](../wiki/modules) / [services/features/department](../wiki/services.features.department) / DepartmentServices

# Variable: DepartmentServices

> `const` **DepartmentServices**: `object`

Defined in: [src/services/features/department.ts:10](https://github.com/CfM47/TechnicalDowntimeManager-FE/blob/c0af63b248ca731c094bccb384a84eab1df3d824/src/services/features/department.ts#L10)

This service is responsible for handling all the requests related to the department feature.

## Type declaration

### create()

> **create**: (`data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Creates a new department record.

#### Parameters

##### data

`any`

The department data to be created.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The department data created.

### delete()

> **delete**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Deletes a department record by its ID.

#### Parameters

##### id

`string`

The department ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The deleted department data.

### getAll()

> **getAll**: (`query`?) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets all department records.

#### Parameters

##### query?

[`DepartmentQuery`](../wiki/types.department.Interface.DepartmentQuery)

The query filters applied to the departments

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

All department records.

### getById()

> **getById**: (`id`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Gets a department record by its ID.

#### Parameters

##### id

`string`

The department ID.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The department data.

### update()

> **update**: (`id`, `data`) => `Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

Updates a department record by its ID.

#### Parameters

##### id

`string`

The department ID.

##### data

`any`

The department data to be updated.

#### Returns

`Promise`\<[`ApiResponse`](../wiki/services.api.api.Interface.ApiResponse)\<`unknown`\>\>

The updated department data.
