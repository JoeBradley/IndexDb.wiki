## Web Workers

JQuery (complete library) does not work with Web Workers.  Web Workers do not have access to the DOM, and JQuery does stuff on load to check the DOM.  So this will fail with requirejs error about not being able to load jquery even though the path and reference are correct.  If JQuery functions such as Ajax are desired, then cut-down versions of JQuery can be built.  Else use the new "fetch" API (not supported by all browsers).

**References:**    
JQuery builder: [http://projects.jga.me/jquery-builder/](http://projects.jga.me/jquery-builder/)   
fetch API: [https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)   


## Dexie.js and TypeScript

If an entity class is mapped to a table (used for lazy loading properties), then the entity class must be in the same file as the DbContext for referencing reasons (circular ref).  I have now just put all DbContext entities in the same file as the DbContext for ease of reference, and entity interfaces in a separate file.

