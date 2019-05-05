# Welcome to the Javascript-new-agnostic wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-getPrototypeOf-__proto__-and-prototype-hierarchy/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-methods-on-prototypes-/wiki)
***

The keyword _**new**_ could be used to execute a [constructor function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/constructor).

Forgetting keyword _**new**_ should not lead to an error unless [strict mode](https://github.com/Incrementis/Javascript-strict-mode-/wiki) is used. The result using no strict mode would be global variables if those are instanced with [_**this**_](https://github.com/Incrementis/Javascript-a-little-bit-about-this-/wiki).

Also an alternative could be used as found in the file "[**new.js**](https://github.com/Incrementis/Javascript-new-agnostic/blob/master/new.js)" within the function _**alternative**_.
 
## Content

The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-new-agnostic/blob/master/wiki_images/Figure1.png)

* 🅱️ utton "_**NO STRICT**_" should show what could happen if keyword _**new**_ is forgotten.
* 🅱️ utton "_**STRICT**_" should show an error within the chrome`s console.
* 🅱️ utton "_**ALTERNATIVE**_" should show a way how to catch a situation when forgetting the keyword _**new**_.

To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.
