```css


/* Default Theme (Light)  */
:root {

}

/*  Dark Theme */
[data-theme="dark"] {
 

}

/*  Auto Dark Mode Fallback  */
@media (prefers-color-scheme: light) {
  :root:not([data-theme]) {
    
  }
}


```