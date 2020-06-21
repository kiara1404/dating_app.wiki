### **What is context in JavaScript?**
In JavaScript context is the object to what method belongs. I will explain this with the following example.

      `var objectA = {`
      `name: 'ObjectA',`
      `sayName: function(){`
        `alert(this.name);`
        `}`
       `}`


      `var objectB = {`
      `name: 'ObjectB',`
      `sayName: function(){`
        `alert(this.name);`
        `}`
       `}`

        `ObjectA.sayName(); //ObjectA
When calling this function, you'd get an alert that says ObjectA. And that is because `this` is placed in the context of the ObjectA object.













### Sources

Understanding Scope and Context in JavaScript | Ryan Morr. (2013, 16 augustus). Geraadpleegd op 26 mei 2020, van http://ryanmorr.com/understanding-scope-and-context-in-javascript/