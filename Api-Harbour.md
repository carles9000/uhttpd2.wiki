## Html example

```html 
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

## Api 

Crearemos una función con el nombre la api que hemos definido en el html, en este caso ‘web_basic’. En esta api definiremos los 2 procesos que queremos controlar del diálogo html: exe_search y exe_clean.


Cuando se ejecute una Api se le enviará un objeto oDom que lo utilizaremos para recuperar y manipular el Dom de nuestra página web. La api siempre ejecutará al final oDom:Send() que será la respuesta que devolvamos a nuestra página desde nuestro servidor. 


Conceptualmente el servidor recibe una petición, procesa datos y envia los datos y manipulación del dom

-----------

We will create a function with the name of the api that we have defined in the html, in this case 'web_basic'. In this api we will define the 2 processes that we want to control from the html dialog: exe_search and exe_clean.


When an API is executed, it will be sent an oDom object that we will use to retrieve and manipulate the Dom of our web page. The api will always execute oDom:Send() at the end, which will be the response that we return to our page from our server.


Conceptually the server receives a request, processes data and sends the data and manipulation of the dom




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

## Class oDom

Estos son los diferentes métodos del objeto oDom que nos ayudará a manipular el Dom de nuestra pagina web

These are the different methods of the oDom object that will help us to manipulate the Dom of our web page


| Method                  | Description   |
| ----------------------- | ------------- |
| GetProc()               | Name of the process specified in the html with an event management tag. In our case we have defined 2 processes: exe_search and exe_clean  |
| Set( id, value )        | We set in the DOM the value of the id with value  |
| Get( id )               | Getter of the value of a Dom id  |
| GetAll()                | Retrieves array of all values from dom. (Allways selector with data-live tag) |
| Files()                 | Retrieves array values of uploaded files |
| Enable( id )            | Activate control id  |
| Disable( id )           | Desactiva control id  |
| Visibility( id, value ) | Show/Hide control. Value == logic value o ‘toggle’  |
| Focus( id )             | Focus control id |
| SetAlert( msg )         | Show alert message | 
| SetError( msg )         | Show error message | 
| SetJS( func, uData )    | Execute javascript function with uData parameters |
| Send()                  | Last function. Send all methods to client |


 


