# Learn HTML

### HTML doctype
> `<!DOCTYPE html>`

### HTML element
Website require html elements to be read by browsers.
> `<html lang="en">`<br>
`</html>`

### Comments
Content in a HTML file that is not displayed by a browser.
> `<!-- Write your comments here --> `

### Meta
Metadata describing the website.
> `charset` character encoding; UTF-8 must be used when this attribute is used because UTF-8 is the only HTML5 supported encoder.

### Viewport
Scales content to be viewed correctly on all devices.
> `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`

# Learn basic CSS
### Class selectors
Used more commonly than type and id selectors.
> `<div class="">`<br>
> `.div`

# Learn CSS colours

### Gradients
Enables gradients in element colours.
> `linear-gradient(gradientDirection, color1, color2, ...);`

### Box Shadow
Applies shadows to elements.
> `box-shadow: offsetX offsetY blurRadius spreadRadius color;`

### Alpha values
Adds opacity to colours.
> `rgba(0,0,0,0%)` adds opacity using RGB values<br>
> `hsla(0,0%,0%,0%` adds opacity using HSL values

# Learn HTML forms
### vh
The vh unit stands for viewport height, and is equal to 1% of the height of the viewport. This makes it relative to the viewport height.
> `100vh`

### Using the margin attribute to remove the horizontal scrollbar
Set the margin in the body element to 0.

### Form method attribute
Form data can be sent to the action URL using either POST or GET.
> `<form action="" method="get">`<br>
> `<form action="" method="post">`

### Linking labels and form elements
This can be done by adding identifying attributes to both fields
> `<label for="name">`<br>
> `<input type="text" id="name">`

### rem
Unit that is relative in size to the font size in the html element.

### Form types
> `text` allows any text in the input.<br>
> `email` only allows emails with an @ and a . in the address.<br>
> `password` obscures the text and warns if the website does not use HTTPS.<br>
> `file` allows users to upload files as part of the form.<br>
> `number` allows numerical characters in the input field.<br>
> > 'min' and 'max' attributes can be added to this type to set min and max allowable values.

### pattern
Sets requirement for characters and minimum length in a password type input.
> `[a-z0-5]{8,}`

### Dropdown menus
These can be made using the select and option elements.
> `<select>`<br>
> `<option value=""></option>`<br>
> `<option value="1"></option>`<br>
> `<option value="2"></option>`<br>
> `<option value="3"></option>`<br>
> `<option value="4"></option>`<br>
> `</select>`

### Styling input according to attributes
> `input[name="password"]`

# Learn the CSS box model

### Rotating an element
> `transform: rotate(0.0deg);`

Add a - for counterclockwise rotation.