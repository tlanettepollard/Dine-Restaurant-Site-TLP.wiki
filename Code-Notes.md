### 10/31/2020 
Finally worked on page after a 2-month break to focus on work; worked on adjusting the positioning of the Features section card "Image Locally"; card-right was keeping the subsection from displaying as flex, column instead of  flex, row in mobile;
What I Learned -using the picture element with srcset and img to account for responsive sizes and hi-def. -using background-position-x and background-position-y.

***
### 02/19/2021 
Restarted project; learned about image-set (CSS) and picture element. 
The image-set() CSS function notation is a method of letting the browser pick the most appropriate CSS image from a given set, primarily for high pixel density screens.

Resolution and bandwidth differ by device and network access. The image-set() function delivers the most appropriate image resolution for a user’s device, providing a set of image options — each with an associated resolution declaration — from which the browser picks the most appropriate for the device and settings.

Learned about Mixins and using values for flex mix-in. You set the values based on what you want to do. 

***
### 02/21/2021
Learned not to make certain tasks over difficult; My events section doesn't need a slideshow. I just need to remove and add classes

***
### 02/23/2021
buttons: transparent for dark-colored backgrounds and dark for white colored backgrounds

***
### 2/24/2021 
Learned there is a difference between visibility: hidden and displayed: none. 

***
### 3/07/2021 
Learned that appearance: none removes the arrow on the selector. 

***
### 05/13/2021 
Will add an updated CSS Reset

***
### 05/16/2021 
Started working on file after time away. Started again. Erased code I had already. Won't do pull request yet. 

***
### 05/22/2021 
Just read an article about using custom HTML tags instead of divs. Thought this would be a great time to give it a try. However, I decided to continue as I was going. 

**Resources**
* [Death to the Div: Creating a Better HTML](https://levelup.gitconnected.com/death-to-div-creating-a-better-html-4775793270fc)

***
### 05/29/2021 
Learned about using px for root/html, then rem for components and em for text elements; Used 62.5% for html font-size based on 16px default size; set body to 10px in case 16px isn't recognized; modules (main elements) should be rem; text elements are em;

**Resources**
* [CSS-Tricks: Rems-Ems](https://css-tricks.com/rems-ems/)

***
### 05/30/2021 
Starting my page styling over. I feel like an imposter. I need to make it my own. I decided to use CSS Grid this time. I'm learning that I need to let flexbox work for me when I am positioning elements. 

***
### 05/31/2021 
Continuing with styling highlights and the rest of the page.

***
### 06/02/2021 
I used a transitions generator for Events section list items; I love flexbox and grid. It has made sizing the sections easier. 

**Resources**
* [Making CSS: Transition](https://makingcss.com/transition)

***
### 06/03/2021 
Had to change my class names on the reservations page so that they wouldn't conflict with the home page. 

***
### 06/04/2021 
Continued with form section;

***
### 06/05/2021 
Trying to recreate form styling on my own. I learned something new:
/* font: normal normal medium 45px/61px Oswald; */ is short-hand for the below font codes

font-style: normal;
font-variant: normal;
font-weight: medium;
font-size: 45px;
line-height: 61px;
font-family: Oswald;

Referred to Stack Overflow about checking email address validity--> http://www.regular-expressions.info/ 
/^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,4}$/;
used to check any email address; the one above tests to see if a properly formed email address was used.

parseInt= converts its first argument to a string, parses that string, then returns an integer or NaN

***
### 06/06/2021 
Adjusting measurements; realizing that I should focus on padding; had trouble with media queries. Going to change tomorrow. 

**Resources**
* [Sass and Media Queries: What You Can and Can't Do](https://designshack.net/articles/css/sass-and-media-queries-what-you-can-and-cant-do/)

***
### 06/07/2021 
Adjusted my media queries by using a mixin with a range of sizes. 

**Resources**
* [CSS Media Queries Breakpoints](https://www.freecodecamp.org/news/css-media-queries-breakpoints-media-types-standard-resolutions-and-more/)
* [Sass and Media Queries](https://dev.to/paul_duvall/sass-and-media-queries-hb2)

***
### 06/11/2021 
Starting again. I need more practice with designing websites using CSS Grid for responsiveness. going back to flex only. 

***
### 06/12/2021 
Starting again. I couldn't figure out the problem with the media queries. The biggest lesson I learned today was the variables and mixin files need to be listed as imports before the other import files. That's why my media queries were messed up and didn't work! 

***
### 06/13/2021 
I think I have the background images set. I read on web.dev about using media queries to add different-sized images. I also took the grid off of the site. Will focus on flex.

***
### 06/14/2021 
I learned that it's best to use px for media queries. 

***
### 06/19/2021 
Learned about using transform/translate to position elements instead of margin. 

***
### 06/26/2021 
I learned about a great app on Twitter--Responsively App. I can open my webpage to see all of the responsive screens at once. I also went back to refactor my sizes to responsive measurements ie., using vw and vh. 

***
### 06/27/2021 
I did an 'addEventListener' to rotate my arrow. WooHoo! (Stack Overflow--You should ideally use the current element and navigate to the necessary element. This will ensure you are fetching the correct element.)

***
### 07/05/2021
Took a break to complete a Codepen challenge. I keep learning from this project about SASS and nesting. I referred to zuohlizhu's Frontend Mentor challenges for guidance. I ended up adding the photos as background images. 

***
### 07/17/2021 
I'm back. Learning a lot about spacing and using media queries set to mobile. 

***
### 07/23/2021 
Learned a lot about using transform and translate to move elements along the x and y-axis of a page.

***
### 08/12/2021
I'm back. I took a break to work on the Calculator App. Today I am focusing on creating my screenshots and writing my README file. 