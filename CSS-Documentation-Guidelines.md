CSS is not a programming language nor a markup language . CSS is a style sheet language. CSS is used for styling Html elements

## CSS Structure and Semantics
For the structure and semantics of our CSS files we will be using BEM. 
BEM stands for Block, Element and Modifier.

### Block
A block is a standalone component or module which has a meaningful function. 
Blocks tend to be larger sections of web-pages, and typically used for headers, navigation-menus, sidebar, footers and many other components of websites. 
In BEM block names are written in lowercase and are separated with hyphens(-).

**Examples** 
```css
.header {
     /* Style for Button Block */
}

.button {
     /* Style for Button Block */
}

.title {
     /* Style for Button Block */
}

.menu {
     /* Style for Button Block */
}
```

## Element

A part of  block that doesn't have a meaning on its own but gains meaning when ties to another block

**Example**

<aside>
💡 **`menu item`**, **`list item`**, **`checkboxCaption`**, **`header title`**

</aside>

## Modifier

Changes the behavior or appearance of a block or element

**Example**

<aside>
💡 **`disabled`**, **`highlighted`**, **`checked`**, **`fixed`**, **`size big`**, **`colorYellow`**

</aside>

## Good Example

```css
/* Block */
    .menu{   } 

/* Block__Element */
    .menu__menuOption {   } /* We -- to seperate the element from the block

/* Block--Modifier*/
    .menu--black {   }  /* We __ to seperate the modifer from the block

/* Block__Element--Modifier */
    
	.menu__menuOption--black {   }

/* Block Level Modifier */

.menu--black .menu__menuoption {   }
```

## Bad Example

```css

/* Block--Element */

    .menu .menu--menuOption {   } /* We -- to seperate the element from the block */
		div.menu--menuOption {  }

/* Block__Modifier*/

    .menu__black {  }  /* We __ to seperate the modifer from the block */
		div.menu__black {  }

/* Block--Element__Modifier */

    div.menu--menuOption__black {   }
```

# Semantics And Structure

Semantics and Structure refer to making our CSS easy to read and understand through meaningful use of html elements and presenting them in an easy to understand manner

We going to use a Modular Approach where we break the styles into small modules based on functionality making it easier to manage and navigate

### Class and ID Naming

When come to naming your classes and ID we want to choose names that prioritize purpose instead of the look of said class or how it will carry out its purpose, **Avoiding Presentational Naming**

 ****

**Example**

```css
.featuredContent {
    flex-basis: 70%;
}

.featuredArticle {
    border: 1px solid #ddd;
    padding: 10px;
    margin-bottom: 20px;
}
```

### Order of Styles

Arrange your CSS styles in a logical manner , this is usually mirroring the flow of the html document. Makes it easier to read overall. selectors follow the same rules e.g. applying styles to a child element you should use similar styles for elements related to that child 

Group Styles based on the components or modules they are styling making a clear separations and makes it easier to find and update styles

Differentiate Styles by structural styles(layout and positioning) and skins styles (colors and fonts) this makes it easier to not affect the layout

**Example**

```html
<body>
    <header> 
        <h1>My Website</h1>
    </header>
    
    <nav>
        <ul>
            <li><a href="#">Home</a></li>
            <li><a href="#">About</a></li>
            <li><a href="#">Contact</a></li>
        </ul>
    </nav>
```

```css
header { /* links to the header in html file */
    background-color: #333;
    color: #fff;
    padding: 20px;
    text-align: center;
}

nav { /* links to the nav in html file */
    background-color: #444;
    padding: 10px;
}
```

### Responsive Design

All types of technology is out than can view a webpage and so we want to adapt our layout and styling of the webpage based of the screen size or device 

**Commenting**

use comments to explain the purpose of sections or specific styles

# Storage and Implementation of CSS files

### Implementation of CSS files

We will be implementing CSS file Externally where we will have a separate file stored in the same place where we store our html 

**Example**

TODO!!!: PASTE IMAGE

```html
<head>
<link rel="stylesheet" href="styles/example.css">
</head>
```

# References

What Makes For a Semantic Class Name ? [https://css-tricks.com/semantic-class-names/](https://css-tricks.com/semantic-class-names/)

CSS Semantics : Best Practices [https://robdodson.me/posts/css-semantics/#:~:text=Perhaps an easier way to,float%2C border%2C background etc.&text=Name your elements based on,not what they look like](https://robdodson.me/posts/css-semantics/#:~:text=Perhaps%20an%20easier%20way%20to,float%2C%20border%2C%20background%20etc.&text=Name%20your%20elements%20based%20on,not%20what%20they%20look%20like).

What are the best practices for naming CSS classes and IDs in front-end Development [https://www.linkedin.com/advice/0/what-best-practices-naming-css-classes-ids-front-end-ecv7e](https://www.linkedin.com/advice/0/what-best-practices-naming-css-classes-ids-front-end-ecv7e)