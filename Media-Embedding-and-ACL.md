> # Notice
> This chapter needs to be reviewed by a project member as it doesn't contain accurate information anymore!

The embedding of media references for processing and the associated presentation to the user in a secure way has proven a topic of controversie in terms of performance and security.

## Presentation options in content

The user will have "editor buttons" to select the media to be inserted in the content. User is not concerned how the insertion and processing and representat takes place.

## Media tag
Abstract representation of a media asset by a unique identifier
Example for image with uuid of 133742

#### Basic Presentation

`{{image 133742}}`

##### Matching

`(?:\{\{\s*?)(image|video|pdf|audio)(?:\s*?)(\d+)(?:\s*?\}\})`

* $1=image or video
* $2=unique id

#### Extended Presentation

"Same" as basic Media tag but extended with a div wrapper to have a basic visualisation in the editor. Extended presentation attributes are packed in a div wrapper for the sole purpose of presentation in  the editor view. The attributes serve as a basic wysiwig aproximation and the entire patter is replaced in the presention.

`<div style='height:300px; width:400px; background-color:grey; float:right'>{{image 42}}</div>`

#### Matching

`(?:<div[^>]+>\s*?\{\{\s*?)(image|video|pdf|audio)(?:\s*?)(\d+)(?:\s*?\}\}\s*?</div>)`

* $1=image or video
* $2=unique id

### Pro
* output agnostic
Fleixible as the represention is output agnostic the 

### Contra

## Direct link

