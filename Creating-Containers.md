⚠️ Requires modding.

To start creating your container create a key inside <a href=https://github.com/dcqout/dcqinvcore/wiki/Containers>containers.json</a> set it's `"identifier"` to the actual json file. From your mod, create a menu and a screen, the screen must implement the interface DcqScreen
```
@Environment(EnvType.CLIENT)
public class FletchingScreen extends AbstractContainerScreen<FletchingMenu> implements DcqScreen {

    private DcqRenderer<FletchingScreen> dcqRenderer = new DcqRenderer("fletching");

}
```
Then create a DcqRenderer `private DcqRenderer<YourScreen> dcqRenderer = new DcqRenderer("screen_name");` the `screen_name` must be the same as your key inside `containers.json` finally override the render function with this
```
@Override
    public void render(GuiGraphics guiGraphics, int x, int y, float f) {
        if (this.dcqRenderer.render(this,guiGraphics,x,y,f) ) {
            super.render(guiGraphics,x,y,f);
        }
    }
```

Now if your screen is registered you should be able to start using your json!
