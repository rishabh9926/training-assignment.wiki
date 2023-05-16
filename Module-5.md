# JSON
* JSON or JavaScript Object Notation is quite a popular data exchange format commonly used for transmitting data between a server and a web application, or between different components of an application.

* JSON is a File format. JSON is a language-independent data format. It was derived from JavaScript, but many modern programming languages include code to generate and parse JSON-format data.
* A JSON object is a collection of key-value pairs, where the keys are strings and the values can be strings, numbers, booleans, arrays, or other JSON objects.
```
{
  "name": "Rishabh Makhar",
  "age": 21,
  "isStudent": false,
  "hobbies": ["reading", "playing guitar", "hiking"],
  "address": {
    "street": "-----",
    "city": "indore",
    "country": "India"
  }
}
```
# JOLT-JSON language for transform:
An open-source JSON to JSON transformation library written in Java developed by Bazaarvoice.
* Provides a set of transforms, that can be "chained" together to form the overall JSON to JSON transform.
* Jolt operates on a JSON object, which is represented as a Java Map. The transformation specifications, also known as "Jolt specs", are written in JSON format and describe how the input JSON object should be transformed into the desired output JSON object.
* It provides a simple way to convert JSON data into a new structure by specifying a set of transformation rules in JSON format.

# JOLT Transformation:
Jolt transformations work by defining a set of transformation rules, called "specs," which describe how input JSON should be transformed into the desired output JSON structure. These specs are defined in a separate JSON document and are applied to the input JSON using the Jolt library.
* Jolt transformations take an input JSON document and apply a set of transformation rules to produce an output JSON document. The transformation can modify the structure, content, or format of the JSON data.
*  Jolt does not handle other data formats like XML or CSV.
## Advantages of JOLT:
* Lightweight and Efficient.
* Declarative Transformation Specification.
* Integration with Java Ecosystem.
## Disadvantages of JOLT:
* Jolt is limited to JSON-to-JSON transformations and does not support other data formats like XML or CSV.
* Based on straightforward syntax, mastering its full potential may require some learning and experimentation.
* Jolt's error handling capabilities are somewhat limited.
## Alternatives to Jolt:
1. JSONata: JSONata is a lightweight query and transformation language specifically designed for JSON data. 
2. JSONPath: JSONPath is a query language for JSON that allows you to specify paths to access and manipulate JSON data.
3. Apache NiFi: Apache NiFi is a data integration and processing framework that includes powerful JSON transformation capabilities. 

## Operations In JOLT:
there are set of operations, also known as "specs," that can be used to perform transformations on JSON data. These operations define how input JSON should be transformed into the desired output JSON structure. Here are some commonly used operations in Jolt:
1. shift
2. default
3. remove
4. sort
5. cardinality
6. modify-default-beta
7. modify-overwrite-beta

### Shift:
The shift operation is the most commonly used operation in Jolt. It allows you to map and restructure JSON data from one form to another. It uses a set of transformation rules defined in a "shift spec" to specify the desired output structure. The shift operation supports various transformation patterns like renaming fields, extracting values, aggregating data, and more.
#### Input
```
{ 
  "client": { 
    "name": "Rishabh Makhar", 
    "email": "makhar@email.com", 
    "birthDate": "01/06/1997", 
    "address": "--colony indore",
    "country": "india",
    "number": "00000000000"
  } 
}
```
#### spec-
```
[
  {
    "operation": "shift",
    "spec": {
      "client": {
        "name": "customer.fullName",
        "birthDate": "customer.birthDate",
        "address": "customer.address.street",
        "country": "customer.address.country",
        "number": ["customer.phoneNumber", "customer.mobileNumber"]
      }
    }
  }
]
```
#### Explaination:
Through the "." (dot) notation, we are able to define levels in the new JSON that we want to create. With "name":"customer.fullName" we take the value of the field name and throw it into the field fullName inside of the object customer, and in "address":"customer.address.street" we take the value of the field address and throw it into the field street inside of the object address which will also be contained in the object costumer.
#### Output
```
{
  "customer" : {
    "fullName" : "Rishabh Makhar",
    "birthDate" : "01/06/1997",
    "address" : {
      "street" : "--colony indore",
      "country" : "india"
    },
    "phoneNumber" : "0000000000",
    "mobileNumber" : "0000000000"
  }
}
```
