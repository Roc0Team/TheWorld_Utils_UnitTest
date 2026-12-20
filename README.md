# TheWorld_Utils_UnitTest

Test nativi portabili per `TheWorld_Utils`. Il progetto CMake genera un eseguibile standard eseguibile con CTest su Windows e Linux, senza dipendere da MSTest/Visual Studio Test Framework.

Da `TerrainTechDemo`:

```powershell
cmake --build .\build\out\cmake --config Debug --target TheWorld_Utils_UnitTest
ctest --test-dir .\build\out\cmake -C Debug -R '^TheWorld_Utils_UnitTest$' --output-on-failure
```

Su Linux:

```bash
cmake --build build/out/cmake-linux --target TheWorld_Utils_UnitTest
ctest --test-dir build/out/cmake-linux -R '^TheWorld_Utils_UnitTest$' --output-on-failure
```

L'eseguibile viene generato in `build/x64` con nome `TheWorld_Utils_UnitTest_d` in Debug e `TheWorld_Utils_UnitTest` in Release.
