## USERS

column name	data type	 details

* id	        integer	         not null, primary key

* username	string	         not null, indexed

* email	        string	         not null, indexed, unique

* phone_number    integer          not null

* img_url         string	         not null

* password_digest	string	         not null

* session_token	string	         not null, indexed, unique

 

## SPOTS

column name     data type	 details

* id	        integer	         not null, primary key

* description	string	         not null

* location	string	         not null

* image_url	datetime	 not null

* rating	        datetime	 not null

* number of beds	string 	         not null

* user_id	        integer	         not null, foreign_key

* price		integer          not null

* roomType	string	         not null

* cancellations	string	         not null

* House rules	string	         not null

* reviews	        string	         not null



## BOOKINGS

column name	data type	 details

* id	        integer	         not null, primary key

* user_id	        integer	         not null, foreign key

* spot_id	        integer	         not null, foreign key

* start_date	date	         not null

* end_date	date	         not null

* guest_number	integer	         not null



## REVIEWS

column name     data type	details

* id	        integer	        not null, primary key

* writer_id	integer	        not null, foreign key

* spot_id	        integer	        not null, foreign key

* rating	        integer	        not null

* review	        string	        not null