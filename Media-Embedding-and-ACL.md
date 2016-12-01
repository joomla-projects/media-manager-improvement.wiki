# Work in progress, no comments while marked as such

The embedding of media references for processing and the associated presentation to the user in a secure way has proven a topic of controversie in terms of performance and security.

## Presentation options in content

The user will have "editor buttons" to select the media to be inserted in the content. User is not concerned how the insertion and processing and representat takes place.

### Media tag
Abstract representation of a media asset by a unique identifier
Example for image with uuid of 42

#### Presentation

`{{image 42}}`

#### Matching

`(?:\{\{\s*?)(image|video|pdf|audio)(?:\s*?)(\d+)(?:\s*?\}\})`

* $1=image or video
* $2=unique id

### Media tag Plus

"Same" as Media tag but extended with a div wrapper to have a basic visualisation in the editor

#### Presentation

`<div style='height:300px; width:400px; background-color:grey; float:right'>{{image 42}}</div>`

#### Matching

`(?:<div[^>]+>\s*?\{\{\s*?)(image|video|pdf|audio)(?:\s*?)(\d+)(?:\s*?\}\}\s*?</div>)`

* $1=image or video
* $2=unique id


### Direct link

