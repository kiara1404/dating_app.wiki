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
> 'A template engine enables you to use static template files in your application. The template engine replaces variables in a template file with actual values, and transforms the template into an HTML file sent to the client.'

There are quite some different templating engines. The ones we learned about during the lectures were EJS and Handlebars but I also know that you can use a templating engine with Wordpress and they use PHP as a script language.

**What templating engine do I use**

I chose to use EJS based on some research between Handelebars and EJS. I thought EJS felt a little more familiar to me.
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
_What are linters?_

_What do I use_

### Packages
_What are packages?_

_Which do I use_


**Sources**

Lab-2. (2020). [Presentatieslides]. Geraadpleegd van https://docs.google.com/presentation/d/1DM7uDHM47PPvr3qjULJF-9qeP8StxW-BS8sSZWMLzYQ/edit#slide=id.g7ded24fd78_0_1941

Tate, D. (2018, 13 maart). JavaScript Templating What is Templating? Geraadpleegd op 4 juni 2020, van https://medium.com/@BuildMySite1/javascript-templating-what-is-templating-7ff49d97db6b

