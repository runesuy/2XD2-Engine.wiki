This tutorial will take you through the steps of making your first simple game using 2XD2-framework.
### Prerequisites
- Basic knowledge of C++ programming.
- 2XD2-framework installed and set up in your development environment.

### Code
The complete code for this tutorial can be found [here](https://github.com/runesuy/2XD2-Engine/tree/master/examples/pong).

### Step 1: Setting Up the Project
1. Create a new C++ project in your IDE.
2. Link the 2XD2-framework libraries to your project.
3. create and set up the [2xd-config.json](https://github.com/runesuy/2XD2-Engine/wiki/2xd-config-file) file. 
Follow link for more information.

4. In main.cpp, setup the game instence using the following code:
```cpp
#include "2XD2/framework/config/DefaultGameConfig.h"
#include "2XD2/framework/Game.h"

using namespace e2XD::framework;

int main() {
    const DefaultGameConfig config; // Create the (default) game configuration
    Game game{config}; // Create the game instance with the configuration

    game.run(); // Start the game loop and open the game window

    return 0;
}
```

### Step 2: Creating the Game Scene
Now that we have a working game instance, and our window is opening, we can create our first game scene.

We create a new class, called `MainScene` that inherits from `e2XD::framework::Scene`.
In this example we use a header file and a source file.

**scenes/MainScene.h**
```cpp
#include "2XD2/framework/scene/Scene.h"

class MainScene : public Scene
{
    public:
    MainScene();
};
```

**scenes/MainScene.cpp**
```cpp
#include "scenes/MainScene.h"

MainScene::MainScene()
{
    // empty for now
}
```

<br>

In order for our game to use this scene, we need to tell the game to use it as the main scene.
To better structure our code, we will create a new class called `PongGame` that inherits from `e2XD::framework::Game`.

**PongGame.h**
```cpp
#include "2XD2/framework/Game.h"

class PongGame : public e2XD::framework::Game
{
public:
    explicit PongGame(const e2XD::framework::IGameConfig& config);
};
```

**PongGame.cpp**
```cpp
#include "PongGame.h"
#include "scenes/MainScene.h"

PongGame::PongGame(const IGameConfig& config) : Game(config)
{
    // Set MainScene as the active scene
    createActiveScene<MainScene>();
}
```

**This page is a work in progress, more coming soon.**