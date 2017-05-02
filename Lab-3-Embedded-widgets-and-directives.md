As your widgets become more complex you will want to break them up into smaller manageable components. Those components could then be reused elsewhere or just help define the connections between parts of your application.
# Move the card template to a directive
We can separate the card from the card list by moving the card template to a directive.   
1. Open the widget Card List in the platform UI by going to [instance]/sp_widget_list.do  
2. Scroll down to the bottom of the widget find the related list Angular Providers  
3.Click **New**  
4. Use the following values for the new Angular Provider:  
  Type: **Directive**  
  Name: **card**
