### **Closures**
A closure has an outer function and a minimal of one inner function. As you can see in the example down below.

     function outerFunction(outerVariable){
         return function innerFunction(innerVariable) {
             console.log('Outer Variable: ' + outerVariable)
             console.log('Inner Variable: ' + innerVariable)
         }
       }

     const newFunction = outerFunction('outside');
     newFunction('inside') // 

Because of closures it's possible to print: `Inner Variable: inside` even though, the innerVariable is defined within the inner function and would normally' not be accessible but because you're declaring `newFunction = outerFunction` the outer function will be executed again. 


### Sources

Learn Closures In 7 Minutes. (2019, 3 december). [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=3a0I8ICR1Vg

