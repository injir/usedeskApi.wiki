Welcome to the usedeskApi wiki!
# Общие параметры
Каждый метод API имеет собственный набор входных параметров. Помимо этого, существуют общие параметры, которые могут быть использованы во всех методах:
## # метод loadByCompanyLimit
***
* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* name
`{ 'name' => 'name',
                        'type' => 'String',
                        'required' => true}`
* avatar
`{ 'name' => 'avatar',
                        'type' => 'String',
                        'required' => false}`
* position
`{ 'name' => 'position',
                        'type' => 'String',
                        'required' => false}`
* note
`{  'name' => 'note',
                        'type' => 'String',
                        'required' => false}`
* company_id
`{   'name' => 'company_id',
                        'type' => 'CompanyId',
                        'required' => true}`
* zendesk_id
`{  'name' => 'zendesk_id',
                        'type' => 'String',
                        'required' => false}`
* spammer
`{   'name' => 'spammer',
                        'type' => 'Bool',
                        'default' => '0',
                        'required' => false}`
* note
`{  'name' => 'note',
                        'type' => 'String',
                        'required' => false}`
* vip
`{   'name' => 'vip',
                        'type' => 'Bool',
                        'default' => '0',
                        'required' => false}`
* client_company_id
`{  'name' => 'client_company_id',
                        'type' => 'Foreign',
                        'table' => 'Model\Client_companies',
                        'required' => false,
                        'validate' => true}`
## # метод loadAll
***

* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* country
`{ 'name' => 'country',
                            'type' => 'String',
                            'required' => true}`
* city
`{ 'name' => 'city',
                            'type' => 'String',
                            'required' => true}`
* position
`{ 'name' => 'position',
                        'type' => 'String',
                        'required' => false}`
* address
`{  'name' => 'address',
                            'type' => 'String',
                            'required' => true}`
* type
`{    'name' => 'type',
                            'type' => 'String',
                            'required' => false}`

### emails
***
* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* email
`{ 'name' => 'email',
                            'type' => 'String',
                            'required' => true}`

### messengers
***
* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* identity
`{ 'name' => 'identity',
                            'type' => 'String',
                            'required' => true}`
* type
`{ 'name' => 'type',
                            'type' => 'String',
                            'required' => false}`

### phones
***
* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* phone
`{ 'name' => 'phone',
                            'type' => 'String',
                            'required' => true}`
* type
`{  'name' => 'type',
                            'type' => 'String',
                            'required' => false}`

### sites
***
* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* url
`{  'name' => 'url',
                            'type' => 'String',
                            'required' => true}`


### social_networks
***
* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* phone
`{ 'name' => 'phone',
                            'type' => 'String',
                            'required' => true}`
* url
`{  'name' => 'url',
                            'type' => 'String',
                            'required' => true}`
* type
`{  'name' => 'type',
                            'type' => 'String',
                            'required' => false}`


## метод loadByCompanyId
***
* id
`{'name' => 'id',
'type' => 'Int',
'required' => false}`
* name
`{ 'name' => 'name',
                        'type' => 'String',
                        'required' => true}`
* message
`{   'name' => 'message',
                        'type' => 'String',
                        'required' => true}`
* enabled
`{ 'name' => 'enabled',
                        'type' => 'Bool',
                        'default' => '1',
                        'required' => false}`
* company_id
`{'name' => 'company_id',
                        'type' => 'CompanyId',
                        'required' => false}`

## метод loadByParentId
***
### actions
* action
`{   'name' => 'action',
                            'type' => 'String',
                            'required' => true}`
* value
`{ 'name' => 'value',
                            'type' => 'String',
                            'required' => true}`
* id
`{'name' => 'id',
                            'type' => 'Int',
                            'required' => false}`

## Tickets
***
* id
`{  'name' =>'id',
                        'type' => 'String',
                        'required' => false}`
* subject
`{ 'name' => 'subject',
                        'type' => 'String',
                        'required' => true}`
* type
`{   'name' => 'type',
                        'type' => 'String',
                        'variants' => array('question', 'task', 'problem', 'incident', 1, 2, 3, 4),
                        'required' => true}`

* priority
`{ 'name' => 'priority',
                        'type' => 'String',
                        'variants' => array('low', 'medium', 'urgent', 'extreme', 1, 2, 3, 4),
                        'required' => true}`
* status_id
`{    'name' => 'status_id',
                        'type' => 'Foreign',
                        'table' => 'Ticket_statuses',
                        'validate' => false,
                        'required' => true}`
* client_id
`{   'name' => 'client_id',
                        'type' => 'Foreign',
                        'table' => 'Clients',
                        'required' => true}`
* assignee_id
`{  'name' => 'assignee_id',
                        'type' => 'Int',
                        'required' => false}`
* channel
`{   'name' => 'channel',
                        'type' => 'String',
                        'required' => true}`
* email_channel_id
`{ 'name' => 'email_channel_id',
                        'type' => 'Foreign',
                        'table' => 'Company_email_channels',
                        'required' => false}`
* email_channel_subject
`{     'name' => 'email_channel_subject',
                        'type' => 'String',
                        'required' => false}`
* email_channel_email
`{  'name' => 'email_channel_email',
                        'type' => 'String',
                        'required' => false}`
* company_id
`{   'name' => 'company_id',
                        'type' => 'CompanyId',
                        'required' => true}`

## Users
***
* id
`{   'name' => 'id',
                        'type' => 'Id'}`
* email
`{ 'name' => 'email',
                        'type' => 'String',
                        'required' => true}`
* password
`{     'name' => 'password',
                        'type' => 'String',
                        'required' => true}`

* avatar
`{     'name' => 'avatar',
                        'type' => 'String'}`
* name
`{    'name' => 'name',
                        'type' => 'Int',
                        'required' => true}`
* position
`{    'name' => 'position',
                        'type' => 'String'}`
* phone
`{  'name' => 'phone',
                        'type' => 'String'}`
* note
`{  'name' => 'note',
                        'type' => 'String'}`
* role
`{ 'name' => 'role',
                        'type' => 'String',
                        'required' => true}`
* user_group_id
`{   'name' => 'user_group_id',
                        'type' => 'Int'}`
* company_id
`{  'name' => 'company_id',
                        'type' => 'CompanyId',
                        'required' => true}`
* reply_behavior
`{   'name' => 'reply_behavior',
                        'type' => 'String'}`
* lang
`{       'name' => 'lang',
                        'type' => 'String'}`
* client_company_id
`{    'name' => 'client_company_id',
                        'type' => 'Int'}`
