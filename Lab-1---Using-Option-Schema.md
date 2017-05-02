This lab starts out with a quick introduction to Widget Options. The Widget’s Options Schema is a way to define configuration options (or parameters) that your widget can accept. For example, the cool clock widget has two options defined, a timezone and second hand color. Whenever you use an instance of the cool clock widget, you can specify values for both of those options.

The options schema supports the following field types:

* String
* Boolean
* Integer
* Reference
* Choice
* Field_list (depends on table)
* Field_name (depends on table)
* Glide_list

For more field types, or if your widget options require uipolicy or client scripts, you can create a table that extends sp_instance and use any field type in the ServiceNow platform.You will see an example of this towards the end of this lab.

**Create a card list widget**

1. From Studio, Click Create Application Fileand type Widgetin the filter. Select Widget and click Create.

2. Create a new widget with the following values:
 Name: CardListSimple
 ID : card_list_simple

3. Click Submit