# Getting started with custom sp_instance extension tables

Widgets like the card list are rarely useful with such basic configuration. A list (whether cards or tables) usually has many requirements depending on the kind of data you want to show. For instance, it can be tedious and arcane to type in a list of fields to show on each card. What if your widget has options that only apply under certain circumstances? In this section, you will learn how to create an sp_instance extension table that allows for more types of options and configurability of your widgets. 
To give a fair comparison, we will create a similar widget. But when you configure this widget you will be able to pick a pre-built view for the list of fields on your cards. If you already have a VTB card layout, you could just re-use it like this:

![VTB view](https://github.com/service-portal/CCW3956/blob/master/images/Screen%20Shot%202017-04-30%20at%206.56.24%20AM.png)


# Create a table that extends sp_instance_table
1. Using STUDIO click Create Application File.

![create application file](https://github.com/service-portal/CCW3956/blob/master/images/Screen%20Shot%202017-05-02%20at%209.46.31%20AM.png)

2. Select: **Data Model**- > **Table**. Click **Create**.
3. Create the table with the following values:

    Label: **Card List Instance**
    Name: [automatically created]
    Extends table: **Instance with Table**
    Create Module: **false**

4. Click Submit

# Create a script include to help build a reference qualifier
1. Using STUDIO click Create Application File.

![create application file](https://github.com/service-portal/CCW3956/blob/master/images/Screen%20Shot%202017-05-02%20at%209.46.31%20AM.png)

2. Select: **Server Development** -> Script Include. Click **Create**.

3. Use the following values for the script include:

    Name: **ListViewHelper**

    Script: 
```javascript
    var ListViewHelper = Class.create();
    ListViewHelper.prototype = {
        initialize: function() {
        },
        getViewsForList: function(table) {
		var views = [];
		var gr = new GlideRecord("sys_ui_list");
		gr.addEncodedQuery("viewNOT LIKErpt^sys_userISEMPTY");
		gr.addQuery("name", table);
		gr.query();
		while(gr.next()) {
			var view = gr.getValue("view");
			if (views.indexOf(view) == -1) {
				views.push(view);
			}
		}
		return views.join(",");
	},

    type: 'ListViewHelper'
    };
```
4. Click Submit.

# Create a reference field to select a view

1. Using STUDIO click on the table **Card List Instance**
(If you don’t see a place to add a new column, close the tab and open the Card List Instance table again)

2. Add a new column

        Type: **Reference**
        Column Label: **View** 
        Column Name: **view** 
        Reference: **UI View** (sys_ui_view) 
        Display: **checked**

3. Right click the header and select **Save**.
4. Near the bottom of the form, under Related Links, click **Advanced view**
