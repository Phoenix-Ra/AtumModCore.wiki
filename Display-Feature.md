# Basics

Here you will learn how the display feature is organized

### Structure

The [DisplayRenderer](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/display/DisplayRenderer.java)
is on the top of the draw hirarchy. It manages the rendering of a [DisplayCanvas](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/display/DisplayCanvas.java) attached to the renderer.

Besides that, it contains the [DisplayData](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/display/data/DisplayData.java) used in canvas and the [DisplayTrigger](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/display/triggers/DisplayTrigger.java) list.

and finally, it implements the InjectablePlaceholderList, so, you can inject placeholders to be used in canvas.


DisplayCanvas is the class that is also a DisplayElement and contains the list of [DisplayElements](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/display/DisplayElement.java). It controls how the elements are displayed.

All the display elements, triggers and actions(info about actions further) are registered in [DisplayManager](https://github.com/Phoenix-Ra/AtumModCore/blob/master/atumod-api/src/main/java/me/phoenixra/atumodcore/api/display/DisplayManager.java). This class also holds the link to the HUD canvas and all active canvases(attached to renderer). P.s. I think it will be changed from active canvases to renderers in future updates
