### Code editors
**Brackets**  
When I started my study at Communication & Multimedia design I didn't write any code for years. I completed an informatica course at my high school but I don't even remember what code editor I used at that time.
For the people who didn't already had a code editor, Brackets was recommended.   
I've used Brackets for over a year. I thought it was a fine editor, especially after installing some expansions like 'Beautify'.  
Another feauture I really liked was the 'Live preview'. This made seeing the changes in my project very fast and easy. It didn't always work though.

**Visual Studio Code**  
At the start of this project I was adviced to move away from Brackets so I installed Visual Studio Code. This was very easy to learn and I really liked I can choose a theme and adjust it to my liking.  
I am still learning how to use all the different types of features of this editor. The one thing I really missed moving away from Brackets was the 'Live preview' feature but I made it work.
I even installed some extensions that I find really handy.
Another feature I found very interesting but really useful along the way is the built-in terminal. When I was working on the back-end side of my application I learned how quick, easy and useful this feature was; I didn't need to switch applications when testing my code.

### Template engine
The first time I got to work with a template engine was during my internship at CrossmarX. They developed their own studio that makes creating your own application a lot easier. The language they used to template was Velocity. I had never heard of this but it was actually very easy to learn and use. You can use it through your HTML.
Here a short example from the test application I built there:
`     


       #set($articles = $session.getTable('article'))

	#foreach($article in $articles)
	<div class="block">
		#if($article.isAllowedToUpdate())
		<div class="btn-update">
			<a href="$article.getEditUrl()">Edit</a>
		</div>
		#end
		
		<div class="blogpost">
		#set($url = $article.getUrl())
		#set($id = $article.get('id'))
		#set($comments = $article.getConnectedTable('comment'))
	
		
			<h2>$article.get('titel')</h2>
			
			#if($article.get('foto'))
				<img src="$article.getBlobUrl('foto')" alt='' height="200px">
			#end
			`
**What is templating?**  
I find it very hard to explain what a template engine does in English so I cited the explanation from the backend presentation:
> "A template engine enables you to use static template files in your application. The template engine replaces variables in a template file with actual values, and transforms the template into an HTML file sent to the client." 

There are quite some different templating engines. The ones we learned about during the lectures were EJS and Handlebars but I also know that you can use a templating engine with Wordpress and they use PHP as a script language.

**What templating engine do I use**

I chose to use EJS based on some research between Handelebars and EJS. I thought EJS felt a little more familiar to me because you also use the angle brackets, just like HTML. 
When using a template engine within JavaScript it's crucial that you make a 'view' folder. In this folder you put all your templating files.

Here is some code from my application:  
This example is for a detail page of people from my database, their profiles. 
`
    <%- include('header'); -%>


    <h2 class="gf_heading">Welcome to <%= data.name %>'s profile! </h2>
    <article class="gf_wrapper">
        <ul class="gf_person">
            <li>
                <h3 class="gf_person_name"><%= data.name %></h3>
            </li>
            <li>
                <p class="gf_person_age"><%= data.age %></p>
            </li>
            <li>
                <p class="gf_person_place"><%= data.place %></p>
            </li>
            <li>
                <img src="img/man.jpeg" alt="" class="gf_person_img"></li>
            <li>
                <p class="gf_person_bio"><%= data.bio %></p>
            </li>
        </ul>
        

    </article>

`

### Linters
**What are linters?**  
Javascript linters are a way to increase the quality of your code. They detect (potential) bugs while you're writing your code and they will give you a warning. They inspect the written code and then analyze it.
If any of your code is not correctly defined by the linter a warning is shown. This warning tells you and explains what part of the code might be the cause of the error.

ESlint is one the most known JavaScript linters and is built in most text-editors. 
> "Preprocess code, use custom parsers, and write your own rules that work alongside ESLint's built-in rules. You can customize ESLint to work exactly the way you need it for your project." (https://eslint.org/, 2020)


### Packages
**What are packages?**
> "A package is a reusable piece of software which can be downloaded from a global registry into a developer’s local environment. Each package may or may not depend on other packages."(https://www.freecodecamp.org/news/javascript-package-managers-101-9afd926add0a/, 2020)

The goal of using packages is to make your life easier. Nobody told you that you have to do everything by yourself, as long you mention and credit the creator.

**Which do I use**
For my application I use Node.js and I have been using NPM, the world largest software registry. Here you can find all kinds of packages for different goals. 

The packages I have been using in my project are:
* array-find
* body-parser
* express
* mongodb
* slug
* nodemon


**Sources**
EJS: Docs. (z.d.). Geraadpleegd op 27 mei 2020, van https://ejs.co/#docs

Lab-2. (2020). [Presentatieslides]. Geraadpleegd van https://docs.google.com/presentation/d/1DM7uDHM47PPvr3qjULJF-9qeP8StxW-BS8sSZWMLzYQ/edit#slide=id.g7ded24fd78_0_1941

Tate, D. (2018, 13 maart). JavaScript Templating What is Templating? Geraadpleegd op 4 juni 2020, van https://medium.com/@BuildMySite1/javascript-templating-what-is-templating-7ff49d97db6b

What are JavasScript linters. (2015, 5 november). Geraadpleegd op 4 juni 2020, van https://www.codereadability.com/what-are-javascript-linters/

Doe, J. (z.d.). What is npm. Geraadpleegd op 4 juni 2020, van https://www.w3schools.com/whatis/whatis_npm.asp


