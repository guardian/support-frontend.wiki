
A React Component linking the Guardian Grid Image library (https://media.gutools.co.uk/search) with an html IMG tag. 

Props supplied are ->
1. GridId : ImageId, Unique identifier taken from image path
2. sizes : string, Comma separated strings, indicating a set of source sizes for use with media size conditions (min/max)
3. srcSizes : number[], Sources resizes in array
4. altText : string, Descriptor
5. imgType? : Image format ('jpg | png') 
6. classModifiers? : string[], multiple css tag (--) modifiers

`<img class=”<Name-image>” `
`sizes="(max-width: 739px) 140px, (max-width: 979px) 500px, (max-width: 1140px) 500p, 500px" `
`srcset="https://media.guim.co.uk/81d6bda5f74a84b952e7162d553ae71499c0c7ed/0_9_540_324/140.png 140w,     https://media.guim.co.uk/81d6bda5f74a84b952e7162d553ae71499c0c7ed/0_9_540_324/500.png 500w" src="https://media.guim.co.uk/81d6bda5f74a84b952e7162d553ae71499c0c7ed/0_9_540_324/500.png" alt="">`





