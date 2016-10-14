### Stylesheet

This document is a list of code conventions to be used at AgeOfInternet project.

### 1. Naming

**1.1** Use camelCase for variables names, objects, methods and parameters.

``` Java

	//good examples
	public Stage currentLevel;
	public int level = 0;
	public Stage remakeLevel(int index);

    //bad examples
	public PauseScreen pausescreen;
	public void drawOn(Graphics2D g, int scrollx, int scrolly);
```

**1.2** Use PascalCase for Class names and interfaces.

``` Java

	//good examples
	public class Menu;

    //bad examples
	public abstract class tile;


```

**1.3** Use camelCase for packages names.

``` Java

    //good example
    pitzik4.ageOfInternet.cutScenes;

    //bad example
    pitzik4.ageofinternet.cutscenes;

```
**1.4** Use SCREAMING_SNAKE_CASE for constant names;

``` Java

    //good example
    public static final int STEP_SIZE = 3;

    //bad example
    public static final int lifeSpan = 20;

```
**1.5** The method name should represent what it does, using a verb.

``` Java

    //good example
    private List<Tile> findConnectionStep(List<Tile> visited, Tile endPoint)

    //bad example
    private boolean connected(Player begin)

```

**1.6** Use meaningful names to naming attributes,methods,parameters,variables and exceptions. Abbreviations should not be used.

``` Java

    //good example
    public Map<Tile, Player> players = new HashMap<Tile, Player>();

    //bad example
    public int x=0;
```

**1.7** There should be no attributes names with just one character. Except the character i in loopings.

``` Java

    //good example
    for(int i=0; i<width; i++)

    //bad example
    public int x=0;

```

### 2.Formatting

**2.1** Use hard tab (4 size) to indent.

``` Java
    //good example
    public void beOwned() {
        sprite = new Sprite(41, x, y, false);
    }

    //bad example
    if(height%Sprite.SPRITE_HEIGHT != 0) {
    throw new RuntimeException("Illegal height for Background: " + height);
    }

```


**2.2** Use a blank line to separate logical groups.

``` Java

    //good example
    public BufferedImage draw() {
        BufferedImage out = new BufferedImage(320, 240, BufferedImage.TYPE_INT_ARGB);
        Graphics2D g = out.createGraphics();

        drawOn(g, 0, 0);
        g.dispose();

        return out;
    }

    //bad example
	public BufferedImage draw() {
    BufferedImage out = new BufferedImage(320, 240, BufferedImage.TYPE_INT_ARGB);
    Graphics2D g = out.createGraphics();
    drawOn(g, 0, 0);
    g.dispose();
    return out;
}

```

**2.3** Lines should have less than 100 characters.

``` Java

    //good example
	if(rightClickMenu == null && ((Level) owner.currentLevel).canUpgrade()) {
	rightClickMenu = new Menu(owner,
                             x+Sprite.SPRITE_WIDTH,
                             y,
                             RI_CLI_MENU_WIDTH,
                             RI_CLI_MENU_OPTIONS,
                             RI_CLI_MENU_TITLE);
	owner.screen.addRenderable(rightClickMenu);
}


    //bad example
    if(rightClickMenu == null && ((Level) owner.currentLevel).canUpgrade()) {
    	rightClickMenu = new Menu(owner, x+Sprite.SPRITE_WIDTH, y, RI_CLI_MENU_WIDTH, RI_CLI_MENU_OPTIONS, RI_CLI_MENU_TITLE);
    	owner.screen.addRenderable(rightClickMenu);
    }

```

**2.4** The opening brace must be in front of the parameters, loops or conditionals (one space), and the close brace must be in a line behind the code.

```Java

    //good example
    if(dialogue == null) {
    	lifeTime++;
    }

    //bad example
    public int getX ()
    {
    	return x;
    }

```

**2.5** In loops, there should be one space after semicolons.

```Java

    //good example
    for(int i=0; i<neighbors.length; i++) {
    	neighbors[i] = neighbors[i] & 0xFFFFFF;
    }

    //bad example
    for(int i = 0;i<sprites.length;i++) {
    	sprites[i] = new Sprite(digitizerFrames[i], 286, 196, bigSpriteSheet, 16, 32);
    }

```

**2.6** Use spaces around operators, comparators, = , : and ?.

``` Java

    //good example
    neighbors[i] = neighbors[i] & 0xFFFFFF;

    //bad example
    if(neighbools[3])
	   position+=8;

```

**2.7** Do not use spaces before the symbols , ) ] and after the symbols ( [.

``` Java

    //good example
    sprite = new Sprite(POSITIONAL_SPRITES[position], x, y, false);

    //bad example
    public ComputerTile( int x,int y,Game owner )

```

#### 3. Comments

**3.1** Comments must start with a capital letter and finish with a final point, and they should be written in English .

    //good example
    //This method verify the player's move.

    //bad example
    //this method verify the player's move

**3.2** There should be a space between the comment symbol and the first word.

    //good example
    // This method starts the game.

    //bad example
    //This method starts the game.

3.3 Comments with one line should be start with "//".

    //good example
    // This method verify the player's points.

    //bad example
    /* This method verify the player's points.*/

3.4 Comments with two or more lines should be start with "/*" and end with "*/"

    //good example
    /* This method checks if the player died,
    and returns the number of remaining lives.*/

    //bad example
    // This method checks if the player died,
    // and returns the number of remaining lives.

### 4. Headers

**4.1** All files must have a header.

**4.2** Must be written in the first lines of the class.

**4.3** The header should contain objective of the class, date and author of the last modification.

    //good example
    
    // Objective: Main class application.
    