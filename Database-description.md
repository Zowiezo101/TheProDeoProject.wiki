This chapter will give an explanation on the database tables and the connections between them.

## Main tables
Main tables are the ones that store details and information on specific subjects, like people and locations. Below is a table with some information on each main table and what their purpose is. 

| Name | Description |
| --- | --- |
| blog | Stores the website blogs. | 
| users | Stores the different users that can add blogs to the website. |
| books | The list of Bible books and their information. |
| events | Events describe things that have happened in the Bible like chapters in a book. It only contains descriptions of actions taken and things that are done. |
| activitys | Smaller parts of the events. The name seems like a typo, but is deliberately chosen. This way every table has the singular object + "s" as the name, which is useful for repeating code for the website. |
| peoples | The list of every persons name mentioned in the Bible. |
| locations | The list of every locations name mentioned in the Bible. |
| specials | The list of objects and other things mentioned in the Bible, that are not people or locations. |
| notes | Thoughts, small bits of information and other notes that are not directly from the Bible. |
| sources | Sources and locations that notes and information are taken from or based on. |

## Link tables
Link tables are used to store connections between records from main tables, or to store extra information those records. Below is a table with some information on each link table and what their purpose is. 

| Name | Description | Tables |
| --- | --- | --- |
| activity_to_aka | Stores any Bible verses this activity is described in | Activitys |
| event_to_aka | Stores any Bible verses this event is descr in | Events |
| location_to_aka | Stores any additional names this location is known as | Locations |
| people_to_aka | Stores any additional names this person is known as | Peoples |
| activity_to_event | Connects activities to events | Activitys, Events |
| activity_to_parent | Connects activities to other activities in a child-parent relation | Activitys |
| event_to_parent | Connects events to other events in a child-parent relation | Events |
| people_to_parent | Connects people to other people in a child-parent relation | Peoples |
| location_to_activity | Connects locations to activities | Locations, Activitys |
| people_to_activity | Connects people to activities | Peoples, Activitys |
| special_to_activity | Connects specials to activities | Specials, Activitys |
| people_to_location | Connects people to locations | Peoples, Locations |
| note_to_item | Connects notes to any of the other main tables | Notes, Books, Events, Activitys, Peoples, Locations, Specials |
| note_to_source | Connects notes to their respective sources | Notes, Sources |

## Language tables
Language tables contain translations for the main tables and two link tables. The columns of the main tables that contains text based information are also present in the corresponding translation tables.

| Name |  Table |
| --- |  --- |
| activitys_lang | Activitys |
| books_lang | Books |
| events_lang | Events |
| location_to_aka_lang | Location_to_aka |
| locations_lang | Locations |
| notes_lang | Notes |
| people_to_aka_lang | People_to_aka |
| peoples_lang | Peoples |
| specials_lang | Specials |

## Type tables
Type tables contain a column with numerical values and a second column with text values. These tables are used to prevent typos and allow other tables to simple use a numerical value. This value can then be translated to a text value using the type tables.

| Name | Description | Table |
| --- | --- | --- |
| type_gender | Containing the two biological sexes | Peoples |
| type_item | The names of the main tables | Notes |
| type_location | Different types of locations, like "well" or "moutain" | Locations |
| type_note | Different types of notes that can be saved in the Notes table | Notes |
| type_people | The relation a person had with a location (e.g. born, died or lived there) | People_to_location |
| type_special | What the object/concept in the Specials table best can be described as | Specials |
| type_tribe | Which of the twelve tribes of Israel this person belongs to | Peoples |

## PHPMyAdmin
If you want learn more about the columns of each table, you can go to [PHPMyAdmin](http://localhost:8080/index.php?route=/server/sql) after starting the Docker database server and using the following SQL query:
```
SELECT table_name, column_name, column_comment FROM INFORMATION_SCHEMA.COLUMNS WHERE table_schema = 'bible';
```

This query will show the description that has been added to every column via a column comment.
