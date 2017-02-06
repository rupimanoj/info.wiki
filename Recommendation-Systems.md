Let us explore the recommendation systems <br/>

Recommender systems are systems that help users discover items they may like. Unlike wiki defination where it says only about predicting the rating user would give. <br/.

Four main paradigms:
* Collaborative filtering
* Content-based filtering
* Social - demographic recommendation
* Contextual recommendation

Advantage of collaborative filtering : <br/>
* Collaborative filtering is independent of item properties. All you need to get started is user and Item Id's and some notion of preferences by users for items.
Problems
* How to deal the case of cold-start even if you have million records available.
* Often performs pretty poorly when there are only a few ratings
* If preferences matrix is sparse, it never works out of box. It always needs tweaks.
<br/><br/><br/>

Content based filtering:
* Use meta data availble sucha s movie stars, book authors and music genres
* How do you define item similarity and too static over time and too homogeneous to be useful.
<br/><br/>
Social and demographic recommendations:
* Just by looking at fb close friend's likes..?
* Privacy concerns need to be carefully addressed to ensure that users are comfortable with using the systems.
<br/><br/>
Contextual
* Recommends something that match user context
* Preference to context than just hostory
* Contextual information is not always easily available and there is a risk of creeping out the user.
<br/><br/>
Non-Trivial things of recommendation systems:
* User interface
* Diversity of items and coverage
* Serendepity/Novelty
<br/><br/>
* Offline evaluation problems: Inherent data bias
* Washing machine -> Show dyer....Short videos/music again show same thing in this case..
* How explaination influence decision of purchasing
* Gifts recommendation..Likes are not time proof..History of ebvents may not help you..
* Latent Dirichlet Allocation (LDA) in collaborative filtering
* Online vs offline recommendation systems
* online evaluation of weights in ensemble modelling
* Recommend er systems vs personification systems
* Can I call web-search as recommendation system..Can we treat it as collaborative filtering approach?

