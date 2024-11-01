* We added custom style classes in style.css
* All custom style classes name has **bcec-** as prefix
* For how to edit the style.css, please refer to https://github.com/bcec-dev/website-rewrite/wiki/Add-css-style-to-style.css

Here are the css classes we added:

```
/*
 * Style for button text
 */
.bcec-no-word-break {
  .wp-element-button {
	word-break: keep-all;
  }
}

/*
 * Style for join now button
 */
.bcec-join-now-button a:hover {
  color: #003E7F !important;
  background-color: #FFFFFF !important;
}

/* Style for announcement page */
.bcec-announcement-query-loop > li:last-child hr {
    display: none;
}

/*
 * Style for header menu bar
 */
nav.bcec-nav-bar {
  width: 100%;
  .wp-block-navigation-item {
    a:hover {
      font-weight: bold;
    }
    &.current-menu-item > .wp-block-navigation-item__content,
    .current-menu-ancestor{
      font-weight: bold;
    }
    body.tribe-events-page-template &.bcec-header-menu-events {
      font-weight: bold;
    }  
  }
  .wp-block-navigation__responsive-container-content {
    column-gap: 0;	
  }
  .wp-block-navigation__container {
	flex: 1;
    column-gap: 0;
    &> .wp-block-navigation-item {
      flex: 2;
      justify-content: center;
      border-left: 1px solid #0073AE;
  
      &:first-child {
        border-left: 0;
        flex: 1;
        justify-content: start;
        padding-right: 54px;
		white-space: nowrap;
      }
/*       &:last-child {
        justify-content: end;
      } */
    }
  }

  .bcec-search {
	border-left: 1px solid #0073AE;
    height: 30px;

    svg.search-icon {
      transform: scaleX(-1);
      width: 30px;
      height: 30px;
    }
    .wp-block-search__button {
      padding-top: 2px;
    }
    .wp-block-search__input {
      margin-right: 2px;
      margin-left: 10px;
      height: 30px;
    }
  }

  /* style for submenu */
  .wp-block-navigation .has-child .wp-block-navigation__submenu-container {
    top: calc(100% + 12px);
    min-width: 320px !important;
	box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);

    .wp-block-navigation-item {
      margin-bottom: 2px;
      &:not(:last-child) {
        border-bottom: 1px solid #c0c0c0;
      }

      .wp-block-navigation-item__content {
        padding: 15px 35px;
      }
    }
  }

  /* add a color bar to the menu when expand the submenu */
  .wp-block-navigation-item.has-child:has(button[aria-expanded="true"]) {
    &::after {
      content: "";
      position: absolute;
      top: calc(100% + 6px);
      left: 0;
      width: 100%;
      height: 6px;
      background-color: #5A5A5A;
      z-index: 1;
    }
    &::before {
      content: "";
      position: absolute;
      top: calc(100%);
      left: 0;
      width: 100%;
      height: 6px;
      background-color: transparent;
      z-index: 1;
    }
  }
	
  /* style for mobile menu */
  .wp-block-navigation__responsive-container.is-menu-open {
    .wp-block-navigation-item {
      border-left: 0;
    }
    .wp-block-navigation .has-child .wp-block-navigation__submenu-container {
      .wp-block-navigation-item {
        border-bottom: 0;

        .wp-block-navigation-item__content {
          padding: 10px 0px;
        }
      }
    }
  }
	
  /* style to replace the arrow button svg */
  .wp-block-navigation-submenu__toggle {
    /* Hide the existing SVG */
    display: inline-block;
    position: relative;
    height: auto;
    width: auto;
  }

  .wp-block-navigation-submenu__toggle svg {
      visibility: hidden;
      position: absolute;
  }

  .wp-block-navigation-submenu__toggle::before {
      content: "";
      display: inline-block;
      width: 20px;
      height: 20px;
      background-image: url('/wp-content/uploads/2024/10/down_arrow.jpg');
      background-size: contain;
      background-repeat: no-repeat;
      vertical-align: middle;
  }
}
/* For mobile style */
@media (max-width: 600px) {
  header {
    .bcec-header-logo {
      max-width: calc(100% - 50px);
	  body:not(.home) & {
        margin-left: 0px !important;
      }
    }

    .bcec-header-container {
      display: flex;
	  .bcec-header-nav-container {
        margin-top: 10px !important;
      }
    }
  }
  .bcec-footer-logo {
    display: flex;
	justify-content: center;
  }
}

/* Style for home page */
.bcec-home-page-congregation-column-arrow {
  filter: none;
  transition: transform 0.3s ease, filter 0.3s ease;
  transform: translateX(0); /* Initial position */
}
.bcec-home-page-congregation-column:has(a:hover) {
  .bcec-home-page-congregation-column-title,
  .bcec-home-page-congregation-column-content {
    color: white;
  }
  .bcec-home-page-congregation-column-group {
    background-color: #003E7F !important;
  }
  .bcec-home-page-congregation-column-arrow {
    filter: invert(1) brightness(2);
    transform: translateX(20px); /*Move right*/
  }
}

/* Style for query block pagination UI */
.wp-block-query-pagination {
  gap: 10px;

  .wp-block-query-pagination-previous,
  .wp-block-query-pagination-next {
    position: relative;
    display: inline-block;
    width: 33px;
    height: 33px;
    text-indent: -9999px; /* Hide the original text */
    /* background-size: contain;
    background-repeat: no-repeat;
    background-position: center; */
    margin-right: 0px !important;
    background-color: #003E7F;

    &:hover {
      background-color: #018882;
    }
  }
  .wp-block-query-pagination-next {
    /* background-image: url('/wp-content/uploads/2024/10/blue-circle-arrow-right.svg'); */
    mask: url('/wp-content/uploads/2024/10/blue-circle-arrow-right.svg') no-repeat center;
    -webkit-mask: url('/wp-content/uploads/2024/10/blue-circle-arrow-right.svg') no-repeat center;
  }
  .wp-block-query-pagination-previous {
    /* background-image: url('/wp-content/uploads/2024/10/blue-circle-arrow-left.svg'); */
    mask: url('/wp-content/uploads/2024/10/blue-circle-arrow-left.svg') no-repeat center;
    -webkit-mask: url('/wp-content/uploads/2024/10/blue-circle-arrow-left.svg') no-repeat center;
  }
  .page-numbers {
    padding: 0px 10px;

    &.current {
      color: #696969;
      text-decoration: underline;
    }
  }
}

```



