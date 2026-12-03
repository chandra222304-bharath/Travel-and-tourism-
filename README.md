# Travel-and-tourism-

Destiny

A multi-page, responsive travel and tourism site, that allows users to research locations and packages, and to view information regarding the brand. Users are also able to enquire about travel.

This site is developed using simple technologies of HTML and CSS. There is no build tool or back-end integration.

Pages

Home – presents Wanderlex and the travelling experience.
Destinations – displays a range of locations such as Bali, Switzerland, Maldives, Thailand, Kashmir and the Himalayas.
Packages – features a selection of travel packages which include a time period, location and cost.
About – includes information relating to the brand and its vision and mission, alongside travel values.
Contact – contains example contact information and a contact form.

Features

Global navigation
Responsive design (for desktop and mobile devices)

Location and package cards
About, mission and footer
Hero, banner and card graphics
Contact form that necessitates name and email input
External image sources (Cloudinary and Unsplash)
Technologies
HTML5
CSS3
Google Fonts (imported using CSS)
External images
Project Structure
```text
.
|-- home.html
|-- home.css
|-- destination.html
|-- destination.css
|-- packages.html
|-- packages.css
|-- about.html
|-- about.css
|-- contact.html
|-- contact.css
`-- README.md
```
Getting Started
There is no need to install any software.
View
Open ‘home.html’ in a browser.
Host
Within the project folder, initiate a local static host. For instance, if using Python:
```bash
python -m http.server 8000
```
and then navigate to:
```text
http://localhost:8000/home.html
```
Navigation
All pages are accessible by selecting the relevant menu item:
[Home](home.html)
[Destinations](destination.html)
[Package](packages.html)
[About](about.html)
[Contact](contact.html)
Contact
At present, the contact page features just a front-end contact form. The ‘action="#"’ does not transmit or save information to or from a server. In order to implement a functional enquiry process, it will be necessary to integrate the form with an email or back-end API service.
Amendments
Alter the information within the relevant .html file.
Edit the styling contained within the appropriate .css file.
Amend the URLs of external images within the HTML document.
Ensure navigation hyperlinks are modified uniformly on each page.
Change the example email, telephone and location details on ‘contact.html’.
Notes
An internet link is required to access the external font, logo and Unsplash/Cloudinary images.
Package costs and contact details are illustrative.
Currently, the site integrates both the Wanderlex and Destiny brand identities.
