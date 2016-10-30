Welcome to the usedeskApi wiki!
# Общие параметры
Каждый метод API имеет собственный набор входных параметров. Помимо этого, существуют общие параметры, которые могут быть использованы во всех методах:
## # метод loadAll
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
