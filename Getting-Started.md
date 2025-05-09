This page walks you through getting started with Pulumock, covering installation, basic usage, and guidance on what to do next.

## Installation

Install the [Pulumock NuGet package](https://www.nuget.org/packages/Pulumock) in your testing project:
```shell
dotnet add package Pulumock
```

## Usage

Here’s a simple step-by-step example:

#### 1. Create a FixtureBuilder
Begin by instantiating a `FixtureBuilder` in your test method or wherever appropriate in your codebase:
```csharp
[Fact]
public async Task ExampleTest() 
{
    var fixtureBuilder = new FixtureBuilder();
}
```

#### 2. Add Mocks
Add desired mocks:
```csharp
[Fact]
public async Task ExampleTest() 
{
    var fixtureBuilder = new FixtureBuilder()
        .WithMockResource(new MockResourceBuilder<ResourceGroup>()
            .WithOutput(x => x.Location, "swedencentral")
            .Build()); 
}
```

#### 3. Execute Test
Build the `FixtureBuilder` to run the Pulumi program in test mode, resulting in a `Fixture` object 
that captures the simulated deployment state without performing any real infrastructure changes:
```csharp
[Fact]
public async Task ExampleTest() 
{
    var fixtureBuilder = new FixtureBuilder()
        .WithMockResource(new MockResourceBuilder<ResourceGroup>()
            .WithOutput(x => x.Location, "swedencentral")
            .Build()); 
    
    var fixture = await fixtureBuilder
        .BuildAsync(async () => await CoreStack.DefineResourcesAsync()); // Your code that creates resources.
}
```

#### 4. Extract information & Write Assertions
Use convenient extension methods to extract information from the `Fixture` and write your assertions:
```csharp
[Fact]
public async Task ExampleTest() 
{
    var fixtureBuilder = new FixtureBuilder()
        .WithMockResource(new MockResourceBuilder<ResourceGroup>()
            .WithOutput(x => x.Location, "swedencentral")
            .Build()); 
    
    var fixture = await fixtureBuilder
        .BuildAsync(async () => await CoreStack.DefineResourcesAsync()); // Your code that creates resources.
    
    var resourceGroup = fixture.Resources.Require<ResourceGroup>();
    var location = await resourceGroup.Location.GetValueAsync();
    
    location.ShouldBe("swedencentral");
}
```

## Next Steps

For more use cases, view the [Cheat Sheet](https://github.com/Pulumock/Pulumock/wiki/Cheat-Sheet). 

You can also explore the [Examples project](https://github.com/Pulumock/Pulumock/tree/main/Source/Example) for a practical, real-world demonstration of Pulumock in action.