### Q. How do I setup Dontbug on Netbeans?

<img src="netbeans-setup.png" width="600" />

In the Netbeans PHP IDE go to **Tools->Options**, click on the PHP icon and in the Debugging Tab make sure:
- Session ID is set to **dontbug**
- The checkbox **Stop at First Line** is selected

**Stop at First Line** is optional. However, its recommended because it helps get you oriented when starting to debug.

### Q. How do I setup Dontbug on PhpStorm?

Setup a new _PHP Remote Debug_ configuration (via **Edit Configurations**). You can leave _Servers_ blank. Even _Ide Key_ should be left blank. PhpStorm is pretty smart about accepting debugging connections and will usually do the right thing automatically.

<img src="phpstorm-configuration.png" width="600" />

If you want to make the debugger stop at the first line (recommended), you can select it from the main menu **Run** dropdown.

<img src="phpstorm-setup.png" width="600" />
 