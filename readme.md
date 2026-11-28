# ExCSS StyleSheet Parser for .NET

ExCSS (Pronoundec Excess) is a CSS 2.1 and CSS 3 parser for .NET.

The goal of ExCSS is to make it easy to read and parse stylesheets into a friendly object model with full LINQ support.

## Why this old fork?

We are using this package in FieldWorks to programmatically generate valid CSS rules. We contributed several bugfixes but they were not accepted into the project before they changed their API and moved to version 3. This is working fine for us so the update did not seem worth the cost.

## NuGet

Install the pagckage from the NuGet Package Manager or via command line

    Install-Package SIL.ExCSS

## Lexing and Parsing - How it all Works

ExCSS uses a Lexer and a Parser based on a CSS3-specific grammar.  The Lexer and Parser read CSS text and parse each
character as individual tokens run against a complex set of rules that define what CSS segment each token represents.
Once parsed, the input styles sheet is turned into a standard .NET object model.  That means it's
fully queryable using Linq to objects.

### A basic example

    var parser = Parser();
    var stylesheet = parser.Parse(".someClass{color: red; background-image: url('/images/logo.png')");

    var imageUrl = stylesheet.Rulesets
                .SelectMany(r => r.Declarations)
                .FirstOrDefault(d => d.Name.Equals("background-image", StringComparison.InvariantCultureIgnoreCase))
                .Term
                .ToString(); // Finds the url('/images/logo.png') image url

## CSS 3 Compatible

The project has a growing suite of tests.  Currently the tests account for and pass all CSS Level 3 selector definitions
found in [the W3 CSS 3 Release Candidate documentation](http://www.w3.org/TR/2001/CR-css3-selectors-20011113/)


## Building and releasing

    dotnet build ExCSS.sln -c Release
    dotnet test ExCSS.sln -c Release

The package is published to NuGet as `SIL.ExCSS`. To release, set `<Version>` in `ExCSS/ExCSS.csproj`, merge to
`master`, and push a tag named `v<Version>` (for example `v2.1.0`). The `build-test` workflow publishes tagged builds.
