### What is scope?

I find it hard to explain what scope is within JavaScript. I found a definition on a website:

> The scope is a policy that manages the accessibility of variables. - _Dmitri Pavlutin_

Variables have a certain kind of accessibility. There's three different kind of scopes.

* Global scope
* Local scope
* Nested or lexical scope

#### **Global scope**
Global scope is when you can access variables anytime within your code. They are declared outside of functions.
    

      `const globalScope = 'Hola';`
      `console.log(globalScope); // 'Hola'`

The variable message can be used anytime in your code and you will see 'Hello' in your console because it's defined outside of a function.

#### **Local scope**
Local scope is when a variable is defined within a function. These variables will not always be accessible. 

          `if (true) {`
          `const localScope = 'Hola';`
          `}`
          `console.log(localScope); // ReferenceError: message is not defined `

As you can see in the example the variable is defined within the function but it's called outside of the function. This will give an error message because the variable only 'exists' within the function. If you'd place `console.log(localScope` within the if statement, you'd see the variable in your console.  

#### **Nested or lexical scope**
> Lexical scoping (sometimes known as static scoping ) is a convention used with many programming languages that sets the scope (range of functionality) of a variable so that it may only be called (referenced) from within the block of code in which it is defined. (https://whatis.techtarget.com/definition/lexical-scoping-static-scoping)



### Sources  

Functions :: Eloquent JavaScript. (z.d.). Geraadpleegd op 20 juni 2020, van https://eloquentjavascript.net/03_functions.html

Pavlutin, D. (2020, 24 april). JavaScript Scope Explained in Simple Words. Geraadpleegd op 21 mei 2020, van https://dmitripavlutin.com/javascript-scope/#1-whats-scope