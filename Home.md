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