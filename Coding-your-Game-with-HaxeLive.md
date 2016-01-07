HaxeLive comes with certain API features that makes it easy build user interfaces regardless of which backend you choose. Your JSON structure may change slightly depending on the backend, but nothing will change in your codebase (except for backend-specific features such as the way events are implemented).

To make life simple, you should only need to know two classes:

  1. `hxlive.[backend].Live`
  2. and `hxlive.[backend].SceneGen`

Where `[backend]` is replaced by the backend of your choice.

## Live
The Live class only requires to be instantiated and added as a child to the current container.

It requires one parameter, which is the path to the file you wish to live preview while you're editing it:

    import hxlive.openfl.Live;
    import openfl.display.Sprite;

    class Main extends Sprite
    {

        private var _live:Live;

        public function new()
        {
            super();

            _live = new Live("info/test.json");

            addChild(_live);
        }

    }

## Managing Scenes
When you are comfortable with a scene, you can then use it in your project without needing the Live class. You can instead use the `SceneGen` class within the appropriate backend to generate. You will need to do extra work, however, to make sure that it is generated correctly.

Here is an example of use of the `SceneGen` class:

    class Scenes extends Array<Sprite>
    {
        public function new()
        {
            super();
        }
    }

    class Main extends Sprite
    {

        private var scenes:Scenes;

        public function new()
        {
            super();
            scenes = [];

            addScene("info/MainMenu.json");
            addScene("info/GameUI.json");
            addScene("info/Combat.json");
        }

        private function addScene(jsonFile:String)
        {
            var data:Dynamic = Json.parse(Assets.getText(jsonFile));
            var content = SceneGen.generate(data);
    
            scenes.push(content);
        }

    }

Your implementation may be different depending on your needs, but this is a simple example of scene management.

Ideally, you may wish to generate each scene into its own class and work with your logic there.