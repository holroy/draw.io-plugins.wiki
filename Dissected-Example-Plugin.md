The [inital introduction](//plus.google.com/+DrawIo1/posts/CXEvmL16mjp) of the draw.io plugins links to an [example plugin](https://googledrive.com/host/0B8WNmkSxRc5EOENlMVY4UWRHc3c/plugtest.js) which is dissected on this page.

    /**
    * Sample plugin.
    */
    Draw.loadPlugin(function(ui) {

This block is the needed introduction and glue to create the plugin. Although you can name the parameter as you wish, this wiki will always presume that the parameter is named `ui` like it is done here.

        // Adds custom sidebar entry
        ui.sidebar.addPalette('BPMNLibrary', 'BPMN', true, function(content) {
    

The `ui.sidebar` refers to the sidebar containing all the different templates, and the plugin creates a new template group named `BPMNLibrary` with the title of `BPMN`. 

            // content.appendChild(ui.sidebar.createVertexTemplate(null, 120, 60));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://googledrive.com/host/0B8WNmkSxRc5EOENlMVY4UWRHc3c/BPMN-Mail-Double-Simpler.svg', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-dotted-2-1-01.png', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-dotted-2-01.png', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-dotted-double-1-01.png', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-dotted-double-2-01.png', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-dotted-double-4-01.png', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-dotted-thick-01.png', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-double-01.png', 100, 100));
            content.appendChild(ui.sidebar.createVertexTemplate('image;image=https://dl.dropboxusercontent.com/u/32326923/pluginImages/bpmn/BPMN-mail-single-01.png', 100, 100));

Loads of images are added to the new template group using contents from a dropbox account. 

            content.appendChild(ui.sidebar.createVertexTemplate('ellipse', 80, 80));
            content.appendChild(ui.sidebar.createVertexTemplate('shape=hexagon', 120, 80));

            content.appendChild(ui.sidebar.createEdgeTemplate('edgeStyle=none;endArrow=none;', 100, 100));
            content.appendChild(ui.sidebar.createEdgeTemplate('shape=link', 100, 100));
            content.appendChild(ui.sidebar.createEdgeTemplate('arrow', 100, 100));
        });

In the final part of the sidebar some other templates are added, and these are the base for the [[Code of an Element|Code-of-an-Element]] page. Notice that all of these have a textual first parameter describing the style/content of the element, and then two parameters, which indicate the size of the element. All of these use either the [[createEdgeTemplate]] or mainly the [[createVertexTemplate]].

        // Collapses default sidebar entry and inserts this before
        var c = ui.sidebar.container;
        c.firstChild.click();
        c.insertBefore(c.lastChild, c.firstChild);
        c.insertBefore(c.lastChild, c.firstChild);

After creating the new template group, the plugin collapses the sidebar entry, and inserts the new element at the start. Why it is doubled, I don't know.

        // Adds logo to footer
        ui.footerContainer.innerHTML = '<img align="right" style="margin-top:14px;margin-right:6px;" ' + 'src="https://www.draw.io/images/logo-small.gif"/>';

The plugin then proceeds to add an image to the far right of the container. This can be used to style draw.io or add links to other places if you are into that.

        // Adds resource for action
        mxResources.parse('helloWorldAction=Hello, World!');

        // Adds action
        ui.actions.addAction('helloWorldAction', function() {
            var ran = Math.floor((Math.random()*100)+1);
            mxUtils.alert('A random number is ' + ran);
        });

Here is the base code used for [[Add action|Add-Action]], and it declares a resource and the corresponding action

        // Adds menu
        ui.menubar.addMenu('Hello, World Menu', function(menu, parent) {
            ui.menus.addMenuItem(menu, 'helloWorldAction');
        });

        // Reorders menubar
        ui.menubar.container.insertBefore(ui.menubar.container.lastChild,
        ui.menubar.container.lastChild.previousSibling.previousSibling);

This action is then [[added to a new menu|Add-menu-item]], which is replaced to be second to last.

        // Adds toolbar button
        ui.toolbar.addSeparator();
        var elt = ui.toolbar.addItem('', 'helloWorldAction');

        // Cannot use built-in sprites
        elt.firstChild.style.backgroundImage = 'url(https://www.draw.io/images/logo-small.gif)';
        elt.firstChild.style.backgroundPosition = '2px 3px';

Another item is added to the toolbar, and this is connected to the predefined action. Not quite sure what the built-in sprites comment refer to, but it does add an image from the draw.io site to the toolbar.
    
        // Displays status message
        ui.editor.setStatus('Hello, World!');
    });

Finally the plugin is completed with a setting of an status message, which I'm not quite sure where it came... 