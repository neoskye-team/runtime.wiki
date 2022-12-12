Thanks for trying out Neoskye!

Because currently the engine isn't uploaded to NuGet yet (and won't be uploaded in the near future) you need to do some initial setup.

Requirements:
- Git
- `SDL2`, `SDL_ttf` and `SDL_image` libraries
- .NET 7 (or higher)

1. Create a new folder and give it a name, `neoskye` in this example.
2. In your `neoskye` folder, create a new folder names `games`
3. Still in the `neoskye` folder, run `git clone https://github.com/neoskye-team/engine.git && git clone https://github.com/neoskye-team/tools.git`.
4. Make sure to build the tools by running `dotnet build` in the `tools` folder
6. Now, in your `games` folder, make a new folder called `MyGame`
7. In this MyGame folder, create 2 directories: `Content` and `Configuration`
8. Create a new file in your `Configuration` folder named `Content.yml` and copy the [default configuration](https://gist.github.com/zTags/ed2edf4e45d718d869eb4910f947c553) into it.
8. Still in your MyGame folder, create your project by running `dotnet new sln && dotnet new console -o Source`
9. In the `Source` folder, run `dotnet add reference ../../../engine/engine.csproj && dotnet tool install --add-source ../../../tools/Neoskye.Content/nupkg`
10. Open your `Source.csproj` file and add this:<pre><code>&lt;Target Name="NeoskyeBuildContent" AfterTargets="Compile"&gt;
&nbsp;&nbsp;&lt;Exec
&nbsp;&nbsp;&nbsp;&nbsp;Command = "dotnet ns-content ../Configuration ../Content $(MSBuildProjectDirectory)/bin/$(Configuration)/$(TargetFramework)/Content"
&nbsp;&nbsp;/&gt;
&lt;/Target&gt;
</code></pre>
  This will call the content builder after your project's code finished building.
11. Copy your SDL libraries to `bin/[Debug|Release]/.net7.0/runtimes/[your runtime]`
12. Confirm that everything works by running `dotnet build`

You're now oficially done with setting up your Neoskye project, well done!
