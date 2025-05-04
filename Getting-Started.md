Welcome to the Pulumock wiki!

This wiki covers installation and basic usage, along with cheat sheets and examples for common use cases to help you effectively integrate Pulumock into your workflow.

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

#### 2. Apply Mocks
Use the builder pattern to add any required mocks to your fixture:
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

#### 3. Build the Fixture & Write Assertions
Build the fixture to run your test setup, then use convenient extension methods to write your assertions:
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
    
    var resourceGroup = fixture.StackResources.Require<ResourceGroup>();
    var location = await resourceGroup.Location.GetValueAsync();
    
    location.ShouldBe("swedencentral");
}
```

## Next Steps

For more use cases, view the [Cheat Sheet](https://github.com/Pulumock/Pulumock/wiki/Cheat-Sheet). 

You can also explore the [Examples project](https://github.com/Pulumock/Pulumock/tree/main/Source/Example) for a practical, real-world demonstration of Pulumock in action.