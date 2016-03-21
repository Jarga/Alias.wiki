# Getting Started

The purpose of Alias is to enable testing teams to quickly build and maintain suites of automated tests.  Many UI test automation frameworks provide suggested patterns for creating tests but very few describe a way to easily create a scalable and maintainable set of shared code for large applications.

One of the most important aspects of a good UI test framework is the ability to react to changes made in the application under test. If a page or area of an application changes you don't want to have to change every script that tests that area, it just becomes unmaintainable. Alias provides an easy means to build an application test framework using the Page Object pattern that is resilient to change.

The other feature of Alias is that it abstracts the concept of the test automation driver. Many products (such as Selenium and CodedUI) have steep learning curves associated with them. Alias normalizes the concepts into very standard Object Oriented techniques and simplifies the concept of UI test automation. This provides a unique facade under which any UI automation driver can run, depending on which tools you or your company prefers, without changing the core interface.

## What is an Alias?

Most actions in the Alias framework require one thing: A reference to an element on the screen. Or, as I call it... an element *Alias*.

The [```Alias```](https://github.com/Jarga/Alias/blob/master/Aliases.Common/Shared/Types/Alias.cs) data type is a container to hold data about a page element.  The framework uses that data to construct ways of finding an element or elements on the page and then you perform actions or assertions on the element(s) returned.

That's the basics.

## Enough with the talk, show me code

Let's start with the [```Aliases.Example```](https://github.com/Jarga/Alias/tree/master/Aliases.Example) project in the main repository.

This example project has one very [basic example test](https://github.com/Jarga/Alias/blob/master/Aliases.Example/Tests/Example.cs). The test does only a few things:

1. Open a webpage to Google.com
2. Types "Testing" into the search box
3. Clicks the search button
4. Verifies that the google search page is opened

This is the method:
```c#
[Fact]
[CustomTrait("Suite", "Example")]
public void Search_Google()
{
    var webSearch = new GoogleSession(TestConfiguration)
                    .Open()
                    .Search("Testing");

    Assert.NotNull(webSearch);
}
```

### Let's break it down

The test appears to be very simple, and that is the purpose. Tests should always be readable, even to someone who is not experienced in UI test automation.  If you can't look at a test and have a rough idea what it is intended to do then it
then it probably needs to be simplified.

#### A. Line 1: Sessions

A test automation session is intended to contain everything you need in order to open the application under test (Note: Just 'Open' not 'Login To'). Every test should be repeatable and runnable on its own (if possible), so every test should be able to open it's own session of the application.

The first line of the example test initializes the test scenario:

```c#
var webSearch = new GoogleSession(TestConfiguration)
```

```TestConfiguration``` is a property of the ```BasicXUnitTests``` class which acts as an easy interface into XUnit's TestOutput and initializes all of the settings that the test will be running with.

The ```TestConfiguration``` implementation is part of the Driver packages (such as ```Aliases.Drivers.Selenium```), it gathers configurations such as the test environment type (Dev, QA, Prod, etc), the BaseTestUrl (optional), the Driver that will be used in the test, and the browser that will be used in the test.

All of these configurations except for the driver can be set two ways currently: using Process level environment variables or the ```App.config``` file

This is the ```App.config``` for the example project:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<configuration>
  <appSettings>
    <add key="TestAutomationUrl" value="https://www.google.com/"/>
    <add key="TestAutomationEnvironment" value="QA"/>
    <add key="TestAutomationBrowser" value="chrome"/>
  </appSettings>
</configuration>
```

This would set the base test url to 'https://www.google.com/', the environment to QA, and the test browser to chrome.

However, the TestAutomationUrl and the TestAutomationEnvironment are intended to be consumed by the application framework, so they are only recorded and exposed through the ```TestConfiguration``` property of the ```BasicXUnitTests``` class. They are exposed via the ```TestConfiguration.BaseTestUrl``` and the ```TestConfiguration.TestEnvironmentType``` properties.

Notice their use in ```GoogleSession.cs```:

```c#
private string GetEnvironmentUrl()
{
    if (string.IsNullOrWhiteSpace(TestConfiguration.BaseTestUrl))
    {
        switch (TestConfiguration.TestEnvironmentType)
        {
            default:
                return "https://www.google.com/";
        }
    }

    return TestConfiguration.BaseTestUrl;
}
```

This would be where the URLs for the test environments would be stored, or if you have dynamic URLs they would be retrieved here. The example project is skipping the check for environment type if the TestUrl is set.

#### B. Line 2: Open

```c#
.Open()
```

I know what you are probably thinking: *Oh! I know what that does!*

Well, you are right, it opens the page!

However, there one very important aspect to note about this simple ```Open()``` method:

```c#
public GoogleBasePage Open()
{
    Open(GetEnvironmentUrl());
    Maximize();

    return New<GoogleBasePage>();
}
```

*It returns the object representation of the page you are opening.*

[This is one of the core concept of the PageObject pattern in Test Automation.]( http://martinfowler.com/bliki/PageObject.html)

#### C. The PageObject (GoogleBasePage.cs)

PageObjects are the core design pattern used in Alias and in many test automation frameworks. Here is a PageObject from the example project:

```c#
public class GoogleBasePage : WebPage
{
    public Alias QueryBox = new Alias() { Name = "q" };
    public Alias SubmitQuery = new Alias() { Css = "[name=btnK], [name=btnG]" };

    public GoogleBasePage(ITestConfiguration testConfig) : base(testConfig)
    {
        EnsureElementLoaded(QueryBox, null, "Google page failed to load.");
    }

    public WebSearchResults Search(string value)
    {
        Type(QueryBox, value);
        Click(SubmitQuery);

        return New<WebSearchResults>();
    }
}

```

There are several important aspects to this PageObject.

<ol>
  <li>
    Element definitions (The Aliases) are visible in the page.
    <br/>
    <p>By having the definitions in the page and by having those definitions strongly typed it makes it really easy to infer the impact of a change to one of the Aliases (a.k.a selectors).</p>
  </li>
  <li>
    In the constructor a call to <code>EnsureElementLoaded</code> is made.
    <br/>
    <p>This is an extremely important concept. This is what's called a <i>Guard Assertion</i>. A Guard Assertion in test automation is when you perform a UI action and during the execution of that action, if the action failed, the framework will trigger an event that will (optionally) fail the test quickly.</p>
    <br/>
    <i>Consider a parallel in this manual test scenario:</i>
    <br/>
    <p>You are going to test an application. You open the browser to the url that the application is supposed to be at, but nothing comes up. Do you continue trying to look for the user name input? No. There is nothing there. Why would you do that? <i>That's just silly.</i></p>
    <br/>
    <p>It's the same with a test automation script. The constructors of the PageObjects give you a location to ensure all your assumptions about the state of the page are met. That allows anyone else who uses that page object to feel comfortable that when they perform an action on that object that it is in a state that the action can actually be performed.</p>
  </li>
  <li>
    The only available action on the page (<code>Search()</code>) returns the next PageObject.
    <br/>
    <p>Not all actions bring you to new pages, but when they do, you should return the page that you are going to.  This gives you the ability to chain actions and create a fluent API that is easy to understand and build upon.</p>
  </li>
</ol>

#### D. Line 3: Search

The last action in the test is the following:

```c#
.Search("Testing");
```

Notice in the test itself that we do not reference any fields directly.  All interaction with the page is through actions implemented in the page object. 

The tests should not need to know anything about the intricacies of interacting with the page, only that it can perform some action. This separation is what allows the tests to be readable and intuitive.

#### E. Line 4: Assert

```c#
Assert.NotNull(webSearch);
```

This line is not required in this particular test because the act of searching will verify that the search page appeared (Using the Guard Assertion pattern i mentioned earlier). However, every test should really have at least one assertion and on any non trivial tests you can potentially have many assertions (Such as asserting that page data matches expected values).

#### F. Project Structure

Notice the following folder structure from the example project:

* Solution
  * Application
    * Google
      * Pages
        * Search Results
          * WebSearchResults.cs
      * GoogleSession.cs
      * GoogleBasePage.cs
  * Tests
    * Example.cs

Structure is very important in a large test automation project.  While it may not seem important when you are only testing one or two pages, it becomes really important when you get to a large application framework.

While the following folder structure is not required, it is highly recommended that you follow it or a similar pattern when creating your applications framework.

Basics:

1. The application code and the Tests are in different root directories
2. Pages in the application code are logically separated based on how application areas. e.g. if you have a Users area of the application and it has 4 pages, they would all go under the Users directory.
3. While the example project does not show it, Tests should also have logical folder separations and tags based on application areas.
4. Shared components should be put in a Components directory in the root Application directory.
5. Shared page layout should be at the root Application directory or in a Layout directory in the root.
6. Other shared code should go in a directory at the same level as the root Application and Tests directory

It seems simple, but having rules around project structure up front will allow new automation engineers to develop faster and help further reduce the learning curve for test automation.