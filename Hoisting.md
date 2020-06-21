### **Hoisting**

* The definition of hoisting is that variables and function declarations are moved to the top of your code. This makes sure that you can call a function before you even declared it.
* MDN Web docs types that this is not what really happens, everything stays exactly where you typed them within your code but all the variable and function declarations are put into memory during the compile phase.
* Only declarations are hoisted.


     
        console.log(name);    
        let name;     
        name = "Kiara";
                         

If you'd type this in your console, you'd get an error saying that name is undefined. This is because the declaration of the variable gets stored in memory, the value does not.

       name = 'Kiara';
       let name;

If you'd type this code in your console, JavaScript will still return the name 'Kiara' to you. This is because de declaration of the variable 'name' is stored in the memory and 'placed at the top of your code'. 

### Sources

Hoisting. (2020, 27 maart). Geraadpleegd op 20 mei 2020, van https://developer.mozilla.org/en-US/docs/Glossary/Hoisting


