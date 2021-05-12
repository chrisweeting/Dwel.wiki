**Users**
-----
|  column name | data type  |  details | 
|---|---|---|
|  id |integer  |not null, primary key   |   |   |
|  email |string   |not null, unique   |   |   |
|  password digest |string  |not null  |   |   |
|session token|string|not null|
|created at |datetime | |
|updated at |datetime | |

* index on email
* index on session token

**Listings**
---
|  column name | data type  |  details | 
|---|---|---|
|  id |integer  |not null, primary key   |   |   |
|uploader id|integer|not null, foreign key|
|  street address |string   |not null   |   |   |
|city|string|not null|
|state|string|not null|
|postal code|integer|not null|
|  description |string  |not null  |   |   |
|images|array|not null|
|status|string|not null|
|price|integer|not null|
|type|string|not null|
|sq ft|integer|not null|
|lot size|integer||
|year built|integer||
|created at |datetime | |
|updated at |datetime | |

* index on id

```//status will show if a listing is "for sale", "for rent"```

**Likes**
---
|  column name | data type  |  details | 
|---|---|---|
|  id |integer  |not null, primary key   |   |   |
|  liker id |integer   |not null, foreign key   |   |   |
|  listing id |integer  |not null, foreign key  |   |   |
|created at |datetime | |
|updated at |datetime | |

* index on liker id
* index on listing id

**Searches**
---
|  column name | data type  |  details | 
|---|---|---|
|  id |integer  |not null, primary key   |   |   |
|  user id |integer   |not null, foreign key   |   |   |
|  street address |string   |   |   |   |
|city|string||
|state|string||
|postal code|integer||
|status|string||
|price|integer||
|type|string||
|sq ft|integer||
|lot size|integer||
|year built|integer||
|created at |datetime | |
|updated at |datetime | |

* index on [id, user id]
