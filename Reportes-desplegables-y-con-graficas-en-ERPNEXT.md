# Columnas

### Definir un JSON para las columnas, el json lleva la misma estructura de un campo de cualquier Doctype comun y corriente.

### Ejemplo:
```
columns = [
	{
		"fieldname": "movement_type",
		"fieldtype": "Data",
		"label": "Movement Type",
	},
	{
		"fieldname": "date",
		"fieldtype": "date",
		"label": "Date"
	},
	{
		"fieldname": "item",
		"fieldtype": "Data",
		"label": "Item",
	},
	{
		"fieldname": "quantity",
		"fieldtype": "Int",
		"label": "Quantity",
	}
]
```
# DATA

### Para agregar registros se debe de hacer conforme estan estructuradas las columnas, cada registro lleva la estructura d un JSON, segun lo quiere ordenar.

### Para poder agregar jerarquias y que se vaya desplegando los registros se usa un campo llamado indent en donde entre mas bajo sea el numero, tiene una jerarquia mayor.

### Ejemplo:
```
data : [
	{'indent': 0.0, 'movement_type': 'Requisiciones'},
	{'indent': 1.0, 'date': datetime.date(2020, 4, 1), 'movement_type': 'INV-REQ-2020-00001'},
	{'item': 'Antitetanica ', 'indent': 2.0, 'date': datetime.date(2020, 4, 1), 'quantity': 2, 	'movement_type': 'INV-REQ-2020-00001'},
	{'item': 'Atropina', 'indent': 2.0, 'date': datetime.date(2020, 4, 1), 'quantity': 1, 	'movement_type': 'INV-REQ-2020-00001'},
	{'item': 'Andilisyn Simple', 'indent': 2.0, 'date': datetime.date(2020, 4, 1), 'quantity': 3, 	'movement_type': 'INV-REQ-2020-00001'},
	{'indent': 1.0, 'date': datetime.date(2020, 4, 2), 'movement_type': 'INV-REQ-2020-00002'},
	{'item': 'Andilisyn Simple', 'indent': 2.0, 'date': datetime.date(2020, 4, 2), 'quantity': 1, 	'movement_type': 'INV-REQ-2020-00002'},
	{'item': 'Antitetanica ', 'indent': 2.0, 'date': datetime.date(2020, 4, 2), 'quantity': 3, 	'movement_type': 'INV-REQ-2020-00002'},
	{},
	{'indent': 0.0, 'movement_type': 'Retorno de Requisiciones'},
	{'indent': 1.0, 'date': datetime.date(2020, 4, 1), 'movement_type': 'RET-INV-REQ-2020-	00001'}, {'item': 'Atropina', 'indent': 2.0, 'date': datetime.date(2020, 4, 1), 'quantity': 1, 	'movement_type': 'RET-INV-REQ-2020-00001'},
	{'item': 'Andilisyn Simple', 'indent': 2.0, 'date': datetime.date(2020, 4, 1), 'quantity': 1, 	'movement_type': 'RET-INV-REQ-2020-00001'},
	{'item': 'Antitetanica ', 'indent': 2.0, 'date': datetime.date(2020, 4, 1), 'quantity': 2, 	'movement_type': 'RET-INV-REQ-2020-00001'},
	{},
	{'indent': 0.0, 'movement_type': 'Honorarios Medicos'},
	{'item': 'Honorario medico victor rapalo', 'indent': 1.0, 'date': datetime.date(2020, 4, 2), 	'quantity': 1, 'movement_type': 'AS-MH-2020-00001'}
]
```
### Este ejemplo dibuja la tabla siguiente:
![](https://gersonc.neocities.org/Image%20ERPNEXT/1.png)

# Message

### Este campo solo es en caso de mostrar un mensaje en una tabla, el campo puede quedar sin ningun valor a la hora de declararlo, no hay problema alguno con eso.

### Ejemplo:
```
message : None
```
# Chart

### Esta variable contiene un arreglo con el cual se pueden dibujar multiples graficas, ya sea de barras, lineales, de pastel entre otros.

### Ejemplo grafica de barras con un solo valor por label:
```
chart : {
	'data': {
			'labels': ['Requisiciones', 'Retorno de requisiciones', 'Honorarios Medicos'],
			'datasets': [
				{
					'values': [2, 1, 1]
				}
			]
	},
	'type': 'bar'
}
```
### Dibuja la siguiente grafica:
![](https://gersonc.neocities.org/Image%20ERPNEXT/2.png)

### Ejemplo grafico de barras con mas de un valor por label:
```
chart = {
	'data': {
		'labels': [2020-04-01,  2020-04-02],
		'datasets': [
				{
					'values': [1, 1],
					'name':  'Requisiciones'
				},
				{
					'values': [1, 0],
					'name': 'Retorno de requisiciones'
				},
				{
					'values': [0, 1],
					'name': 'Honorarios Medicos'}
		]
	},
	'type': 'bar',
}
```
### Dibuja el siguiente grafico:
![](https://gersonc.neocities.org/Image%20ERPNEXT/3.png)

### Ejemplo grafico de lineas con mas de un valor por label:
```
chart = {
	'data': {
		'labels': [2020-04-01,  2020-04-02],
		'datasets': [
				{
					'values': [1, 1],
					'name':  'Requisiciones'
				},
				{
					'values': [1, 0],
					'name': 'Retorno de requisiciones'
				},
				{
					'values': [0, 1],
					'name': 'Honorarios Medicos'}
		]
	},
	'type': 'line',
}
```
### Dibuja el siguiente grafico:
![](https://gersonc.neocities.org/Image%20ERPNEXT/4.png)

### Ejemplo de grafico de pastel:
```
chart ={
	'data': {
		'labels': ['Requisiciones', 'Retorno de requisciones', 'Honorarios Medicos', 'Avances', 			'Retorno de avances'],
		'datasets': [
				{
					'values': [6785.0, 1995.0, 1500.0, 1500.0, 800.0]
				}
		]
	},
	'type': 'pie'
}
```
### Esto dibuja la siguiente grafica:
![](https://gersonc.neocities.org/Image%20ERPNEXT/5.png)
