Firstly we need create Game Window, it's constructor is below
```csharp
Window(string title, WindowSize windowSize, bool isFullscreen)
```
* string title - Sets window title
* WindowSize windowSize - Sets window size, you can use preset from static class WindowSizePresets or create new instance with custom size
* bool isFullscreen - flag which says is your window must be fullscreen or windowed

You can create new field/property which contains this window, or just pass new instance into Game.Run() because you can later get access to this window through static Window.CurrentWindow property

I recomend to call Game.Run() method before any creation of EtherEngine classes or method calls

Simplest Main() method is
```csharp
static void Main(string[] args)
{
    Game.Run(new Window("My game", WindowSizePresets.FullHD, true);
}
```
This will immediately start game and show light blue window

Game class have an event which called GameStarted, it occurs when game engine initialized completely and it's makes this event very important

Proper game start code
```csharp
static void Main(string[] args)
{
    Game.GameStarted += GameStartedHandler;
    Game.Run(new Window("My game", WindowSizePresets.FullHD, true);
}

static void GameStartedHandler(object sender, EventArgs e)
{
    // Code which will run right after game engine initialized
}
```