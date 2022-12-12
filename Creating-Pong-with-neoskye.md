Requirements:
- That you've [created a Neoskye project](https://github.com/neoskye-team/engine/wiki/Creating-a-new-Neoskye-project)

First of all, we need to add some content.  
Download these files:
1. [Ball sprite](https://raw.githubusercontent.com/neoskye-team/assets/main/wiki/ball.png)
2. [Paddle sprite](https://raw.githubusercontent.com/neoskye-team/assets/main/wiki/paddle.png)
3. [Separator sprite](https://raw.githubusercontent.com/neoskye-team/assets/main/wiki/separator.png)
4. [The font](https://raw.githubusercontent.com/neoskye-team/assets/main/wiki/pressstart2p.ttf)

Step 1: Create a scene  
In your game's folder, write the following code to bootstrap neoskye.

```cs
using Neoskye.Framework;
using MyGame.Scenes;

Neoskye<MainScene> engine = new();

Config cfg = engine.GetConfig();

cfg.CapFps = true;
cfg.MaxFps = 60;
cfg.Title = "ProjectStructureTest";

engine.Run();
```
Don't worry about any errors, we'll fix these later.

Step 2: Create a scene  
Create a new folder named `Scenes`, and add a `MainScene.cs` to this folder. In your scene, add a class that implements `Neoskye.Framework.IScene`.
Add the variables you need for this game:
```cs
    const int PADDLE1_X = 25;
    const int PADDLE2_X = 1280 - 50;

    private int paddle1pos;
    private int paddle2pos;
    private int ballx;
    private int bally;
    private int ballvelx;
    private int ballvely;
    private bool goUp;
    private bool goDown;
    private int playerPoints;
    private int aiPoints;

    private Sprite? _paddle;
    private Sprite? _ball;
    private Sprite? _separator;
    private Font? _font;

    private Random rand;
```

Step 3: Implementing the constructor  
Now, we need to give our values some meaning
```cs
public MainScene()
{
    paddle1pos = 720 / 2 - 50 // half of the screen - 50, the sprites are top left aligned and we need to make up for that in our code.
    paddle2pos = 720 / 2 - 50 // same ordeal
    ballx = 1280 / 2 - 10
    bally = 720 / 2 - 10 // center the ball in the middle of the screen
    ballvely = 0 // dont move the ball up or down
    ballvelx = -10 // move towards the player
    rand = new();  // avoid contructing a new random every frame
}
```

Step 4: loading our content  
As you might've seen, our content is declared as nullable, which means that it doesn't get initialized in the constructor, this is what the Initialize function is for, for logic that can't run at the very beginning, but can run when the engine is fully initialized.
```cs
public void Initialize()
{
    this._paddle = new Sprite("paddle"); // no need for the .png extension, it's automatically added
    this._ball = new Sprite("ball");
    this._separator = new Sprite("separator");
    this._font = new Font("pressstart2p"); // no need for the .ttf extension
}
```

Step 5: Handling input  
Add the `Neoskye.Event.IKeyPress` interface to your class and add `using Keys = SDL2.SDL.SDL_Keycode;` to the top of your file.
```cs
public void KeyDown(Keys k)
{
    if (k == Keys.SDLK_w) // if the key pressed is W
        goUp = true;
    if (k == Keys.SDLK_s) // if the key pressed is S
       goDown = true;
}

public void KeyUp(Keys k)
{
    // same idea as before, but the other way around
    if (k == Keys.SDLK_w)
       goUp = false;
    if (k == Keys.SDLK_s)
       goDown = false;
}
```

Step 6: Updating your game  
The `Update` function is used to calculate collission, check the game state among other things, you can't draw from this function.

```cs
public void Update()
{
    // move the player paddle, goUp and goDown cancel eachother out
    if (goUp)
        paddle1pos -= 5;
    if (goDown)
        paddle1pos += 5;

    // Make sure the paddle doesn't go offscreen
    paddle1pos = Math.Clamp(paddle1pos, 5, 720 - 105); // 105 because 5 padding + the size of the sprite
    // if we collide with the paddle, bounce the ball the other way
    if (_ball!.At(ballx, bally).CollidesWith(_paddle!.At(PADDLE1_X, paddle1pos)))  // the `At` function returns a Rect which the sprite occupies at that position
    {
        ballvelx = 10;
        ballvely = (int) Math.Floor(rand.NextSingle() * 30 - 15); // randomly set the ball's vertical velocity from anywhere to -15 to +15
    }

    // same idea but for the AI's paddle
    if (_ball!.At(ballx, bally).CollidesWith(_paddle!.At(PADDLE2_X, paddle2pos)))
    {
        this.ballvelx = -10;
        this.ballvely = (int) Math.Floor(rand.NextSingle() * 30 - 15);
    }

    // bounce the ball against the window border
    if (bally > 720 - 20) // -20 because otherwise the ball will go offscreen
        ballvely = -ballvely; 

    if (bally > 20)
        ballvely = -ballvely;

    // handle the ai paddle
    // if the paddle is below the ball, move up
    if (paddle2pos > bally)
        paddle2pos -= 5;

    / if the paddle is above the ball, go down
    if (paddle2pos < bally) 
        this.paddle2pos += 5;

    // Check for points
    // ai won
    if (this.ballx < 0)
    {
        aiPoints++;
        ballx = 1280 / 2 - 10; // revert ball back to original position
        bally = 720 / 2 - 10;
        ballvelx = 10; // let the ai have the first bat
        ballvely = 0;
    }

    // player won
    if (this.ballx > 1280) 
    {
        playerPoints++;
        // revert ball back to original position
        ballx = 1280 / 2 - 10;
        bally = 720 / 2 - 10;
        ballvelx = -10; // let the player have the first bat
        ballvely = 0;
    }
}
```

Step 7: Drawing  
Pretty simple, just
```cs
public void Draw() {
    _paddle!.Draw(PADDLE1_X, paddle1pos); // the player's paddle
    _paddle!.Draw(PADDLE2_X, paddle2pos); // the ai's paddle
    _ball!.Draw(ballx, bally);
    
    // draw the separator
    for (int i = 20; i < 720; i += 80) // set the step size to separator size * 2 for a dotted line
        _separator!.Draw(1280 / 2 - 10, i);
    
    // draw the score
    _font!.Draw(
        playerPoints.ToString(), // Font.Draw doesn't support ints yet
        (1280 / 4) - (_font!.Measure(playerPoints.ToString() / 2), // place it at 1/4th of the whole screen, adjusted for size
        100, // 100 from the top
        Color.WHITE
    );

    _font!.Draw(
        aiPoints.ToString(), // Font.Draw doesn't support ints yet
        (1280 / 4) - (_font!.Measure(aiPoints.ToString() / 2), // place it at 1/4th of the whole screen, adjusted for size
        100, // 100 from the top
        Color.WHITE
    );
}
```

Step 8: Test it!
`dotnet run` should now run a epic pong game!