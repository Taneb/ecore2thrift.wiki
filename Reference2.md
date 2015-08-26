The examples in this document are written in [Emfatic](https://www.eclipse.org/emfatic/),
a language designed to be compiled into [EMF's ECore](https://eclipse.org/modeling/emf/).

```
@thrift(javans="namespace")  
package package_name;
```

Generates a Thrift file with the Java namespace set to *namespace*.  
Something of this form should be at the start of every `.emf` file that will be
used with Ecore2Thrift.

```
class StructName {  
  attr String field1;  
  @doc(optional="true")  
  attr int field2;  
}
```

Generates a struct or an exception with name *StructName* and the fields
*field1* of type `string`, and *field2* of type `i32`.

```
class AnotherStruct {  
  attr StructName aStruct;  
  val int[*] someNumbers;  
}
```

Generates a struct or an exception with name *AnotherStruct* and the fields
*aStruct* of type `StructName` and *someNumbers* of type `list<int>`.

Note that Ecore2Thrift decides whether to generate a struct or an exception
depending on ahow it is used elsewhere in the specification.

```
class MyService {  
  op void anOperation(  
    int parameter1,  
    AnotherStruct parameter2  
  ) throws AnException, AnotherException;  
  op int anotherOperation(  
    @doc(optional="true") String stringParameter  
  );  
  op StructName[*] getStructs();  
}
```

Generates a service named *MyService*, with three operations:

* *anOperatorion*, which has no return value and two parameters, *parameter1* of
type`int` and *parameter2* of type `AnotherStruct`, and may throw the
*AnException* or *AnotherException* exceptions.
* *anotherOperation*, which returns an *int* and has one optional paramter,
*stringParamter* of type `string`.
* *getStructs*, which has no parameters and has the return type
`list<StructName>`
