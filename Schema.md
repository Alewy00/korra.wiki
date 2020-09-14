

USER

| column name     	| date type  	| constraints             	|
|-----------------	|------------	|-------------------------	|
| id              	| integer    	| not null, primary key   	|
| email           	| string     	| not null, index, unique 	|
| username        	| string     	| not null, index, unique 	|
| password_digest 	| string     	| not null                	|
| session_token   	| string     	| not null, index, unique 	|
| created_at      	| datetime   	| not null                	|
| updated_at      	| datetime   	| not null                	|

Question

| column name 	| data type 	| constraints                 	|
|-------------	|-----------	|-----------------------------	|
| id          	| integer   	| not null, primary key       	|
| body        	| string    	| not null                    	|
| author_id   	| integer   	| not null, index,foreign key 	|
| topic_id    	| integer   	| index,foreign key           	|
| updated_at  	| datetime  	| not null                    	|
| created_at  	| datetime  	| not null                    	|

Answer 

| column name 	| data type 	| constraints                   	|
|-------------	|-----------	|-------------------------------	|
| id          	| integer   	| not null, primary key         	|
| body        	| string    	| not null                      	|
| author_id   	| integer   	| not null, index,foreign key   	|
| question_id 	| integer   	| not, null, index, foreign key 	|
| updated_at  	| datetime  	| not null                      	|
| created_at  	| datetime  	| not null                      	|

Topics

| column name 	| data type 	| constraints           	|
|-------------	|-----------	|-----------------------	|
| id          	| integer   	| not null, primary key 	|
| title       	| string    	| not null              	|
| updated_at  	| datetime  	| not null              	|
| created_at  	| datetime  	| not null              	|


