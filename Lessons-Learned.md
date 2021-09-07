This page is a log of important lessons learned during the course of this project. I leave it here in the hopes it might help me or someone else in the future. 

### General
- Changing frameworks partway though a project is a significant cost, so seriously consider if it is worth it. I was glad I switched from Jinja2 to React, but less glad that I decided to incorporate flask-restful.

- Always consider how well supported new packages are before incorporating them. I realized after incorporating flask-restful, that it is not well supported and would likely be a limiting factor in the future. 

### Front End (React hooks v17.0.2)
- Only store information in React state variables that, when updated, require something to change on the page. Use normal variables for other info that needs to be stored. 

- Avoid saving array indices (ie passing to child as prop) relating to data associated with child from parent component if those indices can change. Use an immutable id instead and then locate the data/index associated with the child component from within the child component. 

- Always check sibling values carefully when testing delete operations to ensure all expected updates are actually happening. Even better try to minimize what needs to change in siblings on deletion as much as possible.  
