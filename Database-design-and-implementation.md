# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

The database includes four models: Movie, Genre, Review and User.

The Movie model holds basic information about a movie - it's title, release year and a description. Movies have a many-to-many relationship with the Genre model as one movie can belong to multiple genres and there can be multiple movies in one genre. Additionally, movie also has a one-to-many relationship with reviews, because a review always belongs to just one specific movie, but a movie can have multiple reviews.

The User model includes user information, such as the username, user creation date, age and gender. Users have a one-to-many relationship with the reviews they have made.

The Review model includes an integer rating between 1 and 5, a possible written comment limited to 512 characters and the date the review was created. It also holds the movie_id and user_id foreign keys that connect it to the respective movie and user.

The Genre model simply holds the name of a genre and the model is used in populating the Movie model's genre information.

**Movie**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer |  |  | | primary key | 
| title | string | max. 64 characters | Title of the movie | not null, unique |  |
| release_year | integer |  | Release year | not null |  |
| description | string | max. 512 characters | Short description/summary of the movie |  |  |
| average_rating | float |  | Average rating from all the reviews given to the movie |  |  |

**Review**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer |  |  |  | primary key | 
| rating | integer | integer values between 1-5 |  | not null |  |
| comment | string | max. 512 characters | Written review |  |  |
| date | date |  | Review creation date | not null |  |
| movie_id | integer |  |  | not null | Foreign key referring to the movie table (movie.id) |
| user_id | integer |  |  | not null | Foreign key referring to the user table (user.id) |

**Genre**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer |  |  | | primary key | 
| name | string | max. 32 characters | Name of the genre | unique, not null |  |

**User**

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
| id | integer |  |  | | primary key | 
| username | string | max. 32 characters |  | unique, not null |  |
| age | integer |  |  | not null |  |
| gender | integer | 1 = "male", 2 = "female", 3 = "other" (Inspired by ISO/IEC 5218) |  | not null |  |
| account_creation_date | date |  | Date when the user profile was created | not null |  |

**Relation diagram**

The black arrows in the relation diagram represent the many-to-many and one-to-many relations between the different database tables.

![](https://github.com/hennaoj/Movie-Rating-System/blob/main/wiki_images/relation_diagram.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
| Database Descriptions, Tables and Relation Diagram | Henna Ojala | 2.5h | 
| Updated wiki tables and created three scripts | Joona Meriläinen | 4h | 
| Added more functionality to the database | Joonas Sutinen | 4h | 
|||| 
|||| 
|||| 