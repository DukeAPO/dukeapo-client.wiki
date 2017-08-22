## Background

This goes over how to add a new section to the website. 

The JavaScript framework we use is called React. A JavaScript framework is just a system that builds on normal JavaScript that gives us more useful features and tools.

One of the best features of React is **components**. They let you break down a complicated mockup or website into smaller parts that you can reuse. For instance, if you have a section with five FAQs and each with a title and body, you can make a FAQ component and a FAQ section component. The FAQ component would define what a single FAQ looks like and the FAQ section component would then make five of these and feed in the necessary data.

## Creating a section component

Let's start by creating a section component. All of our components go in the components folder here: `dukeapo-client/components/`. Make a new folder for your section, e.g. `mkdir WelcomeSection`. 

Inside that folder, we need two files to start with, a JavaScript file and a CSS file. I would name mine `WelcomeSection.js` and `WelcomeSections.css` for instance.

The JS file defines both the structure of the section (ie. is there heading? are there pictures? etc.) as well as any actions (e.g. clicking on this button will send you there). The CSS file styles the section by setting the size, color, font, opacity, etc. of objects. Note that there's no HTML file b/c our HTML actually is inside the JS file.

## Creating a basic JavaScript file

### Imports

Open up your JavaScript file. Begin by importing a few things:

```
import React from 'react';
import classes from './WelcomeSection.css';
import banner from '../Assets/DukeApoBanner.png';
```

First thing we did above was to import React. You'll always need to do that since we're using React!
Next, import your CSS class you created as a variable. 
If you have any pictures you want to use that are hosted inside our repository, import those too. Note that `./` = same folder as this file whereas `../` = go up one folder. Those are called 'relative file paths' in case you want to look up how they work.

For more complicated sections, you'll also need to import other components in order to use them. This also lets us share code—for instance, if I make a button component, multiple sections can import it so we don't have to write it over and over again.

### JSX

JSX is basically just HTML inside a JavaScript file. Here's a basic structure:

```
export const WelcomeSection = () => (
  <div>
    <div className={classes.container}>
      <h1 className={classes.welcomeHeader}>Welcome to Duke Alpha Phi Omega!</h1>
      <p className={classes.welcomeText}>
        words go here... 
      </p>
    </div>
  </div>
)
export default WelcomeSection;
```
If you want some good examples, I usually just look at the HackDuke [website](hackduke.org) and its [repository](https://github.com/hack-duke/hackduke-code-for-good-website/tree/master/src/components)


## CSS

Sample CSS could look like this:

```
.container {
	width: 100%;
	height: 100%;
	background-size: 100% 100%;
	background-repeat: no-repeat;
}

.tracksHeader {
	line-height: 1em;
	color: white;
	font-size: 5em;
	letter-spacing: 5px;
	margin: 0;
	padding: 0;
	text-align: center;
}

.tracksText {
	color: white;
	line-height: 2em;
	margin: 0 12vw;
	padding: 50px 0 0 0;
	text-align: left;
}
```

To get CSS right, it's mostly a lot of Googling things like "how to get text to change color on hover" and copy/pasting until it works.

## Using your section

Now that you made your section component, you have to use it in the Home page so it actually shows up.

Go and open up `dukeapo-client/src/home/index.js`. 

You can probably figure out just my looking through the file, but all you have to do now is:

Import your component `import WelcomeSection from '../../components/WelcomeSection';`

Add it to the navbar so you can scroll to it. Note that this doesn't apply to all sections:
```
      {
        label: 'Welcome',
        scrollToId: 'WelcomeSection'
      },
```

Lastly, add it to the JSX inside this file:
```
    return (
      <div>
        <Header navigation={navigation}/>
        <Image src={banner}/>
        {WelcomeSection}
        {statistics}
        {whatWeDo}
        <Footer/>
      </div>
    );
```
