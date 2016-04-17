# HTML style guide

## BEM

We are following BEM Methodology, using it's definitions and code structure conventions.   


While developing such a site it is useful to mark out "blocks" of which the site consists.   
For example: Logo, Search, Auth block and Menu.   

### Block

* A block is an independent entity, a "building block" of an application. A block can be either simple or compound (containing other blocks).
```html
<nav>
    <ul>
        <li>
            <a href="#">Menu item 0</a>
        </li>
        <li>
            <a href="#">Menu item 1</a>
        </li>
        <li>
            <a href="#">Menu item 2</a>
        </li>
    </ul>
</nav>
```

### Element

* An element is a part of a block that performs a certain function. Elements are context-dependent: they only make sense in the context of the block they belong to.
```html
<li>
    <a href="#">Menu item 1</a>
</li>
```

#### Naming scheme

* Each item that is stylized - must have a class, it is necessary to minimize cascading. CSS class for a block coincides with its block name.
```html
<nav id="main-nav" class="main-nav">
 
</nav><!--/.main-nav-->
```

* CSS class for an element is a block name and an element name separated by double underscore.
```html
<nav id="main-nav" class="main-nav">
    <ul class="main-nav__list">
 
    </ul>
</nav><!--/.main-nav-->
```

### Modifier

To avoid developing another block that is only minimally different from an existing one, we can use a modifier.   
A modifier is a property of a block or an element that alters its look or behavior.   
A modifier has a name and a value. Several modifiers can be used at once   

* An element modifier changes the look of the "current" item
```html
<li class="main-nav__item main-nav__item_state_current">
    <a class="main-nav__link" href="#">Menu item 1</a>
</li>
```

* Finished component should look like this:
```html
<nav id="main-nav" class="main-nav">
    <ul class="main-nav__list">
        <li class="main-nav__item main-nav__item_state_current">
            <a class="main-nav__link" href="#">Menu item 0</a>
        </li>
        <li class="main-nav__item">
            <a class="main-nav__link" href="#">Menu item 1</a>
        </li>
        <li class="main-nav__item">
            <a class="main-nav__link" href="#">Menu item 2</a>
        </li>
    </ul>
</nav><!--/.main-nav-->
```

### Order of attributes

* Order of attributes
```html
<!--BAD-->
<td class="" id="" colspan="" rowspan="">
<img src="" width="" id="" class="" height="" alt="">
<input data-hint-message='' name="" id="" class="" type="text" size="" maxlength="" ... value="" placeholder="">
 
<!--GOOD-->
<td id="" class="" colspan="" rowspan="" ... >
<img id="" class="" src="" width="" height="" ... alt="">
<input id="" class="" name="" type="text" size="" maxlength="" ... value="" placeholder="" data-hint-message=''>
```

* Double quotes
```html
<!--BAD-->
<input id='' class="" name='' type='text' size="" maxlength='' ... value='' placeholder='' data-hint-message="">
 
<!--BAD-->
<input id='' class='' name='' type='text' size='' maxlength='' ... value='' placeholder='' data-hint-message=''>
 
<!--GOOD-->
<input id="" class="" name="" type="text" size="" maxlength="" ... value="" placeholder="" data-hint-message=''>
 
<!--NOTE: be careful date- attribute is an exception!-->
```

### Comments

* In TODO: always specify all modifiers for component and add a comment about the end of the component.
```html
<!--TODO: list of modifiers: add-to-cart-button_disabled, add-to-cart-button_active-->
<button id="add-to-cart-button" class="add-to-cart-button">
    <span class="add-to-cart-button__icon"></span>
    <span class="add-to-cart-button__text">Add to cart</span>
</button><!--/.add-to-cart-button-->
```
