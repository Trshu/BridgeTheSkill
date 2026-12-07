# Developer interfaces

The Streamlit app calls Python modules directly. Run database initialization before launching the app.

|Interface|Contract|
|-|-|
|`database.initialize(db\_path=None)`|Creates the schema and loads the sample catalog when empty. Uses the project database by default.|
|`database.get\_roles()` and `database.get\_skills()`|Return lists of dictionaries used to populate the role and skill selectors. Roles expose `id` and `title`. Skills expose `id` and `name`.|
|`database.get\_required\_skills(role\_id)`|Returns the set of skill IDs required by the specified role.|
|`database.get\_courses()`|Returns course records with titles, descriptions, URLs, and skill names.|
|`recommendations.analyze\_skills(role\_id, skill\_ids)`|Takes the selected role ID and a list of existing skill IDs. Returns up to three course dictionaries with `title`, `score`, and `explanation`.|
|`alpha\_analysis.analyze(role\_id, skill\_ids)`|Returns missing skill names, course records, and a source label. Uses catalog matching if the recommendations module is absent.|

The engine identifies missing skills by set difference, ranks courses using TF-IDF and cosine similarity, and uses matching course skill tags to explain recommendations. Scores are similarity values, not probabilities.

