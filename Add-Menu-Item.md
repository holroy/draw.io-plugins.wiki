Adding of a menu item is a breeze, and just requires some [actions|Add-Action] to be specified in front of the following code:

    ui.menubar.addMenu('My Menu', function(menu, parent) {
        ui.menus.addMenuItem(menu, 'myInsertText');
        ui.menus.addMenuItem(menu, 'myInsertEllipse');
    });

    // Reorders menubar
    ui.menubar.container
      .insertBefore(ui.menubar.container.lastChild,
                    ui.menubar.container.lastChild.previousSibling.previousSibling);

The reordering done in the last part, moves the menu to the second to last menu on the right. Different other options could be guessed upon, but this is normally a good place to place an extra menu, as we're accustomed to the other menues being in their original positions.