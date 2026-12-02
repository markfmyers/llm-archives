# llm-archives

### Instructions

Click the "Use this template" button for this repository and choose "Create a new repository". You can give it the same name (llm-archives).

Once it's ready, go to [Groq](https://console.groq.com/keys) and follow the directions to get an API key. You'll need to login (or create an account if you don't have one).

Copy the API key value and then click on the Settings of your GitHub repository and click on "Secrets and variables" on the left side, then choose "Codespaces"

Click the green "New Repository Secret" button and paste your API Key into the "Secret" box, then put GROQ_API_KEY in the Name box above it. Click "Add Secret" and click on the name of the repository to return to the main page.

From there, click the green "Code" button and create a new Codespace in the Codespaces tab.

In the Terminal type the following: pip install requests groq beautifulsoup4 feedparser and hit enter.

Then type: python get_stories.py

You should see a file called maryland_matters_posts.json appear. Let's look at it. It contains some details of recent Maryland Matters stories.

Back in the Terminal, type: python entity_extraction.py and watch the output.

Reflection:

The output was solid with a few flaws. Every identifiable person/place/organization was identified, with a few that surprised me. The story identifies The Baltimore Banner's reporting on Angela Alsobrooks, and then lists Baltimore as a place in the story, saying it was implied. That one I am not sure is essential. Separately, it pulled the name of Kilmar Abrego Garcia, whose name appears in a sidebar link between paragraphs. While it did objectively do its job, Garcia is not relevant to this story, so I am not sure his inclusion is necessary. I am content that this task swiftly identified every name/place/organization included in the story, though it could improve with some further measures to determine whether the connection is worth distributing in the response to this prompt.

The Diamondback could use this for their stories as a way to freshen their tag usage. For the story I linked, it includes the following tags:

- chris van hollen 
- Chuck Schumer 
- congress 
- democrats 
- Sen. Chris Van Hollen 
- senate 
- Senate majority leader

I think these aren't the most efficient way to compile important entities in the story. Some of them are repetitive and can be confusing (Van Hollen and Sen. Van Hollen). The entities for each story using a refined version of this process could form a robust entity library for their archive which would help the newsroom in their indexing and scanning of their previous coverage.