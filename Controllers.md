## Description

[**@nestjsx/crud**](https://www.npmjs.com/package/@nestjsx/crud) - core package which provides `@Crud()` controller decorator for endpoints generation, global configuration, validation, helper decorators.

## Table of Contents

- [Install](#install)
- [Getting started](#getting-started)
- [API endpoints](#api-endpoints)
- [Options](#options)
  - [model](#model)
  - [validation](#validation)
  - [params](#params)
  - [routes](#routes)
  - [query](#query)
- [Request validation](#request-validation)
- [IntelliSense](#intellisense)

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
import { Crud, CrudController } from '@nestjsx/crud';

import { Company } from './company.entity';
import { CompaniesService } from './companies.service';

@Crud({
  model: {
    type: Company,
  },
})
@Controller('companies')
export class CompaniesController implements CrudController<Company> {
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

`Crud()` decorator accepts the following `CrudOptions`:

### model

```typescript
{
  model: {
    type: Entity|Model|DTO
  },
}
```

_Required_

`Entity`, `Model` or `DTO` class must be provided here. Everything else described bellow is optional. It's needed for a built in validation based on NestJS `ValidationPipe`.

### validation

```typescript
{
  validation?: ValidationPipeOptions | false;
}
```

_Optional_

Accepts `ValidationPipe` options or `false` if you want to use your own validation implementation.

### params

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

### routes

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

### query

```typescript
{
  query?: {
    allow?: string[];
    exclude?: string[];
    persist?: string[];
    filter?: QueryFilter[];
    join?: JoinOptions;
    sort?: QuerySort[];
    limit?: number;
    maxLimit?: number;
    cache?: number | false;
  }
}
```

_Optional_

It's a set of query options fro GET request.

#### allow

```typescript
{
  allow: ['name', 'email'];
}
```

_Optional_

An Array of fields that are allowed to be received in GET requests. If empty or _undefined_ - allow all.

#### exclude

```typescript
{
  exclude: ['accessToken'];
}
```

_Optional_

An Array of fields that will be excluded from the GET response (and not queried from the DB).

#### persist

```typescript
{
  persist: ['createdAt'];
}
```

_Optional_

An Array of fields that will be always persisted in GET response.

#### filter

```typescript
{
  filter: [
    {
      field: 'isActive',
      operator: 'ne',
      value: false,
    },
  ];
}
```

_Optional_

An Array of `filter` objects that will be merged (combined) with query `filter` if those are passed in GET request. If not - `filter` will be added to the DB query as a stand-alone condition.

If multiple items are added, they will be interpreted as `AND` type of conditions.

#### join

```typescript
{
  join: {
    profile: {
      persist: ['name'],
      eager: true,
    },
    tasks: {
      allow: ['content'],
    },
    notifications: {
      exclude: ['token']
    },
    company: {},
    'company.projects': {
      persist: ['status']
    },
    'users.projects.tasks': {
      exclude: ['description'],
    },
  }
}
```

_Optional_

An Object of relations that allowed to be fetched by passing `join` query parameter in GET requests.

Each key of `join` object must **strongly match** the name of the corresponding resource relation. If particular relation name **is not** present in this option, then user **will not be able** to get this relational objects in GET request.

Each relation option can have (all below are optional):

`allow` - an Array of fields that are allowed to be received in GET requests. If empty or _undefined_ - allow all.  
`exclude` - an Array of fields that will be excluded from the GET response (and not queried from the DB).  
`persist` - an Array of fields that will be always persisted in GET response.  
`eager` - type `boolean` - whether or not current relation should persist in every GET response.

#### sort

```typescript
{
  sort: [
    {
      field: 'id',
      order: 'DESC',
    },
  ];
}
```

_Optional_

An Array of `sort` objects that will be merged (combined) with query `sort` if those are passed in GET request. If not - `sort` will be added to the DB query as a stand-alone condition.

#### limit

```typescript
{
  limit: 25,
}
```

_Optional_

Default `limit` that will be aplied to the DB query.

#### maxLimit

```typescript
{
  maxLimit: 100,
}
```

_Optional_

Max amount of results that can be queried in GET request.

**_Notice:_** **_it's strongly recommended to set up this option. Otherwise DB query will be executed without any LIMIT if no `limit` was passed in the query or if the `limit` option hasn't been set up in crud options_**.

#### cache

```typescript
{
  cache: 2000,
}
```

_Optional_

If `Caching Results` is implemented on you project, then you can set up default `cache` in milliseconds for GET response data.

Cache can be reseted by using `cache=0` query parameter in your GET requests.

## Request validation

Query params and path params validation is performed by an interceptor. It parses query and path parameters and then validates them.

Body request validation is done by `ValidationPipe`. It uses `model.type` from `CrudOptions` as a DTO that describes validation rules. We distinguish body validation on `create` and `update` methods. This was achieved by using [validation groups](https://github.com/typestack/class-validator#validation-groups).

Let's take a look at this example:

```typescript
import { Entity, Column, OneToMany } from 'typeorm';
import { IsOptional, IsString, MaxLength, IsNotEmpty } from 'class-validator';
import { Type } from 'class-transformer';
import { CrudValidationGroups } from '@nestjsx/crud';

import { BaseEntity } from '../base-entity';
import { User } from '../users/user.entity';
import { Project } from '../projects/project.entity';

const { CREATE, UPDATE } = CrudValidationGroups;

@Entity('companies')
export class Company extends BaseEntity {
  @IsOptional({ groups: [UPDATE] })
  @IsNotEmpty({ groups: [CREATE] })
  @IsString({ always: true })
  @MaxLength(100, { always: true })
  @Column({ type: 'varchar', length: 100, nullable: false })
  name: string;

  @IsOptional({ groups: [UPDATE] })
  @IsNotEmpty({ groups: [CREATE] })
  @IsString({ groups: [CREATE, UPDATE] })
  @MaxLength(100, { groups: [CREATE, UPDATE] })
  @Column({ type: 'varchar', length: 100, nullable: false, unique: true })
  domain: string;

  @IsOptional({ always: true })
  @IsString({ always: true })
  @Column({ type: 'text', nullable: true, default: null })
  description: string;

  /**
   * Relations
   */

  @OneToMany((type) => User, (u) => u.company)
  @Type((t) => User)
  users: User[];

  @OneToMany((type) => Project, (p) => p.company)
  projects: Project[];
}
```

You can import `CrudValidationGroups` enum and set up validation rules for each field on firing of `POST`, `PATCH` requests or both of them.

## IntelliSense

Please, keep in mind that we compose crud controllers by the logic inside our `@Crud()` class decorator. And there are some unpleasant but not very significant side effects of this approach.

First, there is no IntelliSense on composed methods. That's why we need to use `CrudController` interface. This will help to make sure that you're injecting proper `CrudService`. 

Second, even after adding `CrudController` interface you still wouldn't see composed methods, accessible from `this` keyword, furthermore, you'll get a TS error. In order to solve this, you can do as follows:

```typescript
...
import { Crud, CrudController } from '@nestjsx/crud';

@Crud(Hero)
@Controller('heroes')
export class HeroesCrud implements CrudController<Hero> {
  constructor(public service: HeroesService) {}

  get base(): CrudController<Hero> {
    return this;
  }
}
```