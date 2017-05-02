# Providing an empty state

When you dropped the card list widget onto the page using the designer it was nothing more than a box with an outline. Even editing the instance options only slightly revealed what the widget does. When practical, your widgets should provide an empty state and tip users off about how to proceed and what it will look like when it has data.

Using the Demo data field on a widget is good for previewing a widget in the widget editor but won’t work in the designer. This is because the demo data is overwritten as soon as there is an instance record. Here are a couple of ways you can provide an empty state for a good experience in the designer.   
# Show a default title
1. From STUDIO, Open the Card List widget.   
2. Add the following code to the client controller:   
