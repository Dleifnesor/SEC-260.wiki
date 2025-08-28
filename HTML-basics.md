# HTML Basics and Elements

## What is HTML?

HTML (HyperText Markup Language) is the standard markup language used to create web pages. It uses a system of tags to structure content and define how it should be displayed in web browsers.

## Hypertext

**Hypertext** refers to text that contains links connecting multiple web pages together. These links allow users to navigate between different pages and resources on the web by clicking on them. This interconnected system of linked documents forms the foundation of the World Wide Web.

## HTML Elements

HTML elements are the building blocks of web pages. They consist of tags that tell the browser how to structure and display content.

### Basic Element Structure

HTML elements typically follow this pattern:
```html
<tagname>content</tagname>
```

- **Opening tag**: `<tagname>` - starts the element
- **Content**: the actual text or other elements inside
- **Closing tag**: `</tagname>` - ends the element (note the forward slash)

### Headers

Headers are HTML elements used to define headings and indicate the hierarchical structure of content on a webpage. They range from `<h1>` (most important) to `<h6>` (least important).

#### Header Examples

```html
<h1>Main Title</h1>
<h2>Section Heading</h2>
<h3>Subsection Heading</h3>
<h4>Sub-subsection Heading</h4>
<h5>Minor Heading</h5>
<h6>Smallest Heading</h6>
```

#### Header Usage Guidelines

- Use `<h1>` for the main page title (typically only one per page)
- Use `<h2>` through `<h6>` to create a logical hierarchy
- Don't skip heading levels (don't jump from `<h2>` directly to `<h5>`)
- Headers help with SEO and accessibility

### Attributes

HTML elements can include **attributes** that provide additional information about the element:

```html
<h1 id="main-title" class="header-style">Welcome to My Website</h1>
```

Common attributes include:
- `id` - unique identifier for the element
- `class` - CSS class name for styling
- `title` - tooltip text that appears on hover

## Best Practices

1. Always close your tags properly
2. Use semantic HTML elements that describe your content
3. Maintain proper nesting and indentation
4. Use lowercase for tag names and attributes
5. Quote all attribute values