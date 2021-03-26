To create a new game, you need to import the main game file, ./src/game.js into your JavaScript file:


```js
import { Game } from '../src/game.js';
```

and then create a new extension for its game class.


```js
class MyGame extends Game {}
```

by using that extended class, you can now access all engine mechanics, including the initialization and game loop.