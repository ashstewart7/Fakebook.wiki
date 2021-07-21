```
import React, { Component } from 'react';
import "./createPost.css";
import sendApiData from './sendApiData.js';
```
See imports

***
```
    constructor(props) {
        super(props);
        this.state = {textContent: '', contentType:"text", videoType:"", mediaSource:"", userDetails:this.props.globals.userDetails};
        this.handleChange = this.handleChange.bind(this);
        this.handleSubmit = this.handleSubmit.bind(this);
        this.onContentTypeChange = this.onContentTypeChange.bind(this);
        this.onVideoTypeChange = this.onVideoTypeChange.bind(this);
        this.handleMediaSourceChange = this.handleMediaSourceChange.bind(this);
      }
```
See constructors

***
```
    handleChange(event) {
              this.setState({textContent: event.target.value});  
    }
    handleMediaSourceChange(event) {
      this.setState({mediaSource: event.target.value});  
    }
```
See Change Handlers

***

```
    async handleSubmit(event) {
        event.preventDefault();
        await sendApiData("create",this.state)
        console.log("Post submitted" , this.state)
        
      }
```
Prevent submit from doing anything. Send a post to the API which will create the post.

***

```
      onContentTypeChange(event) {
        this.setState({
          contentType: event.target.value
        });
      }
      onVideoTypeChange(event) {
        console.log("CHANGED")
        this.setState({
          videoType: event.target.value
        });
      }
```
See Change Handlers

***

```
              <form onSubmit={this.handleSubmit} id="createForm">
                  <h2>Enter text content in the box below:</h2>
                    <label id="contentbox">
                      Enter text content:<br />
```
Create form

***

```
<input className="textContentInput" type="text" onKeyPress={(e) => { e.key === 'Enter' && e.preventDefault(); }} value={this.state.textContent} onChange={this.handleChange} />
```
Crete text input, which doesn't submit when enter is pressed.
```
                    </label>
                    <div className="radioHolder">
```
Create radioHolder for post type

***

```
                        <input type="radio" id="text" value="text" checked={this.state.contentType === "text"} onChange={this.onContentTypeChange} />
                        <input type="radio" id="image" value="image" checked={this.state.contentType === "image"} onChange={this.onContentTypeChange} />
                        <input type="radio" id="video" value="video" checked={this.state.contentType === "video"} onChange={this.onContentTypeChange} />
```
Create radio buttons. In the CSS, these are made invisible but they have an id for the for attribute.

***

```
                        <label htmlFor="text" className="option text">Create text post</label>
                        <label htmlFor="image" className="option image">Create image post</label>
                        <label htmlFor="video" className="option video">Create video post</label>
```
Create labels, which is what you see.

The htmlFor means that when you click it, it works like clicking a radio button.
The CSS then gives whichever one has the same class as the active radio a different color.

***

```
                    </div>
                    {this.state.contentType==="video"?<div id="videoType" className="ratioHolder">
```
Add the video type selector only if video.

***

```
                        <input type="radio" id="youtube" value="youtube" checked={this.state.videoType === "youtube"} onChange={this.onVideoTypeChange} />
                        <input type="radio" id="mp4" value="mp4" checked={this.state.videoType === "mp4"} onChange={this.onVideoTypeChange} />
```
Create radio buttons. In the CSS, these are made invisible but they have an id for the for attribute.

***

```
                        <label htmlFor="youtube" className="option youtube">Upload youtube post</label>
                        <label htmlFor="mp4" className="option mp4">Upload MP4 post</label>
```
Create labels, which is what you see.

The htmlFor means that when you click it, it works like clicking a radio button.
The CSS then gives whichever one has the same class as the active radio a different color.

***

```
                    </div>:<></>}
                    {this.state.contentType==="text"?<></>:<input className="textContentInput" placeholder="Place Link here!" type="text" onKeyPress={(e) => { e.key === 'Enter' && e.preventDefault(); }} value={this.state.mediaSource} onChange={this.handleMediaSourceChange} />}
```
If image or video, also show the media source box.

***

```
              <input type="submit" value="Submit" />
            </form>
          </div>
        );
    }
}
```
Submit button