## Server 

Ejemplo sencillo de como crear el server y una ruta

_Example of how to create the server and a route_

```php
#define KEY_ESCAPE   27

function main()

	InitServer() 	
	
	while inkey(0)	!= KEY_ESCAPE
	end

retu nil 

function InitServer()		

	hb_threadStart( @WebServer() )
		
retu nil 


function WebServer()

	local oServer 	:= UHttpd2New()
	
	oServer:SetPort( 81 )
	
	//	Routing...				
		
		oServer:Route( 'basic', 'basic.html'	) 	

	//	----------------------------------------------  //

	IF ! oServer:Run()
	
		? "=> Server error:", oServer:cError

		RETU 1
	ENDIF
	
RETURN 0

```

## Html 
### Librerias/Libraries

```html
<!doctype html>
<html lang="en">
<head>

<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Basic</title>
<link rel="shortcut icon" type="image/png" href="files/uhttpd2/images/favicon.ico"/>

	<!-- Httpd2 environment -->

<link rel="stylesheet" href="https://code.jquery.com/ui/1.13.1/themes/base/jquery-ui.css">
<link rel="stylesheet" href="https://jqueryui.com/resources/demos/style.css">
<script src="https://code.jquery.com/jquery-3.6.0.js"></script>
<script src="https://code.jquery.com/ui/1.13.1/jquery-ui.js"></script>
		
<script src="files/uhttpd2/uhttpd2.js"></script>
<link href="files/uhttpd2/uhttpd2.css" rel="stylesheet" >

	<!-- ------------------ -->

</head>
```

### Ejemplo Cuerpo/Body example

Observa los diferentes tags y datas / Observe the different tags and data

```php
<body>

	<div id="basic" data-dialog  data-api="web_basic">
	  <label>Register</label>
	  <input id="basic-register" data-live value="" >
	  <button  id="basic-btn_search" data-onclick="exe_search" >Accept</button>
	  <button  id="basic-btn_clean"  data-onclick="exe_clean" >Clean</button>
	  <hr>
	  <div id="basic-info"></div>
	</div>

	<script>
	   $(document).ready( function(){ 
		UInitDialog("basic");
	   });
	</script>

</body>
```
## Backend Harbour 

Crearemos una funcion api con el mismo nombre que el tag data-api del html

We will create an api function with the same name as the data-api tag of the html

```php
function web_basic( oDom )

do case
	case oDom:GetProc() == 'exe_search'; Search( oDom )						
	case oDom:GetProc() == 'exe_clean' ; oDom:Set('info','' )
				
	otherwise 				
		oDom:SetError( "Proc don't defined => " + oDom:GetProc())
endcase
	
retu oDom:Send()	

// -------------------------------------------------- //

static function Search( oDom )

	local cSearch 	:= Val( oDom:Get( 'register' ) )
	local cInfo	:= ''
	
	USE ( 'data\test.dbf' ) shared new 
	
	DbGoto( cSearch )
	
		cInfo := field->first + '<br>' + field->last 

	oDom:Set( 'info', cInfo )		
	
retu nil

```
### Public functions server


| Function        | Description   |
| --------------- | ------------- |
| UGet( key )     | Retrieves the value of the key variable in method GET. If not specified, it returns an array with all the values.  | 
| UPost( key )    | Retrieves the value of the key variable in method POST. If not specified, it returns an array with all the values.  | 
| UCookie( cKey ) | Retrieves the value of the key variable in method COOKIE. If not specified, it returns an array with all the values.  | 
| UServer( key )  | Retrieves the value of the key variable in a set of variables of server. If not specified, it returns an array with all the values.  | 
| UFiles()        | Retrieves array of uploaded updated. Structure: - 'Content-type': MIME of the file - 'success'	: File upload t./.f. - 'error'		: message error  - 'filename' 	: Name of the file - 'ext' 		: File extension - 'size' 		: Size of the file - 'tmp_name' 	: Name of the temporary file located in /.tmp |
| UGetIp()        | Retieves IP value |
| ULoadHtml( cFileHtml, ... ) | From a function we can load an html page, preprocess its content and return it to the client. We can pass after the file name different variables. We can collect these variables from the html -> {{ pvalue(n) }} where n is the parameter number. We can pass a first parameter that is a hash and has a key named "name". We could retrieve this in this way: {{ pavalue(1)[ 'name' ] }}. The default html file will be in the project's \html folder, so if we want to load the \html\basic.html file, for example, we'll do ULoadHtml( 'basic.html' ) |
| USetCookie( cKey, cValue, nSecs ) | Generate a cookie |
| UGetCookie( cKey ) | Retrieves cookie value with name = key |
| SetDirFiles( cFileName ) | If we want a file to be accessible from the web, we will need to indicate it on the server using this function. If we want to enable a folder, we will specify route name |
| Route( cRoute, bAction ) | We define a route and what we want to do when it enters the server. If the second parameters is an html file it will load and display it. If the file has no extension, the server will check if it is a function and in that case it will execute it. | 
| UIsAjax() | Retrieves if the request is made via Ajax |
| UGetServer() | Retrieves server instance. Useful to retrieve and query values of server variables: cPathHtml, cPathLog, nTimeSession,... | 
| USetStatusCode(nStatusCode) | Set status code | 
| UAddHeader( cType, cValue ) | Set Header with type and value. Ex. UAddHeader("Content-Type", "application/json") |
| UGetHeader( type ) | Retieves header |
| URedirect(cURL, nCode) | Redirect to cUrl |
| UWrite( ... ) | Write to the web the different values | 
| UHtmlEncode(cString) | Encode web special characters | 
| UHtmlDecode( cString ) | Decode web special characters | 
| UUrlEncode(cString) | Encode url special characters | 


### Config Server


| Method/Prop.    | Description   |
| --------------- | ------------- |
| SetPort( nPort )| Where nPort is port. Default 80  |
| Route( cRoute, bAction )| Define route: cRoute is key of route, bAction html file or function |
| cSessionPath | Data. Default '/.sessions' |
| cSessionName | Data. Default USESSID |
| cSessionPrefix | Data. Default sess_ |
| cSessionSeed | Data. Password |
| nSessionExpired | Data. Default 3600 |
| nSessionTime | Data. Default 3600 | 
| nSessionLifeDays | Data. Days in server. Default 3 days. After collector will deleted session |
| nSessionGarbage | Data. Max files session. After, will be executed recollector | 
| lSessionCrypt | Data. Session encrypted. Default .F. |






```







