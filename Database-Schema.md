# Users
| Column Name     |  Data Type    | Details                   |
| :-----------:   |:-------------:| :----:                    |
|      id         |    Integer    | not null, primary key     |
|     email       |    String     | not null, unique, index   |
| password_digest |    String     | not null, unique to email |
| session_token   |    String     | not null, unique          |
|   created_at    |    String     | not null                  |
|   updated_at    |    String     | not null                  |



# Notes
| Column Name     |  Data Type    | Details                                 |
| :-----------:   |:-------------:| :----:                                  |
|      id         |    Integer    | not null, primary key                   |
|     title       |    String     | not null, unique on notebook_id, index  |
|    content      |    String     | not null                                |
|     user_id     |    Integer    | not null, foreign key, index            |
|  notebook_id    |    Integer    | not null, foreign key, index            |
|   created_at    |    DateTime   | not null                                |
|   updated_at    |    DateTime   | not null                                |

# Notebooks
| Column Name     |  Data Type    | Details                      |
| :-----------:   |:-------------:| :----:                       |
|      id         |    Integer    | not null, primary key        |
|     title       |    String     | not null, unique on user_id  |
|    user_id      |    String     | not null, index, foreign key |
|   created_at    |    DateTime   | not null                     |
|   updated_at    |    DateTime   | not null                     |


# Tags
| Column Name     |  Data Type    | Details                   |
| :-----------:   |:-------------:| :----:                    |
|      id         |    Integer    | not null, primary key     |
|     label       |    String     | not null, unique          |
|   created_at    |    String     | not null                  |
|   updated_at    |    String     | not null                  |

# Taggings

| Column Name     |  Data Type    | Details                                         |
| :-----------:   |:-------------:| :----:                                          |
|      id         |    Integer    | not null, primary key                           |
|     tag_id      |    Integer    | not null, foreign key, unique on note_id, index |
|    note_id      |    Integer    | not null, foreign key, unique on tag_id, index  |
|   created_at    |    String     | not null                                        |
|   updated_at    |    String     | not null                                        |


Evernote MVP's:
 
* Notes
* Notebooks
* Tags
* Rich-text editing
* Bonus: Reminders
* Bonus: Search
* Bonus: Auto save
> I am a blockquote