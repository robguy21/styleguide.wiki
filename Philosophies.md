# Philosophies/Principles

This page will discuss the general principles and philosophies applied in this framework.

It is also **highly** recommended that you apply these principles when writing everyday css.

## BEM Naming Convention ([Click to see BEM Documentation](http://getbem.com/introduction/))

**Block**__*Element*--Modifier

Let's break down what **BEM** means for you:
* Block: The `base` (or `root`) of your component.
    * Cannot have child Blocks.
    * Denoted by `nothing`

* Element: A building block of your component 
    * Can have child Elements
    * Denoted by `__` such that: `.$(base)__$(element)`

* Modifier: A modifier of some `Element` or `Block`
    * Should not have child Elements
    * Denoted by `--` such that: `.$(base)--$(modifier)` or `.$(base)__$(element)--$(modifier)`


When creating a new component you need to keep in mind what the HTML structure of this component will be. This will play the primary role when it comes to naming your component's classes.

Let's take a simple component such as a menu as an example.

Firstly we know that this menu will have some container and some children.

```html
<ul>
    <li>
        Item 1
    </li>
    <li>
        Item 2
    </li>
</ul>
```

You'll want your containing `<ul>` to be your root class for this component so we'll let this be the base class

```scss
// my `block` level class
.menu { // this will be applied onto our root container
}
```

You're `<li>`s are now the children of your root container. This means that they will be our `Element` class
```scss
// my `block` level class
.menu { // this will be applied onto our root container
}

// my `element` level class
// note the tabbing
    .menu__item { // this will be applied onto our first level children of our root container
        
    }
```

Let's add some arbitrary styles...
```scss
// my `block` level class
.menu { // this will be applied onto our root container
    background-color: #efefef;
    padding-bottom: 5px;
    padding-top: 5px;
    position: relative;
}

// my `element` level class
// note the tabbing
    .menu__item { // this will be applied onto our first level children of our root container
        color: #000;
        display: inline-block;
    }
```

For me to discuss `Modifiers` I'm going to need to borrow your imagination- let's say that the above style is used for some header menu on our home page and for some reason your designer has told you that the `/about` page must have the same menu except the background color should be `#b5d4ss`. Despite your outrage the designer thinks that having the `#b5d4ss` color will make your site super hip with the kids.

So let's add this modifier in 3 stages.
1) Make `.menu` a [scss placeholder](http://sass-lang.com/documentation/Sass/Selector/Placeholder.html)
2) Extend our new `%menu` in a new `.menu` class
3) Extend `%menu` into some modifier on our Block level class (`.menu`).

```scss
// my `block` level class
%menu { // this will be applied onto our root container
    background-color: #efefef;
    padding-bottom: 5px;
    padding-top: 5px;
    position: relative;
}
.menu { @extend %menu;}
    .menu--bg-alt { // woah! yes `-` is a valid separator since we aren't subscribing to CamelCase or snakeCase
        @extend %menu;
        background-color: #b5d4ss; // over-riding `%menu`'s background color
    }

// my `element` level class
// note the tabbing
    .menu__item { // this will be applied onto our first level children of our root container
        color: #000;
        display: inline-block;
    }
```

And that about closes this section off. I highly recommend taking a deeper dive into `BEM` as it can get a bit more tricky and it's fairly normal to have this type of class at the end of the day...
`.gallery__inner__item__img` (1) and `.gallery__inner__item__label--bold` (2)

I'll break the above down quickly, but this isn't supposed to be a resource on BEM fully, just a brief over-view of these principles.

(1) `gallery__inner__item__img`

`gallery` is our **Block**, `__inner` is our first level **Element**, `__item` is our second level **Element**, and `__img` is our third level **Element**

(2) `gallery__inner__item__label--bold`

Skipping over `gallery__inner__item` as that is discussed in (1)
`__label` is our third level child and it was a modifier `--bold` which would presumably add `font-weight: bold` or some other modifier to make it bold.

The expected `html` for the above is fairly safe to assume to be along the lines of:

```html
<div class="gallery">
    <div class="gallery__inner">
        <div class="gallery__inner__item">
            <div class="gallery__inner__item__label> <!-- Or class="gallery__inner__item__label--bold"
                Hello World
            </div>
            <div class="gallery__inner__item__img>
                <img src="" alt="" />
            </div>
        </div>
    </div>
</div>
``` 


## SMACSS

**Smaccs** (Scalable and Modular Architecture for CSS) is a styleguide for writing... you guessed it... Scalable and Modular Architecture for CSS.

I could spend pages and pages talking about smaccs (approximately 21 pages if we're including an About, Introduction, and Resources). But I won't- because you can find all of that over at [Jonathan Snook's website about smaccs](https://smacss.com/book/about).

Essentially SMACSS suggests 5 levels of CSS Rules - **Base**, **Layout**, **Module**, **State**, and **Theme**.

This framework has a folder structure loosely based on the 5 levels which may not be clear initially. I will discuss this in the `Folder Layout` (or whatever I've called it) section.

This impacts you in the following ways-
* *Base* styles are typically taken care of, the framework does a decent job of flushing unwanted styles and standardizing the look across browsers, it makes no attempt to predict what you want to do with it, it just gives you a pretty neat starting point.

* *Layout* rules are more defined by the folder structures and folder-specific components.

* *Modules* are what you'll be writing, mostly. Sure you may initially touch on some *Base* styles but you'll find yourself playing in this area for the majority of your time.

* *State* this ties in with modules. You may have some `.primary-menu` that has a state of being collapsed or hidden (denoted as `.primary-menu .primary-menu--is-hidden`. The important take away here is when designing your components state-specific styles should be seen as separate from your normal styles, this differentiating must be made clear in how you write your css and is mostly achieved by following BEM.

* *Theme* rules are an area where you will rarely find yourself. For now I will avoid this section since it will only impact you once every `x` projects and a solution specific to the project will most likely be defined and solved at the start of the project.

Some suggestions I'd personally enforce are the following:

* When changing *state* classes do not modify the *Base* class. Such that `.my-class` will never be modified to `.my-class--is-open` but rather `.my-class.my-class--is-open` and `.my-class.my-class--is-closed`

* Avoid general *state* names such as `.is-red` `.is-open` and `.open` or `.closed` as these have a high chance of colliding with someone else in the project.

* Let your parent dictate *state*, so if some child *Element* is modified when the sky is blue your container would receive the modification of state and apply it to the child. Example below

```scss
.base {
    position: relative;
    display: block;
    
    &.base--sky-is-blue {
        & > .element {
            background-color: #0000ff;
        }
    }
}
    .element {
        background-color: #fff;
    }
```

## General Principles // @todo

## Why this matters

By following these standard conventions it makes working with this framework incredibly easy to understand. These guidelines is what the framework was built on and has proven itself incredibly well designed and thoroughly easy to use on medium teams and I cannot foresee any issue migrating this framework to a larger team **if all these principles are followed**.

At the end of the day this framework is really just a launching pad for you to write the CSS of your app/blog/porn-site in a scalable way that follows good-practices.