# EDR algo

Emotion driven recommendation algorithm

A recommendation algorithm that periodically prompts user for the emotion of the next batch of content.

## Why

There is this video by CGP Grey called ' I Dare You to Watch This Without Getting Angry ' (the title might have been different in the past) that really stuck in my head.

The realization is simple - anger begets anger. Memes that spread through the 'pissed off' channel are simply dominant and humans might not be conscious about it.
I try to avoid interacting with anger inducing content in the internet, but is also gets me sometimes - the only social media platform I currently use is X and from time to time I have to ban someone because they write something incendiary. I do not want to waste more time than I need so I just block and move on (luckily this one is easy on X, some platforms make it hard to block).
The thing is - I am not immune. Sometimes I spend way too much time to read something that is negative value in my life. Sometimes I waste time to respond. All that fuels the algorithm, because I decided to interact with something I hate and in the end I get more of useless shit on my feed.

I was wondering - would the people actively choose to view anger driving content if they had the choice? Maybe, maybe not. The issue is that there is no way to opt out of stuff like that, at least not explicitly.

This is where EDR algorithm comes in.

## What

I would like this project to have two distinct parts:
- the recommendation algorithm itself that takes into account not only the expected value of a given post for a given user, but also the type of content. Obviously we want to have things like 'sadness', 'awe', 'anger', but maybe type of topic as well? like 'IT', 'nature', 'space'
- POC website that shows how this would look like in practice. User is prompted to choose the leading tag for the upcoming feed and algo serves the content on the feed. User can change this any time using the tool on the right (using 3 main columns like X)

We need content to realize that. I was wondering if we could use live X or is this unfeasible? Should we stuck to pre-created content? Can we scrape things like TikTok, Instagram etc?
This is basically classifier (emotion, topic) and recommendation algo and a simple web app.

## How

This is POC; the website has to be as simple as possible.

For classifier and algorithm; the classifier is a multiclass classifier. Do not know if SVM or NN is the best choice here. Maybe something else. LLM is also a valid choice but might be costly, but also easy to implement I guess. Not necessarily fast.
Recommender system - no idea, not done that previously

## Sources

`ssrn_id2013137_code502159.pdf` - paper that outlines how viral the content is wrt emotion that it evokes
