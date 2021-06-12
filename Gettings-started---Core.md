Start with install package [HtmlMakerKit.Core](https://www.nuget.org/packages/HtmlMakerKit.Core)

This library delivers main class named `HtmlElement` (from namespace `HtmlMakerKit.Core.Element`) that allow to create html element with attributes and inner content.

```c#
HtmlElement html = HtmlElement.New("div");
```

### HtmlElement core properties

```c#
HtmlElement html = HtmlElement.New("div");
html.InnerHTML = "Hello!";
html.Attributes.Add("class", "margin-16");
html.ChildElements.Add(HtmlElement.New("p"));
```

### HtmlElement extensions methods

#### Adding children
```c#
HtmlElement html = HtmlElement.New("div").AddChildren(
   HtmlElement.New("p"),
   HtmlElement.New("a"),
);
```

#### Adding inner text
```c#
HtmlElement html = HtmlElement.New("div").SetInnerHTML("Hello world!");
```

#### Adding attributes
```c#
HtmlElement htmlLink = HtmlElement.New("link").AddAttibutes(
   ("rel", "stylesheet"),
   ("href", "http://example.org/style.css")
);
```

### Checking if element has

#### specyfic child
```c#
HtmlElement html = HtmlElement.New("div");
html.ChildElements.Add(HtmlElement.New("p"));
bool hasParagraph = html.HasChild((child) => child.Markup == "p");
```

#### specyfic attribute
```c#
HtmlElement html = HtmlElement.New("div");
html.AddAttibutes("hidden");
bool isHidden = html.HasAttribute("hidden");
```

#### any inner html
```c#
HtmlElement html = HtmlElement.New("div").SetInnerHTML("Hello");
bool hasInnerText = html.HasInnerHTML();
```

#### something
```c#
HtmlElement html = HtmlElement.New("div").AddChildren(
	HtmlElement.New("p")	
);
bool hasSomething = html.HasContent();
```
