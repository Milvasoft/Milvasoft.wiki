It contains models that you can use in the library or in your projects.

## Response Models

### BaseResponse

Base response model for API responses.

| Properties        | Description| Default Value |
| :-------------: |:-----:|:-----:|
| Success| Information of whether the request was successful. | `true` |
| Message| Message of response. | "Process Succesful!" |
| StatusCode| Http status code of response. | [MilvaStatusCodes](https://github.com/Milvasoft/Milvasoft/blob/master/Milvasoft.Helpers/Utils/MilvaStatusCodes.cs).Status200OK |

### ExceptionResponse

Response model that can be returned in error situations.

| Properties        | Description| 
| :-------------: |:-----:|
| Result| Result of request. |
| ErrorCodes| Error codes of request, if exists. |


### ObjectResponse

Response model for requests that return a object.

| Properties        | Description| 
| :-------------: |:-----:|
| Result| Result object. |


## File Models

### IFileDTO

Abstraction for file upload process.

| Properties        | Description| 
| :-------------: |:-----:|
| FileName| Name of file. |
| File| File object. |

### IFileEntity

Abstraction for file upload process.

| Properties        | Description| 
| :-------------: |:-----:|
| FileName| Name of file. |
| FilePath| Path of file. |


## InvalidString

The model used to control the blacklist with dependency injection of the attributes that perform string validation.

| Properties        | Description| 
| :-------------: |:-----:|
| Name| Name of invalid string. |
| Values| Invalid values. |

***

## OrderByProp

Model used to forward multiple sort requests from the client to the database.

| Properties        | Description| 
| :-------------: |:-----:|
| PropName| Determines order by Property name of entity. |
| Ascending| Determines order by ascending or descending. |
| Priority| Priority of order operation. Ex. first order by creation date then order by updated date. |

## PaginationDTO

Model for use in retrieving paging parameters from the client.

| Properties        | Description| 
| :-------------: |:-----:|
| DTOList| Items in page. |
| PageCount| Page count information. |
| TotalDataCount| Total data count of all pages. |
