# WET
## Pros
## Cons

# Bootstrap. 
## Pros 

*     Bootstrap is an open source front end framework used for Web application dev.  
*     Predefined classes that are used to construct the ui. 
*     Responsive classes use a 12 grid system for layout – adjusts the layout based on the screensize. 
*     Supports javascript components like tooltips, modal windows, alerts etc. Although requires popperjs to also be installed 
*     Fairly customizable 
*     Cross browser compatible. 
*     Good Documentation 
*     Mobile first styling 
*     Highly supported with many extensions 

## Cons 

*       Can require lots of style overrides and might require you to compile your own version to eliminate bloat and this can create slower loading times for users. - no purge CSS 

*     Requires special classes that create the look so will require some learning 

*     The look is all the same unless customized (which could be a pro depending on how it's used)

*     Somewhat complicated customization - Non customized look can take some work. 

*     Some components include embedded SVG's and can cause issues with some content security policies. Items included here are – accordion, close button, checkbox and radio, switches, navbar toggle buttons and more.  

In a takeaway, bootstrap is great for getting a website up and going with premade classes and styles but requires more work to configure if customization is what you are looking for. It would be difficult to extract away from bootstrap because of the encompassing nature of the tag structure. 
There may be room for the two to work together so adding tailwind after the fact may work (although untested to date). 

# Tailwind. 

Tailwind is a CSS utility framework. It is unlike other frameworks like bootstrap as tailwind doesn't provide any built in UI components. "Tailwind is written in PostCSS and configured in JavaScript, which means you have the full power of a real programming language at your fingertips." 

## Pros 

*     Use tailwind directly in your HTML. Style elements directly and quickly. No need to write the CSS yourself saving time. 

*     Predefined classes 

*     Very easily customized, All customization done in config file. 

*     Good documentation 

*     Responsive design 

*     Unused styles are purged making the file smaller (purge css) 

*     Headless UI plug in for adding components like bootstrap for menu, listbox, switch, radio and more.  

*     Mobile first styling 

*     Can also create components in separate style sheets if wanted. 

*     Implemented throughout DTS

## Cons 

*     Requires a bit of a learning curve to get used to how it works 

*     The classes can end up being quite long. 

*     There aren't components provided but there is a plug in that can be added called headless UI. 

*     Can lack consistency in similarly styled elements because of the high customizability 


Tailwind is very easy and quick to learn and an produce excellent results in little time. Because of its flexibility and versatility it would be recommended. Many react components have already been created using tailwind and can easily be adopted and molded to other projects.  