# libGDX Viewports

So… VIEWPORTS! The bane of the libGDX beginner. Viewports are a critical component to controlling how players peer into the world you’ve created for them. And yet some people manage to make games without them. How do they do that? And more importantly, why? Viewports will dramatically improve the visual way your game is consumed by players and they are very easy to understand after grasping a few key concepts.
Most people make the mistake of jumping straight into projections and world units and all that jazz. No, let’s just look at a game without a viewport.

![Untitled_1 4 1](https://user-images.githubusercontent.com/12948924/151670859-700dfdef-6201-4998-b39a-fb3b722c2fd9.png)

See, it doesn’t look like there’s anything wrong here. But, what if you resize the window.

![Untitled_1 4 2](https://user-images.githubusercontent.com/12948924/151670977-a95fbccf-e2c1-4678-baf2-4099d88fb3b8.png)

Ahh, yes. That, indeed, looks like crap. And what if we want our game to work on various devices with different aspect ratios? We want everyone to have a similar experience and we certainly don’t want anyone to have an unfair advantage. We need to have some way of controlling that.

Let’s apply a FitViewport.

![Untitled_1 6 1](https://user-images.githubusercontent.com/12948924/151670863-8d4bfa50-2fad-462e-9ed5-4c24a5be5f35.png)

```java
public class Core extends ApplicationAdapter {
    private TextureRegion textureRegion;
    private SpriteBatch spriteBatch;
    private FitViewport fitViewport;
    
    @Override
    public void create() {
        spriteBatch = new SpriteBatch();
        Texture texture = new Texture(Gdx.files.internal("texture.png"));
        textureRegion = new TextureRegion(texture);
        fitViewport = new FitViewport(800, 800);
    }
    
    @Override
    public void render() {
        ScreenUtils.clear(Color.BLACK);
        fitViewport.apply();
        spriteBatch.begin();
        spriteBatch.draw(textureRegion, 0, 0);
        spriteBatch.end();
    }
    
    @Override
    public void resize(int width, int height) {
        fitViewport.update(width, height);
    }
    
    @Override
    public void dispose() {
        spriteBatch.dispose();
        textureRegion.getTexture().dispose();
    }
}
```

You have to provide a world width and height to create one. Think of these values as the size of your game window under perfect conditions for now. 800 by 800 is a fine example. Let’s do our resize test again. We’re always going to have the same aspect ratio. This “world” we defined will always be visible. The trouble is that we get these black borders on the side.

![Untitled_1 6 2](https://user-images.githubusercontent.com/12948924/151670870-50db6c31-43ae-4d6c-b7d5-82f46ba9273a.png)

It’s like trying to watch an old movie on a modern wide-screen TV. Monitors are no longer square.

Choosing a viewport is all about compromise. FitViewport’s concession is adding black borders. FillViewport’s is cutting off part of the view to fill the entire screen.

![Untitled_1 7 1](https://user-images.githubusercontent.com/12948924/151670876-66c25acd-a08c-4071-b7b8-661621b4fb03.png)

```java
public class Core extends ApplicationAdapter {
    private TextureRegion textureRegion;
    private SpriteBatch spriteBatch;
    private FillViewport fillViewport;
    
    @Override
    public void create() {
        spriteBatch = new SpriteBatch();
        Texture texture = new Texture(Gdx.files.internal("texture.png"));
        textureRegion = new TextureRegion(texture);
        fillViewport = new FillViewport(800, 800);
    }
    
    @Override
    public void render() {
        ScreenUtils.clear(Color.BLACK);
        fillViewport.apply();
        spriteBatch.begin();
        spriteBatch.draw(textureRegion, 0, 0);
        spriteBatch.end();
    }
    
    @Override
    public void resize(int width, int height) {
        fillViewport.update(width, height);
    }
    
    @Override
    public void dispose() {
        spriteBatch.dispose();
        textureRegion.getTexture().dispose();
    }
}
```

It maintains the same aspect ratio, but some of the world is going to be hidden.
Neither one of these are completely ideal. That’s why a lot of people go with ExtendViewport for their games.

![Untitled_1 8 1](https://user-images.githubusercontent.com/12948924/151670880-79a4fa20-e955-4c1d-9ee9-5d574990c499.png)

```java
public class Core extends ApplicationAdapter {
    private TextureRegion textureRegion;
    private SpriteBatch spriteBatch;
    private ExtendViewport extendViewport;
    
    @Override
    public void create() {
        spriteBatch = new SpriteBatch();
        Texture texture = new Texture(Gdx.files.internal("texture-long.png"));
        textureRegion = new TextureRegion(texture);
        extendViewport = new ExtendViewport(800, 800);
        extendViewport.getCamera().position.set(800, 400, 0);
    }
    
    @Override
    public void render() {
        ScreenUtils.clear(Color.BLACK);
        extendViewport.apply();
        spriteBatch.setProjectionMatrix(extendViewport.getCamera().combined);
        spriteBatch.begin();
        spriteBatch.draw(textureRegion, 0, 0);
        spriteBatch.end();
    }
    
    @Override
    public void resize(int width, int height) {
        extendViewport.update(width, height);
    }
    
    @Override
    public void dispose() {
        spriteBatch.dispose();
        textureRegion.getTexture().dispose();
    }
}
```

It keeps the aspect ratio like a FitViewport, but to avoid the black borders it extends the visible world to fill in the empty space. So, you’re not going to have full control of the view dimensions, but this is the best option for explorable worlds.

The truth is you have to pick the best viewport for the circumstances of your game. And you don’t have to stick with one viewport either. You can have a different viewport for every screen. For example, your game screen could have an ExtendViewport and your menu could have a ScreenViewport.

![Untitled_1 9 1](https://user-images.githubusercontent.com/12948924/151670885-9593e80f-934d-47d4-b5b3-4ec3a17c671a.png)

```java
public class Core extends ApplicationAdapter {
    private SpriteBatch spriteBatch;
    private ScreenViewport screenViewport;
    private Skin skin;
    private Stage stage;
    private Dialog dialog;
    
    @Override
    public void create() {
        spriteBatch = new SpriteBatch();
        skin = new Skin(Gdx.files.internal("ui/Particle Park UI.json"));
        screenViewport = new ScreenViewport();
        stage = new Stage(screenViewport, spriteBatch);
        Gdx.input.setInputProcessor(stage);
    
        dialog = new Dialog("Game Menu", skin);
        dialog.getTitleLabel().setAlignment(Align.center);
        Table table = dialog.getContentTable();
        table.pad(10);
        
        table.row();
        table.defaults().width(150);
        TextButton textButton = new TextButton("Play", skin);
        table.add(textButton);
        
        table.row();
        textButton = new TextButton("Options", skin);
        table.add(textButton);
        
        table.row();
        textButton = new TextButton("Quit", skin);
        table.add(textButton);
        dialog.show(stage);
    }
    
    @Override
    public void render() {
        ScreenUtils.clear(Color.DARK_GRAY);
        screenViewport.apply();
        stage.act();
        stage.draw();
    }
    
    @Override
    public void resize(int width, int height) {
        screenViewport.update(width, height, true);
        dialog.setPosition(Math.round((stage.getWidth() - dialog.getWidth()) / 2), Math.round((stage.getHeight() - dialog.getHeight()) / 2));
    }
    
    @Override
    public void dispose() {
        spriteBatch.dispose();
        stage.dispose();
        skin.dispose();
    }
}
```

ScreenViewport is ideal for UI because it will always be pixel for pixel. No black borders and no stretching. If your window is 540x1080, your “world” would be 540x1080. With Scene2D’s ability to dynamically resize widgets with nine patches and the like, there’s really no need for any other viewport in this context. This is really the only way to avoid nasty blurring of fonts and edges. The exception to this is pixel art games, but those should be using advanced setups with framebuffers.

How about a game screen with a user interface overlayed on the top? The best way to achieve this is by having two viewports at the same time.

![Untitled_1 10 1](https://user-images.githubusercontent.com/12948924/151670892-1c60e8e3-8bf2-436d-af57-e695d642903e.png)

```java
package com.ray3k.demonstration;

import com.badlogic.gdx.ApplicationAdapter;
import com.badlogic.gdx.Gdx;
import com.badlogic.gdx.graphics.Color;
import com.badlogic.gdx.graphics.Texture;
import com.badlogic.gdx.graphics.g2d.SpriteBatch;
import com.badlogic.gdx.graphics.g2d.TextureRegion;
import com.badlogic.gdx.scenes.scene2d.Stage;
import com.badlogic.gdx.scenes.scene2d.ui.*;
import com.badlogic.gdx.utils.ScreenUtils;
import com.badlogic.gdx.utils.viewport.ExtendViewport;
import com.badlogic.gdx.utils.viewport.ScreenViewport;

public class Core extends ApplicationAdapter {
    private SpriteBatch spriteBatch;
    private ExtendViewport extendViewport;
    private TextureRegion textureRegion;
    private ScreenViewport screenViewport;
    private Skin skin;
    private Stage stage;
    
    @Override
    public void create() {
        spriteBatch = new SpriteBatch();
        Texture texture = new Texture(Gdx.files.internal("texture-long.png"));
        textureRegion = new TextureRegion(texture);
        extendViewport = new ExtendViewport(800, 800);
        extendViewport.getCamera().position.set(800, 400, 0);
        
        skin = new Skin(Gdx.files.internal("ui/Particle Park UI.json"));
        screenViewport = new ScreenViewport();
        stage = new Stage(screenViewport, spriteBatch);
        Gdx.input.setInputProcessor(stage);
    
        Table root = new Table();
        root.setFillParent(true);
        root.pad(10);
        stage.addActor(root);
        
        Table table = new Table();
        root.add(table).growX();
        
        table.defaults().space(5);
        Label label = new Label("Player Health:", skin);
        table.add(label);
        
        ProgressBar progressBar = new ProgressBar(0, 100, 1, false, skin);
        progressBar.setValue(50);
        table.add(progressBar).expandX().left();
        
        TextButton textButton = new TextButton("Menu", skin);
        table.add(textButton);
        
        root.row();
        table = new Table();
        table.setBackground(skin.getDrawable("highlight"));
        root.add(table).growX().expandY().bottom();
        
        ButtonGroup<CheckBox> buttonGroup = new ButtonGroup<>();
        table.defaults().space(20);
        CheckBox checkBox = new CheckBox("Option1", skin, "radio");
        table.add(checkBox);
        buttonGroup.add(checkBox);
    
        checkBox = new CheckBox("Option2", skin, "radio");
        table.add(checkBox);
        buttonGroup.add(checkBox);
    
        checkBox = new CheckBox("Option3", skin, "radio");
        table.add(checkBox);
        buttonGroup.add(checkBox);
    
        checkBox = new CheckBox("Option4", skin, "radio");
        table.add(checkBox);
        buttonGroup.add(checkBox);
    
        checkBox = new CheckBox("Option5", skin, "radio");
        table.add(checkBox);
        buttonGroup.add(checkBox);
    }
    
    @Override
    public void render() {
        ScreenUtils.clear(Color.BLACK);
        extendViewport.apply();
        spriteBatch.setProjectionMatrix(extendViewport.getCamera().combined);
        spriteBatch.begin();
        spriteBatch.draw(textureRegion, 0, 0);
        spriteBatch.end();
        
        screenViewport.apply();
        stage.act();
        stage.draw();
    }
    
    @Override
    public void resize(int width, int height) {
        extendViewport.update(width, height);
        
        screenViewport.update(width, height, true);
    }
    
    @Override
    public void dispose() {
        spriteBatch.dispose();
        textureRegion.getTexture().dispose();
        stage.dispose();
        skin.dispose();
    }
}
```

You can, in fact, use as many viewports as you want simultaneously. You just have to make sure to apply each viewport before you start drawing things for that layer. So, I apply the ExtendViewport to draw my game world, then I apply my ScreenViewport to draw the Scene2D stage on top.

Hey. Yeah. I’m talking to you. We’ve been avoiding the conversation about world units so far. Let’s talk. I like pixels. My monitor resolution is measured in pixels. My game graphics are made out of pixels. Coming from using the AWT Canvas from way back, pixels make sense to me. But your game world is not made up of pixels. A lot of you use libraries like Box2D to handle your physics and collision detection. Box2D uses meters. For scale, your player character could be just 1 meter tall.

![Untitled_1 17 1](https://user-images.githubusercontent.com/12948924/151670896-a8c3fdcf-6187-4121-a934-0bb030920d2f.png)

This works because measurements are nice and small. You get more floating-point error when you increase the scale of your numbers. Box2D would simply implode if you tried to feed it pixel values. I have to admit, I use pixel units for my jam games and I always regret it when I’m defining gravity in tens of thousands of pixels per frame. Not good. Even if you don’t use Box2D, using meters or any sort of game unit that you define is also a lot simpler to work with and conceptualize.

Now some people come up with some crazy formulas to convert from pixel to meter. That is not necessary. You define your viewports in your world units. So, my example of a Viewport before: 800x800 pixels. For simplicity, I’ll just say 1 meter is 100 pixels, but you come up with your own scale that matches the elements of your game. This could be the size of your player or your tiles if you’re making a tile-based game. We’ll now create our new Viewport as 8x8 units. Then we’ll position the elements of our game in game units and the speed the player moves in units per frame.  

![Untitled_1 8 1](https://user-images.githubusercontent.com/12948924/151670880-79a4fa20-e955-4c1d-9ee9-5d574990c499.png)

```java
public class Core extends ApplicationAdapter {
    private TextureRegion textureRegion;
    private SpriteBatch spriteBatch;
    private ExtendViewport extendViewport;
    
    @Override
    public void create() {
        spriteBatch = new SpriteBatch();
        Texture texture = new Texture(Gdx.files.internal("texture-long.png"));
        textureRegion = new TextureRegion(texture);
        extendViewport = new ExtendViewport(8, 8);
        extendViewport.getCamera().position.set(8, 4, 0);
    }
    
    @Override
    public void render() {
        ScreenUtils.clear(Color.BLACK);
        extendViewport.apply();
        spriteBatch.setProjectionMatrix(extendViewport.getCamera().combined);
        spriteBatch.begin();
        spriteBatch.draw(textureRegion, 0, 0, 16, 8);
        spriteBatch.end();
    }
    
    @Override
    public void resize(int width, int height) {
        extendViewport.update(width, height);
    }
    
    @Override
    public void dispose() {
        spriteBatch.dispose();
        textureRegion.getTexture().dispose();
    }
}
```

We functionally have the same game, but the units are a lot saner now.

There are some things that cannot be measured in game units, however. Input for one thing is measured in pixels relative to the window. That’s fine because we can “unproject” the screen coordinates. There are two methods available to us: unproject transforms from screen coordinates to world units. 

```java
Vector2 vector2 = new Vector2(x, y);
gameViewport.unproject(vector2);
```

Project transforms from world units to screen coordinates.

```java
Vector2 vector2 = new Vector2(x, y);
gameViewport.project(vector2);
```

An analogy you can use for this is a movie projector. Your game lives in the projector on those tiny film frames. It is “projected” onto the big screen, or the game window in our case, for your audience to see. And when you have a point on the screen that needs to go back into the game, it needs to be “unprojected”.

Yes, every viewport has a camera that you can use for project/unproject, but that camera is capable of so much more! This is what you manipulate during gameplay to change the position of the camera.

![Untitled_1 26 1](https://user-images.githubusercontent.com/12948924/151670898-83c96874-07c3-47ce-935c-adeb391f6abc.png)

```java

```

Now the view follows the player character. You can modify the movement to be a little smoother to be less jarring, but this all depends on the type of game you want to make. You can even use the camera to add a screen shake effect.

Another trick is to change the zoom of the camera. You can give the player direct control of the zoom so they can set it to a comfortable level.

![Untitled_1 28 1](https://user-images.githubusercontent.com/12948924/151670903-1b8c9493-c7a1-44f2-9ef7-e00971df7845.png)

```java
((OrthographicCamera) gameViewport.getCamera()).zoom = .5f;
```

![Untitled_1 28 2](https://user-images.githubusercontent.com/12948924/151670905-7e977000-11c7-4018-8bdb-d9b483c7b5d1.png)

```java
((OrthographicCamera) gameViewport.getCamera()).zoom = 2f;
```

Or you can have the gameplay define the zoom. In VTOL, I used a dynamic zoom based on the player’s speed so they can see obstacles ahead of them.

![Untitled_1 29 1](https://user-images.githubusercontent.com/12948924/151670909-33299ba0-7596-4cb6-9189-468b0d4e2408.png)

![Untitled_1 29 2](https://user-images.githubusercontent.com/12948924/151670917-b7ce5fb4-f33e-4efe-bacd-cae4ba9e03c6.png)

With control of the zoom and position, you can make your game more cinematic. You can add points of interest or wrest control from the player during the story breaks.

You’ve got the basics of viewports down. Now let’s get crazy. You can use viewports for more than just your main view. You can use it for minimaps as well as a split screen. How this is done is by setting the position and size of an additional viewport and overlaying it on top of your main view for the minimap.

![Untitled_1 30 1](https://user-images.githubusercontent.com/12948924/151670923-2eb433fc-f5e6-4cf0-b5be-47770898cfe7.png)

And for the splitscreen, position and resize the two viewports side by side.

![Untitled_1 31 1](https://user-images.githubusercontent.com/12948924/151670926-af932db6-e78a-4b5a-b3a1-af839a63d4be.png)

It’s that simple.

I think the gold standard for split screens is Lego Batman. And we can see here our resident genius Groxar made an excellent implementation in libGDX.

![Untitled_1 33 1](https://user-images.githubusercontent.com/12948924/151670928-105f74c1-aca8-454a-b952-daa94c6d4c41.png)

This technique is much more involved and actually leans more on camera manipulation and masks. Make sure to watch our [video on masks](https://youtu.be/qDKmcNFFFng) and see [Groxar's code example](https://github.com/Raxorg/Alejandria/blob/master/core/src/com/epicness/alejandria/module/modules/viewports/AdvancedSplitScreen.java).

Remember that FitViewport had black borders? If you must use that viewport, they don’t necessarily have to be “black”. You can overlay it on top of another viewport with a pattern.

![Untitled_1 34 1](https://user-images.githubusercontent.com/12948924/151670931-93ed1909-6906-45bd-a11b-84697a93285f.png)

Or better yet, fill it with relevant player statistics.

![Untitled_1 35 1](https://user-images.githubusercontent.com/12948924/151670937-fb90c0c6-b2eb-45c0-9fd3-7ba5a0c22db3.png)

Make the gutter part of the game.

That’s viewports in a nutshell. Like I said, there isn’t much to them once you get the basics down. Good luck on your aspect ratio and black bar adventures!