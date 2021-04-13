### 1. Go to the handler.py file of the frappe app
frappe-bench/apps/frappe/frappe/handler.py

### 2. Find and edit the lines of code of the functions def is_whitelisted (method)
```
def is_whitelisted(method):
	# check if whitelisted
	if frappe.session['user'] == 'Guest':
		if (method not in frappe.guest_methods):
			frappe.msgprint(_("Not permitted"))
			raise frappe.PermissionError('Not Allowed, {0}'.format(method))

		if method not in frappe.xss_safe_methods:
			# strictly sanitize form_dict
			# escapes html characters like <> except for predefined tags like a, b, ul etc.
			for key, value in frappe.form_dict.items():
				if isinstance(value, string_types):
					frappe.form_dict[key] = frappe.utils.sanitize_html(value)

	else:
	      if not method in frappe.whitelisted:
		frappe.msgprint(_("Not permitted"))
		raise frappe.PermissionError('Not Allowed, {0}'.format(method))
```
### 2. Replace by

```
def is_whitelisted(method):
	# check if whitelisted
	if frappe.session['user'] == 'Guest':
		if (method not in frappe.guest_methods):
			frappe.msgprint(_("Not permitted"))
			raise frappe.PermissionError('Not Allowed, {0}'.format(method))

		if method not in frappe.xss_safe_methods:
			# strictly sanitize form_dict
			# escapes html characters like <> except for predefined tags like a, b, ul etc.
			for key, value in frappe.form_dict.items():
				if isinstance(value, string_types):
					frappe.form_dict[key] = frappe.utils.sanitize_html(value)

	# else:
	# 	if not method in frappe.whitelisted:
	# 		frappe.msgprint(_("Not permitted"))
	# 		raise frappe.PermissionError('Not Allowed, {0}'.format(method))
```