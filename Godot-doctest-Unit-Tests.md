Rider has a built-in support for the [doctest](https://github.com/onqtam/doctest) unit testing framework, which is used in Godot. Additionally, the Godot support plugin provides extra customization to avoid the need for manual configuration.

# Steps to Run Godot Unit Tests in Rider

1. Follow the Godot [docs](https://docs.godotengine.org/en/stable/contributing/development/core_and_modules/unit_testing.html), adding `vsproj=yes` to the SCons command. For example:
`scons vsproj=yes dev_build=yes tests=yes`

2. Open the generated `.sln` file in Rider.

3. Build the solution in Rider.

4. Open a `.h` file with a specific test. 
For example: godot/modules/noise/tests/test_fastnoise_lite.h, test [FastNoiseLite] Basic noise generation.

5. You can run or debug a test using the gutter icon next to the test declaration.
<img width="750" alt="image" src="https://github.com/user-attachments/assets/bb511563-f656-47c2-8818-cdd3a51ad054" />

6. For **Rider 2025.1** an additional step is required. Open **Project Properties** on `godot` project in Rider and add `--test` to the Command Arguments.
<img width="1530" alt="image" src="https://github.com/user-attachments/assets/f6c43ccf-8548-4ffa-9f20-3a3df52ae486" />

# Fixes made in Rider 2025.2:

* [RIDER-122019](https://youtrack.jetbrains.com/issue/RIDER-122019) Godot doctest Unit Tests - Stuck in 'pending'
* [RIDER-124763](https://youtrack.jetbrains.com/issue/RIDER-124763) Godot project properties on *nix is not showing Cpp properties and Cpp TestRunner properties