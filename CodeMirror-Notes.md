## The ChangeObj

**Example:** changeObject is a JavaScript object of objects. 

    // An example of a changeObj.
    {
      "from":{"line":4,"ch":37,"xRel":1},
      "to":{"line":4,"ch":37,"xRel":1},
      "text":["l"],"removed":[""],
      "origin":"+input"
    }

**JavaScript Object:** 

    // Creation of a JavaScript Object
    var JSObj = {
      color:"green", // color property, note the coma
      shape:"circle" // shape property, not comma absense
    };

    // Access Properties
    console.log(JSObj.color); // "green" would be logged to console


**Notice:** changeObj has two layers of objects. To access the second layer...

    // From changeObj Example
    var inner_layer = changeObj.from.line; // inner_layer should be "4"



***
**CodeMirror Link:** http://codemirror.net/doc/manual.html 
