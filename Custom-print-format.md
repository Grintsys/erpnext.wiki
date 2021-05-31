### **Confifguración del formato de impresión**
1. Buscar la lista de formatos de impresión y dar click en nuevo
1. Asignarle un nombre, doctype y módulo al que va a pertenecer
1. Marcar como formato personalizado
1. Seleccionar estándar como si

Los formatos de impresión se proporcionan en el lado del servidor utilizando el lenguaje de plantillas Jinja . Todos los formularios tienen acceso al objeto doc que contiene información sobre el documento que se está formateando. También puede acceder a utilidades comunes a través del módulo frappe. Para aprovechar el soporte al crear un formato de impresión basado en HTML, puede consultar el foro de la comunidad ERPNext o comenzar una nueva publicación para su consulta. Para el estilo, se proporciona Bootstrap CSS Framework y puede disfrutar de la gama completa de clases.

**# Ejemplo**

    
    <div class="row">
        <div class="col-md-3 text-right">Customer Name</div>
        <div class="col-md-9">{{ doc.customer_name }}</div>
    </div>
    <div class="row">
        <div class="col-md-3 text-right">Date</div>
        <div class="col-md-9">{{ doc.get_formatted("invoice_date") }}</div>
    </div>
    <table class="table table-bordered">
        <tbody>
            <tr>
                <th>Sr</th>
                <th>Item Name</th>
                <th>Description</th>
                <th class="text-right">Qty</th>
                <th class="text-right">Rate</th>
                <th class="text-right">Amount</th>
            </tr>
            {%- for row in doc.items -%}
            <tr>
                <td style="width: 3%;">{{ row.idx }}</td>
                <td style="width: 20%;">
                    {{ row.item_name }}
                    {% if row.item_code != row.item_name -%}
                    <br>Item Code: {{ row.item_code}}
                    {%- endif %}
                </td>
                <td style="width: 37%;">
                    <div style="border: 0px;">{{ row.description }}</div></td>
                <td style="width: 10%; text-align: right;">{{ row.qty }} {{ row.uom or row.stock_uom }}</td>
                <td style="width: 15%; text-align: right;">{{
                    row.get_formatted("rate", doc) }}</td>
                <td style="width: 15%; text-align: right;">{{
                    row.get_formatted("amount", doc) }}</td>
            </tr>
            {%- endfor -%}
        </tbody>
    </table>

**Tenga en cuenta que:**

Para obtener valores con formato de fecha y moneda, use, doc.get_formatted("fieldname")

Para cadenas traducibles, utilice {{ _("This string is translated") }}

Para acceder a elementos del doctype utilice doc.fieldname

### **Primeros pasos**

Declaraciones {% … %}

Expresiones {{…}}

Comentarios {#… #}

Declaraciones de línea #… ##

**Agrupar items en una tabla**

    <table class="table table-bordered table-condensed">
	<thead>
		<tr>
			<th width="40%">{{ _("Item") }}</th>
			<th width="30%" class="text-right">{{ _("Qty") }}</th>
			<th width="30%" class="text-right">{{ _("Price") }}</th>
			<th width="30%" class="text-right">{{ _("Amount") }}</th>
		</tr>
	</thead>
	<tbody>
	{% for group in doc.items | groupby("item_code") %}
    {% set group_count = group.list|length %}
    {% set count = 1 %}
    {% set item_desc = [] %}
        {% for item in group.list %}
            {% if count == 1 -%}
                {% set _ = item_desc.append(item.item_name) %}
            {%- endif %}
            {% set count = count + 1 %}
        {%- endfor %}
        <tr>
            <td style="width: 35%; text-align: left;">{{ group.grouper }} - {{ item_desc[0] }}</td>
            {% set tot_qty = group.list|sum(attribute='qty') %}
            {% set tot_amt = group.list|sum(attribute='net_amount') %}
            {% set avg_rate = tot_amt / tot_qty %}
            <td style="width: 15%; text-align: right;">{{ (tot_qty | round(2)|string).rstrip('0').rstrip('.') }} </td>
            <td style="width: 15%; text-align: right;">{{ "{:,.2f}".format(avg_rate) }} </td>
           <td style="width: 25%; text-align: right;">{{ "{:,.2f}".format(tot_amt) }}</td>
        </tr>
	{%- endfor %}
	</tbody>
    </table>

Para lograr esto solo debemos utilizar el attributo groupby y luego ingresar el fieldname por el cual desea agrupar sus items en la tabla como a continuación:

{% for group in doc.items | groupby("item_code") %}

La documentación completa la puede seguir en el siguiente enlace
[documentación jinja](https://jinja.palletsprojects.com/en/3.0.x/templates/) 
