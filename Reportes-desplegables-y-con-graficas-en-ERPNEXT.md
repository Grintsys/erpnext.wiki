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

# DATA

### Para agregar registros se debe de hacer conforme estan estructuradas las columnas, cada registro lleva la estructura d un JSON, segun lo quiere ordenar.

### Para poder agregar jerarquias y que se vaya desplegando los registros se usa un campo llamado indent en donde entre mas bajo sea el numero, tiene una jerarquia mayor.

### Ejemplo:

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
