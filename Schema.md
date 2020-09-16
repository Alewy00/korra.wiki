

**USER**

| column name     	| date type  	| constraints             	|
|-----------------	|------------	|-------------------------	|
|**id**         	| integer    	| not null, primary key   	|
| **email**         	| string     	| not null, index, unique 	|
| **username**        	| string     	| not null, index, unique 	|
| **password_digest** 	| string     	| not null                	|
| **session_token**  	| string     	| not null, index, unique 	|
| **created_at**     	| datetime   	| not null                	|
| **updated_at**      	| datetime   	| not null                	|

* References **Question** through a _has_many_ relationship
* References **Answer** through a _has_many_ relationship

**Question**

| column name 	| data type 	| constraints                 	|
|-------------	|-----------	|-----------------------------	|
|**id**         	| integer   	| not null, primary key       	|
| **body**        	| string    	| not null                    	|
| **author_id**  	| integer   	| not null, index,foreign key 	|
| **updated_at** 	| datetime  	| not null                    	|
| **created_at** 	| datetime  	| not null                    	|

* References **User** through a _belongs_to_ relationship
* References **Answer** through a _has_many_ relationship
* Optional reference to **Topic** through a _belongs_to_ relationship


**Answer**

| column name 	| data type 	| constraints                   	|
|-------------	|-----------	|-------------------------------	|
| **id**          	| integer   	| not null, primary key         	|
| **body**        	| string    	| not null                      	|
| **author_id**  	| integer   	| not null, index,foreign key   	|
| **question_id**	| integer   	| not, null, index, foreign key 	|
| **updated_at**  	| datetime  	| not null                      	|
| **created_at**  	| datetime  	| not null                      	|

* References **User** through a _belongs_to_ relationship
* References **Question** through a _belongs_to_ relationship

**Topic**

| column name 	| data type 	| constraints           	|
|-------------	|-----------	|-----------------------	|
|**id**         	| integer   	| not null, primary key 	|
| **title**      	| string    	| not null              	|
| **updated_at**  	| datetime  	| not null              	|
| **created_at**  	| datetime  	| not null              	|

* References **Question** through a _has_many_ relationship

**Question_topics**

| column name 	| data type 	| constraints                  	|
|-------------	|-----------	|------------------------------	|
| **question_id** 	| integer   	| not null,index,foreign key   	|
| **topic_id**   	| integer   	| not null, index, foreign key 	|
| **updated_at**	| datetime  	| not null                     	|
| **created_at** 	| datetime  	| not null                     	|

* Join Table between **Question** and **Topic**



