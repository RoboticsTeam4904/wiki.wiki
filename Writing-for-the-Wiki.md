# Wiki Writing Guidelines

## Materials

- GitHub repo access
- a basic knowledge of Markdown
- a text or Markdown editor

## Essential Knowledge
In the end, remember that these guidelines exist to *guide* you in writing. You, as the author, can and should use your own judgement to decide what is and isn't helpful, necessary, and graciously professional; you should be proud of your work and break these "rules" if you feel you need to.

Also, *please* try to fix little formatting errors in Markdown. It's really fussy; for example, a numbered list won't work write without the proper preceding spacing. I suggest using a Markdown GUI like MacDown or Mou (both available via `$ brew cask install` / http://caskroom.io), especially since the GitHub editor is weird; for example, the "undo" functionality undoes way too much.

Finally, if you aren't familiar with Markdown, there exist copious resources for your consumption. We recommend the following:

1. Complete @gjtorikian's [MarkdownTutorial](https://www.markdowntutorial.com) for an introduction to the syntax.  
2. Read up on [Github flavored Markdon](https://guides.github.com/features/mastering-markdown/#GitHub-flavored-markdown), an extension of Markdown syntax that adds a few features and is automatically enabled on GitHub .md files.

## Determine the Page Type
Is your article a...  
...tutorial?  
...research writeup?

*more to be added here later*

## Writing Tutorials

**Elements of a Tutorial**  (in order of appearance)

1. Provide a time estimate. Format it like:  
	`**Time Required:** 5-10 minutes`
2. If any prerequesties are required, list them:  
	`**Prerequesites:** 5-10 minutes`
3. Break the procedure into broad steps, and give each one a section title:  
	`## I. Cloning the Repo`
4. Using Markdown numbered lists, explain each step:

		1. Open Eclipse.  
		2. Go to Help --> Install New Software```.
5. If you find it especially difficult to explain certain steps, use screenshots to illustrate. (you probably want to remove any personal information visible)
6. Finally, list common issues/mistakes/blockers that someone might run into in a troubleshooting section at the bottom of the page.  
	`### Troubleshooting`
7. Feel free to include notes/NBs wherever you see fit:
	`*Note: Do stuff and don't do other stuff.*`
8. Add links to any relevent resources, sources, etc.

## Writing Up Research

1. Put a table of contents.
2. Use headings (like those in tutorials) to seperate sections.
3. List your sources at the bottom of your document.
4. At the top of the document, record the current date:  
	`**Last Updated:** mm/dd/yy`  
	If you update the article, update this value.