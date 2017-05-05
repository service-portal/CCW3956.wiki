# Using data & events across widgets

So far the incident workspace page only has one widget but this is the perfect time to think about sharing data and interactions between widgets. As soon as you add another widget to the page you will probably ask yourself one of these questions:

* How do I keep my widgets in sync when changing records or filters?
* How can my widgets share context?
* How do I maintain and persist state?

You can easily drop widgets onto a page and have them all do their own thing. A portal homepage is a good example of that. In this case, all the widgets on the page are ultimately going to react to a single table&filter or a selected record.

To share data between widgets you can use a custom javascript dependency or an angular provider called a service. In this lab you will create a toolbar widget, data service, and then use that data service across your widgets.

# Add a toolbar widget
1. Using STUDIO click Create Application File.
2. Select Service Portal -> Widget. Click Create.
3. On the widget editor click Create a new widget. Use the following values:  
 
   Widget name: **Workspace header**   
   Widget ID: **workspace_header**   

   Click **Submit**.

4. Edit the option schema with the following values:   
   Label: **Title**   
   Name: **title**   
   Type: **string**   
   
   Label: **Table**   
   Name: **table**   
   Default Value: **incident**   
   Type: **string**   

   Label: **Count expressions**   
   Name: **count_expressions**   
   Hint: **Label,query;Label,query;...**  
   Default Value: **Unassigned Incidents,assigned_toISEMPTY;New Incidents,state=1**   
   Type: **string**  

5. Click **Save**
6. Enter this for the HTML Template:
```html
<div class="workspace-header clearfix">
    <div class="pull-right">
      <div class="count" ng-repeat="counter in c.counters">
        {{counter.count}}
        <span class="count-label">{{::counter.label}}</span>
      </div>
    </div>
    <div class="h2">
      {{::c.options.title}}
    </div>
</div>
```
7. Enter this for CSS:
```css
$workspace-header-background: $gray-light !default;
$workspace-header-padding: 5px !default;

.workspace-header {
	background-color: $workspace-header-background;
  margin: 0px;
  margin-bottom: 5px;
  padding: $workspace-header-padding;
  
  @include border-top-radius(3px);
  @include border-bottom-radius(3px);
  
  
  .count {
  	font-size: 3rem;
    text-align: center;
    display: inline-block;
    margin-right: 20px;
    
    .count-label {
      font-size: 1.8rem;
    	display: block;
    }
  }
}
```
