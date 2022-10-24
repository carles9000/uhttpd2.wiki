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

