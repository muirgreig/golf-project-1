# golf-project-1

### Mocks

### Overview
Fairmile Golf Academy is a fully responsive website designed for golfers of all ages and abilities to access lessons, fictionally situated in the city of Edinburgh Scotland but to be accessed by users anywhere. 

Intention of the website is to have a fluid and clear UX, showing visitors the facilities available for potential users, the different types of lessons on offer and driving traffic to the booking enquiry page for users to then submit contact data. 

### Table of Contents
1. [Design](#design)
    - [Objectives and Planning](#objectives-and-planning)
    - [User Stories](#user-stories)
    - [Wireframes](#wireframes)
    - [Typography](#typography)
    - [Colour Scheme](#colour-scheme)

2. [Features](#features)
    - [Shared](#shared)
    - [Homepage](#homepage)
    - [Lessons page](#lessons-page)
    - [Booking page](#booking-page)
    - [Success page](#success-page)

3. [Technologies Used](#technologies-used)

4. [Testing](#testing)

### Design
Overall design for the website is to be completly responsive across all devices presenting a professional and welcoming online experience. With simplicity in mind the site is desigened to ensure users can understand exactly whats on offer and drive traffic to booking page within a 3 click limit after arriving on site, no matter what area/page they are on. The emphasis on light green colours to accompany the effect of being on a golf course with all CTA points (book now) to change to encourage engagement.

1. ### Objectives and Planning

  - **Overall Goal**: To design a professional looking, friendly user experience for visitors on site that provides essential information on services available and easy access to submit user details.

 - **Visitor Goals**: 
    - Understand quickly what the academy offers and who it is for.
    - Find out which lessons are available and submit contact details with minimal effort.
    - Find contact details and social media links of academy easily.

 - **Business Goals**: 
    - Encourage visitors to browse facilities and lessons.
    - Make contact details and social links easy accessible to encourage conversion.
    - Convert traffic into data booking submissions/enquiries easily.

 - **Target Audience**: 
    - Beginners, intermediate or advanced skillset users. 
    - Anyone looking to improve or begin their journey into the sport. 
    - No target age limit for visitors - contact to cater for all with traditional avenues (Phone, email) or social media links.

2. ### User Stories:
    - As a visitor I want to be able to find information about what the academy is and who it relates to. 
    - As a visitor I want to be able to find key details of facilities on offer and types of lessons available.
    - As a visitor I want to be able to find every type of contact information easily.
    - As a potential customer I want to be able to find the specific lesson that can help me improve.
    - As a potential customer I want to be able to access and fill in booking form on all devices. 

### Wireframes
I used Figma platform to create the wireframe images for this website. Approaching the mobile view first as instructed I ensured each view was responsive as the dimensions of the devices increased.

1. #### Homepage

     <details><summary>Click to view wireframes</em></summary>

    ![Home Page Wireframes](readme-assets/Home-wireframes.jpeg)

    </details>

2. #### Lessons page

     <details><summary>Click to view wireframes</em></summary>

    ![Home Page Wireframes](readme-assets/Lessons-wireframes.jpeg)

    </details>

3. #### Booking page

     <details><summary>Click to view wireframes</em></summary>

    ![Home Page Wireframes](readme-assets/Booking-wireframes.jpeg)

    </details>

4. #### Success page

     <details><summary>Click to view wireframes</em></summary>

    ![Home Page Wireframes](readme-assets/Success-wireframes.jpeg)

    </details>


### Typography

I used Google fonts site to obtain the 2 sources required for the text on all pages. Both provide a sharp yet subtle professional look that elevates the sites style. 
  - **Primary font**: Arimo.
  - **Secondary font**: Inter.
  - Both had sans-serif as back-up font.

### Colour Scheme
The palette colours derive from the shades of greens and colours on the course photography of the hero image and the logo used on index page and is stored as CSS variables.

![Colour](readme-assets/Colours-1.png)

- The standard white colour is used as the basic colour of the website canvas.  
- The primary colour is used to highlight the outer edges of the site, utilised in top, bottom banners and as the filler colour in buttons. Using this light colour also emphasises the blue social links.
- The secondaty darker shade of green is used across all text on site excluding buttons. The darker green carries the initial feeling of the hero image on the index throughout and keeps styling consistent and coherent throughout. 
- An additional darker blue colour which is default colour on Bootstrap, I used to highlight engagement of book CTA buttons on pages.

### Features

**Shared across all pages**:
- Top social links bar on tablet size devices and upwards is shown at top of the page and aligned right so it is short cursor journey from navigation menu elements. Hidden on small screens.
![Top-Social bar](readme-assets/Top-social.png)
- Nav bar contains logo and academy name on left with links menu on right and book now button. On smaller screens it collapses into hamburger menu and title disappears. 
![Navigation bar](readme-assets/nav-bar.png)
- Traditional contact information at bottom of screen, displayed just above the footer.
- Sticky footer contains social links also, alsways sits at bottom of page and appears on all device sizes. 
![Contact-footer](readme-assets/contact:footer.png)

**Homepage**:
- The index page carries a hero image to welcome users to the site that provides an accommodating feel that alludes to the subject of the site.
- Directly below the hero image is the about section that expands further of what the site is built for. A short synopsis is displayed to provide the user of key details on the academy and traffic driver CTA button to booking form. 
![index synopsis](readme-assets/index-about.png)

- Facilities section utilises responsive Bootstrap cards to outline what user facilities can be accessed.
    - Each card has an image at the top, a title, a short description and a final line of any limitations related to the subject.
    - All cards follow the same format to keep consistency and aesthetic appeal.
![Facilities](readme-assets/Facilities.png)

**Lessons Page**:
- The lessons page follows a similar layout to the homepage with hero image at the top, a description section and card section. 
    - The intro section describes the breakdown of 4 pillar coaching programme and years experience of coaches available. A generic Google maps image of Edinburgh was added to bring a more engaging flow.
![Offer](readme-assets/offer.png)

    - The 4 cards each provide a clear description of lessons available that can help with your golf game with CTA buttons that leads to booking form. 
![Lessons](readme-assets/Lessons.png)

**Booking Page**:
- The booking page includes a Bootstrap form with instructions that allows users to submit information regarding a lesson they are interested in. All data points are required. 
    - Form includes drop down menu for lessons and calendar for date to be selected. 
![Booking](readme-assets/booking-ss.png)

**Success Page**:
- This page is used to provide feedback to user of successful admission of booking/data. 
    - A Thank you message is returned with a further description of the next steps for the user. 
    - A homepage buttin is displayed to return user to index page.
![Success](readme-assets/success.png)





### Technologies Used
- **HTML5**: Web page structure and content framework.
- **CSS**: Custom styling, CSS variables.
- **Bootstrap 5.3**: Templates used for grids, cards, navigation bar and form components. 
- **Google Fonts**: Used to source primary/secondary fonts.
- **Font Awesome**: Used to source social and contact icons.
- **Balsamic**: Used to create wireframe images.
- **favicons**: Used to source icons.
- **figma**: Used to create wireframe images.
- **Git/GitHub**: Git used to track versions and changes. Hub used to host code and deploy pages.
- **Visual Studio Code**: Web development environment used to create site.


### Testing

### Bugs

### Deployment
The site is deployed with GitHub Pages:
1. Open the repository on GitHub.
2. Go to Settings > Pages.
3. Under Build and deployment, set Source to Deploy from a branch.
4. Choose the main branch and the / (root) folder, then click Save.
5. After a minute or two, the site is live at https://muirgreig.github.io/golf-project-1/




### Additional goals
- Lesson page extra: Each book now button on individual cards will take you to the booking page with that lesson already highlighted in drop-down menu that would improve efficiency.
- Coaches page: A page identifying coaches associated with academy and their experience.
- Pricing page for each lesson type.
- Online calendar showing available lesson slots.
- Gallery/video page : A page dedicated to action shots of lessons and video of the academy centre.
- Testimonials: Page dedicated to customers and their experiences.

### Credits