A model is a class with .cs (for C#) as an extension having both properties and methods. Models are used to set or get the data. If your application does not have data, then there is no need for a model. If your application has data, then you need a model. <a href="https://dotnettutorials.net/lesson/model-asp-net-core-mvc/"><b>For more.<b></a><br>
## 1.Repsonse
### 1.1 Base Response
Base response model for API responses.
| Properties        | Description| Default Value |
| :-------------: |:-----:|:-----:|
| Success| "Information of whether the request was successful." | `true` |
| Message| "Message of response." | `"Process Succesful!"`|
| StatusCode| "Http status code of response." |`MilvaStatusCodes.Status200OK`|

If request is success: `Success = true`.
If request is fail: `Success = false`. 

### 1.2 Exception Response
Model of Exception.
| Properties        | Description| 
| :-------------: |:-----:|
| Result| "Result of request." |
| ErrorCodes| "Error codes of request, if exists." |
### 1.3 Object Response
Response model for requests that return a object.
| Properties        | Description| 
| :-------------: |:-----:|
| Result| "Result object." |

***

## 2. Communication Model
Standart communication model. <br>
For example, it can be used when you have two APIs communicating in a project and these APIs often need the same key when communicating.
| Properties        | Description| 
| :-------------: |:-----:|
| TransmittedModel| "Model transmitted during communication." |
| TransmittedId| "Key that must always be transmitted during communication." |

***

## 3. IFile DTO
Abstraction for multiple file upload process.
| Properties        | Description| 
| :-------------: |:-----:|
| FileName| "Name of file." |
| File| "File." |

***

## 4. IFile Entity
Abstraction for multiple file upload process.
| Properties        | Description| 
| :-------------: |:-----:|
| FileName| "Name of file." |
| FilePath| "Path of file." |

***

## 5. Invalid String
Invalid strings for prevent hacking or someting.
| Properties        | Description| 
| :-------------: |:-----:|
| Name| "Name of invalid string." |
| Values| "Invalid values." |

***

## 6. Order by Properties
Order by properties for multiple ordey by in database.
| Properties        | Description| 
| :-------------: |:-----:|
| PropName| "Determines order by Property name of entity." |
| Ascending| "Determines order by ascending or descending." |
| Priority| "Priority of order operation. Ex. first order by creation date then order by updated date." |

***

## 7. Pagination DTO
Stores pagination information.
| Properties        | Description| 
| :-------------: |:-----:|
| DTOList| "Items in page." |
| PageCount| "Page count information." |
| TotalDataCount| "Total data count of all pages." |

***
***
