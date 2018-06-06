# Wire Frames / Hierarchy

## Functional Component Hierchy
* Root
    * App
        * NavBar
        * MainPage
        * Search

##  NavBar
* Navbar
    * Components
        * SessionButtonsContainer + SessionButtons
            * State: session
## Projects
* ProjectIndexContainer + ProjectIndex
    * Route: /#/dashboard
    * State: projects, users, likes, comments
    * Components:
        * ProjectIndexItem
            * state: projects[:id], users[:id]

### Home Page
   
[![home.png](https://s26.postimg.cc/kvyg7sh61/home.png)](https://postimg.cc/image/q7dcsi38l/)

## Project Show

[![Project_Show.png](https://s26.postimg.cc/8rns4v6m1/Project_Show.png)](https://postimg.cc/image/h9x897d4l/)

## Project Form

[![Project_Form.png](https://s26.postimg.cc/ldy71aw3t/Project_Form.png)](https://postimg.cc/image/5sgvhck5h/)

## Project Search

[![Search.png](https://s26.postimg.cc/50e7iasux/Search.png)](https://postimg.cc/image/gpi769jth/)