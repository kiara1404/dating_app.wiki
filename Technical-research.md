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
_What is templating?_
I find it very hard to explain what a template engine does in English so I cited the explanation from the backend presentation:
> 'A template engine enables you to use static template files in your application. The template engine replaces variables in a template file with actual values, and transforms the template into an HTML file sent to the client.'

 

_What templating engine do I use_


### Linters
_What are linters?_

_What do I use_

### Packages
_What are packages?_

_Which do I use_