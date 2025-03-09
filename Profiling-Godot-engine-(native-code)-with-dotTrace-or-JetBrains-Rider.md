> The following instruction is Windows-only. Native profiling in JetBrains dotTrace and Rider is currently Windows-only.

For this guide, I have in mind a case when there is some code, which is slowing down the main thread. 
For the example I have put a heavy code inside the `_input` method in GDScript. However it doesn't matter, which bindings were used GDScript, C#, Rust or any other. This guide is intended to cover a use-case when using the Godot GDScript profiler is not enough and you need to see what is happening in the native code of the engine.

1. Follow the Godot [docs](https://docs.godotengine.org/en/stable/contributing/development/compiling/compiling_for_windows.html) to compile the engine with symbols and generate sln file. Alternatively, you may use un-official builds with native symbols linked [here](https://github.com/godotengine/godot-proposals/issues/1342)

2. Open sln in Rider

3. Run the Game. It doesn't matter how. I was using the run-configuration in Rider. You may make a copy of auto-generated run-configuration and customize it to directly run the Game.
<img width="1013" alt="image" src="https://github.com/user-attachments/assets/9aab545d-ad51-4668-93a2-968c51652f47">

4. Run -> Profile running process
<img width="285" alt="image" src="https://github.com/user-attachments/assets/2e45afdc-0b79-4ad6-a5c2-5b05fa6a4b2a">

5. Type `godot` and select the game process
<img width="975" alt="image" src="https://github.com/user-attachments/assets/e8e2ad26-dd13-476f-affe-33ed1aab879d">

6. Open the snapshot

7. Select "Main Thread"
<img width="320" alt="image" src="https://github.com/user-attachments/assets/93cafa10-47b0-4883-be28-d1f4c94c44ed">

Expand the tree until realizing which operation took time.
<img width="1683" alt="image" src="https://github.com/user-attachments/assets/cbbeee8a-27c9-465e-9fde-07564d562565">

In this case, there is some heavy code inside the _input method in GDScript
<img width="603" alt="image" src="https://github.com/user-attachments/assets/6f837655-83b8-4953-8610-228962b4609b">

Please let me know, what you think about this instruction and the JetBrains native profiling in [here](https://github.com/JetBrains/godot-support/issues/223).

Minor dotTrace requests which I filed, while preparing this doc:
* [DTRC-31337](https://youtrack.jetbrains.com/issue/DTRC-31337) Navigation from the native profiling snapshot doesn't work
* [DTRC-31338](https://youtrack.jetbrains.com/issue/DTRC-31338) Attempt to open snapshot in a Standalone dotTrace
* [DTRC-31336](https://youtrack.jetbrains.com/issue/DTRC-31336) Change Standalone path automatically changes working dir
* [DTRC-31341](https://youtrack.jetbrains.com/issue/DTRC-31341) Main thread should be the first one (Rider integration)
* [DTRC-31342](https://youtrack.jetbrains.com/issue/DTRC-31342) DPA: enable per run-configuration
* [DTRC-31343](https://youtrack.jetbrains.com/issue/DTRC-31343) DPA: Filterning doesn't work for native code
* [DTRC-31344](https://youtrack.jetbrains.com/issue/DTRC-31344) Run->"Profile running process" usability