Create a JavaScript file with below code

```
var myarray = [];
exports.listener = function(eobj) {  

	if(eobj.type == "SequenceExpression"){
		//do something with SequenceExpression
	}else if(eobj.type == "Identifier"){
		//do something with Identifier
	}else if(eobj.type == "MemberExpression"){
		//do something with MemberExpression
	}else if(eobj.type == "AssignmentExpression"){
		//do something with AssignmentExpression
	}
	return eobj;
};
```

While calling the command line pass this file as argument

```
           node smartlexer.js <source file> <emit listener js file>
```

Example command line

```
           node smartlexer.js myfile.c EmitListener.js
```
