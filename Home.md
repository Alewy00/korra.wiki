Welcome to the korra wiki!

USER

| column name     	| date type  	| constraints             	|
|-----------------	|------------	|-------------------------	|
| Id              	| integer    	| not null, primary key   	|
| email           	| string     	| not null, index, unique 	|
| username        	| string     	| not null, index, unique 	|
| password_digest 	| string     	| not null                	|
| session_token   	| string     	| not null, index, unique 	|
| created_at      	| datetime   	| not null                	|
| updated_at      	| datetime   	| not null                	|
