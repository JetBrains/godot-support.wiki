Rider has a built-in support for the [doctest](https://github.com/onqtam/doctest) unit testing framework, which is used in Godot. However some additional customization is provided in the Godot support plugin to avoid the need of manual settings customization.

1. Follow the Godot [docs](https://docs.godotengine.org/en/stable/contributing/development/core_and_modules/unit_testing.html) with additional `vsproj=yes`. Something like `scons vsproj=yes dev_build=yes tests=yes` would be sufficient for most cases.

2. Open sln in Rider

3. Build the solution in Rider

4. Open .h file with a specific test. For example 'godot/modules/noise/tests/test_fastnoise_lite.h', test '[FastNoiseLite] Basic noise generation'.

5. One of the ways to run or debug a test is from the gutter-mark.
<img width="750" alt="image" src="https://github.com/user-attachments/assets/bb511563-f656-47c2-8818-cdd3a51ad054" />

6. For Rider 2025.1 an additional step is required. Open Project Properties on godot project in Rider and add `--test`
<img width="1530" alt="image" src="https://github.com/user-attachments/assets/f6c43ccf-8548-4ffa-9f20-3a3df52ae486" />

Fixes made in Rider 2025.2:
* [RIDER-122019](https://youtrack.jetbrains.com/issue/RIDER-122019) Godot doctest Unit Tests - Stuck in 'pending'
* [RIDER-124763](https://youtrack.jetbrains.com/issue/RIDER-124763) Godot project properties on *nix is not showing Cpp properties and Cpp TestRunner properties