We all wish to arrive to a feature-full and stable version as soon as possible, but the Road is still quite long. Here are a couple things we should address before thinking we made a 1.0 version:

* [ ] ListField, especially default and nullify behaviour, check the Issue label
* [ ] DecimalField, maybe simply better documentation, check the Issue label
* [ ] GridFS, imperfect support, check the Issue label
* [ ] De-/Referencing, inconsistent behaviour, performance concerns, check the Issue label
* [ ] Aggregation Framework, use it, recommend over Map-Reduce and implement new functionalities, check the Issue label
* [ ] Connection(Client), how we use it, how we test it, check the Issue label
* [ ] Index creation: we support almost all possible way to create index, the corresponding code is dirty and poorly comprehensible. Time for a cleanup and clearness on how to use it.
* [ ] Implement PyMongo 3.X optimizations, mainly bulk possibilities
* [ ] Automatic testing of various MongoDB versions
* [ ] Work on performance, some open issues are about this point, also checking [MongoMallard](https://github.com/elasticsales/mongoengine) The elastics sales fork loses some features but is very performant because it doesnt cast everything into Document objects all the time.
* [ ] Search support - native support of search
* [ ] Unique Python code-base, get rid of 2to3, using six?
* [ ] Drop Python 2.6 support, update the test to use cleaner assertIn, assertIsNone, use with() context managers where it is possible
* [ ] Drop PyMongo 2.X support? Why not, it will probably be more than one year old and support connections to MongoDB 2.X
* [ ] Drop MongoDB 2.4 support? 3.2 (or more) may be out by that time