This page is a log of important lessons learned during the course of this project. I leave it here in the hopes it might help me or someone else in the future. 


- Changing frameworks partway though a project is a significant cost, so seriously consider if it is worth it. I was glad I switched from Jinja2 to React, but less glad that I decided to incorporate flask-restful.
- Always consider how well supported new packages are before incorporating them. I realized after incorporating flask-restful, that it is not well supported and would likely be a limiting factor in the future. 
- Only store information in React state variables that, when updated, require a something to change on the page. Use normal variables for other info that needs to be stored. 