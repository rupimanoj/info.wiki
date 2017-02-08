* Long live Age of recommendation..Transforming from information to recommendation
* Era of Search to Era of Discovery
* In search/Personalization search you have an explicit query
* Paradox of Choice..People get overloaded with choice..Making a choice involves cost
* Narrow the choices and present it to user
* Two third of Netflix movies are recommended.Not by Query
* Amazon 35 percent of sales through recommendations
* Estimate a Utility function that automatically predicts how user will like an item.
* Can be based on past behavior, relation to other users, Item similarity or context.
* C -> Set of Users S -> items
* C x S -> R..totally ordered set..we want to choose sub sample of S that maximizes u
* Importance of time in recommendation systems..How to incorporate into formulation
* Two may process as in any other machine learning..Offline component and online content
* Online gives you context for recommending (Context -> Location Or Time)
* Collaborative Filtering..Based on Past user behavior
* No domain expertise is required, It is agnostic
* We are leveraging the relationship between users
* User based approaches and Item based approaches...Similarity between items is decided only based on user behavior in the past.
* Content based..Irrespective of user history concentrate on features of item
* Personalized learning to Rank..Learning to rank is extremely important as part of RS
* Demographic and Social Recommendations
* Hybrid approach
* How RS can be associated with Data Mining
* RS -> ML + All other those things..User interface, system requirements, Serendipity, Privacy related issues
* Explore VS Exploit
* CF APPROACH --Controlling amount of Serendepity..its not on past data..its explore approach
* What works???
* If you have only one developer what you will do?
* Collaborative filtering blindly..if you don't have domain knowledge..
* But CF wont solve cold start case
* Data  preprocessing -> Outlier removal, Denoising, Removal of global effects
* Dimensionality Reduction..Using MF/SVD
* Matrix Factorization + CF second best guess
* List of m Users and n Items
* Explicit opinion or Implicit Opinion
* Usually implicit is better than explicit..Implicit is easy to get
* Explicit can be noise..Ratings are noisy..We give Aspirational ratings
* Do you want to watch documentary everyday..I like average comedy daily
* Explicit is also much harder to get
* Find neighbors of active user and generate a prediction..A rating that would be given by the target user to the product
* Pros - Requires minimal domain knowledge, produces good enough results in most cases
* Cons - Need reliable user feedback data, will not consider contextual information such as at session level , requires items to be standardized..catalouge of items is very large..result in sparse matrix..
* Non - collaborative can be simiple o fbase lining..do the average of all users
* Nearest neighbour approach as collaborative filtering
* MAE VS RMS
* Improving from base lining is difficult
* CineMatch Algorithm
* Netflix winning algorithm - RMS is 0.8 compared to RMS 1.0 of average method
* What is A/B testing?
* How over fitting is described in RSystems?
* Any more FEngineering is required other than considering user ratings
* No clicks into features for example
* No entry into feature engineering
* How I get weights in user collborative filtering..
* Pearson Co-relation
* Instead of thinking equally similar..it should be weighted
* Pearson Co-relation and Cosine rule
* How/Why do we restrict the users..? Data Sparsity..?
* What if your neighbors did not rate the other products?
* How to scale CF?
* Practicals limit on sparsity of matrix?
* Where to consider computational complexity?
* Poor relation among like minded but sparse-rating user.....? What if availabel ratingsare disjoint..
* Latent models in RS
* Compacting sparse to dense in Latent models
* Instead of items..into topics, or say generes of movies..that is idea of latent modelling
* Item based collaborative filtering
* Similarity between users vs similarity between items
* Exact same information is used in both methods
* Comparison of User vs Item based collaborative filtering
* CF have no of users at least one tenth of the size of the product catalouge
* Sparsity Problem in netflix problem..
* 500,000 USERS * 17,000 = 8,500 M positions..Out of which only 100 M ratings are given
* PCA, Clustering, Matrix Factorization for dimensionality reduction
* O(MN)..but in practice O(M+N) M users N products
* Scalability problem
* Instead of dimensionality reduction..Can use clustering approaches
* Only compute similarity for similar users
Model based Collaborative Filtering Algorithms:
* Memory based and Model based
* Netflix prize in model based CF
* SVD..Matrix factorization RBM ALGORITHMS for prize winning
* Linear blend gave 0.88 of above algorithms
* Limitation: Not adaptable as user add ratings in model base done
* m X n = ( m X r )   ( r X r )  ( r X n ) MFactorization
* simon Funk's SVD
* Latent no of factors..
* SVD using stochastic gradient descent or any iterative optimization problem
* User factor vector..Item factor vector
* low-rank approximate factorizations
* Matrix decomposition  is  a powerful technique to find the hidden structure behind the data. SVD, PCA, NMF,etc.,are popular decomposition models
* LOW RANK APPROXIMATE FACTORIZATION
* LEAST SQUARE MATRIX FACTORIZATION
* SVD
* Non negative matrix factorization

