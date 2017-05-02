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

For more field types, or if your widget options require ui-policy or client scripts, you can create a table that extends sp_instance and use any field type in the ServiceNow platform.You will see an example of this towards the end of this lab.

**Create a card list widget**

1. From Studio, Click **Create Application File** and type Widget in the filter. Select Widget and click Create.

![Create new](https://github.com/service-portal/CCW3956/blob/master/images/Screen%20Shot%202017-05-02%20at%209.46.31%20AM.png)

2. Create a new widget with the following values:
 Name: CardListSimple
 ID : card_list_simple
![Add a widget](https://github.com/service-portal/CCW3956/blob/master/images/Screen%20Shot%202017-04-26%20at%208.35.42%20PM.png)

3. Click Submit