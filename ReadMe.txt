To create an empty Template to solve your puzzles:

Requirements:
- .NET 11 SDK  (check with: dotnet --list-sdks)
- VS Code with the "C# Dev Kit" extension

Repository layout:
- AdventOfCodeNet11\            the WinForms app (your puzzle solutions)
- FileGeneratorForAocNet11\     one-time generator for the Year/Day files
- .vscode\launch.json           Build / Run / Build & Run launchers
- .vscode\tasks.json            build tasks (Ctrl+Shift+B builds AdventOfCodeNet11)

Editor settings:
  Tab size      = 2
  Indent size   = 2
  Tab character = Insert spaces

Instructions (VS Code, "Run and Debug" panel):
- Run "Build & Run: FileGeneratorForAocNet11 (Console)" !!
  It creates the Year/Day folders + files inside "AdventOfCodeNet11\"
  and adds them to "AdventOfCodeNet11.csproj".
- Run "Build & Run: AdventOfCodeNet11 (WinForms)"

- Press some random buttons on the GUI to see if you get "0" everywhere.
- You can now delete the "FileGeneratorForAocNet11\" folder and its entries in
  .vscode\launch.json + .vscode\tasks.json, we'll never need it again.

Info:
- foreach Part of each Day in Every-Year of AOC
  you can write your C#-code in a dedicated class.
- Insert "Input" and "Test-Example-Input" for this day and Rebuild
- Pressing the corresponding button on the MainForm, 
  the Day-Part will be executed with both of them 
  ("Input" and "Test-Example-Input").
  The Framework will only measure the time for the real "Input"
  
  The Result in the MessageBox is already copied to Clipboard.
  
  So when you're sure it's the result you want to try,
  you can click the link at the top of the class and paste your result.

Best Regards
Collin

PS: Try compressing the folder again and see how it compares to the initial ".zip" :-)
