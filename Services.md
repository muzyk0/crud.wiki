## Description

**Nestjsx/crud** was design to support any ORM and any DB.

Here is the list of supported ORMs and those that are going to be implemented in the nearest future:

- [x] [TypeORM](https://typeorm.io) - [@nestjsx/crud-typeorm](https://www.npmjs.com/package/@nestjsx/crud) - [docs](https://github.com/nestjsx/crud/wiki/ServiceTypeorm)
- [x] [Prisma](https://www.prisma.io/) - `@nestjsx/crud-prisma` - [docs](https://github.com/nestjsx/crud/wiki/ServicePrisma)
- [ ] [Mongoose](https://mongoosejs.com/)
- [ ] [Sequelize](http://docs.sequelizejs.com/)

The Prisma adapter keeps the existing `@Crud()` controller layer and request parsing, but it requires explicit model metadata for scalar fields, relations, primary keys, soft delete, and unique lookups because Prisma does not expose TypeORM-style runtime reflection.
