# Columnas

### Definir un JSON para las columnas, el json lleva la misma estructura de un campo de cualquier Doctype comun y corriente.

### Ejemplo:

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

#DATA

### Para agregar registros se debe de hacer conforme estan estructuradas las columnas, cada registro lleva la estructura d un JSON, segun lo quiere ordenar.

### Para poder agregar jerarquias y que se vaya desplegando los registros se usa un campo llamado indent en donde entre mas bajo sea el numero, tiene una jerarquia mayor.

### Ejemplo:

