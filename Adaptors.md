To get data from a source or to write data to a destination, Transporter uses Adaptors. These are software connectors that are built into Transporter to handle input and output. Running `transporter about` will list the available Adaptors.

## elasticsearch

The Elasticsearch adaptor can only write to Elasticsearch. Incoming messages from the pipeline become JSON documents in an Elasticsearch index.

## mongodb

The MongoDB adaptor can read and write to MongoDB databases of all types. Messages are converted to and from JSON documents by the adaptor. When reading from a MongoDB instance, it can be put into tail mode which, once initial data has been copied, allows it to generate a synchronizing stream of changes. When writing, the MongoDB adapter can put into bulk mode to send multiple updates or new records in a single batch.

## postgres

The PostgreSQL/Postgres adaptor reads and writes to a PostgreSQL database. When reading, Postgres table rows are converted to a flat JSON document of column names as keys and row values as values. Using logical replication, reading can create a stream of changes in the table. When writing, the message's top level key/values are mapped to column names and values. 

## rethinkdb

The RethinkDB adaptor can read and write to RethinkDB databases.  Messages are converted to and from JSON documents by the adaptor. When reading from a RethinkDB cluster, it can be put into tail mode which, once initial data has been copied, allows it to generate a synchronizing stream of changes. 

## file

The file adaptor can read and write disk files, standard in/out or pipes. When writing, the adaptor writes a single JSON string generated from the Message contents. When reading, the adaptor assumes each line read is a JSON object, parses it and populates the Message with the result.

## transformer

Although listed as an adaptor, the Transformer is a special case of Adaptor for running JavaScript functions on messages. As such, it has its own section in the Wiki.

