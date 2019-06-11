## Description

[**@nestjsx/crud**](https://www.npmjs.com/package/@nestjsx/crud) - core package which provides `@Crud()` controller decorator for endpoints generation, global configuration, validation, helper decorators.

## Table of Contents

- [Install](#install)
- [Getting started](#getting-started)
- [API endpoints](#api-endpoints)
- [Options](#options)
  - [model](#model-options)
  - [validation](#validation-options)
  - [params](#params-options)
  - [routes](#routes-options)

## Install

```shell
npm i @nestjsx/crud class-transformer class-validator
```

## Getting started

Let's take a look at the example of using `@nestjsx/crud` with TypeORM.

Assume we have some TypeORM **enitity**:

```typescript
import { Entity, PrimaryGeneratedColumn, Column } from 'typeorm';

@Entity()
export class Company {
  @PrimaryGeneratedColumn() id: number;

  @Column() name: string;
}
```

Then we need to create a **service**:

```typescript
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { TypeOrmCrudService } from '@nestjsx/crud-typeorm';

import { Company } from './company.entity';

@Injectable()
export class CompaniesService extends TypeOrmCrudService<Company> {
  constructor(@InjectRepository(Company) repo) {
    super(repo);
  }
}
```

We've done with the service so let's create a **controller**:

```typescript
import { Controller } from '@nestjs/common';
import { Crud } from '@nestjsx/crud';

import { Company } from './company.entity';
import { CompaniesService } from './companies.service';

@Crud({
  model: {
    type: Company,
  },
})
@Controller('companies')
export class CompaniesController {
  constructor(public service: CompaniesService) {}
}
```

All we have to do next is to connect our service and controller in the `CompaniesModule` as we usually do:

```typescript
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';

import { Company } from './company.entity';
import { CompaniesService } from './companies.service';
import { CompaniesController } from './companies.controller';

@Module({
  imports: [TypeOrmModule.forFeature([Company])],
  providers: [CompaniesService],
  exports: [CompaniesService],
  controllers: [CompaniesController],
})
export class CompaniesModule {}
```

That's it.

## API Endpoints

`Crud()` decorator generates the following API endpoints:

### Get many resources

> `GET /heroes`  
> `GET /heroes/:heroId/perks`

_Result:_ array of resources | pagination object with data  
_Status Codes:_ 200

### Get one resource

> `GET /heroes/:id`  
> `GET /heroes/:heroId/perks:id`

_Request Params:_ `:id` - some resource field (slug)  
_Result:_ resource object | error object  
_Status Codes:_ 200 | 404

### Create one resource

> `POST /heroes`  
> `POST /heroes/:heroId/perks`

_Request Body:_ resource object | resource object with nested (relational) resources  
_Result:_ created resource object | error object  
_Status Codes:_ 201 | 400

### Create many resources

> `POST /heroes/bulk`  
> `POST /heroes/:heroId/perks/bulk`

_Request Body:_ array of resources objects | array of resources objects with nested (relational) resources

```json
{
  "bulk": [{ "name": "Batman" }, { "name": "Batgirl" }]
}
```

_Result:_ array of created resources | error object  
_Status codes:_ 201 | 400

### Update one resource

> `PATCH /heroes/:id`  
> `PATCH /heroes/:heroId/perks/:id`

_Request Params:_ `:id` - some resource field (slug)  
_Request Body:_ resource object (or partial) | resource object with nested (relational) resources (or partial)  
_Result:_: updated partial resource object | error object  
_Status codes:_ 200 | 400 | 404

### Delete one resource

> `DELETE /heroes/:id`  
> `DELETE /heroes/:heroId/perks/:id`

_Request Params:_ `:id` - some resource field (slug)  
_Result:_: empty | resource object | error object  
_Status codes:_ 200 | 404

## Options

`Crud()` decorator accepts the following options:

### model options

```typescript
{
  model: {
    type: Entity|Model|DTO
  },
}
```

_Required_  
`Entity`, `Model` or `DTO` class must be provided here. Everything else described bellow is optional. It's needed for a built in validation based on NestJS `ValidationPipe`.

### validation options

```typescript
{
  validation?: ValidationPipeOptions | false;
}
```

_Optional_  
Accepts `ValidationPipe` options or `false` if you want to use your own validation implementation.

### params options

```typescript
{
  params?: {
    [key: string]: {
      field: string;
      type: 'number' | 'string' | 'uuid';
      primary?: boolean;
    },
  },
}
```

_Optional_  
By default `@Crud()` decorator will use `id` with the type `number` as a primary slug param.

If you have, for instance, a resorce field called `slug`
or whatever, it's a UUID and you need it to be a primary slug by which your resource should be fetched, you can set up this params options:

```typescript
{
  params: {
    slug: {
      field: 'slug',
      type: 'uuid',
      primary: true,
    },
  },
}
```

If you have a controller path with that looks kinda similar to this `/companies/:companyId/users` you need to add this param option:

```typescript
{
  params: {
    ...
    companyId: {
      field: 'companyId',
      type: 'number'
    },
  },
}
```

### routes options

```typescript
{
  routes?: {
    getManyBase?: {
      interceptors?: [],
      decorators?: [],
    },
    getOneBase?: {
      interceptors?: [],
      decorators?: [],
    },
    createOneBase?: {
      interceptors?: [],
      decorators?: [],
    },
    createManyBase?: {
      interceptors?: [],
      decorators?: [],
    },
    updateOneBase: {
      interceptors?: [],
      decorators?: [],
      allowParamsOverride?: boolean,
    },
    deleteOneBase?: {
      interceptors?: [],
      decorators?: [],
      returnDeleted?: boolean,
    },
  }
}
```

_Optional_  
It's a set of options for each of the generated routes. 

`interceptors` - an array of your custom interceptors  
`decorators` - an array of your custom decorators  
`allowParamsOverride` - whether or not to allow body data be overriten by the URL params on PATH request. Default: `false`  
`returnDeleted` - whether or not an entity object should be returned in the response body on DELETE request. Default: `false`