### 1. Create dashboard file

In the address of the doctype create a python file with the name of the doctype followed by the word dashboard, for example

```
patient_statement_dashboard.py
```

### 2.Example of code in the file

A function called get_date is created where the properties that this file returns are detailed, in which the dasboardh is configured for the doctype

```
from __future__ import unicode_literals
from frappe import _

def get_data():
	return {
		'heatmap': True,
		'heatmap_message': _('This is based on the Time Sheets created against this project'),
		'fieldname': 'patient_statement',
		'transactions': [
			{
				'label': _('History'),
				'items': ['Inventory Requisition', 'Return of inventory requisition', 'Advance Statement', 'Medical 
                                           Honorarium', 'Account Statement Payment', 'Sales Invoice']
			},
                 ]
         }
```

### It is shown as follows:
![](https://gersonc.neocities.org/Image%20ERPNEXT/example_dashboard.png)