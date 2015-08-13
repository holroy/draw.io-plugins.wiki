In order for an action to be properly added you need to add a resource, and the actual action. This can be done using the following snippet:

    mxResources.parse('myAlert=My alert');

    ui.actions.addAction('myAlert', function() {
        alert("Hi there"); 
    });

Currently the parameter list of `addAction` is somewhat of a mystery, but a little better example which creates an action for use in a menu later on is this:

    mxResources.parse('myInsertEllipse=Insert Ellipse');

    ui.actions.addAction('myInsertEllipse', function() {
        var theGraph = ui.editor.graph;
        if(theGraph.isEnabled() && !theGraph.isCellLocked(theGraph.getDefaultParent())){
          var pos=theGraph.getInsertPoint();
          var newElement=new mxCell("",
                    new mxGeometry(pos.x, pos.y, 80, 80),
                    "ellipse;whiteSpace=wrap;html=1;");
        
          newElement.vertex=!0;
          theGraph.setSelectionCell(theGraph.addCell(newElement))
        }
    }, null, null, "Ctrl+Shift+Q");

This action uses some of the basic methods to insert an element. First of all it uses the `ui.editor.graph` which is the canvas upon elements are drawn. Next it uses some `mxXxxx` methods to access properties related to elements, i.e. `mxCell` and `mxGeometry`. Where the `mxCell` is the common element used for nodes, which are styled into a lot of different appearances.

Lastly the resource defines the menu text, and the keyboard shortcut hint to be used later on (if it is placed in a menu). This keyboard shortcut is **not** binded to the key listed, that does require a `bindAction()`.

The two null parameters are not known what they do, but they are possibly related to creating actions with images and image sources. But that is flagrant guesswork currently.