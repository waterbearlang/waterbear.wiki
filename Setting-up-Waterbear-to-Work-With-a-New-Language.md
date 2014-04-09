## Explanation
This page is intended to help you to understand everything required for getting a new language with no Waterbear support running in Waterbear.

## File Hierarchy 
To begin you should start by creating a new directory which will house all of your language specific config files. This file structure should look like this:  

    +waterbear  
      +languages  
        +myNewLanguage  
          +blocks  
          +examples  
          +templates  
            examples.html
            stage.html
          config.json  
          ide.js  
          -index.html  
          -runtime.html  
          runtime.js  
Items marked with "+" are folders while "-" marks files that are automatically generated.

##Getting Started
To get started you need at minimum  
* blocks  
* templates
* examples.html
* stage.html  
* config.json  
* ide.js  

### blocks
The folder blocks holds your block definitions.

### examples.html
The examples file holds menu definitions for the examples that you include in the examples folder. They are of the form:  
`<li><button class="load-example" data-example="EXAMPLE_FILE_NAME">Examples Name</button></li>
`  

### stage.html
Stage.html allows you to define the Stage which is where your languages code will be ran if it runs in the browser. A skeleton file for this looks like:  

    <div class="results">
        <div class="scripts_text_view"></div>
    </div>

### config.json
config.json holds information for the build script about your language. The file takes the form of:  

     {
	    "runsInBrowser": true, ;;can be true or false dictates whether the language will run in the browser or just display code
	    "plugins": ["blocktype1", "blocktype2], ;;a list of all the block categories you have defined
	    "runtimeLibs": [], ;;list of runtime libraries you use during runtime of code
                           ;;a good example of this would be if you are using a language to JS interpreter
                           ;;you would put the lib here
	    "styles": ["highlight-github"], ;;styles for the code can use highlight-github or nothing
	    "ideLibs": ["ajax", "beautify", "highlight", "events.min"] ;;libraries used by the IDE
                                                                   ;;include at least ajax and events.min
    }