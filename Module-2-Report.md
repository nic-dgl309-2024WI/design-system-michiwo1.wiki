# Report and project revisions
## Tasks
### Design system template
#### Setting Up and Starting
- Changed the name of index.html to about-me.html for a new homepage.
- Made a new index.html to be the homepage of the design system site.
- Created design-system.css for website-specific styles.
- Linked index.html to both styles.css and design-system.css to make sure the design system styles are used first.
- Optionally made design-system.js and linked it to index.html for JavaScript use.
#### CSS Setup
- Defined color variables in styles.css using shades of gray for simple and scalable design.
- Applied a CSS reset to make sure the site looks the same on all browsers, using border-box for all elements.
#### HTML and Semantics
- Built top, side, and mobile navbars to improve how users navigate the site.
- Added comments to sections to clearly show their purpose.
#### Styling and Responsive Design
- Used BEM naming for classes to keep the CSS code clear and easy to scale.
- Styled the navbars to show which page is active and make links change on hover, making the site nicer to use.
### Colour and Accessibility
#### Choosing and Setting Up Colors
- Picked main and extra colors for text and backgrounds, plus some special accent colors.
- Made sure colors are easy to see together, using a tool called WebAim Contrast Checker.
- Added color choices to `styles.css` with names like `--clr-primary-100` for different shades.

#### Making the Color Page
- Created a `colours.html` page from `index.html` and made sure it shows which page is active in the menu.
- Put color samples on `colours.html`, showing each color, its code, and how it's used, like for headings or text.
- Organized colors into groups like main colors and accent colors.
- Showed which color combinations work well, and checked their contrast with WebAim.

#### Styling
- Used a simple naming system for styles in `design-system.css`, keeping everything easy to understand.
- Kept the original style for text, not changing the font.

### Typography and Accessibility
#### Choosing Fonts
- Selected fonts: one for titles and another for main text. They can be the same but look different in size or thickness.
- Adjusted font details like how big, heavy, and spaced out letters are. You could also pick colors for the text.
#### Updating the CSS File
- Added chosen fonts to the styles.css file.
- Made variables for font types, sizes, and weights.
- Created special CSS classes based on these variables to use on your site.
#### Using Fonts on the Site
- Checked fonts on your website to ensure they look correct, especially on menus.
- Applied new font classes to text on all pages for a consistent look.
#### Making a Page for Typography
- Created a new page named typography.html and updated menu links to show it's the current page.
- Planned out the page layout to show off the fonts, including:
 - How each font looks in upper and lower case, plus numbers.
 - Names of CSS classes for each font (like u-ff-serif for a serif font).
 - Detailed uses for fonts, like which ones are for titles and which are for body text.
#### Adding Typography Details
- Filled typography.html with all needed font info.
- Linked to Google Fonts in the page head or styles.css for any online fonts used.
#### Styling the Typography Page
- Used simple, clear class names for CSS without changing the page layout, focusing just on showing the fonts.
## Feedback
### Template page
- The top navbar is not laid out as required.
- The identifier does not show that this is the active page.
- The link does not have a hover state.
- The hover state does not meet accessibility requirements.
- The links do not go to the proper pages.

### Template page - Mobile
- Hover states are not implemented.

### Colours page
- The Colour link is not active on this page.
- There are not multiple class names for colours that have both a text and background use.

### Typography page
- The Typography link is not active on this page.
- The headings typeface is not appropriate for the client.
- The body text typeface is not accessible.
- There is not an A-Z in both all caps and lowercase for each typeface.
- There is not a class name for each typeface.
- There is not a defined selection of fonts.
- It is not evident what each font is used for.
- The utility classes for each font are not displayed.
- The fonts are not applied to the design system site.

## Revisions
### Template page
#### The top navbar is not laid out as required.  

Before
<img width="1440" alt="Screenshot 2024-02-25 at 10 00 10" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/c158cc49-a5fa-48df-b17c-c723f3bab2a9">
↓  
After
<img width="1440" alt="Screenshot 2024-02-25 at 10 05 45" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/9310e3f2-5629-46de-90ad-af59404745e6">

#### The identifier does not show that this is the active page.  

Before  
<img width="249" alt="Screenshot 2024-02-25 at 10 07 44" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/c50c9166-54f9-48ef-b672-80eb7f734686">  
↓  
After  
<img width="213" alt="Screenshot 2024-02-25 at 10 13 03" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/6756da6d-579e-4d02-862b-565d7efcc2f7">

#### The link does not have a hover state.
Before  
<img width="249" alt="Screenshot 2024-02-25 at 10 07 44" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/c50c9166-54f9-48ef-b672-80eb7f734686">  
↓  
After  
<img width="220" alt="Screenshot 2024-02-25 at 10 15 23" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/acdebaf7-d2cd-4c3a-84a7-2d160f54d4bd">

#### The links do not go to the proper pages.
Before  
````
<li>01 Colors</li>
<li>02 Typography</li>
````
↓  
After  
````
<li><a href="colors.html" class="u-link--none-underline is-active-page">01 Colors</a></li>
<li><a href="typography.html" class="u-link--none-underline">02 Typography</a></li>  
````
### Template page - Mobile
#### Hover states are not implemented.
<img width="378" alt="Screenshot 2024-02-25 at 10 23 24" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/92600459-6f3d-4594-b6d8-6f645a7f08a5">

### Colours page
#### The Colour link is not active on this page.
Before  
<img width="249" alt="Screenshot 2024-02-25 at 10 07 44" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/a14b08b9-f7d7-477d-9317-543f3185f731">

↓  
After  
<img width="237" alt="Screenshot 2024-02-25 at 10 40 09" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/bfc8e349-428d-4875-9f06-bfc9b2091b70">

### Typography page
#### The Typography link is not active on this page.
<img width="219" alt="Screenshot 2024-02-25 at 10 51 47" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/a9651f83-0e33-49b2-a00a-e7b45dd68ff9">

#### The headings typeface is not appropriate for the client.
Before  
<img width="1349" alt="Screenshot 2024-02-25 at 11 49 08" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/9903aca0-dae4-4e51-91cb-8c9bf6d37c78">
↓  
After  
<img width="1311" alt="Screenshot 2024-02-25 at 11 53 12" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/deb3a7cb-b1e8-4ee0-bd33-016f946ccba0">

#### The body text typeface is not accessible.
#### There is not an A-Z in both all caps and lowercase for each typeface.
Before 
<img width="1349" alt="Screenshot 2024-02-25 at 11 49 08" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/81379f68-a7b5-4ef5-ac4a-1be346acaa99">
↓  
After 
<img width="1306" alt="Screenshot 2024-02-25 at 12 08 04" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/c7bc605a-75ba-4f7f-9534-af4efdd04f44">

#### There is not a class name for each typeface.
#### The utility classes for each font are not displayed.
Before 
<img width="1349" alt="Screenshot 2024-02-25 at 11 49 08" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/540e4781-eae5-4077-9e4d-6072f781c97f">
↓  
After
<img width="1314" alt="Screenshot 2024-02-25 at 12 18 30" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/0a85de11-d37e-4b75-b2ad-41dfac1c5331">

#### There is not a defined selection of fonts. 
#### It is not evident what each font is used for.
Before 
<img width="1349" alt="Screenshot 2024-02-25 at 11 49 08" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/540e4781-eae5-4077-9e4d-6072f781c97f">
↓  
After
<img width="1304" alt="Screenshot 2024-02-25 at 12 24 51" src="https://github.com/nic-dgl309-2024WI/design-system-michiwo1/assets/54099086/40e5c380-4eb9-4f60-abf6-be6f72e6d4b9">



## Reflection
I have experience in front-end development, but I hadn't thought much about Typography and Colour. This was a great learning opportunity for me. I usually think designers handle these areas, but now I see that front-end engineers should also know this to improve their work. Learning the BEM method for CSS was really helpful. I've used CSS frameworks like Tailwind, and I found some similarities. This made me realize the importance of organizing CSS to work more efficiently.

Also, the instructions for the assignments were mostly in text, which led to some misunderstandings. Having references like websites or images might have prevented these misunderstandings.