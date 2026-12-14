# effect-mongodb

## 0.10.1

### Patch Changes

- [`d38ff7a`](https://github.com/doubleloop-io/effect-mongodb/commit/d38ff7ad49baeff3631b54f605b20252bc3f8269) Thanks @VenomAV! - Allow `mongodb` 7 as peer dependency, to let consumers upgrade to 7.8.0 or later and fix CVE-2026-126837

## 0.10.0

### Minor Changes

- [`b6bce8c`](https://github.com/doubleloop-io/effect-mongodb/commit/b6bce8c06243ab4757c37c78ef68b0714ba45559) Thanks @devmatteini! - Add `Db.dropDatabase`

- [`0150ab5`](https://github.com/doubleloop-io/effect-mongodb/commit/0150ab512a9969257e87db1745a3d0ea89adcc97) Thanks @devmatteini! - Add `Collection.listIndexes` and `DocumentCollection.listIndexes`

## 0.9.0

### Minor Changes

- [`df33179`](https://github.com/doubleloop-io/effect-mongodb/commit/df33179d0e88c20cad03718ad8ddbf6e4cda18f6) Thanks @VenomAV! - Add `Db.createCollection`

- [`9f325b5`](https://github.com/doubleloop-io/effect-mongodb/commit/9f325b598b698ad584e63f722d770f327d57a979) Thanks @VenomAV! - Add `server.address` and `server.port` to `Db`, `Collection` and cursor spans

  `Db`, `DocumentCollection`, `Collection` and every cursor now carry the client hosts, so their spans expose the same
  `server.address`/`server.port` attributes as the `MongoClient` spans. With an SRV connection string `server.address` is
  the SRV host and `server.port` is omitted. With several seed hosts the server attributes are omitted.

  `DbErrorSource` and `CollectionErrorSource` gain `hosts` and `srvHost`; `ClientErrorSource` gains `srvHost`.

## 0.8.0

### Minor Changes

- [`4432755`](https://github.com/doubleloop-io/effect-mongodb/commit/4432755cf28a234fa3b3ddba6ad2ccf6372b39a0) Thanks [@devmatteini](https://github.com/devmatteini), [@gabeins](https://github.com/gabeins)! - Migrate to Effect v4.

  From this version, this library supports only Effect v4. For Effect v3, use version 0.7.x (which will receive bug fixes
  when necessary).

  Read the breaking changes of Effect v4 that also affect this library in
  the [Effect migration guide](https://github.com/Effect-TS/effect/blob/4cddd3c41e71fc4990d37c42b1bcf2ce3780b41d/MIGRATION.md).

  **Breaking changes in `effect-mongodb`**

  - The peer dependency `effect` is `^4.0.5`.
  - `Schema.Codec<A, I, RD, RE>` replaces `Schema.Schema<A, I, R>` in `Db.collection`, `DocumentCollection.typed`,
    `DocumentFindCursor.typed`, `Collection.aggregate` and `FindCursor.project`. `RD` and `RE` are the requirements to
    decode and to encode.
  - `Collection<A, I, RD, RE>` replaces `Collection<A, I, R>`.
  - `FindCursor<A, I, RD, RE>` replaces `FindCursor<A, I, R>`.
  - `AggregationCursor<A, I, RD, RE>` replaces `AggregationCursor<A, I, R>`.
  - The requirements of operations that only decode documents are `RD`. The requirements of operations that only encode
    documents are `RE`. The requirements of all other operations are `RD | RE`.
  - `Schema.SchemaError` replaces `ParseResult.ParseError` in the error channel of `Collection`, `FindCursor` and
    `AggregationCursor` operations.
  - `FindCursor.toArrayResult` replaces `FindCursor.toArrayEither`. It returns `Result` values instead of `Either` values.
  - `FindCursor.toStreamResult` replaces `FindCursor.toStreamEither`. It returns `Result` values instead of `Either`
    values.
  - The span names, the `db.operation.name` span attribute and the `MongoError` messages of `toArrayResult` and
    `toStreamResult` use the new names. For example, `mongodb.FindCursor.toArrayResult` replaces
    `mongodb.FindCursor.toArrayEither`.

  **Breaking changes in `@effect-mongodb/services`**

  - `DbService.Service` replaces the `DbService.Tag` value and type.
  - `DbService.Shape<T>` replaces the `DbService.Service<T>` type helper.
  - `MongoClientService.Service` replaces the `MongoClientService.Tag` value and type.
  - `MongoClientService.Shape<T>` replaces the `MongoClientService.Service<T>` type helper.
  - The name `Service` has a new meaning in both modules (inherited from Effect). Change `Service<T>` to `Shape<T>` before
    you change `Tag` to `Service`.
  - Layers are memoized across `Effect.provide` calls (inherited from Effect). If you provide the same `DbInstance` or
    `MongoClientService` layer instance more than once, you get a single `MongoClient`. Use `Layer.fresh` or
    `Effect.provide(layer, { local: true })` to build a new client every time.

## 0.7.0

### Minor Changes

- [`196e4e7`](https://github.com/doubleloop-io/effect-mongodb/commit/196e4e7caf347ea52c0ec4886480b8867f7358d0) Thanks @devmatteini! - All effect-mongodb ecosystem packages now share a single version number and are released together. Previously, packages
  were versioned independently (e.g. effect-mongodb@0.6.0, @effect-mongodb/services@0.2.5), making compatibility between
  packages difficult to track. Now, if you use effect-mongodb@0.7.0, the matching services package is
  @effect-mongodb/services@0.7.0.

## 0.6.0

### Minor Changes

- [`4c098d5`](https://github.com/doubleloop-io/effect-mongodb/commit/4c098d5114aaee314dcaec98670a27d6ea71cdc9) Thanks [@VenomAV](https://github.com/VenomAV)! - Make `FindCursor` and `DocumentFindCursor` lazy and reusable

  A cursor is now an immutable description of the query (collection, filter and options). The MongoDB driver cursor is
  created every time a terminal function (`toArray`, `toArrayEither`, `toStream`, `toStreamEither`) runs, so the same
  cursor can be executed multiple times and each run reads fresh data from the database. Builder functions (`filter`,
  `project`, `sort`, `limit`) always return a new cursor without touching the original one.

  The `cursor` field, which exposed the driver cursor, has been replaced by `collection`, `filter` and `options`.

## 0.5.0

### Minor Changes

- [`f23f662`](https://github.com/doubleloop-io/effect-mongodb/commit/f23f662366b196b5f4307036a648ab2c816320e8) Thanks [@VenomAV](https://github.com/VenomAV)! - Trace every MongoDB operation with its own span

  Each operation that talks to MongoDB (client, database, collection and cursor functions) is now wrapped in a `client`
  span named `mongodb.<Module>.<function>`, carrying the OpenTelemetry database attributes `db.system.name`,
  `db.operation.name`, `db.namespace`, `db.collection.name` and, for client operations, `server.address` and
  `server.port`.

  `MongoError` messages now report the module name without the `Impl` suffix, e.g. `Error in Collection.findOne` instead
  of `Error in CollectionImpl.findOne`.

## 0.4.1

### Patch Changes

- [`b3b5377`](https://github.com/doubleloop-io/effect-mongodb/commit/b3b537774c6ba0b695ab877416d77af032569041) Thanks [@VenomAV](https://github.com/VenomAV)! - Add findOneAndUpdate function in Collection and DocumentCollection

## 0.4.0

### Minor Changes

- [#60](https://github.com/doubleloop-io/effect-mongodb/pull/60) [`fb7d3ef`](https://github.com/doubleloop-io/effect-mongodb/commit/fb7d3efc51d0f6ae392e85b970c09643cf03a70f) Thanks [@Botik](https://github.com/Botik)! - Add `bulkWrite` to `Collection` and `DocumentCollection`

### Patch Changes

- [`3f672cc`](https://github.com/doubleloop-io/effect-mongodb/commit/3f672cc33798bc7fd433250cfc4cab5fc2c71305) Thanks [@devmatteini](https://github.com/devmatteini)! - Fix connect error with multiple hosts in connection string [#58](https://github.com/doubleloop-io/effect-mongodb/issues/58)

## 0.3.3

### Patch Changes

- [`8bbb497`](https://github.com/doubleloop-io/effect-mongodb/commit/8bbb49704f1e5460822f508a29f52fc3ce5e47b6) Thanks [@devmatteini](https://github.com/devmatteini)! - Add `dropIndexes` to `Collection` and `DocumentCollection`

## 0.3.2

### Patch Changes

- [`facda4f`](https://github.com/doubleloop-io/effect-mongodb/commit/facda4f91f42546dfc8180942ed812b0aec79e0d) Thanks [@VenomAV](https://github.com/VenomAV)! - Add `updateOne` to `Collection` and `DocumentCollection`

## 0.3.1

### Patch Changes

- [`191c6c6`](https://github.com/doubleloop-io/effect-mongodb/commit/191c6c695c52b2e62f09ef8ba25a208223e258b1) Thanks [@VenomAV](https://github.com/VenomAV)! - Bump patch to work around changeset issue in the previous release

## 0.3.0

### Minor Changes

- [`4c9d190`](https://github.com/doubleloop-io/effect-mongodb/commit/4c9d190b1fedcb31c15bbceecbabfa019f234354) Thanks [@VenomAV](https://github.com/VenomAV)! - Export internal Filter type to allow it to be used by clients

## 0.2.0

### Minor Changes

- [`ec45cb5`](https://github.com/doubleloop-io/effect-mongodb/commit/ec45cb5e1b8b4d8731a9cc041fa9b1bcc82c82bc) Thanks [@VenomAV](https://github.com/VenomAV)! - Wrap mongodb driver MongoClient type into a TaggedClass

- [`89b1063`](https://github.com/doubleloop-io/effect-mongodb/commit/89b1063fa0ae52b4dbfccef507f481b43330ce6e) Thanks [@VenomAV](https://github.com/VenomAV)! - Wrap mongodb driver Db type into a TaggedClass

### Patch Changes

- [`7faa2c5`](https://github.com/doubleloop-io/effect-mongodb/commit/7faa2c5732f6297b7515787529bfac58c97d6082) Thanks [@devmatteini](https://github.com/devmatteini)! - Export `MongoClient.connectScoped` options type `MongoClientScopedOptions`

## 0.1.4

### Patch Changes

- [`9b50f17`](https://github.com/doubleloop-io/effect-mongodb/commit/9b50f179f2c209ba24b8fbcd4753ce1708522f8f) Thanks [@VenomAV](https://github.com/VenomAV)! - Make cursor and collection classes pipeable

## 0.1.3

### Patch Changes

- [`f4750b7`](https://github.com/doubleloop-io/effect-mongodb/commit/f4750b7f43f395d137f3d59f4f6e829553475c77) Thanks [@devmatteini](https://github.com/devmatteini)! - Fix `Collection.updateMany` success return type `UpdateResult<I>` to allow custom defined `_id` types

- [`b5469c5`](https://github.com/doubleloop-io/effect-mongodb/commit/b5469c5ce92b40483feff0e3541b0acffcf4db9e) Thanks [@devmatteini](https://github.com/devmatteini)! - Fix `Collection.replaceOne` success return type `UpdateResult<I>` to allow custom defined `_id` types

- [`3f9d487`](https://github.com/doubleloop-io/effect-mongodb/commit/3f9d4877c8dcf1926da175fd6ff5b345d7926591) Thanks [@devmatteini](https://github.com/devmatteini)! - Fix `Collection.insertOne` success return type `InsertOneResult<I>` to allow custom defined `_id` types

- [`8332e0c`](https://github.com/doubleloop-io/effect-mongodb/commit/8332e0c76faf9f7594364ba73b54a37d73f98c79) Thanks [@devmatteini](https://github.com/devmatteini)! - `Collection/DocumentCollection.dropIndex` return type is the same as mongodb driver

- [`891b6bf`](https://github.com/doubleloop-io/effect-mongodb/commit/891b6bf32e3483707166656db1d116e75bd51122) Thanks [@devmatteini](https://github.com/devmatteini)! - Swap `Collection.aggregate` pipeline and schema parameter positions

  ```typescript
  // Before
  Collection.aggregate(pipeline, schema)

  // After
  Collection.aggregate(schema, pipeline)
  ```

- [`4e17b58`](https://github.com/doubleloop-io/effect-mongodb/commit/4e17b584406669236a0e9c2375749685981e70f0) Thanks [@VenomAV](https://github.com/VenomAV)! - Review all errors, providing contextual information and standardizing error messages

- [`bd026cf`](https://github.com/doubleloop-io/effect-mongodb/commit/bd026cf25fcbbdf3f6ae2fed4f240651626d0b7a) Thanks [@devmatteini](https://github.com/devmatteini)! - Fix `Collection.insertMany` success return type `InsertManyResult<I>` to allow custom defined `_id` types

## 0.1.2

### Patch Changes

- [`5de41db`](https://github.com/doubleloop-io/effect-mongodb/commit/5de41dbbacb1fcfd4c38cc3e9c24a992741d94b6) Thanks [@devmatteini](https://github.com/devmatteini)! - Fix errors on `DocumentCollection`:

  - `insertOne` data-first overload when only passing collection and doc
  - `insertMany` return type is always `InsertManyResult`
  - `rename` now returns a new `DocumentCollection` (like `Collection.rename`)
  - `dropIndex` now returns void (like `Collection.dropIndex`)

## 0.1.1

### Patch Changes

- [`e167c6f`](https://github.com/doubleloop-io/effect-mongodb/commit/e167c6fe94cda5b9ee04f17496e4dd303a06769d) Thanks [@devmatteini](https://github.com/devmatteini)! - fix: set base tsconfig types to node and remove DOM from lib

- [`468805d`](https://github.com/doubleloop-io/effect-mongodb/commit/468805d21bc921d7690060e95e4dd447aeca149b) Thanks [@devmatteini](https://github.com/devmatteini)! - Add close to MongoClient

- [`a0c6e2e`](https://github.com/doubleloop-io/effect-mongodb/commit/a0c6e2e37bb72e96e999c416602ef34b5264e2a9) Thanks [@devmatteini](https://github.com/devmatteini)! - Improve the composability of functions by returning mutable arrays and accepting readonly arrays as input parameters.

- [`122d816`](https://github.com/doubleloop-io/effect-mongodb/commit/122d816a53c6ea41b254e8ea76d7a8d17a44ce8f) Thanks [@devmatteini](https://github.com/devmatteini)! - Add connectScoped to MongoClient

## 0.1.0

### Minor Changes

- [`e52f494`](https://github.com/doubleloop-io/effect-mongodb/commit/e52f4944ccae2dea261138781460b3d40567eb53) Thanks [@devmatteini](https://github.com/devmatteini)! - upgrade mongodb version to 6.9.0 to fully support mongodb server 8

## 0.0.5

### Patch Changes

- [`4287f85`](https://github.com/doubleloop-io/effect-mongodb/commit/4287f85efbd7aa91e96d0a382622b4cc46bbe748) Thanks [@devmatteini](https://github.com/devmatteini)! - Remove services related types from Db and MongoClient that are moved to the new package `@effect-mongodb/services`

- [`00874e9`](https://github.com/doubleloop-io/effect-mongodb/commit/00874e936a7e54925c848749a54df536171587ac) Thanks [@VenomAV](https://github.com/VenomAV)! - Add estimetedDocumentCount and countDocuments in Collection and DocumentCollection

## 0.0.4

### Patch Changes

- [`a8530e7`](https://github.com/doubleloop-io/effect-mongodb/commit/a8530e703a9b065f660f31db5cf9ea9dca12bd69) Thanks [@devmatteini](https://github.com/devmatteini)! - Add dropIndex function in Collection and DocumentCollection

- [`6cc9c61`](https://github.com/doubleloop-io/effect-mongodb/commit/6cc9c6108cab2d4c8ed2555fb603df5791f75f1c) Thanks [@devmatteini](https://github.com/devmatteini)! - Add createIndex function in Collection and DocumentCollection

- [`16c906a`](https://github.com/doubleloop-io/effect-mongodb/commit/16c906af4ef5afc5b62522c73c9f571176ee5048) Thanks [@devmatteini](https://github.com/devmatteini)! - Add findOneAndReplace function in Collection and DocumentCollection

- [`6f0a8d4`](https://github.com/doubleloop-io/effect-mongodb/commit/6f0a8d4404a74238fbc901fae5a212c1c7c6b2bc) Thanks [@devmatteini](https://github.com/devmatteini)! - Use Filter type in FindCursor and DocumentFindCursor filter function.
  Add optional filter parameter to find functions in Collection and DocumentCollection

- [`d50d85d`](https://github.com/doubleloop-io/effect-mongodb/commit/d50d85db297b5d6e8e4b7db2f151c64bf9ac3c9e) Thanks [@devmatteini](https://github.com/devmatteini)! - Add drop function in Collection and DocumentCollection

## 0.0.3

### Patch Changes

- [`04a7439`](https://github.com/doubleloop-io/effect-mongodb/commit/04a74397723f0f4ae68af8defba49dff8f31fc31) Thanks [@devmatteini](https://github.com/devmatteini)! - - Db.listCollections with ListCollectionsCursor
  - Db.dropCollection
  - DocumentCollection/Collection.deleteOne
  - DocumentCollection/Collection.deleteMany
  - DocumentCollection/Collection.updateMant
  - DocumentCollection/Collection.replaceOne
  - DocumentCollection/Collection.rename
  - DocumentCollection/Collection.createIndexes
  - DocumentCollection/Collection.aggregate with DocumentAggregationCursor and AggregationCursor

## 0.0.2

### Patch Changes

- [`9f05864`](https://github.com/doubleloop-io/effect-mongodb/commit/9f05864b7119728b0a27f144732b08d437f53c95) Thanks [@VenomAV](https://github.com/VenomAV)! - Setup for first release

  - Add some documentation for contributing and releasing
  - Basic functionalities in `effect-mongodb`
