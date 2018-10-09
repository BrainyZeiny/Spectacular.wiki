## Schema Design

[For Image Link of Schema on Rails:] (https://i.imgur.com/1mUTwMn.png)

## Cart Items 
| column_name       | value           | null  |
| ------------- |:-------------:| -----:|
| user_id    | integer | false | 
| spectacle_id      | integer     |   false |

- Add index: user_id 
- Add index: spectacle_id

#### Cart-Items Associations
- belongs_to Spectacles
- belongs_to User

## User 
| column_name       | value           | null |
| ------------- |:-------------:| -----:|
| user_id    | integer | true |
| username | string     |    true |
| password_digest | string      |    true |
| session_token | string      |    true |

#### User-Associations
- has_many :cartitems
- has_many :cart
   
## Spectacle 
| column_name       | value           | null |
| ------------- |:-------------:| -----:|
| color    | string | true |
| shape | string     |    true |
| material | string      |    true |
| sex | string      |    true |
| title    | string | true |
| description    | text | true |
| price    | float | true |
| fit    | string | true |
| spectacle | string | true

#### Spectacle-Associations
- has_many :cartitems
- has_many :users_cart    



