When working a little with draw.io, it turns out that a lot of the elements are actually the same element, but they are different styled. To prove my point do the following: 

 * Add some different element on to the canvas
 * Select an element, and hit the _Edit style_ button from the _Style_ tab of the _Format Panel_ on the right. (If it is not visible, press <kbd>Ctrl+Shift+P</kbd>)
 * Copy the style
 * Select and open another element, and paste the style into this, and watch it transform

In other words, it seems like most elements adhere to the style, and can be textually copied. In addition you can also change the shape using the _Edit shape_ button. Loads of fun, if you want to...

The upside of this, is that when we want to add an action like inserting a given element, what we need to do is simply to add it manually, open up the _Edit style_ and copy the style string into our new [action|Add-Action]. And for most version this will work neatly.

## Advanced elements

A lot of formatting related to an element will actually be stored in the style portion, and even if you change the shape this will be recorded here. However shape changes doesn't make for easy reading, whilst most style changes are easy to figure out and change manually if one wants to.