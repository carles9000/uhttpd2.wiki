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

| Tag           | Description |
| ------------- | ------------- |
| data-dialog   | Defines where the dialog div starts  |
| data-api      | API name (function that we will define in harbour)  |
| data-oninit   | Process to be executed when starting the dialog on the client  |
| data-live     | Control: the value and control can be manipulated from our backend in some process of the api  |
| data-onclick  | Control event: name of the api process that will be executed in the 'click' event of a control  |
| data-onchange | Control event: name of the api process that will be executed in the 'change' event   |
| data-upload   | Used in button. We will put the id of the "file" type button, in the case of using one |


Todos los ids de  los controles han de ir predefinidods por el id que define el dialogo mas un '-' 
Observad el ejemplo, como el id del dialogo se llama 'basic' y los ids de los controles empiezan por 'basic-'.

Al final de cada dialogo pondremos esta pequeña funcion UInitDialog( id ), en la que el id es el del dialogo. Esto inicializará el diálogo una vez cargado en el navegador

-------------

All the ids of the controls must be predefined by the id that defines the dialog plus a '-'
Observe the example, as the id of the dialog is called 'basic' and the ids of the controls start with 'basic-'

At the end of each dialog we'll put this little function InitDialog( id ), where the id is that of the dialog. This will initialize the dialog once loaded in the browser

```javascript
	<script>
	   $(document).ready( function(){ 
		UInitDialog("basic");
	   });
	</script>
```



