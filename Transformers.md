Transformers are specialized adaptors which feed incoming messages into a JavaScript script. The simplest example of a Transformer script is this:

```javascript
module.exports = function(msg) {
    return msg;
};
```

In this, the `msg` is returned unmodified for continued processing. [[Messages]] have a number of fields which represent the data being carried in the message, the operation the data is a associated with, the namespace which the data belongs to and a timestamp for then it was ingested into the Transporter.