CliWrap v3.0 introduced a lot of breaking changes. This guide should cover most of the common scenarios with suggestions how to migrate to the latest version of CliWrap. If you still have problems or questions, create a [new issue](https://github.com/Tyrrrz/CliWrap/issues).

# Basic execution scenarios

**CliWrap v2.5**

```csharp
var result = await Cli.Wrap("cli.exe")
    .SetArguments("Hello world!")
    .ExecuteAsync();

var exitCode = result.ExitCode;
var stdOut = result.StandardOutput;
var stdErr = result.StandardError;
var startTime = result.StartTime;
var exitTime = result.ExitTime;
var runTime = result.RunTime;
```

**CliWrap v3.0**

```csharp
var result = await Cli.Wrap("cli.exe")
    .WithArguments("Hello world!")
    .ExecuteBufferedAsync();

var exitCode = result.ExitCode;
var stdOut = result.StandardOutput;
var stdErr = result.StandardError;
var startTime = result.StartTime;
var exitTime = result.ExitTime;
var runTime = result.RunTime;
```

If you're not interested in buffering stdout and stderr, you can now also do the following:

```csharp
var result = await Cli.Wrap("cli.exe")
    .WithArguments("Hello world!")
    .ExecuteAsync();
```

# Command configuration

## Setting arguments

**CliWrap v2.5**

```csharp
Cli.Wrap("foo").SetArguments("bar baz");
```

**CliWrap v3.0**

```csharp
Cli.Wrap("foo").WithArguments("bar baz");

// -or-

Cli.Wrap("foo").WithArguments(a => a.Add("bar").Add("baz"));
```

## Setting working directory

**CliWrap v2.5**

```csharp
Cli.Wrap("foo").SetWorkingDirectory("path")
```

**CliWrap v3.0**

```csharp
Cli.Wrap("foo").WithWorkingDirectory("path")
```

## Setting environment variables

**CliWrap v2.5**

```csharp
Cli.Wrap("foo")
    .SetEnvironmentVariable("var1", "value1")
    .SetEnvironmentVariable("var2", "value2")
```

**CliWrap v3.0**

```csharp
Cli.Wrap("foo").WithEnvironmentVariables(e => e
    .Set("var1", "value1")
    .Set("var2", "value2"));
```

## Configuring validation

**CliWrap v2.5**

```csharp
Cli.Wrap("foo")
    .EnableExitCodeValidation(true)
    .EnableStandardErrorValidation(true)
```

**CliWrap v3.0**

```csharp
Cli.Wrap("foo")
    .WithValidation(CommandResultValidation.ZeroExitCode);

// -or-

Cli.Wrap("foo")
    .WithValidation(CommandResultValidation.None);
```

\* Note, standard error validation has been removed entirely.

\*\* Note, other configuration options (encoding, callbacks, etc) no longer exist and have been replaced with different execution models.

\*\*\* Note, in addition to the changes listed above, `WithXyz()` methods now return new immutable objects, instead of modifying the original instance.

# Setting encoding

**CliWrap v2.5**

```csharp
await result = Cli.Wrap("foo")
    .SetStandardOutputEncoding(Encoding.UTF8)
    .SetStandardErrorEncoding(Encoding.UTF8)
    .ExecuteAsync();
```

**CliWrap v3.0**

```csharp