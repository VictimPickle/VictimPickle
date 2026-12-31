# Mobin Ghorbani

I study computer science at the University of Tehran. I work on probabilistic models, recommender systems and Persian NLP. I use Python, C++ and SQL.

[Email](mailto:mobinghorbanihokmabad@gmail.com) · [Repositories](https://github.com/VictimPickle?tab=repositories)

## [Where is the robot?](https://victimpickle.github.io/robot-localization-hmm/)

At step 36, the model misses the robot by two squares. The red arrow marks its actual position. The outline shows the model’s best guess.

[![Filtering puts the robot in the wrong cell. Smoothing recovers its position using later sensor readings.](https://raw.githubusercontent.com/VictimPickle/robot-localization-hmm/main/docs/step-36.png)](https://victimpickle.github.io/robot-localization-hmm/)

With only the readings available at that moment, the filter assigns **14.6%** probability to the correct cell. Using the full recording, the smoother assigns **89.2%**. I implemented both passes and Viterbi decoding over a sparse transition graph, then checked them against exhaustive path enumeration on a small grid.

[Replay the experiment](https://victimpickle.github.io/robot-localization-hmm/) · [Read the implementation](https://github.com/VictimPickle/robot-localization-hmm/blob/main/localization/inference.py) · [Compare sensor combinations](https://github.com/VictimPickle/robot-localization-hmm#how-much-does-each-sensor-help)

## Other experiments

**[CineScope](https://github.com/VictimPickle/movie-recommendation-systems) · Movie recommendations**  
I split 100,836 MovieLens ratings by time and ranked unseen films for 96 eligible test users. The strongest result came from a simple historical activity baseline. It scored **0.337 NDCG@10**, ahead of SVD at 0.254 and the validation-selected hybrid at 0.249. [Full results](https://github.com/VictimPickle/movie-recommendation-systems/blob/main/experiments/results.json)

**[Persian product reviews](https://github.com/VictimPickle/QB12-AI-P03) · Text classification**  
My part of this team project was predicting whether a reviewer recommends a product. I used word and character TF-IDF features with a linear SVM. Holding out entire products and removing repeated text across splits makes it harder for the classifier to rely on familiar reviews. [Evaluation tests](https://github.com/VictimPickle/QB12-AI-P03/blob/main/tests/test_reviews.py)

**[UT Dining](https://github.com/VictimPickle/UT-Dining-Desktop) · Browser automation**  
I built a Chrome extension for the university dining portal. It tracks meal availability and keeps a record of confirmed reservations across popup sessions. A simulated portal lets me [test the reservation flow](https://github.com/VictimPickle/UT-Dining-Desktop/tree/main/tests/chrome) without placing real orders.

More work in [Markov decision processes](https://github.com/VictimPickle/MDP-Gridworld), [automata](https://github.com/VictimPickle/automata-simulator-suite) and [applied statistics](https://github.com/VictimPickle/statistical-methods-wrestling).
