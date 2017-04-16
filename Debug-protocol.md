The game has a debug protocol which can be instantiated by running the game with the "-net" commandline parameter.
This lets you interact with the game with other programs.

The address of this socket is **localhost:37001**. It even has an unfinished https debug page but since it isn't finished it can't really be used for anything:

<image>

The debug protocol has some various featres some of which is utilized in script studio:
* Script reloading:
  * This will recompile and reload all scripts. | `Request().utf8("scripts").utf8("reload").end()`
* List installed mods
  * This returns the list of installed mods. |  **self.w3net.send(Request().pkglist().end())**
* Get rooth path of game
  * This returns the rooth path of the game. |  **self.w3net.send(Request().sc_root_path().end())**
* Execute(command)
 * This will execute "command" as if you would input it into the console. | **self.w3net.send(Request().remote(cmd).end()) **