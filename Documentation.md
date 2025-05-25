### Parse an HTML string:

```typescript
import { flow } from 'tag-flow'
const htmlContent = '<div><h1>Hello</h1> World!</div>';
const fl = flow(htmlContent);
console.log(fl.q("h1").html)
```
```html
<h1>Hello</h1>
```
```typescript
fl.q("h1").setName("h3")
fl.save("new.html");
```
```html
<div><h3>Hello</h3> World!</div>
```

### Query by:
* Tag name
  ```ts
  fl.q("div")
  ```
* Class
  ```ts
  fl.q(".className")
  ```
* ID
  ```ts
  fl.q("#myId")
  ```
* Inner HTML
  ```ts
  // Returns tags containing this text
  fl.q("*Hello")
  ```

### Edit Elements
```ts
// Add Element to .content
fl.q(".content").addElement({type: "text",text: "Hello World"} as TFText);
// Remove Element from .content
fl.q(".content").remove(0);
// Remove .content
fl.q(".content").remove();
// Remove all children of .content
fl.q(".content").innerHTML = "";
// or
fl.q(".content").removeChildren();
```

### Edit Attributes
```ts
// Add href attribute to all `a` tags
fl.q("a").attr("href", "https://google.com");
// Remove an attribute
fl.q("a").delAttr("href");
```

### Edit Inner HTML
```ts
// Add inner HTML to query result
fl.q(".content").innerHTML = "<h1>Good Morning</h1>";
// or
fl.q(".content").setInnerHTML("<h1>Good Morning</h1>");
// Get the raw inner HTML as a string
console.log(fl.q(".content").innerHTML);
```

### Edit Tag Names
```ts
// Change all `h1` to `h2`
const htmlContent = '<div><h1>Hello</h1> World!</div>';
const fl = flow(htmlContent);
fl.q("h1").name = "h2";
// or
fl.q("h1").setName("h2");
```