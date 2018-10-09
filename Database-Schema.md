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
| user_id    | integer | false |
| username | string     |    false |
| password_digest | string      |    false |
| session_token | string      |    false |

#### User-Associations
- has_many :cartitems
- has_many :cart
   
## Spectacle 
| column_name       | value           | null |
| ------------- |:-------------:| -----:|
| color    | string | false |
| shape | string     |    false |
| material | string      |    true |
| sex | string      |    true |
| title    | string | false |
| description    | text | true |
| price    | float | false |
| fit    | string | false |
| spectacle | string | false

#### Spectacle-Associations
- has_many :cartitems
- has_many :users_cart    



