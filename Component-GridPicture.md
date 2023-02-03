The GridPicture component can show completely different images at different breakpoints

A React Component linking multiple Guardian Grid Image library images (https://media.gutools.co.uk/search) with a PICTURE html tag containing multiple SOURCE tags and a fallback IMG tag.

Props supplied are ->
1. sources: [GridImage Props]
2. fallback: : ImageId, Unique identifier taken from image path in (media.gutools.co.uk/images/...)
3. fallbackSize: string, Comma separated string for each for given media size conditions
4. altText : string, Descriptor
5. fallbackImgType: Image format ('jpg | png')

PROCESS =>
Loop through each **source**
* Create <**picture** className=’<name>’>
* N x Create <**source**
sizes=’??,??’ [GridSlot.size]
media=’min-width>739’ [GridSlot.media]
srcSet=‘https://media.guim.co.uk/<ImageId>/500.jpg 500w, https://media.guim.co.uk/<ID>/140.jpg 140w,’ [] >	
* <**img** class=”<Name-image>” sizes="(max-width: 739px) 140px, (max-width: 979px) 500px, (max-width: 1140px) 500p, 500px" 
srcset="https://media.guim.co.uk/81d6bda5f74a84b952e7162d553ae71499c0c7ed/0_9_540_324/140.png 140w,     https://media.guim.co.uk/81d6bda5f74a84b952e7162d553ae71499c0c7ed/0_9_540_324/500.png 500w" src="https://media.guim.co.uk/81d6bda5f74a84b952e7162d553ae71499c0c7ed/0_9_540_324/500.png" alt="">

