# Advanced use

## Spring MVC annotation support table

| annotation      | Annotation field        | support     | Action description                                           | Remark                                                       |
| --------------- | ----------------------- | ----------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| @RequestMapping | value/path              | support     | bind one or more urls                                        |                                                              |
| @RequestMapping | method                  | support     | Restricts the requested HTTP method type                     |                                                              |
| @RequestMapping | consumes                | not support | Restriction request Content-Type   must be included in this field, otherwise an exception will be thrown |                                                              |
| @RequestMapping | produces                | not support | Restriction request Accept must   correspond to this field, otherwise an exception will be thrown |                                                              |
| @GetMapping     | Same as @RequestMapping | support     | @RequestMapping + restrict method type to GET                |                                                              |
| @PostMapping    | Same as @RequestMapping | support     | @RequestMapping + restrict method type to POST               |                                                              |
| @PutMapping     | Same as @RequestMapping | support     | @RequestMapping + restrict method type to PUT                |                                                              |
| @DeleteMapping  | Same as @RequestMapping | support     | @RequestMapping + restrict method type to DELETE             |                                                              |
| @RequestBody    | none                    | support     | The decorated parameters can be mapped with the HTTP request Body under a   series of operations | After the plugin reads, it will splice the other parameters to the url,   and the request example is displayed in json format |
| @RequestParam   | value/name              | support     | Override parameter variable name                             |                                                              |
| @RequestParam   | required                | support     | Specifies whether it is required, the default is true        |                                                              |

## Annotation / Swagger annotation correspondence table
> This plug-in supports reading comments/annotation information to generate documents, because there are many Swagger users, considering the minimum cost of transformation, the annotations use the Swagger set, and the annotations define some tags by themselves. For details, see the table below !

| annotation        | Annotation field | Corresponding Notes                                          | Function description                                         | Remark                                                       |
| ----------------- | ---------------- | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| @Api              | tags             | #tags or @tags                                               | Interface group name                                         | The plugin uses this field information in two places (document file   name/Postman folder name for batch generation) |
| @Api              | description      | Uncommented tag parts are concatenated (with newlines) or @description | Interface Group Description                                  | The group description doesn't work, so I use it as a fallback for tags,   and use this field when there is no tags field. For the specific logic, see   the code (cn.gudqs7.plugins.docer.pojo.annotation.CommentInfo#getItemName) |
| @Api              | hidden           | #hidden or @hidden                                           | Hide all interfaces under this class                         | That is, skip all interfaces under this class and do not generate (but   this field will be ignored when you right-click directly on the class, after   all, it is all named by name, and it is unreasonable to ignore it! |
| @ApiOperation     | value            | Uncommented tag parts are joined together (newlines can be used) | Interface name (interface brief description)                 |                                                              |
| @ApiOperation     | notes            | #notes or @notes                                             | Detailed description of the interface                        |                                                              |
| @ApiOperation     | hidden           | #hidden or @hidden                                           | hide this interface                                          | That is, skip this interface and do not generate it (but this field will   be ignored when you right-click on the method, after all, it is named after   all, and it is unreasonable to ignore it! |
| @ApiOperation     | tags             | not support                                                  | Override the tags field of @Api on the Controller to group the interfaces | It is not supported for the time being, and there is no such requirement   for individuals. At present, the grouping logic is a group under a class,   which is placed under the same file, and different folders under different   packages. (Mainly, the current code logic needs to support big changes) |
| @ApiOperation     | other fields     | not support                                                  |                                                              |                                                              |
| @ApiParam         | name             | not support                                                  | Override variable name                                       | Swagger itself cannot change the MVC rules, it generally needs to be   matched with @RequestParam, and this plugin supports @RequestParam |
| @ApiParam         | value            | The non-tagKey=tagValue part after @param                    | field description                                            |                                                              |
| @ApiParam         | required         | @param xxx required                                          | Is the field required                                        | The default is required=false, it can be written as required=true, or it   can be written directly as required |
| @ApiParam         | example          | @param xxx example=yyy                                       | field example value, field default value                     |                                                              |
| @ApiParam         | hidden           | @param xxx hidden                                            | hide the field                                               | The writing method is the same as required, and the same is true for all   bool values. |
| @ApiModel         | value            | The non-tag part of the class comment (can wrap)             | class brief                                                  |                                                              |
| @ApiModel         | description      | not support                                                  | class description                                            | It is not supported for the time being, consider adding it later, it is   not very useful. |
| @ApiModelProperty | value            | The non-tag part of the field   comment (can wrap)           |                                                              |                                                              |
| @ApiModelProperty | notes            | #notes or @notes                                             |                                                              |                                                              |
| @ApiModelProperty | example          | #example or @example                                         |                                                              |                                                              |
| @ApiModelProperty | required         | #required or @required                                       |                                                              | The value is true or false. Since the default value is false, when you   want to specify true, you can omit the value and leave it blank, that is,   @required == @required true (this is true for all bool types) |
| @ApiModelProperty | hidden           | #hidden or @hidden                                           |                                                              | Ditto                                                        |
| @ApiModelProperty | name             | not support                                                  | Override field variable name                                 | It is not supported for the time being. Considering that there is no   inconsistent name style before and after (the front end has no right to   speak), let's do it for the time being! |
## more useful comments/annotations
> Although annotations are mentioned, more often, I add annotations to improve the documentation. After all, annotations are more intrusive and need to add dependent jars.

### Comments

#### @ or #, both are the same
> As you may have noticed, there are always two ways to write comments in the table above, but they are only different in prefixes.  
> When I parse in the code, both symbols will be judged and treated equally, so either way of writing is OK.  
> The reason for adding a `#` at the beginning is mainly considering that most students do not know (and I do not know) how to set custom comment tags to ensure that a certain rule in IDEA will not be processed with warnings. And `#` will not trigger this alarm rule!  

#### Comments or annotations? @important has the final say!

> Although you have annotations, I prefer to use annotations to generate documentation. In this case, you need to use this annotation to tell the plugin to use annotations and ignore annotations!  
> The reason for this design is that although I prefer annotations, I also know that most annotations are incomplete, while annotations are generally more complete; therefore, when designing priorities, if there are annotations, the information of annotations will be preferentially used;  
> So, we need a way to increase the priority of comments; at this point I thought of CSS `!important`, so I added this annotation.  
> The value of the comment is `true/false`, generally written as `#important`.  
> The supported positions of the annotation are as follows: on the class, on the field, on the method, and in the parameter (that is, the line `@param`, note that the comment of the parameter is in the format of `xx=xx`, which is different from the other three writing methods)  

#### Interfaces are not success or failure? Are there multiple states? Try @code!

> If your interface has multiple return status codes, it is usually an error code;  
> You can use `@code 50001 error message xxxx` to describe this state, if there are more than one, just write a few more lines!  

Please see an example:  
````java
/**
 * Add a new user
 *
 * @param createUserRequest user information
 * @return whether the operation was successful
 * #hiddenResponse totalCount
 * #code 10001 User nickname already exists
 * #code 10002 The user age range is invalid, that is, the user age must be a number between 0 and 200
 */
@PostMapping("/createUser")
public BaseResponse<Boolean> createUser(CreateUserRequest createUserRequest) {
    return BaseResponse.success();
}
````
The generated document is as shown in the figure below, and there will be an additional code meaning information table  
![tag-code-doc.png](imgs/tag-code-doc.png)

> Friendly reminder, this function is also supported by Swagger, please turn to the notes below to view it!  

#### A parameter field or return value field does not need to appear in this interface, but will appear in that interface, what should I do?

> Sometimes, some data transmission classes are reused by multiple interfaces, but a certain interface may not need a certain field (regardless of the input and output parameters), in this case, we can use `@hiddenRequest` and `@hiddenResponse` to exclude fields ;  
> Similarly, you can use `@onlyRequest` and `@onlyResponse` to specify only required fields.  
> The `request` suffix refers to the input parameter, and the `response` suffix refers to the output parameter.  
> Also, only one of exclusion and only includes can appear, otherwise the exclusion will take precedence and the other will not work.  
> Regarding the output parameters, the usage is relatively certain. After all, there is only one return value, which is the root object, and it is very convenient to specify fields; as in the previous example, I have hidden the `totalCount` paging-related output parameter, which is under the return type. A field; you can also use the `data.xxx` format to specify fields in a multi-level structure through `.`.  
> For the input parameters, the method I use is based on the parsing method of `Spring MVC`, that is, if all parameters are bound in `application/x-www-form-urlencoded` method, the component name and variable name in the form correspond;  
> And when the parameter is an object type, the field under it is the same as the component name in the form, not the variable name prefix with the parameter; as in the previous example, the variable `createUserRequest` is like this.  
> The total is written without the prefix of the parameter variable name.  
> This is not the same as `includeParameters, ignoreParameters` in the `@ApiOperationSupport` annotation defined by `knife4j`;  
> But don't worry, I have already processed it in the program. When using its annotations, just follow the writing method of `knife4j`, and the plug-in can still be recognized correctly.  

#### Use @json or @date to specify datetime format

> Both annotations have the same function, `@date` has higher priority;  
> This annotation can only be used on fields.  

Example:  
````java
/**
 * Start time (precision in days)
 * @json yyyy-MM-dd
 * @data yyyy-MM-dd
 */
private Date startTime;
````
The result of the generated document is as follows:  
````json
{
  "startTime": "2022-05-29"
}
````

> This annotation is based on `@JsonFormat` and `@DateTimeFormat` annotation field `pattern` evolved, so the annotation will also be recognized, when both exist, the annotation priority is high! (`@important` has no effect at this time)

#### Use @noResponse to cancel sample generation under Postman request.

> As the title, after adding a comment, the returned example will not be generated under the generated Postman request!  
> This annotation can be used on classes, methods, and methods with high priority (proximity principle).  


#### Use @guid and @random to control example value generation

> You can specify an example value as a GUID with `@guid`;  
> Use `@random` to specify that the generation of the string example value is random (when there is a field description, it is not random, and the annotation can be specified as random at this time, when there is no field description, the default is random);  
> These two annotations only apply to fields of type string;  
> This annotation can be used, on method parameters, on fields.  


### Notes

#### @ApiResponse and @ApiResponses corresponding to @code

- `code` and `message` of `@ApiResponse` correspond to Code and meaning respectively
- `@ApiResponses` is used to contain multiple `@ApiResponse`


#### @ApiOperationSupport for @onlyRequest/@hiddenRequest

- Note that this annotation is only owned by `knife4j`.
- As mentioned above, `knife4j` is written with parameter variables as a prefix, which is different from my comment, please don't confuse the two!
- `knife4j` only supports input parameters, not output parameters, and my annotations support both. You can use annotations to set output parameters on the basis of annotations, which will take effect. (this applies to the vast majority of more comments)

#### @JsonFormat and @DateTimeFormat for @json/@date

- The `pattern` field value of `@JsonFormat` corresponds to the annotation `@json`.
- The `pattern` field value of `@DateTimeFormat` corresponds to the annotation `@date`.

#### Hibernate validator partial annotation support

- `@NotNull / @NotEmpty / @NotBlank`: Fields or parameters that contain any of these three annotations, whether they are required or not, will be set to true.
- `@Length`: When this annotation is included, its field `max / min` specifies the maximum and minimum character lengths, and other reference information columns will have corresponding descriptions.
- `@Range / @Min / @Max`: The range of numbers is specified, and other reference information columns will have corresponding descriptions.

> The above Hibernate validator annotations are supported on parameters or fields.


## More functions than document generation

### Export to Postman

Right-click directly on the project (or a directory/a class/multiple selections are also available), and then click the `Export Api Interface to Postman` button, as shown below  
![img.png](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/gen-doc-batch.png)  
The generated result file has `xxx.postman_collection.json` in the postman directory under the document and directory (usually project path/api-doc), and then select this file in the Postman import interface.  

> There are two modes for exporting to Postman
- Offline mode, generate files to the postman directory.  
- Online mode, specify Postman's Api Key through the configuration file, which can be generated directly into your workspace through the api (but you cannot control which workspace is generated, and the Api provided by Postman is not perfect.)

> In addition, when only one class is selected and right-clicked, a new Collection will be generated based on this class as the identifier (by default, the project name or specified in the configuration file);    
> The advantage of this is that the original Collection will not be overwritten by debugging a class.

### Use Search Everywhere to search by url and quickly jump to the interface definition

Double-click `Shift` to enter `Search Everywhere` and switch to Api, or use the shortcut keys `Ctrl + \ ` or `Ctrl + Alt + N` to enter the interface as shown below.    
At this point you can search and jump to the interface by url or interface description.  

![img.png](https://github.com/docer-savior/docer-savior-idea-plugin/raw/master/parts/imgs/search-everywhere-api.png)

### Quickly generate all set/get methods of entity class using smart context or suffix

> The following shows how to use the suffix, but the effect obtained by using the smart context is similar, but I personally think that the suffix is more efficient!

The following demo uses the base class  
```java

import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
class Foo {

    private Integer testInt;

    private Long testLong;

    private Float testFloat;

    private Double testDouble;

    private Boolean testBoolean;

}
```

#### generate set
```java
public void usage01() {
    // Usage 1, generate all set methods, with default values, via postfix
    Foo foo = new Foo();
    // Uncomment below, cursor after allset, press Tab
//        foo.allset
    // You can get the following result, and foo.allset will disappear automatically
    foo.setTestInt(0);
    foo.setTestLong(0L);
    foo.setTestFloat(0f);
    foo.setTestDouble(0D);
    foo.setTestBoolean(false);
}
```

#### generate get
```java
public void usage03() {
    // Usage 3, generate all get methods, via postfix
    Foo foo = new Foo();
    // Uncomment below, cursor after allget, press Tab
//        foo.allget
    // You can get the following result, and foo.allget will disappear automatically
    Integer testInt = foo.getTestInt();
    Long testLong = foo.getTestLong();
    Float testFloat = foo.getTestFloat();
    Double testDouble = foo.getTestDouble();
    Boolean testBoolean = foo.getTestBoolean();
}
```


### Lombok's @Builder quickly generates call chains for all assignment methods

```java
public void usage04() {
    // Usage 4, generate all set methods, via builder, via postfix
    // Uncomment below, cursor after allbuilder, press Tab
//        Foo.builder().allbuilder
    // The following result can be obtained
    Foo foo = Foo.builder()
            .testInt(0)
            .testLong(0L)
            .testFloat(0f)
            .testDouble(0D)
            .testBoolean(false)
            .build();
}
```

### Generate all set methods according to a piece of b.setXxx(a.getXxx()) method code with source object (a) target object (b) to quickly realize object conversion

```java
public void usage05() {
    // Usage 5, assign the data of src to dest, which is often used to convert two different classes directly (the field names need to be the same), through postfix
    Foo src = new Foo();
    Foo dest = new Foo();
    // Uncomment below, cursor after convert, press Tab
//        dest.setTestInt(src.getTestInt());.convert
    // The following result can be obtained
    dest.setTestInt(src.getTestInt());
    dest.setTestLong(src.getTestLong());
    dest.setTestFloat(src.getTestFloat());
    dest.setTestDouble(src.getTestDouble());
    dest.setTestBoolean(src.getTestBoolean());
}
```

### According to a method declaration whose input parameter is the source object (a) and the return value is the target object (b), an object conversion method is generated

```java
public Foo usage09(Foo src) {
    // Usage 9 By triggering Show Context Actions on the method name, a shortcut key (like Alt + Enter or right-click menu selection)
    //  You can see Generate Convert, select it to generate the content in the comments below (excluding return null;)
//        Foo foo = new Foo();
//        foo.setTestInt(src.getTestInt());
//        foo.setTestLong(src.getTestLong());
//        foo.setTestFloat(src.getTestFloat());
//        foo.setTestDouble(src.getTestDouble());
//        foo.setTestBoolean(src.getTestBoolean());
//        return foo;
    return null;
}
```

> The above code is under `cn.gudqs.example.genset.GenerateSetterAndGetterUsage` of [example code block](https://github.com/docer-savior/docer-savior-plugin-usage-examples).  
> Welcome to the Clone experience.